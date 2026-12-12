# `<pipeline>`

The `<pipeline>` element defines a sequence of steps to be executed in order. It serves as the top-level container for all pipeline components (`<variables>` → `<databases>` → `<preflight>` → `<flow>`).

## `<databases>`

The `<databases>` element declares database, Key-Value, HDFS/WebHDFS, and SQL-on-Hadoop connections through nested `<database>` elements.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `databases.description` | No | Human-readable description of the database collection. |
| `databases` child element | No | A `<database>` connection definition. Any number of database child elements may be included. |
| `databases.id` | No | Optional identifier for an individual database definition. |
| `databases.name` | Yes | Unique connection name used by database-aware pipeline nodes. |

Notes:
- `<databases>` is optional and may occur once within a `<pipeline>` (after `<variables>`).
- Reference a configured connection by its `database.name`, for example with `db="reporting_db"`, `target_db="warehouse_db"`, or `stage_store="hdfs_web"`.

### `<database>`

The `<database>` element defines a named database or storage connection and its connection pool settings within a `<databases>` container.

| Attribute | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Optional identifier for the database definition. |
| `name` | Yes | Unique database handle name referenced by `db`, `database`, `target_db`, `stage_store`, and related attributes. |
| `driver` | No | Driver name: relational SQL (`sqlserver`/`mssql`, `azuresql`, `sqlite`, `postgres`, `mysql`, `oracle`), Key-Value (`bbolt`/`bolt`, `badger`, `redis`/`valkey`, `etcd`), Hadoop FS (`hdfs`, `webhdfs`, `swebhdfs`, `httpfs`), or SQL-on-Hadoop (`hive`, `hive2`, `impala`, `sparksql`, `trino`). Defaults to `sqlserver` when omitted. |
| `type` | No | Alias for `driver`. |
| `connection_string` | Yes | Driver-specific connection string, DSN, directory path, HDFS NameNode/Knox URL, or Hive/Trino endpoint. Supports `{{VariableName}}` variable interpolation. |
| `max_open_conns` | No | Maximum number of simultaneous open connections in the pool. Defaults to `25` (`oltp` / omitted), `50` (`bulk`), `15` (`analytics`), `20` (`batch`), or `10` (`hadoop` / `warehouse`) if omitted or `<= 0`. |
| `max_idle_conns` | No | Maximum number of idle connections retained in the pool for reuse. Defaults to `10` (`oltp` / `batch` / omitted), `25` (`bulk`), `8` (`analytics`), or `5` (`hadoop` / `warehouse`) if omitted or `<= 0`. Automatically clamped to `max_open_conns` if greater. |
| `conn_max_lifetime_seconds` | No | Maximum duration a connection may be reused before being recycled (alias `conn_max_lifetime`). Accepts duration strings (e.g., `5m`, `300s`) or integer seconds. Defaults to `5m` (`300s`, `oltp` / omitted), `30m` (`1800s`, `bulk` / `analytics`), `15m` (`900s`, `batch`), or `45m` (`2700s`, `hadoop` / `warehouse`) if omitted or `<= 0`. |
| `conn_max_idle_time_seconds` | No | Maximum duration an idle connection may remain in the pool before being closed (alias `conn_max_idle_time`). Accepts duration strings (e.g., `2m`, `120s`) or integer seconds. Defaults to `2m` (`120s`, `oltp` / omitted), `10m` (`600s`, `bulk` / `analytics`), `5m` (`300s`, `batch`), or `15m` (`900s`, `hadoop` / `warehouse`) if omitted or `<= 0`. |
| `workload` | No | Optional tuning profile metadata label describing runtime usage patterns (`oltp`, `bulk`, `analytics`, `batch`, `hadoop`, `warehouse`). Automatically selects workload-tuned pool defaults when individual pool attributes are omitted. |
| `description` | No | Human-readable description of the database connection. |

Notes:
- Declare `<database>` elements inside the `<databases>` container.
- Attribute names are case-insensitive and support snake_case, kebab-case (`-`), and dot (`.`) separators.
- Connection strings support variable placeholders using `{{VariableName}}`.
- When pool tuning attributes are omitted, the runtime applies workload-aware default pool values (`oltp` / default: `max_open_conns=25`, `max_idle_conns=10`, `conn_max_lifetime=5m`, `conn_max_idle_time=2m`; `bulk`: `50`/`25`/`30m`/`10m`; `analytics`: `15`/`8`/`30m`/`10m`; `batch`: `20`/`10`/`15m`/`5m`; `hadoop` / `warehouse`: `10`/`5`/`45m`/`15m`).

Example:

```xml
<databases>
  <database
    id="analytics-db"
    name="analytics_db"
    driver="postgres"
    connection_string="host=localhost port=5432 user={{PG_USER}} password={{DB_PASSWORD}} dbname=analytics sslmode=disable"
    max_open_conns="50"
    max_idle_conns="20"
    conn_max_lifetime_seconds="300"
    workload="analytics"
    description="Analytics reporting replica database" />
</databases>
```

## `<variables>`

The `<variables>` element declares pipeline variables through nested `<variable>` elements.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `description` | No | Human-readable description of the variables collection. |
| `variable` child element | No | A variable definition. Any number of variable child elements may be included. |
| `variable.id` | No | Optional identifier for an individual variable definition. |
| `variable.name` | Yes | Name used to access the variable throughout the pipeline. |

Notes:
- `<variables>` is optional and may occur once within a `<pipeline>` (before `<databases>`).
- Initialized variables are available to pipeline nodes and may be interpolated where supported using `{{VariableName}}`.

### `<variable>`

The `<variable>` element defines an initial pipeline variable within a `<variables>` container.

| Attribute | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Optional identifier for the variable definition. |
| `name` | Yes | Variable name used to retrieve or interpolate the value throughout the pipeline. |
| `type` | No | Value type. Defaults to `string`; supported values are `string`, `int` / `integer`, `bool` / `boolean`, `float` / `double` / `float64`, `datetime`, and `date`. |
| `value` | Yes | Initial variable value. Flow parses it according to `type`. |
| `description` | No | Human-readable description of the variable. |

Notes:
- Declare `<variable>` elements inside the `<variables>` container.
- Variable names can be interpolated in supported fields using `{{VariableName}}`.

## `<preflight>`

The `<preflight>` element contains setup and validation nodes that can be run before the main `<flow>` pipeline.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` / `description` | No | Optional identifier and human-readable description. |
| pipeline nodes | No | Zero or more executable child elements used for environment checks, initialization, connectivity validation, or other preparation steps. |

Notes:
- `<preflight>` is optional and may occur once, before `<flow>`, within a `<pipeline>`.
- Preflight and flow nodes are parsed into separate collections. The caller chooses whether to execute preflight nodes, flow nodes, or preflight followed by flow.

## `<flow>`

The `<flow>` element is the pipeline's main execution container. Its child nodes are parsed and executed in document order.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` / `description` | No | Optional identifier and human-readable description. |
| pipeline nodes | No | Zero or more executable child elements, including `script`, `sql`, `sql_bulk`, `kv`, `kv_bulk`, `hdfs`, `hadoop_job`/`livy`/`yarn_job`, `kafka`, `assert`, `http_client`, `template`, `template_html`, file, Excel, path-extraction, `group`, `if`, `foreach`, `while`, `parallel`, and `lock` nodes. |

Notes:
- `<flow>` is optional in the pipeline schema, but it is normally used to contain the pipeline's executable work.
- Child nodes execute sequentially unless a control-flow element such as `<parallel>`, `<foreach>`, `<while>`, or `<lock>` changes that behavior.

## Child Actions Allowed under `<flow>` or `<preflight>`

### Conditional Execution, Synchronization, and Logical Grouping

#### `<foreach>`

The `<foreach>` element runs its nested pipeline nodes once for every row returned by its SQL driver query.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the foreach step. If omitted, Flow generates an identifier in the form `foreach_N`. |
| `language` | No | Driver-query language. Defaults to `sql`; the foreach runtime executes SQL drivers (including SQL-on-Hadoop engines). |
| `lang` | No | Alias for `language`. |
| `db` | Yes | Name of the configured database connection used to execute the driver query. |
| `database` | No | Alias for `db`. |
| `stream` / `buffer` / `mode` | No | Constant-memory streaming cursor (`stream="true"`, default) or in-memory row buffering (`buffer="true"` / `mode="buffer"`). |
| `input_variable` | No | Name of a pipeline variable that supplies the SQL driver query. When non-empty, takes precedence over inline query content. |
| `content` | Conditional | Inline SQL driver query placed before nested pipeline elements. Required when `input_variable` does not resolve to a non-empty SQL query. |
| nested pipeline nodes | No | Child steps executed sequentially for each returned row. The query's columns are available as pipeline variables in their original, lowercase, and uppercase forms. |

Notes:
- Each iteration sets `LOOP_INDEX` to the zero-based row index before executing child nodes.
- The foreach result reports the number of driver rows and completed iterations.

#### `<group>`

The `<group>` element organizes nested pipeline nodes into a sequential block. It can execute conditionally and can optionally wrap its child nodes in a database transaction or pin a dedicated database session connection.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the group. |
| `name` | No | Alias for `id`. |
| `input_variable` | No | Name of the pipeline variable used for conditional execution. |
| `equals` | No | Expected value for the condition. Alias for `if_equals`. |
| `val` / `value` / `if_val` / `if_equals` | No | Aliases for `equals` (expected value required for the group to execute when `input_variable` is set). |
| `condition` | No | Inline condition expression. Used when `input_variable` is not set. |
| `cond` | No | Alias for `condition`. |
| `transaction` | No | Boolean that wraps child-node execution in a database transaction (with dialect-aware nested savepoints). Defaults to `false`. |
| `tx` | No | Alias for `transaction`. |
| `session` | No | Boolean that pins a single dedicated database connection (`*sql.Conn`) from the pool for `db` across all child steps, enabling session-scoped temporary tables (`#Temp`, `CREATE TEMP TABLE`) to persist across multiple `<sql>`, `<sql_bulk>`, `<foreach>`, `<excel_write>`, and nested `<group>` tags without holding an open transaction. Defaults to `false`. |
| `pin_connection` / `pin_conn` / `sticky` | No | Aliases for `session`. |
| `db` | Conditional | Name of the configured database connection for the transaction or pinned session. Required when `transaction` or `session` is `true`. |
| `database` | Conditional | Alias for `db`. |
| `timeout` | No | Optional duration (e.g., `30s`, `5m`) applied as a context deadline across the group execution. |
| `description` | No | Optional human-readable description. |
| nested pipeline nodes | No | Child steps executed sequentially when the condition passes, or unconditionally when no condition is supplied. |

Notes:
- If a transaction child step fails, Flow rolls back the transaction; otherwise it commits after all child steps complete.
- When `session="true"` is enabled, a `<group transaction="true">` nested inside it (or on the same group) starts its transaction directly on the pinned session connection so session-scoped `#Temp` tables remain visible inside the transaction.
- When a condition is present but does not pass, the group and its child nodes are skipped.

#### `<while>`

The `<while>` element repeatedly executes its nested pipeline nodes while its condition evaluates to true.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the while step. If omitted, Flow generates an identifier in the form `while_N`. |
| `input_variable` | Conditional | Name of the pipeline variable evaluated before each iteration. |
| `equals` | No | Expected condition value used with `input_variable`. |
| `val` / `value` / `if_val` / `if_equals` | No | Aliases for `equals`. |
| `condition` | Conditional | Inline condition expression, used when `input_variable` is not set. |
| `cond` | Conditional | Alias for `condition`. |
| `max_iterations` | No | Positive maximum iteration count. Defaults to `1000` to prevent unbounded loops. |
| `max_loops` | No | Alias for `max_iterations`. |
| nested pipeline nodes | No | Child steps executed sequentially during each iteration. |

Notes:
- Each iteration sets `WHILE_INDEX` to its zero-based index before executing child nodes.
- Execution stops when the condition is false, the maximum iteration limit is reached, a child step fails, or the pipeline context is canceled.

#### `<if>`, `<then>`, `<else>`

The `<if>` element conditionally executes one of two child branches. `<then>` contains the branch for a passing condition, and `<else>` contains the branch for a failing condition.

| Entity / attribute | Mandatory | Description |
| --- | --- | --- |
| `<if>` | No | Conditional container that evaluates a pipeline variable or condition expression. |
| `if.id` | No | Optional identifier for the conditional step. |
| `if.input_variable` | Conditional | Name of the pipeline variable evaluated by the condition. |
| `if.equals` | No | Expected condition value used with `input_variable`. |
| `if.val` / `if.value` / `if.if_val` / `if.if_equals` | No | Aliases for `equals`. |
| `if.condition` | Conditional | Inline condition expression, used when `input_variable` is not set. |
| `if.cond` | Conditional | Alias for `condition`. |
| `if.description` | No | Human-readable description of the conditional step. |
| `<then>` | No | Container for nodes executed when the condition passes. |
| `<else>` | No | Container for nodes executed when the condition fails. |
| inline child nodes | No | Child nodes placed directly inside `<if>` are treated as part of the `<then>` branch. |

#### `<parallel>`

The `<parallel>` element executes nested child nodes concurrently across a pool of worker goroutines. Variable states are thread-isolated during branch execution and safely merged upon completion with automatic collision namespacing (`WORKER_<id>_<key>`).

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Optional identifier for the parallel block. |
| `max_threads` | No | Maximum number of concurrent worker threads (`4` default in Visual Studio; `0` or omitted in XML runs all children concurrently). |
| `threads` / `concurrency` | No | Aliases for `max_threads`. |
| `description` | No | Human-readable description of the parallel block. |
| nested pipeline nodes | No | Child steps executed concurrently in parallel goroutines. |

Notes:
- Context cancellation propagates to all active parallel child nodes if any branch errors or the pipeline is stopped.
- Memory and thread-safe registry snapshots ensure concurrent writes do not race.

#### `<lock>`

The `<lock>` element acquires a distributed mutual-exclusion lock on a registered `<database>` handle (`redis`, `etcd`, `postgres`, `sqlserver`/`azuresql`, `mysql`, `sqlite`, or `oracle`) before executing nested child steps, and releases it automatically on completion, failure, or cancellation.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` / `name` | No | Optional identifier for the lock container. |
| `db` / `database` | Yes | Name of the configured `<database>` connection backing the lock. |
| `key` | Yes | Logical lock key name (supports `{{VariableName}}` interpolation, e.g. `etl:orders:{{RunDate}}`). |
| `timeout` | No | Maximum duration to wait while attempting to acquire the lock before failing (e.g., `30s`, `2m`). |
| `ttl` | No | Lease time-to-live for distributed lock stores (`redis`, `etcd`, `flow_locks`). Defaults to `30s` / `5m`. |
| `description` | No | Human-readable description of the lock scope. |
| nested pipeline nodes | No | Child steps executed sequentially while holding the lock. |

### Executable Tasks under `<flow>` and `<preflight>`

> **Shared Node-Level Retry Policy (`RetryAttributes`)**: `<script>`, `<sql>`, `<sql_bulk>`, `<kv>`, `<kv_bulk>`, `<http_client>`, `<hdfs>`, `<hadoop_job>`, `<livy>`, and `<yarn_job>` all support `retries` (int, default `0`), `retry_delay` (duration, default `500ms`), `retry_backoff` (`exponential` | `linear` | `fixed`), `retry_max_delay` (duration), and `retry_on` (comma-separated error classes).

#### `<script>`

Executes dynamic code using embedded pure-Go (`go`, `lua`) interpreters or external shell/script runtimes (`pwsh`, `powershell`, `bash`, `sh`, `cmd`, `git-bash`, `zsh`, `dotnet-script` / `csx`).

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the script step. |
| `language` / `lang` | No | Script runtime (`go`, `lua`, `pwsh`, `powershell`, `bash`, `sh`, `shell`, `cmd`, `git-bash`, `zsh`, `dotnet-script`, `csx`). |
| `file_path` / `file` / `path` | No | External script file path to load and execute. Supports `{{VariableName}}` interpolation. |
| `input_variable` | No | Pipeline variable providing script source code dynamically when `file_path` and inline body are omitted. |
| `output_variable` | No | Pipeline variable receiving trimmed `stdout` / `print(...)` output (always also stored in `LAST_OUTPUT`). |
| `timeout` | No | Execution timeout duration (e.g., `30s`, `5m`). |
| `description` | No | Human-readable description of the script step. |
| `content` | Conditional | Inline script code (wrap in `<![CDATA[ ... ]]>` when using `<` or `&`). |

#### `<template>` & `<template_html>`

`<template>` renders Go `text/template` content and `<template_html>` (alias `<html_template>`) renders XSS-safe Go `html/template` content using the current pipeline variables.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | Yes | Unique identifier for the template node. |
| `name` | No | Friendly name for the parsed Go template. |
| `file` | No | Path to an external template file (mutually exclusive with inline `content`). |
| `engine` | No | Template engine hint (`text` or `html`). |
| `output_variable` | No | Name of the pipeline variable that receives the rendered output. |
| `mode` | No | Logging behavior (`summary` logs a brief message; `text` / unset logs the rendered text). |
| `description` | No | Human-readable description of the template step. |
| `content` | Conditional | Inline template body text located between opening and closing tags. Required when `file` is not set. |

#### `<sql>`

The `<sql>` element executes a SQL statement against a configured relational SQL or SQL-on-Hadoop (`hive`, `impala`, `sparksql`, `trino`) `<database>` connection.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the SQL step (`sql_N` if omitted). |
| `db` / `database` | Yes | Name of the configured `<database>` connection on which to execute the SQL statement. |
| `input_variable` | No | Name of a pipeline variable that supplies the SQL statement dynamically. Takes precedence over inline content when non-empty. |
| `output_variable` | No | Name of the pipeline variable that receives the query output or affected row count (always also stored in `LAST_OUTPUT`). |
| `timeout` | No | Statement execution timeout duration (e.g., `30s`, `45m`). |
| `description` | No | Human-readable description of the SQL step. |
| `content` | Conditional | SQL statement placed between `<sql>` and `</sql>`. Required when `input_variable` is not set. |

#### `<sql_bulk>`

The `<sql_bulk>` element streams the rows returned by a source SQL query into a destination table in constant `O(1)` memory—supporting native SQL Server TDS `CopyIn`, multi-row prepared batch inserts, and HDFS-staged `LOAD DATA INPATH` for Hive/Impala.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the bulk SQL step (`sql_bulk_N` if omitted). |
| `db` / `database` | Yes | Name of the configured source `<database>` connection executing the extraction query. |
| `target_db` / `target_database` | No | Name of the configured destination `<database>` connection (defaults to `db`). |
| `target_table` | Yes | Destination table receiving the streamed rows. Supports `{{VariableName}}` placeholders. |
| `batch_size` | No | Maximum number of rows written per batch (defaults to `10000`). |
| `input_variable` | No | Name of a pipeline variable supplying the source SQL query dynamically. |
| `output_variable` | No | Name of the pipeline variable receiving the total number of rows copied. |
| `stage_store` | No | *(Hive / Impala)* Name of a registered `hdfs` / `webhdfs` `<database>` handle used to stream rows into a temporary HDFS file before executing `LOAD DATA INPATH`. |
| `stage_prefix` | No | *(Hive / Impala)* Temporary HDFS staging directory prefix (defaults to `/tmp/flow_stage`). |
| `stage_format` | No | *(Hive / Impala)* Delimited staging format (`tsv` or `csv`, defaults to `tsv`). |
| `tablock` | No | *(SQL Server)* Enables or disables a table lock during bulk insert (defaults to `true`). |
| `check_constraints` | No | *(SQL Server)* Evaluates destination table constraints during bulk insert (defaults to `false`). |
| `fire_triggers` | No | *(SQL Server)* Executes destination table triggers during bulk insert (defaults to `false`). |
| `keep_nulls` | No | *(SQL Server)* Preserves explicit `NULL` values during bulk insert (defaults to `false`). |
| `timeout` | No | Bulk operation timeout duration. |
| `content` | Conditional | Source SQL query placed between `<sql_bulk>` and `</sql_bulk>`. Required when `input_variable` is not set. |

#### `<kv>`

The `<kv>` element executes atomic key-value store operations (`get`, `put` / `set`, `delete` / `del`, `scan` / `list`) against configured Key-Value `<database>` handles (`bbolt`, `badger`, `redis`, `etcd`).

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the KV step (`kv_N` if omitted). |
| `db` / `database` | Yes | Name of the configured Key-Value `<database>` connection. |
| `bucket` | No | Target bucket name (`bbolt`, `badger`) or namespace key prefix (`redis`, `etcd`). Defaults to `default`. |
| `op` | No | Operation type: `get`, `put` / `set`, `delete` / `del`, `scan` / `list`. |
| `key` / `value` | No | Target key name and write payload (supports `{{VariableName}}`). |
| `input_variable` | No | Name of a pipeline variable supplying the inline DSL operation string. |
| `output_variable` | No | Name of the pipeline variable receiving the retrieved value or scan output. |
| `content` | Conditional | Inline DSL operation command (e.g., `set user:101 Alice` or `get user:101`). |

#### `<kv_bulk>`

The `<kv_bulk>` element streams rows in batches between a SQL `<database>` and a Key-Value `<database>` store.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the bulk KV step (`kv_bulk_N` if omitted). |
| `db` / `database` | Yes | Name of the configured source `<database>` connection. |
| `target_db` / `target_database` | No | Name of the configured destination `<database>` connection. |
| `bucket` / `target_bucket` | Conditional | Source or destination Key-Value bucket / namespace prefix. |
| `target_table` | Conditional | Destination SQL table when exporting from a KV bucket to SQL. |
| `batch_size` | No | Maximum number of records committed per batch chunk (defaults to `10000`). |
| `input_variable` | No | Name of a pipeline variable supplying the source SQL query. |
| `output_variable` | No | Name of the pipeline variable receiving the total count of transferred records. |
| `content` | Conditional | Source SQL query projecting at least two columns (`key`, `value`) when streaming from SQL to KV. |

#### `<hdfs>`

The `<hdfs>` element performs pure-Go HDFS, WebHDFS, HttpFS, and Apache Knox filesystem operations backed by an `hdfs`, `webhdfs`, `swebhdfs`, or `httpfs` `<database>` handle.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the HDFS step. |
| `db` / `database` / `store` | Yes | Name of the configured HDFS / WebHDFS `<database>` connection. |
| `op` / `operation` | Yes | Filesystem operation: `list`, `stat`, `mkdir`, `get` (`download`), `put` (`upload`), `move` (`rename`), or `delete` (`rm`). |
| `remote_path` / `path` | Conditional | Target HDFS path (supports `{{VariableName}}` interpolation). |
| `local_path` / `local_file` / `file` | Conditional | Local file path for `get` / `put` operations (sandbox-confined when `WorkDir` is active). |
| `dest_path` / `destination` / `to` | Conditional | Destination HDFS path for `move` / `rename` operations. |
| `overwrite` | No | Overwrite existing destination file on `put`, `get`, or `move` (`true` / `false`). |
| `recursive` | No | Apply `mkdir` or `delete` recursively (`true` / `false`). |
| `output_variable` | No | Pipeline variable receiving JSON directory listings (`list`), metadata JSON (`stat`), or byte count (`put` / `get`). |
| `timeout` | No | Operation timeout duration (e.g., `2m`, `10m`). |

#### `<hadoop_job>`, `<livy>`, `<yarn_job>`

Submits, polls, and cancels remote batch workloads on Hadoop clusters via **Apache Livy** (`<hadoop_job engine="livy">` or `<livy>`) or the **YARN ResourceManager REST API** (`<hadoop_job engine="yarn">` or `<yarn_job>`).

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the Hadoop job step. |
| `engine` / `mode` | No | Target REST engine (`livy` default on `<hadoop_job>`, `yarn` on `<yarn_job>`). |
| `url` / `uri` / `endpoint` | Yes | Base Livy URL (`https://livy.corp:8998`) or YARN ResourceManager URL (`http://rm.corp:8088`). |
| `file` / `class_name` / `args` / `conf` | Conditional | *(Livy)* Structured Spark `.jar` / `.py` path, main class, arguments, and Spark conf JSON object. |
| `queue` / `job_name` | No | YARN scheduler queue name and application/batch display name. |
| `auth` / `user` / `password` | No | Authentication mode (`none`, `basic`, `spnego`, `kerberos`) and Basic/Kerberos credentials. |
| `spn` / `keytab` / `ccache` / `principal` / `realm` / `krb5_conf` | No | Kerberos / SPNEGO authentication settings. |
| `wait` / `poll_interval` / `timeout` | No | Polling behavior (`wait="true"` default, `poll_interval="3s"`, `timeout="30m"` with automatic remote kill on timeout/cancel). |
| `job_id_var` / `app_id_var` | No | Pipeline variable receiving the allocated Livy batch ID or YARN `application-id`. |
| `output_variable` | No | Pipeline variable receiving the final status JSON payload. |
| `content` | Conditional | Optional raw Livy `/batches` JSON or YARN `am-container-spec` submission JSON (`<![CDATA[ ... ]]>`). |

#### `<assert>`

The `<assert>` element checks whether a pipeline variable meets an expected condition and can halt the pipeline, continue with a warning, set a failure variable, or run fallback nodes when the check fails.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the assertion step. |
| `input_variable` | Yes | Name of the pipeline variable evaluated by the assertion. |
| `equals` / `value` | Conditional | Expected value for the assertion (`equals` takes precedence when both are set). |
| `operator` | No | Comparison operator (`==`, `!=`, `>`, `>=`, `<`, `<=`, `ne`, `eq`). |
| `message` | No | Custom message included in the assertion result when the check fails. |
| `on_failure` | No | Failure action: `halt` (default) stops the pipeline; `warn` / `continue` records a warning and continues. |
| `output_variable` | No | Name of a pipeline variable set when the assertion fails. |
| `fail_val` | No | Value assigned to `output_variable` on failure (defaults to `"true"`). |
| `description` | No | Human-readable description of the assertion step. |
| `on_failure` child element | No | Nested pipeline nodes executed only when the assertion fails. |

#### `<file_read>`

The `<file_read>` element loads a local file's contents into a pipeline variable.

| Attribute | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the file-read step (`file_read_N` if omitted). |
| `file` / `path` / `filename` | Yes | Path of the file to read. Supports `{{VariableName}}` interpolation. |
| `output_variable` | Yes | Name of the pipeline variable that receives the file contents (also stored in `LAST_OUTPUT`). |

#### `<file_save>`

The `<file_save>` element writes content from a pipeline variable or from its inline body to a local file.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the file-write step (`file_save_N` if omitted). |
| `file` / `path` / `filename` | Yes | Destination file path. Supports `{{VariableName}}` interpolation. |
| `input_variable` | No | Name of a pipeline variable supplying the content to write (takes precedence over inline `content`). |
| `append` / `mode` | No | Write mode (`append="true"` or `mode="append"` appends; default overwrites). |
| `content` | Conditional | Inline text placed between `<file_save>` and `</file_save>` when `input_variable` is not set. |

#### `<excel_write>`

The `<excel_write>` element creates or updates an `.xlsx` workbook and populates a worksheet with the rows returned by a SQL query.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the Excel-save step (`excel_write_N` if omitted). |
| `file` | Yes | Destination `.xlsx` file path. Supports `{{VariableName}}` interpolation. |
| `sheet` | No | Name of the worksheet to create or update (defaults to `Sheet1`). |
| `db` / `database` | Conditional | Name of the configured `<database>` connection used to execute the query. |
| `input_variable` | No | Optional pipeline variable supplying the SQL query string. |
| `content` | Conditional | Inline SQL query placed between `<excel_write>` and `</excel_write>`. |

#### `<excel_read>`

The `<excel_read>` element reads an `.xlsx` worksheet and serializes its rows as a JSON array of objects.

| Attribute | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the Excel-read step (`excel_read_N` if omitted). |
| `file` | Yes | Path of the `.xlsx` workbook to read. Supports `{{VariableName}}` interpolation. |
| `sheet` | No | Worksheet name to read (defaults to the first worksheet). |
| `header` | No | Boolean controlling whether the first row contains column names (defaults to `true`). |
| `output_variable` | Yes | Name of the pipeline variable receiving the serialized JSON (also stored in `LAST_OUTPUT`). |

#### `<json_path>`

The `<json_path>` element extracts values or nodes from JSON supplied by a file or pipeline variable.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the JSON-path step (`json_path_N` if omitted). |
| `file` | Conditional | Path to the source JSON file (takes precedence over `input_variable`). |
| `input_variable` | Conditional | Name of the pipeline variable containing source JSON when `file` is not set. |
| `path` / `jsonpath` / `query` | Conditional | JSONPath query expression (required when query content is not supplied inline). |
| `mode` | No | Output format: `value` (default), `json`, or `json_array`. |
| `output_variable` | Yes | Name of the pipeline variable receiving the extracted value (also stored in `LAST_OUTPUT`). |
| `content` | Conditional | Inline JSONPath query when `path` / `jsonpath` is not set. |

#### `<yaml_path>`

The `<yaml_path>` element extracts values or nodes from YAML supplied by a file or pipeline variable.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the YAML-path step (`yaml_path_N` if omitted). |
| `file` | Conditional | Path to the source YAML file (takes precedence over `input_variable`). |
| `input_variable` | Conditional | Name of the pipeline variable containing source YAML when `file` is not set. |
| `path` / `yamlpath` / `query` | Conditional | Path query expression evaluated against normalized YAML. |
| `mode` | No | Output format: `value` (default), `json`, `json_array`, or `yaml`. |
| `output_variable` | Yes | Name of the pipeline variable receiving the extracted value (also stored in `LAST_OUTPUT`). |
| `content` | Conditional | Inline path query when `path` / `yamlpath` is not set. |

#### `<xml_xpath>`

Flow implements XML-path extraction with the `<xml_xpath>` element. It evaluates an XPath expression against XML supplied by a file or pipeline variable.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the XML-path step. |
| `file` | Conditional | Path to the source XML file (takes precedence over `input_variable`). |
| `input_variable` | Conditional | Name of the pipeline variable containing source XML when `file` is not set. |
| `xpath` | Conditional | XPath expression to evaluate (required when not supplied inline). |
| `mode` | No | Output format: `text` (default), `xml`, or `json_array`. |
| `output_variable` | Yes | Name of the pipeline variable receiving the extracted output (also stored in `LAST_OUTPUT`). |
| `content` | Conditional | Inline XPath expression when `xpath` is not set. |

#### `<kafka>`

The `<kafka>` element reads bounded batches from an Apache Kafka topic into a pipeline variable or a pre-existing SQL table (using consumer groups with manual offset commits), or publishes messages from a pipeline variable or database `SELECT` query to a topic (using an idempotent producer waiting for all-ISR acknowledgments). See the [Kafka Node Reference](../kafka.md) for envelope schemas, SQL contracts, and delivery guarantees.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Optional unique identifier (`kafka_N` generated when omitted). |
| `operation` | Yes | `read` or `write`. |
| `brokers` | Yes | Comma-separated `host:port` Kafka bootstrap addresses. Supports `{{VariableName}}` interpolation. |
| `topic` | Yes | Target Kafka topic name. Supports `{{VariableName}}` interpolation. |
| `group` | Conditional | Consumer group ID; required for `read` (not allowed on `write`). Supports `{{VariableName}}` interpolation. |
| `start_offset` | No | `earliest` (default) or `latest` when no committed offset exists or it is out of range (`read` only). |
| `output_variable` | Conditional | Read destination: stores a JSON array of message envelopes (also written to `LAST_OUTPUT`). Mutually exclusive with `db`. |
| `input_variable` | Conditional | Write source: pipeline variable containing a JSON array of message envelopes. Mutually exclusive with `db`. |
| `db` | Conditional | Registered `<database>` handle for a SQL table read destination (`target_table`) or SQL `SELECT` write source. |
| `target_table` | Conditional | Pre-existing SQL destination table for database reads (`topic`, `partition`, `offset`, `timestamp`, `key`, `value`, `headers`). |
| `timeout` | No | Operation timeout duration (defaults to `30s`). |
| `max_messages` | No | Maximum messages per execution (defaults to `100`, maximum `10000`). |
| `max_message_bytes` | No | Maximum accounted size per message (defaults to `1048576` / `1 MiB`). |
| `max_batch_bytes` | No | Maximum accounted batch size (defaults to `4194304` / `4 MiB`, maximum `67108864` / `64 MiB`). |
| `tls` | No | Enable TLS (`true` / `false`, default `false`) with server certificate verification (`MinVersion: TLS 1.2`). |
| `tls_ca_file` | No | Optional PEM CA bundle path appended to system roots (subject to `WorkDir` confinement). |
| `tls_cert_file` / `tls_key_file` | No | Optional PEM client certificate and private key for mutual TLS; supply both together. |
| `tls_server_name` | No | Optional TLS SNI / server-name verification override. |
| `sasl_mechanism` | No | `PLAIN`, `SCRAM-SHA-256`, or `SCRAM-SHA-512` (SASL requires `tls="true"`). |
| `sasl_username` / `sasl_password` | Conditional | SASL credentials (required when `sasl_mechanism` is set; redacted in error output). |
| `content` | Conditional | Single `SELECT` statement returning `key`, `value`, `headers`, and `timestamp` columns when `operation="write"` and `db` is set. |

#### `<http_client>`

The `<http_client>` element sends an HTTP request and can store its response body and status code in pipeline variables.

| Attribute / field | Mandatory | Description |
| --- | --- | --- |
| `id` | No | Unique identifier for the HTTP-client step (`http_N` if omitted). |
| `uri` / `url` | Yes | Target request URL. Supports `{{VariableName}}` interpolation. |
| `method` | No | HTTP method (`GET` default, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`, `OPTIONS`). |
| `data` | No | Request payload (takes precedence over inline `content`). |
| `content` | Conditional | Inline request payload when `data` is empty. |
| `headers` | No | Custom headers as comma-, semicolon-, or newline-separated `Name: Value` pairs. |
| `content_type` | No | Sets the request `Content-Type` header. |
| `output_variable` | No | Variable name that receives the HTTP response body (also stored in `LAST_OUTPUT`). |
| `status_code_var` | No | Variable name that receives the integer HTTP status code (aliases: `status_code_variable`, `status_var`, `status_variable`). |
| `timeout` | No | Total request timeout as a Go duration, such as `30s` or `2m`. |
| `follow_redirects` / `max_redirects` | No | Redirect following toggle (`true` default) and maximum redirect chain depth. |
| `cookie_jar` | No | Enables an in-memory cookie jar for the request client. |
| `proxy` | No | HTTP proxy URL. |
| `tls_insecure_skip_verify` | No | Disables TLS certificate verification. Use only for trusted development or test endpoints. |
| `tls_handshake_timeout` / `tls_server_name` / `tls_min_version` / `tls_max_version` | No | TLS handshake duration, SNI server name, and protocol version bounds. |
| `disable_keep_alives` / `disable_compression` | No | Disable connection reuse or automatic compression handling. |
| `max_idle_conns` / `max_idle_conns_per_host` / `max_conns_per_host` | No | Connection-pool limits (`max_idle_conns_per_host` defaults to `10` when unset so pooled transports retain warm keep-alive sockets). |
| `idle_conn_timeout` / `response_header_timeout` / `expect_continue_timeout` | No | Transport timeouts expressed as Go durations. |
| `max_response_header_bytes` / `write_buffer_size` / `read_buffer_size` | No | HTTP transport header and socket buffer sizes in bytes. |
| `force_attempt_http2` | No | Forces HTTP/2 negotiation when supported by the transport. |
