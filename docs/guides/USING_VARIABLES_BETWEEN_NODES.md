# Using Variables Between Nodes: Cross-Step Data Flow & Incremental ETL Guide

In Flow, pipeline nodes do not run in isolation—every node shares a thread-safe in-memory [`Registry`](../variables.md) that allows outputs from one step to parameterize, branch, or drive subsequent steps across databases, scripts, templates, HTTP APIs, and message brokers.

This guide covers how variables are produced and consumed across nodes, starting with the classic **incremental high-watermark replication pattern** (`<sql>` querying `MAX(loaddate)` on `target_db` → `<sql_bulk>` streaming new rows from `source_db`), followed by a complete node-by-node reference and multi-node patterns.

---

## 1. How Data Moves Between Nodes

```mermaid
flowchart LR
    subgraph Init["1. Startup Initialization"]
        VARS["&lt;variables&gt; + -config + -vars"]
    end

    subgraph Producer["2. Producer Node (e.g., &lt;sql&gt;)"]
        P_EXEC["Execute Step"] --> P_OUT["Store Result in Registry:<br/>• output_variable='MaxLoadDate'<br/>• LAST_OUTPUT"]
    end

    subgraph Registry["*flow.Registry"]
        STATE[("In-Memory Variable Map<br/>MaxLoadDate = '2026-12-11T00:00:00Z'")]
    end

    subgraph Consumer["3. Consumer Node (e.g., &lt;sql_bulk&gt;)"]
        C_INTERP["Interpolate {{MaxLoadDate}}<br/>or Read input_variable"] --> C_EXEC["Stream / Execute Downstream Work"]
    end

    VARS --> STATE
    P_OUT --> STATE
    STATE --> C_INTERP
```

### Three Ways a Node Writes Variables

1. **Named Output Attributes (`output_variable`, `status_code_var`, `job_id_var`)**: Almost every executable node accepts `output_variable="MyVar"` to persist its output under a key you choose. Specialized nodes also expose secondary output attributes such as `status_code_var` (`<http_client>`) and `job_id_var` (`<hadoop_job>`, `<livy>`, `<yarn_job>`).
2. **Automatic Runtime Variables (`LAST_OUTPUT`, Loop Counters & Row Columns)**:
   - `LAST_OUTPUT`: Updated automatically after each node with that node's output string.
   - [`<foreach>`](../foreach.md): Automatically sets `LOOP_INDEX` (`0, 1, 2, ...`) and binds every column of the current SQL row in **original**, **lowercase**, and **UPPERCASE** forms.
   - [`<while>`](../while.md) & [`<parallel>`](../parallel.md): Automatically maintain `WHILE_INDEX` and `_THREAD_ID`.
3. **Direct Registry Mutation in Scripts**: Embedded [Go (`"host/vars"`)](../golang.md) and [Lua (`vars`)](../lua.md) scripts can create or mutate multiple typed variables in a single step via `vars.Set(...)`, `vars.SetInt(...)`, `vars.SetString(...)`, etc.

### Four Ways a Downstream Node Reads Variables

| Mechanism | Syntax | Where It Is Used |
| :--- | :--- | :--- |
| **1. Mustache Interpolation** | `{{VarName}}` | Inside SQL text (`<sql>`, `<sql_bulk>`, `<foreach>`, `<excel_write>`, `<kv_bulk>`), `<database connection_string>`, URLs/headers/bodies (`<http_client>`), broker/topic/table/TLS/SASL attributes (`<kafka>`), paths (`<file_read>`, `<file_save>`, `<hdfs>`), `<lock key>`, and `<script>` bodies. |
| **2. Variable Name Reference** | `input_variable="VarName"` | Attribute expecting the **variable's name** (never wrap in `{{...}}`!): `<if>`, `<while>`, `<group>`, `<assert>`, `<kafka operation="write">`, dynamic SQL/script sources (`<sql>`, `<sql_bulk>`, `<script>`), `<file_save>`, and `<json_path>` / `<yaml_path>` / `<xml_xpath>`. |
| **3. Go Template Context** | `{{.VarName}}` | Inside [`<template>`](../template.md) and [`<template_html>`](../template_html.md) bodies (note the leading dot `.` required by Go's `text/template` and `html/template` engines). |
| **4. Runtime / OS Env Bridges** | `vars.Get*` / `$env:Var` / `$Var` | `vars.GetString("VarName")` in Go/Lua; `Environment.GetEnvironmentVariable("VarName")` in C# (`csx`); `$env:VarName` in PowerShell; `"${VarName}"` in Bash/sh. |

> [!IMPORTANT]
> **`input_variable="VarName"` vs. `{{VarName}}`**:
> - Pass the **bare variable name** to `input_variable` and `output_variable`: `input_variable="MaxLoadDate"` (correct) — **not** `input_variable="{{MaxLoadDate}}"` (wrong).
> - Use **`{{MaxLoadDate}}`** inside SQL queries, URLs, file paths, and inline `condition` expressions.

---

## 2. Flagship Walkthrough: High-Watermark Incremental Load (`<sql>` → `<sql_bulk>`)

A foundational data engineering pattern is **incremental high-watermark replication**:
1. Connect to `target_db` and run `<sql>` to fetch `MAX(loaddate)` from the destination table into a variable (`MaxLoadDate`).
2. Run `<sql_bulk>` on `source_db` using `{{MaxLoadDate}}` in the `WHERE` clause to stream only new or updated records into `target_db` in constant $O(1)$ memory.

```mermaid
sequenceDiagram
    autonumber
    participant Flow as Flow Executor & Registry
    participant Target as target_db (Warehouse)
    participant Source as source_db (OLTP)

    Flow->>Flow: Initialize <variables> (MaxLoadDate = '1900-01-01T00:00:00')
    Flow->>Target: <sql db="target_db" output_variable="MaxLoadDate"><br/>SELECT COALESCE(MAX(loaddate), '1900-01-01...') FROM fact_orders
    Target-->>Flow: Single row, single column -> '2026-12-10T23:59:59'
    Flow->>Flow: Registry["MaxLoadDate"] = "2026-12-10T23:59:59"
    Flow->>Source: <sql_bulk db="source_db" target_db="target_db"><br/>SELECT ... FROM orders WHERE loaddate > '2026-12-10T23:59:59'
    loop Batches of 25,000 rows (O(1) RAM)
        Source-->>Flow: Stream source rows
        Flow->>Target: Bulk insert batch (TDS CopyIn / Prepared Batch)
    end
    Flow->>Flow: Registry["RowsCopied"] = "18420"
```

### Complete Production Pipeline (PostgreSQL Source → SQL Server Target)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pipeline name="IncrementalOrdersReplication"
          description="Fetches MAX(loaddate) from target_db and bulk-streams delta rows from source_db"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/etl-madness/flow/main/xsd/pipeline.xsd">

    <!-- 1. Declare variables upfront for self-documentation and safe defaults -->
    <variables>
        <variable name="DefaultEpoch" type="string" value="1900-01-01T00:00:00.000"
                  description="Fallback watermark when target table is empty on first run" />
        <variable name="MaxLoadDate" type="string" value="1900-01-01T00:00:00.000"
                  description="Populated at runtime from target_db MAX(loaddate)" />
        <variable name="TargetTable" type="string" value="dbo.fact_orders" />
        <variable name="RowsCopied" type="int" value="0" />
    </variables>

    <!-- 2. Register source and target database pools -->
    <databases>
        <database name="source_db"
                  driver="postgres"
                  workload="bulk"
                  connection_string="postgres://etl_reader:{{SRC_DB_PASS}}@pg-oltp.internal:5432/commerce?sslmode=require" />

        <database name="target_db"
                  driver="sqlserver"
                  workload="bulk"
                  connection_string="sqlserver://etl_writer:{{TGT_DB_PASS}}@dw-sql.internal:1433?database=EnterpriseDW&amp;trustServerCertificate=true" />
    </databases>

    <!-- 3. Optional preflight connectivity check (flow -preflight) -->
    <preflight>
        <sql id="ping_source" db="source_db" timeout="10s">SELECT 1;</sql>
        <sql id="ping_target" db="target_db" timeout="10s">SELECT 1;</sql>
    </preflight>

    <!-- 4. Main incremental ETL flow -->
    <flow>
        <!-- Step 1: Query MAX(loaddate) from target_db and store scalar in MaxLoadDate.
             CONVERT(..., 126) formats DATETIME2 as clean ISO-8601 ('YYYY-MM-DDTHH:MI:SS.mmm')
             and COALESCE falls back to DefaultEpoch when dbo.fact_orders has 0 rows. -->
        <sql id="get_target_high_watermark"
             db="target_db"
             output_variable="MaxLoadDate"
             timeout="30s">
            <![CDATA[
            SELECT CONVERT(
                VARCHAR(33),
                COALESCE(MAX(loaddate), CAST('{{DefaultEpoch}}' AS DATETIME2(3))),
                126
            ) AS max_loaddate
            FROM {{TargetTable}};
            ]]>
        </sql>

        <!-- Step 2: Stream only rows newer than MaxLoadDate from source_db into target_db.
             Wrap in CDATA because '>' is an XML special character, and wrap '{{MaxLoadDate}}'
             in single quotes because SQL timestamps/strings require string literals. -->
        <sql_bulk id="stream_incremental_orders"
                  db="source_db"
                  target_db="target_db"
                  target_table="{{TargetTable}}"
                  batch_size="25000"
                  tablock="true"
                  keep_nulls="true"
                  timeout="30m"
                  output_variable="RowsCopied">
            <![CDATA[
            SELECT
                order_id,
                customer_id,
                order_status,
                total_amount,
                loaddate
            FROM public.orders
            WHERE loaddate > '{{MaxLoadDate}}'
            ORDER BY loaddate ASC;
            ]]>
        </sql_bulk>

        <!-- Step 3: Log a run summary using an embedded Go script reading both variables -->
        <script id="log_sync_summary" language="go">
            <![CDATA[
            package main

            import (
                "fmt"
                "host/vars"
            )

            func main() {
                watermark := vars.GetString("MaxLoadDate")
                copied := vars.GetInt("RowsCopied")
                fmt.Printf("Incremental sync from watermark %s completed: %d row(s) loaded.\n", watermark, copied)
            }
            ]]>
        </script>
    </flow>
</pipeline>
```

---

### Four Essential Rules for `<sql>` → `<sql_bulk>` Watermarks

Understanding how `<sql>` extracts values and how `<sql_bulk>` interpolates them prevents subtle cross-database bugs:

#### Rule 1: Single-Row, Single-Column Queries Store a Pure Scalar
When `<sql>` executes a `SELECT` that returns **exactly 1 row and 1 column**, Flow strips the column header and stores **only the trimmed cell value** in `output_variable` (e.g., `2026-12-10T23:59:59.120`).
- If a query returns **multiple columns or multiple rows**, Flow formats `output_variable` as tab-separated text *including a header row* (`col1\tcol2\nval1\tval2`), which cannot be interpolated directly into a `WHERE` scalar literal. Always project a single scalar column for watermark variables.

#### Rule 2: Always Handle Empty Target Tables (`NULL` Watermarks)
`SELECT MAX(loaddate) FROM dbo.fact_orders` **always returns 1 row**—even when the table is completely empty! On an empty table, the single cell is SQL `NULL`, which Flow serializes into `output_variable` as the literal string `"NULL"`.
- If you do not guard against `NULL`, `WHERE loaddate > '{{MaxLoadDate}}'` becomes `WHERE loaddate > 'NULL'`, failing with a timestamp conversion error on the initial load.
- **Recommended Fix A (In-SQL `COALESCE`)**: Wrap `MAX(loaddate)` in `COALESCE(MAX(loaddate), ...)` as shown above so empty tables automatically return `'1900-01-01T00:00:00'`.
- **Recommended Fix B (Explicit `<if>` Branching on `"NULL"`)**: Branch between a full initial load and an incremental load:

```xml
<sql id="get_raw_watermark" db="target_db" output_variable="MaxLoadDate">
    SELECT MAX(loaddate) FROM {{TargetTable}};
</sql>

<if id="route_initial_vs_delta" input_variable="MaxLoadDate" equals="NULL">
    <then>
        <!-- Initial full load (no WHERE filter needed) -->
        <sql_bulk id="initial_full_load" db="source_db" target_db="target_db" target_table="{{TargetTable}}">
            SELECT order_id, customer_id, total_amount, loaddate FROM public.orders;
        </sql_bulk>
    </then>
    <else>
        <!-- Incremental delta load -->
        <sql_bulk id="delta_load" db="source_db" target_db="target_db" target_table="{{TargetTable}}">
            <![CDATA[
            SELECT order_id, customer_id, total_amount, loaddate
            FROM public.orders
            WHERE loaddate > '{{MaxLoadDate}}';
            ]]>
        </sql_bulk>
    </else>
</if>
```

#### Rule 3: Format `DATETIME` / `TIMESTAMP` Watermarks as ISO-8601 Text in SQL
When a Go SQL driver scans an unformatted native `TIMESTAMP` or `DATETIME` column, Go formats the `time.Time` struct using Go's default `.String()` layout (for example, `2026-12-10 23:59:59 +0000 UTC`). While PostgreSQL accepts `+0000 UTC`, engines like SQL Server, Oracle, or MySQL may reject Go's timezone suffix.

Formatting the watermark as an ISO-8601 string inside the target `SELECT` guarantees portable text across any `target_db` → `source_db` dialect pair:

| `target_db` Dialect | Portable Watermark `SELECT` Expression | Example `output_variable` Value |
| :--- | :--- | :--- |
| **SQL Server / Azure SQL** | `SELECT CONVERT(VARCHAR(33), COALESCE(MAX(loaddate), '1900-01-01T00:00:00'), 126) FROM dbo.fact_orders` | `2026-12-10T23:59:59.123` |
| **PostgreSQL** | `SELECT TO_CHAR(COALESCE(MAX(loaddate), TIMESTAMP '1900-01-01 00:00:00'), 'YYYY-MM-DD"T"HH24:MI:SS.US') FROM fact_orders` | `2026-12-10T23:59:59.123456` |
| **MySQL / MariaDB** | `SELECT DATE_FORMAT(COALESCE(MAX(loaddate), '1900-01-01 00:00:00'), '%Y-%m-%d %H:%i:%s.%f') FROM fact_orders` | `2026-12-10 23:59:59.123456` |
| **Oracle** | `SELECT TO_CHAR(COALESCE(MAX(loaddate), TIMESTAMP '1900-01-01 00:00:00'), 'YYYY-MM-DD HH24:MI:SS.FF6') FROM fact_orders` | `2026-12-10 23:59:59.123456` |
| **SQLite** | `SELECT COALESCE(MAX(loaddate), '1900-01-01T00:00:00Z') FROM fact_orders` | `2026-12-10T23:59:59Z` |
| **Integer Surrogate Key (Any DB)** | `SELECT COALESCE(MAX(event_id), 0) FROM fact_orders` | `948201` *(use unquoted `WHERE event_id > {{MaxEventID}}`)* |

#### Rule 4: Quote String & Date Placeholders (`'{{Var}}'`) vs. Numeric Placeholders (`{{Var}}`)
`{{VarName}}` inside `<sql>` and `<sql_bulk>` performs fast single-pass text replacement before the SQL statement is sent to the source database driver:
- **Dates, timestamps, UUIDs, and strings** must be enclosed in SQL single quotes: `WHERE loaddate > '{{MaxLoadDate}}'`.
- **Integers, floats, `LIMIT` / `TOP` counts, and table/schema identifiers** are written unquoted: `WHERE id > {{MaxID}} LIMIT {{BatchLimit}}`.
- Wrap queries containing `<` or `<=` in `<![CDATA[ ... ]]>` so XML parsers do not treat `<` as an opening XML tag.

---

## 3. Complete Node-by-Node Variable Producer & Consumer Matrix

Every Flow component participates in the `Registry`. Use this table to see what each node writes and where it reads variables:

| Node | Writes To | Format Stored in Variable | Reads Via `input_variable` | Supports `{{VarName}}` Interpolation In |
| :--- | :--- | :--- | :--- | :--- |
| **[`<sql>`](../sql.md)** | `output_variable`, `LAST_OUTPUT` | • `1x1` query: trimmed scalar string (`"NULL"` if SQL `NULL`)<br>• Multi-row/col query: `col1\tcol2\n...` TSV<br>• DML (`INSERT`/`UPDATE`/`DELETE`): affected row count (`"42"`) | Dynamic SQL query string | Inline SQL body |
| **[`<sql_bulk>`](../sql_bulk.md)** | `output_variable`, `LAST_OUTPUT` | Total streamed row count (`"25000"`) | Dynamic source `SELECT` query | Inline `SELECT` body, `target_db`, `target_table`, `stage_store`, `stage_prefix` |
| **[`<foreach>`](../foreach.md)** | `LOOP_INDEX` + row columns (`col`, `lower`, `UPPER`) | `LOOP_INDEX` (`int`); each row column as string (`"NULL"` if SQL `NULL`) | Dynamic driver `SELECT` query | Inline driver `SELECT` body |
| **[`<while>`](../while.md)** | `WHILE_INDEX` | Zero-based iteration index (`int`) | Variable tested against `equals` | `condition`, `equals` |
| **[`<if>`](../if_then_else.md)** / **[`<group>`](../group.md)** | *(Pass-through from children)* | Children mutate parent `Registry` directly | Variable tested against `equals` | `condition`, `equals` |
| **[`<parallel>`](../parallel.md)** | `_THREAD_ID` + merged dirty vars | Non-conflicting vars merge directly; conflicting edits become `WORKER_<id>_<key>` | — | Child nodes read isolated worker snapshot |
| **[`<assert>`](../assert.md)** | `output_variable` *(on failure only)* | Sets `output_variable` to `fail_val` (default `"true"`) when check fails | Variable evaluated by assertion | `condition`, `equals`, `value`, `message` |
| **[`<script>`](../script.md)** | `output_variable`, `LAST_OUTPUT`, plus `vars.Set*` (Go/Lua) | Trimmed `stdout` / `print(...)` output; typed values via `vars.Set*` | Dynamic script source code | `file_path`, inline script code (Lua/shells), plus `host/vars` (Go), `vars` (Lua), `cmd.Env` (CSX/PWSH/Bash) |
| **[`<template>`](../template.md)** / **[`<template_html>`](../template_html.md)** | `output_variable`, `LAST_OUTPUT` | Rendered text or HTML string | — | `file` path uses `{{VarName}}`; **template body uses `{{.VarName}}`** |
| **[`<http_client>`](../http_client.md)** | `output_variable`, `status_code_var`, `LAST_OUTPUT` | Trimmed HTTP response body (`output_variable`); integer HTTP status (`status_code_var`) | — | `uri` / `url`, `headers`, `content_type`, `data`, inline request body |
| **[`<kafka>`](../kafka.md)** | `output_variable`, `LAST_OUTPUT` | • `read` to var: JSON array of message envelopes<br>• `read` to DB / `write`: message count | `write`: JSON array of message envelopes | `brokers`, `topic`, `group`, `target_table`, `tls_*`, `sasl_*` |
| **[`<kv>` / `<kv_bulk>`](../kv.md)** | `output_variable`, `LAST_OUTPUT` | • `get`: value<br>• `scan`: `KEY\tVALUE` lines<br>• `kv_bulk`: copied count | `<kv>`: DSL command<br>`<kv_bulk>`: SQL query | `db`, `target_db`, `bucket`, `target_bucket`, `op`, `key`, `value`, inline body |
| **[`<json_path>`](../json_path.md)** / **[`<yaml_path>`](../yaml_path.md)** / **[`<xml_xpath>`](../xml_path.md)** | `output_variable`, `LAST_OUTPUT` | Extracted scalar(s), JSON/YAML object, or `json_array` | Source JSON, YAML, or XML string | `file`, `path` / `jsonpath` / `yamlpath` / `xpath` |
| **[`<file_read>`](../file_read.md)** / **[`<file_save>`](../file_save.md)** | `output_variable`, `LAST_OUTPUT` *(read)* | Full UTF-8 / UTF-16 decoded file text | `<file_save>`: content to write | `file` / `path` / `filename`, `<file_save>` inline body |
| **[`<excel_read>`](../excel_read.md)** / **[`<excel_write>`](../excel_write.md)** | `output_variable`, `LAST_OUTPUT` *(read)* | `<excel_read>`: JSON array of row objects | `<excel_write>`: SQL query | `file`, `<excel_write>` inline SQL body |
| **[`<hdfs>`](../hadoop.md)** | `output_variable`, `LAST_OUTPUT` | `list`/`stat` JSON metadata or `put`/`get` byte count | — | `remote_path`, `local_path`, `dest_path` |
| **[`<hadoop_job>`](../hadoop_job.md)** / **[`<yarn_job>`](../yarn_job.md)** | `job_id_var`, `output_variable`, `LAST_OUTPUT` | Batch/App ID (`job_id_var`); final status JSON (`output_variable`) | — | `url`, `file`, `class_name`, `args`, `conf`, `queue`, `job_name`, inline JSON |
| **[`<lock>`](../lock.md)** | *(Pass-through from children)* | Children mutate parent `Registry` while lock is held | — | `key` (e.g., `etl:orders:{{RunDate}}`) |

---

## 4. Essential Multi-Node Chaining Patterns

### Pattern A: Passing Multiple Columns Between Steps (`<sql>` JSON vs. `<foreach>`)

What if your metadata table stores **several** control columns at once (for example, `window_start`, `window_end`, and `target_partition`)? You have two clean options:

#### Option 1: Single-Row `<foreach>` (Zero-Parsing Automatic Variable Binding)
Wrap the downstream steps inside a 1-row `<foreach>`. Flow automatically exposes every column of that row as a pipeline variable (`window_start`, `window_end`, `target_partition`):

```xml
<foreach id="load_batch_metadata" db="target_db">
    SELECT
        CONVERT(VARCHAR(33), window_start, 126) AS window_start,
        CONVERT(VARCHAR(33), window_end, 126)   AS window_end,
        target_table_name
    FROM dbo.etl_control_schedule
    WHERE job_name = 'orders_hourly' AND status = 'READY';

    <!-- Every column from the SELECT above is now an active Registry variable! -->
    <sql_bulk id="copy_window"
              db="source_db"
              target_db="target_db"
              target_table="{{target_table_name}}"
              output_variable="WindowRows">
        <![CDATA[
        SELECT order_id, customer_id, total_amount, loaddate
        FROM public.orders
        WHERE loaddate >= '{{window_start}}'
          AND loaddate <  '{{window_end}}';
        ]]>
    </sql_bulk>

    <sql id="mark_schedule_complete" db="target_db">
        UPDATE dbo.etl_control_schedule
        SET status = 'COMPLETED', rows_loaded = {{WindowRows}}
        WHERE job_name = 'orders_hourly' AND status = 'READY';
    </sql>
</foreach>
```

#### Option 2: SQL JSON Object → `<json_path>` Extraction
If you prefer flat sequential steps without nesting inside `<foreach>`, return a single JSON column from `<sql>` (1 row, 1 column) and extract fields with [`<json_path>`](../json_path.md):

```xml
<sql id="fetch_window_json" db="source_db" output_variable="WindowMeta">
    SELECT json_build_object(
        'min_id', COALESCE(MIN(id), 0),
        'max_id', COALESCE(MAX(id), 0)
    )::text
    FROM public.orders_outbox;
</sql>

<json_path id="extract_min_id" input_variable="WindowMeta" path="$.min_id" output_variable="MinID" />
<json_path id="extract_max_id" input_variable="WindowMeta" path="$.max_id" output_variable="MaxID" />

<sql_bulk id="replicate_id_range" db="source_db" target_db="target_db" target_table="dbo.orders_archive">
    <![CDATA[
    SELECT id, payload, created_at
    FROM public.orders_outbox
    WHERE id >= {{MinID}} AND id <= {{MaxID}};
    ]]>
</sql_bulk>
```

---

### Pattern B: Dynamic SQL Generation (`<template>` → `<sql_bulk input_variable="...">`)

When a source query requires conditional predicates, dynamic column lists, or reusable SQL templates, render the SQL text with [`<template>`](../template.md) into a variable and pass that variable's name to `<sql_bulk input_variable="...">` (or `<sql input_variable="...">`):

```xml
<variables>
    <variable name="IncludeArchived" type="bool" value="false" />
    <variable name="MaxLoadDate" type="string" value="2026-12-01T00:00:00" />
    <variable name="RenderedSourceQuery" type="string" value="" />
</variables>

<flow>
    <!-- Note: Inside <template>, use Go template dot syntax {{.VarName}} -->
    <template id="build_extract_sql" output_variable="RenderedSourceQuery" mode="summary">
        <![CDATA[
        SELECT order_id, customer_id, status, loaddate
        FROM public.orders
        WHERE loaddate > '{{.MaxLoadDate}}'
        {{- if not .IncludeArchived }}
          AND status <> 'ARCHIVED'
        {{- end }}
        ORDER BY loaddate ASC
        ]]>
    </template>

    <!-- Pass the variable NAME via input_variable (no curly braces!) -->
    <sql_bulk id="run_dynamic_bulk"
              db="source_db"
              target_db="target_db"
              target_table="dbo.fact_orders"
              input_variable="RenderedSourceQuery"
              output_variable="CopiedCount" />
</flow>
```

---

### Pattern C: REST OAuth Token → API Fetch → `<json_path>` → Database (`<http_client>`)

Chain HTTP authentication, status assertions, JSON extraction, and SQL updates using `output_variable` and `status_code_var`:

```xml
<flow>
    <!-- 1. Request short-lived OAuth2 bearer token -->
    <http_client id="get_oauth_token"
                 url="https://auth.partner.example/oauth/token"
                 method="POST"
                 content_type="application/x-www-form-urlencoded"
                 data="grant_type=client_credentials&amp;client_id={{CLIENT_ID}}&amp;client_secret={{CLIENT_SECRET}}"
                 output_variable="AuthResponseJSON"
                 status_code_var="AuthStatus" />

    <assert id="assert_auth_ok"
            input_variable="AuthStatus"
            equals="200"
            on_failure="halt"
            message="OAuth token request failed with HTTP {{AuthStatus}}" />

    <!-- 2. Extract access_token from JSON response -->
    <json_path id="extract_token"
               input_variable="AuthResponseJSON"
               path="$.access_token"
               output_variable="BearerToken" />

    <!-- 3. Call protected endpoint using {{BearerToken}} and {{MaxLoadDate}} -->
    <http_client id="fetch_exchange_rates"
                 url="https://api.partner.example/v1/rates?since={{MaxLoadDate}}"
                 method="GET"
                 headers="Authorization: Bearer {{BearerToken}}"
                 output_variable="RatesPayloadJSON"
                 status_code_var="RatesStatus" />

    <!-- 4. Parse JSON in Go or save to disk / database -->
    <file_save id="archive_rates_json"
               file="staging/rates_{{MaxLoadDate}}.json"
               input_variable="RatesPayloadJSON" />
</flow>
```

---

### Pattern D: Kafka Batch Read → Script Transform → Kafka / SQL (`<kafka>`)

[`<kafka>`](../kafka.md) reads message batches as a JSON array into `output_variable` and accepts a JSON array from `input_variable` on writes, enabling in-memory filtering or enrichment between topics:

```xml
<flow>
    <!-- 1. Consume up to 500 messages into RawEvents -->
    <kafka id="consume_raw"
           operation="read"
           brokers="{{KAFKA_BROKERS}}"
           topic="orders.raw"
           group="flow-enricher"
           max_messages="500"
           output_variable="RawEvents" />

    <!-- 2. Inspect or filter base64-encoded envelopes in Go -->
    <script id="filter_valid_events" language="go">
        <![CDATA[
        package main

        import (
            "encoding/json"
            "host/vars"
        )

        type Header struct {
            Key   string `json:"key"`
            Value []byte `json:"value"`
        }
        type Envelope struct {
            Key     []byte   `json:"key"`
            Value   []byte   `json:"value"`
            Headers []Header `json:"headers"`
        }

        func main() {
            var incoming []Envelope
            _ = json.Unmarshal([]byte(vars.GetString("RawEvents")), &incoming)

            filtered := make([]Envelope, 0, len(incoming))
            for _, msg := range incoming {
                if len(msg.Value) > 0 { // Skip tombstones
                    filtered = append(filtered, msg)
                }
            }

            out, _ := json.Marshal(filtered)
            vars.SetString("FilteredEvents", string(out))
            vars.SetInt("FilteredCount", len(filtered))
        }
        ]]>
    </script>

    <!-- 3. Only publish when FilteredCount > 0 -->
    <if id="has_events_to_publish" condition="{{FilteredCount}} > 0">
        <then>
            <kafka id="publish_filtered"
                   operation="write"
                   brokers="{{KAFKA_BROKERS}}"
                   topic="orders.clean"
                   input_variable="FilteredEvents" />
        </then>
    </if>
</flow>
```

---

### Pattern E: Gathering Variables from Concurrent `<parallel>` Branches

Inside a [`<parallel>`](../parallel.md) container, each concurrent branch receives a thread-isolated clone of the `Registry` so goroutines never race:

- **Best Practice (Distinct Variable Names)**: Give each parallel branch a **unique** `output_variable` name (e.g., `OrdersMaxDate` and `CustomersMaxDate`). When `<parallel>` finishes, both variables merge cleanly into the main `Registry`:

```xml
<parallel id="fetch_watermarks_concurrently" max_threads="2">
    <sql id="wm_orders" db="target_db" output_variable="OrdersWatermark">
        SELECT CONVERT(VARCHAR(33), COALESCE(MAX(loaddate), '1900-01-01T00:00:00'), 126) FROM dbo.fact_orders;
    </sql>

    <sql id="wm_customers" db="target_db" output_variable="CustomersWatermark">
        SELECT CONVERT(VARCHAR(33), COALESCE(MAX(updated_at), '1900-01-01T00:00:00'), 126) FROM dbo.dim_customers;
    </sql>
</parallel>

<!-- Both OrdersWatermark and CustomersWatermark are available here -->
```

- **Collision Behavior (`WORKER_<id>_<VarName>`)**: If two parallel branches mutate the **same** variable name to different values (note that `LAST_OUTPUT` always differs across branches), Flow preserves each worker's value under `WORKER_0_<VarName>`, `WORKER_1_<VarName>`, etc.

---

## 5. Common Pitfalls & Security Checklist

1. **`{{VarName}}` vs. `{{.VarName}}`**:
   - Use **`{{VarName}}`** everywhere in Flow **except** inside `<template>` and `<template_html>` bodies, which use Go template syntax **`{{.VarName}}`**.
   - Incidentally, Flow's `InterpolateVars` leaves unknown tokens like `{{.Field}}` untouched, so Go templates are never corrupted by Mustache scanning.
2. **`input_variable` Expects a Key Name, Not Mustache Braces**:
   - Write `<assert input_variable="RowsCopied" ... />` or `<sql_bulk input_variable="RenderedSQL" ... />`. Writing `input_variable="{{RowsCopied}}"` looks up a variable literally named `"18420"` instead of `"RowsCopied"`.
3. **Static `timeout` Attributes**:
   - Node `timeout` attributes (`<sql>`, `<sql_bulk>`, `<group>`, `<http_client>`, `<kafka>`) are validated and parsed directly as Go duration literals (`"30s"`, `"15m"`) and do **not** undergo `{{VarName}}` interpolation.
4. **Validating Untrusted External Strings Before SQL Interpolation**:
   - Because `{{VarName}}` inside `<sql>` and `<sql_bulk>` performs text substitution rather than driver-level bind parameterization, only interpolate trusted internal values (such as database watermarks, numeric IDs, or validated config variables). When consuming untrusted external input (e.g., from an HTTP webhook or file), validate format/type strictly in `<assert>` or an embedded Go/Lua `<script>` (or execute parameterized `db.Query(dbName, sql, args...)` via Go's `"host/db"` bridge) before running SQL.
5. **Inspecting Variables Live During Development**:
   - Use Flow's interactive debug flags or logging steps to inspect current variable values between nodes—see the **[Pipeline Debugging Guide](DEBUGGING_GUIDE.md)** for step-by-step examples.

---

## 6. Related Documentation

- **[`<variables>` Container & Scoping](../variables.md)** & **[`<variable>` Type Reference](../variable.md)**
- **[`<sql>` Query & Command Node](../sql.md)** & **[`<sql_bulk>` Streaming Replication Node](../sql_bulk.md)**
- **[SQL & SQL Bulk Deep Dive](../sql_and_sql_bulk.md)**
- **[Configuration & Override Hierarchy](CONFIG_HIERARCHY.md)**
- **[Pipeline Debugging Guide](DEBUGGING_GUIDE.md)**
