---
title: Database Schema & Table Name Overrides Guide
description: Complete guide to customizing database schema and table names at build time (-ldflags) and at runtime (-tables-config / FLOW_TABLES_CONFIG) across flow, go-flow, go-flowAPI, FlowUI, and OS packages.
---

# Database Schema & Table Name Overrides Guide

The ETL Madness Flow ecosystem uses up to **14 database tables** across artifact storage, execution telemetry, API audit logging, authentication, and granular RBAC/ACLs. By default, tables use the `dbo` schema on SQL Server, PostgreSQL, and Oracle (and unqualified names on SQLite and MySQL).

All schema and table definitions are centralized in **`github.com/etl-madness/flow` (`tables.go`)** so **`go-flow`** (CLI, `builder`, `db_importer`) and **`go-flowAPI`** stay 100% consistent. **`FlowUI`** communicates exclusively with `go-flowAPI` over HTTP and requires **zero database configuration changes**.

You can customize schema and table names in two ways — at build time and at runtime.

1. **Build-Time Overrides (`-ldflags "-X ..."`)**: Bake custom defaults directly into compiled binaries and OS packages (`.deb`, `.rpm`, `.pkg`, `.tgz`, `.msi`).
2. **Runtime Overrides (`-tables-config` / `FLOW_TABLES_CONFIG`)**: Supply a JSON or YAML mapping file at startup without recompiling.
3. **Dynamic DDL Generation (`-print-ddl <dialect>`)**: Render ready-to-run `CREATE SCHEMA` / `CREATE TABLE` / `CREATE INDEX` SQL using your active build-time or runtime configuration.

---

## 1. Complete Table & Symbol Reference

| Logical JSON / YAML Key | Build-Time `-ldflags` Symbol (`github.com/etl-madness/flow.*`) | Default Value | Used By | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `schema` | `DefaultSchema` | `"dbo"` | All | Default schema prefix (`""` for unqualified names) |
| `pipeline_content` | `DefaultTablePipelineContent` | `"flow_pipeline_content"` | `go-flow`, `db_importer`, `go-flowAPI` | Stored pipeline XML definitions |
| `options_content` | `DefaultTableOptionsContent` | `"flow_options_content"` | `go-flow`, `db_importer`, `go-flowAPI` | Stored CLI/execution options XML |
| `config_content` | `DefaultTableConfigContent` | `"flow_config_content"` | `go-flow`, `db_importer`, `go-flowAPI` | Stored `<Configuration>` XML profiles |
| `pipeline_runs` | `DefaultTablePipelineRuns` | `"pipeline_runs"` | `go-flow`, `builder`, `go-flowAPI` | High-level pipeline run summaries |
| `pipeline_events` | `DefaultTablePipelineEvents` | `"pipeline_events"` | `go-flow`, `builder`, `go-flowAPI` | Per-node execution events & `node_output` |
| `api_events` | `DefaultTableAPIAuditEvents` | `"flow_api_events"` | `go-flowAPI` | HTTP/API audit logs |
| `api_users` | `DefaultTableAPIUsers` | `"flow_api_users"` | `go-flowAPI` | BasicAuth & Windows/AD user accounts |
| `api_groups` | `DefaultTableAPIGroups` | `"flow_api_groups"` | `go-flowAPI` | Logical API user groups |
| `api_user_groups` | `DefaultTableAPIUserGroups` | `"flow_api_user_groups"` | `go-flowAPI` | User-to-group memberships |
| `pipeline_groups` | `DefaultTablePipelineGroups` | `"flow_pipeline_groups"` | `go-flowAPI` | Logical pipeline groups & glob patterns |
| `pipeline_group_members` | `DefaultTablePipelineGroupMembers` | `"flow_pipeline_group_members"` | `go-flowAPI` | Pipeline-to-group memberships |
| `pipeline_acl` | `DefaultTablePipelineACL` | `"flow_pipeline_acl"` | `go-flowAPI` | Granular user/group `allow`/`deny` ACLs |
| `locks` | `DefaultTableLocks` | `"flow_locks"` | `flow`, `go-flow`, `go-flowAPI` | Distributed `<lock>` lease table (`sqlite` / `oracle` & custom lock stores) |
| *(API-only)* | `main.DefaultTableTemplateContent` *(in `go-flowAPI`)* | `"flow_template_content"` | `go-flowAPI` | Reusable non-runnable `pipeline`, `options`, and `config` templates with authorship (`CreatedBy`, `UpdatedBy`) and timestamps |

### 1.1 Component Usage Matrix (`go-flowAPI`, `go-flow`, `db_importer`, `builder`, `FlowUI`)

| Table (JSON / YAML Key) | Default Name | `go-flowAPI` | `go-flow` CLI | `go-flow` `builder` | `db_importer` | `FlowUI` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `schema` | `dbo` | ✅ All 14 tables | ✅ All 6 tables | ✅ Telemetry tables | ✅ All 3 artifact tables | *(via `go-flowAPI` HTTP)* |
| `pipeline_content` | `flow_pipeline_content` | ✅ CRUD, upload, execute | ✅ `-import-file`, `-export`, `resource_loader` | — | ✅ Import / export | *(via `go-flowAPI` HTTP)* |
| `options_content` | `flow_options_content` | ✅ CRUD, upload, execute | ✅ `-import-file`, `-export`, `resource_loader` | — | ✅ Import / export | *(via `go-flowAPI` HTTP)* |
| `config_content` | `flow_config_content` | ✅ CRUD, upload, execute | ✅ `-import-file`, `-export`, `resource_loader` | — | ✅ Import / export | *(via `go-flowAPI` HTTP)* |
| `pipeline_runs` | `pipeline_runs` | ✅ Run logging & `/api/v1/runs` | ✅ Run summary logging (`log_db`) | ✅ Run log viewer | — | *(via `go-flowAPI` HTTP)* |
| `pipeline_events` | `pipeline_events` | ✅ Event logging & `/api/v1/events` | ✅ Step event logging (`log_db`) | ✅ Step event viewer | — | *(via `go-flowAPI` HTTP)* |
| `api_events` | `flow_api_events` | ✅ Audit logging & `/api/v1/audit` | — | — | — | *(via `go-flowAPI` HTTP)* |
| `api_users` | `flow_api_users` | ✅ Auth & `/api/v1/users` | — | — | — | *(via `go-flowAPI` HTTP)* |
| `api_groups` | `flow_api_groups` | ✅ `/api/v1/groups` | — | — | — | *(via `go-flowAPI` HTTP)* |
| `api_user_groups` | `flow_api_user_groups` | ✅ User-to-group memberships | — | — | — | *(via `go-flowAPI` HTTP)* |
| `pipeline_groups` | `flow_pipeline_groups` | ✅ `/api/v1/pipeline-groups` | — | — | — | *(via `go-flowAPI` HTTP)* |
| `pipeline_group_members` | `flow_pipeline_group_members` | ✅ Pipeline-to-group memberships | — | — | — | *(via `go-flowAPI` HTTP)* |
| `pipeline_acl` | `flow_pipeline_acl` | ✅ `/api/v1/acls` & RBAC enforcement | — | — | — | *(via `go-flowAPI` HTTP)* |
| `locks` | `flow_locks` | ✅ Distributed `<lock>` & `/api/v1/health` | ✅ Distributed `<lock>` | ✅ Distributed `<lock>` | — | *(via `go-flowAPI` HTTP)* |
| *(API-only)* | `flow_template_content` | ✅ `/api/v1/templates` CRUD & instantiate (`go-flowAPI v1.4.1+`) | — | — | — | *(via `go-flowAPI` HTTP)* |

---

## 2. Method 1: Changing Schema & Table Names at Build Time (`-ldflags`)

Because all 14 defaults (`DefaultSchema` + 13 `DefaultTable*` symbols) in `github.com/etl-madness/flow` are package-level `var` strings, you can override any of them at compile time using Go's `-ldflags "-X ..."` flag—with **no source code edits required**.

### 2.1 Compiling `go-flowAPI` with a Custom Schema & Table Names

**Linux / FreeBSD / OpenBSD / macOS (POSIX `sh` / `bash`):**
```sh
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w \
  -X github.com/etl-madness/flow.DefaultSchema=etl_flow \
  -X github.com/etl-madness/flow.DefaultTablePipelineRuns=etl_runs \
  -X github.com/etl-madness/flow.DefaultTablePipelineEvents=etl_events" \
  -o go-flowAPI .
```

**Windows (PowerShell):**
```powershell
$env:CGO_ENABLED = "0"
go build -trimpath -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl_flow -X github.com/etl-madness/flow.DefaultTablePipelineRuns=etl_runs" -o go-flowAPI.exe .
```

### 2.2 Compiling `go-flow` CLI & `db_importer` with Matching Defaults

```sh
LDFLAGS="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl_flow"
CGO_ENABLED=0 go build -trimpath -ldflags="$LDFLAGS" -o flow .
CGO_ENABLED=0 go build -trimpath -ldflags="$LDFLAGS" -o db_importer ./db_importer
```

### 2.3 Baking Custom Defaults into OS Packages (`.deb`, `.rpm`, `.pkg`, `.tgz`, Windows)

All Unix package build scripts in `go-flowAPI/packaging/scripts/` honor `FLOW_EXTRA_LDFLAGS`. Be sure to either **`export FLOW_EXTRA_LDFLAGS`** or pass it **inline on the same command line** (setting `FLOW_EXTRA_LDFLAGS=...` on a separate line without `export` will not be inherited by child `sh` scripts):

```sh
# Option A: Export first so subsequent build commands inherit it
export FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl_flow"
FREEBSD_MAJOR=15 sh ./packaging/scripts/build-freebsd-pkg.sh amd64

# Option B: Pass inline on the same command line
FREEBSD_MAJOR=15 FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl_flow" \
  sh ./packaging/scripts/build-all.sh host
```

On Windows PowerShell (`Build-Packages.ps1`):
```powershell
$env:FLOW_EXTRA_LDFLAGS = "-X github.com/etl-madness/flow.DefaultSchema=etl_flow"
.\packaging\scripts\Build-Packages.ps1 -Target windows -Arch amd64
```

### 2.4 Baking Custom Defaults into `go-flowAPI` Docker Images

`go-flowAPI/Dockerfile` accepts `ARG FLOW_EXTRA_LDFLAGS=""`, and all `docker-compose*.yml` files forward `FLOW_EXTRA_LDFLAGS` under `build.args`:

```sh
# Standalone docker build
docker build \
  --build-arg FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl_flow" \
  -t go-flow-api:latest .

# Docker Compose (Bash / Linux / macOS / FreeBSD)
FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl_flow" \
  docker compose up -d --build
```

```powershell
# Docker Compose (PowerShell)
$env:FLOW_EXTRA_LDFLAGS = "-X github.com/etl-madness/flow.DefaultSchema=etl_flow"
docker compose up -d --build
```

Generate matching SQL DDL directly from the built container image:
```sh
docker run --rm --entrypoint /app/go-flowAPI go-flow-api:latest -print-ddl sqlserver > init-etl.sql
```

*(For SQLite containers, `docker/docker-entrypoint.sh` automatically runs `/app/go-flowAPI -print-ddl sqlite` at startup, so build-time table overrides are applied automatically.)*

---

## 3. Method 2: Changing Schema & Table Names at Runtime (`-tables-config`)

To override schema or table names without recompiling, create a JSON or YAML file containing only the entries you want to change. Any omitted fields automatically inherit the build-time defaults (with your `schema` applied).

### 3.1 Complete JSON Configuration (`tables.json` All 12 Tables)

You may include all 12 tables or omit any field to inherit the build-time default (with your `schema` applied automatically):

```json
{
  "schema": "etl_flow",
  "pipeline_content": "flow_pipeline_content",
  "options_content": "flow_options_content",
  "config_content": "flow_config_content",
  "pipeline_runs": "etl_pipeline_runs",
  "pipeline_events": "etl_pipeline_events",
  "api_events": "audit_schema.flow_api_events",
  "api_users": "flow_api_users",
  "api_groups": "flow_api_groups",
  "api_user_groups": "flow_api_user_groups",
  "pipeline_groups": "flow_pipeline_groups",
  "pipeline_group_members": "flow_pipeline_group_members",
  "pipeline_acl": "flow_pipeline_acl"
}
```

### 3.2 Complete YAML Configuration (`tables.yaml` All 12 Tables)

```yaml
schema: etl_flow
pipeline_content: flow_pipeline_content
options_content: flow_options_content
config_content: flow_config_content
pipeline_runs: etl_pipeline_runs
pipeline_events: etl_pipeline_events
api_events: audit_schema.flow_api_events
api_users: flow_api_users
api_groups: flow_api_groups
api_user_groups: flow_api_user_groups
pipeline_groups: flow_pipeline_groups
pipeline_group_members: flow_pipeline_group_members
pipeline_acl: flow_pipeline_acl
```

> **Special Rules:**
> - **Per-table explicit schema:** Setting `"api_events": "audit_schema.flow_api_events"` overrides the top-level `"schema"` for that specific table.
> - **Unqualified tables:** Set `"schema": ""` to omit any schema prefix on all tables.
> - **Dialect handling:**
>   - **SQLite (`sqlite`/`sqlite3`):** Schema prefixes are stripped automatically (single-file SQLite databases do not use custom schemas).
>   - **MySQL / MariaDB:** The default `dbo.` prefix is stripped automatically, while explicit custom database prefixes (e.g. `etl_db.pipeline_runs`) are preserved.
>   - **SQL Server / PostgreSQL / Oracle:** Unqualified table names are prefixed with `<schema>.`.
> - **SQL Injection Protection:** Every schema and table segment is strictly validated against `^[A-Za-z_][A-Za-z0-9_]{0,127}$` at load time; invalid characters or multi-dot names are rejected before any SQL query is built.

### 3.3 Passing the Mapping File at Runtime

**CLI Flag (`-tables-config`):**
```sh
# go-flowAPI
go-flowAPI -tables-config /etc/go-flow-api/tables.json -addr :5180

# go-flow CLI
go-flow -tables-config /etc/go-flow-api/tables.json -file my_pipeline.xml

# db_importer
db_importer -tables-config /etc/go-flow-api/tables.json -dsn "..." -file my_pipeline.xml -name my_pipeline
```

**Environment Variable / OS Service (`go-flow-api.env`):**
Add `FLOW_TABLES_CONFIG` to `/etc/go-flow-api/go-flow-api.env` (Linux/OpenBSD), `/usr/local/etc/go-flow-api/go-flow-api.env` (FreeBSD), `/opt/flow-api/etc/go-flow-api.env` (macOS), or `C:\ProgramData\ETL Madness\Flow API\go-flow-api.env` (Windows):

```dotenv
FLOW_TABLES_CONFIG="/etc/go-flow-api/tables.json"
```

*(In Docker deployments targeting SQLite, `docker-entrypoint.sh` automatically detects `FLOW_TABLES_CONFIG` and runs `go-flowAPI -tables-config "$FLOW_TABLES_CONFIG" -print-ddl sqlite` to initialize the custom tables.)*

---

## 4. Generating Custom DDL (`-print-ddl <dialect>`)

Both `go-flowAPI` and `go-flow` include `-print-ddl <dialect>` (`sqlserver`, `postgres`, `mysql`, `sqlite`, or `oracle`), which prints complete `CREATE SCHEMA`, `CREATE TABLE`, and `CREATE INDEX` statements using your active build-time or `-tables-config` configuration and exits:

```sh
# Generate SQL Server DDL for custom schema & tables
go-flowAPI -tables-config tables.json -print-ddl sqlserver > init-sqlserver.sql

# Generate PostgreSQL DDL
go-flowAPI -tables-config tables.json -print-ddl postgres > init-postgres.sql

# Initialize a SQLite database directly
go-flowAPI -tables-config tables.json -print-ddl sqlite | sqlite3 /var/db/go-flow-api/flow_api.db

# Generate DDL using build-time -ldflags defaults (no config file needed)
./go-flowAPI -print-ddl oracle > init-oracle.sql
```

### Verifying Active Table Names at Runtime
Query the public health endpoint on `go-flowAPI` to confirm the exact active table names loaded by the server:
```sh
curl -s http://localhost:5180/api/v1/health
```
The JSON response includes a `"tables": { ... }` object listing all 12 active table names.

---

## 5. Complete JSON Schema for `tables.json` / `tables.yaml`

Use this JSON Schema (Draft 2020-12) to validate your `-tables-config` mapping file in editors (VS Code, JetBrains) or CI pipelines:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://etl-madness.github.io/flow-docs/schemas/tables-config.schema.json",
  "title": "ETL Madness Flow TableConfig",
  "description": "Schema and table name override mapping for flow, go-flow, db_importer, builder, and go-flowAPI.",
  "type": "object",
  "additionalProperties": false,
  "$defs": {
    "tableRef": {
      "type": "string",
      "pattern": "^[A-Za-z_][A-Za-z0-9_]{0,127}(\\.[A-Za-z_][A-Za-z0-9_]{0,127})?$",
      "description": "Unqualified table name or schema-qualified <schema>.<table> identifier."
    }
  },
  "properties": {
    "schema": {
      "type": ["string", "null"],
      "pattern": "^([A-Za-z_][A-Za-z0-9_]{0,127})?$",
      "default": "dbo",
      "description": "Default schema prefix applied to unqualified table names. Use empty string \"\" for unqualified names."
    },
    "pipeline_content":       { "$ref": "#/$defs/tableRef", "default": "flow_pipeline_content" },
    "options_content":        { "$ref": "#/$defs/tableRef", "default": "flow_options_content" },
    "config_content":         { "$ref": "#/$defs/tableRef", "default": "flow_config_content" },
    "pipeline_runs":          { "$ref": "#/$defs/tableRef", "default": "pipeline_runs" },
    "pipeline_events":        { "$ref": "#/$defs/tableRef", "default": "pipeline_events" },
    "api_events":             { "$ref": "#/$defs/tableRef", "default": "flow_api_events" },
    "api_users":              { "$ref": "#/$defs/tableRef", "default": "flow_api_users" },
    "api_groups":             { "$ref": "#/$defs/tableRef", "default": "flow_api_groups" },
    "api_user_groups":        { "$ref": "#/$defs/tableRef", "default": "flow_api_user_groups" },
    "pipeline_groups":        { "$ref": "#/$defs/tableRef", "default": "flow_pipeline_groups" },
    "pipeline_group_members": { "$ref": "#/$defs/tableRef", "default": "flow_pipeline_group_members" },
    "pipeline_acl":           { "$ref": "#/$defs/tableRef", "default": "flow_pipeline_acl" }
  }
}
```

---

## 6. Complete 12-Table Database Schema Reference

Regardless of the custom schema or table names you configure, each table must preserve the column names and constraints below (all 12 tables are generated automatically by `-print-ddl <dialect>`):

### 6.1 Artifact Storage Tables (`pipeline_content`, `options_content`, `config_content`)

| Column | Type (`SQL Server` / `Postgres` / `MySQL` / `SQLite` / `Oracle`) | Constraints |
| :--- | :--- | :--- |
| `ID` | `INT IDENTITY` / `SERIAL` / `INT AUTO_INCREMENT` / `INTEGER AUTOINCREMENT` / `NUMBER IDENTITY` | `PRIMARY KEY` |
| `Name` | `NVARCHAR(255)` / `VARCHAR(255)` / `TEXT` / `VARCHAR2(255)` | `NOT NULL UNIQUE` |
| `Description` | `NVARCHAR(MAX)` / `TEXT` / `LONGTEXT` / `CLOB` | `NULL` |
| `PipelineXML` *(or `OptionsXML` / `ConfigXML`)* | `NVARCHAR(MAX)` / `TEXT` / `LONGTEXT` / `CLOB` | `NULL` |
| `CreatedAt` | `DATETIME2` / `TIMESTAMPTZ` / `DATETIME` / `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT CURRENT_TIMESTAMP` |
| `UpdatedAt` | `DATETIME2` / `TIMESTAMPTZ` / `DATETIME` / `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT CURRENT_TIMESTAMP` |

### 6.2 Execution Telemetry Tables (`pipeline_runs`, `pipeline_events`)

**`pipeline_runs`:**
| Column | Logical Type | Constraints |
| :--- | :--- | :--- |
| `run_id` | `VARCHAR(64)` | `PRIMARY KEY` |
| `file_path`, `config_path`, `options_path` | `VARCHAR(512)` | `NULL` |
| `status` | `VARCHAR(32)` | `NOT NULL` |
| `started_at`, `finished_at` | `TIMESTAMP` | `NOT NULL` |
| `duration_ms` | `BIGINT` | `NOT NULL` |
| `task_count` | `INT` | `NOT NULL` |
| `user_name`, `os_user_name`, `db_user_name`, `application_name`, `hostname` | `VARCHAR(255)` | `NULL` |
| `spid` | `BIGINT` | `NULL` |
| `error_class` | `VARCHAR(128)` | `NULL` |
| `error_message` | `TEXT` / `NVARCHAR(MAX)` / `CLOB` | `NULL` |

**`pipeline_events`:**
| Column | Logical Type | Constraints |
| :--- | :--- | :--- |
| `id` | `BIGINT IDENTITY` / `BIGSERIAL` / `INTEGER AUTOINCREMENT` | `PRIMARY KEY` |
| `run_id` | `VARCHAR(64)` | `NOT NULL` |
| `execution_id`, `spid`, `node_kind`, `status` | `VARCHAR(64)` | `NULL` |
| `sequence_num` | `BIGINT` | `NOT NULL` |
| `occurred_at` | `TIMESTAMP` | `NOT NULL` |
| `event_type` | `VARCHAR(64)` | `NOT NULL` |
| `node_id`, `user_name`, `os_user_name`, `db_user_name`, `application_name`, `hostname` | `VARCHAR(255)` | `NULL` |
| `options_path` | `VARCHAR(512)` | `NULL` |
| `rows_read`, `rows_written`, `rows_affected` | `BIGINT` | `NULL` |
| `error_message`, `node_output` | `TEXT` / `NVARCHAR(MAX)` / `CLOB` | `NULL` |

### 6.3 API Audit Table (`api_events`)

| Column | Logical Type | Constraints |
| :--- | :--- | :--- |
| `event_id` | `VARCHAR(64)` | `PRIMARY KEY` |
| `occurred_at` | `TIMESTAMP` | `NOT NULL DEFAULT CURRENT_TIMESTAMP` |
| `event_type` | `VARCHAR(128)` | `NOT NULL` |
| `http_method` | `VARCHAR(16)` | `NOT NULL` |
| `path` | `VARCHAR(512)` | `NOT NULL` |
| `artifact_type` | `VARCHAR(64)` | `NULL` |
| `artifact_name`, `auth_user` | `VARCHAR(255)` | `NULL` |
| `run_id` | `VARCHAR(64)` | `NULL` |
| `remote_addr` | `VARCHAR(128)` | `NULL` |
| `status_code` | `INT` | `NOT NULL` |
| `status` | `VARCHAR(32)` | `NOT NULL` |
| `duration_ms` | `BIGINT` | `NOT NULL` |
| `error_message`, `details_json` | `TEXT` / `NVARCHAR(MAX)` / `CLOB` | `NULL` |

### 6.4 Auth, Groups & Granular Pipeline ACL Tables (`api_users`, `api_groups`, `api_user_groups`, `pipeline_groups`, `pipeline_group_members`, `pipeline_acl`)

- **`api_users`**: `username VARCHAR(255) PK`, `password_hash VARCHAR(512) NOT NULL`, `permission VARCHAR(128) NOT NULL`, `is_active BOOL/BIT NOT NULL DEFAULT 1`, `description VARCHAR(512)`, `created_at TIMESTAMP NOT NULL`, `updated_at TIMESTAMP NOT NULL`.
- **`api_groups`**: `id INT IDENTITY PK`, `name VARCHAR(128) NOT NULL UNIQUE`, `description VARCHAR(512)`, `created_at TIMESTAMP NOT NULL`, `updated_at TIMESTAMP NOT NULL`.
- **`api_user_groups`**: `group_name VARCHAR(128) NOT NULL`, `username VARCHAR(255) NOT NULL`, `created_at TIMESTAMP NOT NULL`, `PRIMARY KEY (group_name, username)`, `INDEX (username)`.
- **`pipeline_groups`**: `id INT IDENTITY PK`, `name VARCHAR(128) NOT NULL UNIQUE`, `description VARCHAR(512)`, `name_pattern VARCHAR(255)`, `created_at TIMESTAMP NOT NULL`, `updated_at TIMESTAMP NOT NULL`.
- **`pipeline_group_members`**: `group_name VARCHAR(128) NOT NULL`, `pipeline_name VARCHAR(255) NOT NULL`, `created_at TIMESTAMP NOT NULL`, `PRIMARY KEY (group_name, pipeline_name)`, `INDEX (pipeline_name)`.
- **`pipeline_acl`**: `id INT IDENTITY PK`, `principal_type VARCHAR(32) NOT NULL` (`user` | `group`), `principal_name VARCHAR(255) NOT NULL`, `target_type VARCHAR(32) NOT NULL` (`pipeline` | `pipeline_group` | `*`), `target_name VARCHAR(255) NOT NULL`, `permissions VARCHAR(128) NOT NULL`, `effect VARCHAR(16) NOT NULL DEFAULT 'allow'` (`allow` | `deny`), `description VARCHAR(512)`, `created_at TIMESTAMP NOT NULL`, `updated_at TIMESTAMP NOT NULL`, `UNIQUE (principal_type, principal_name, target_type, target_name, effect)`, `INDEX (target_type, target_name)`, `INDEX (principal_type, principal_name)`.

---

## 7. Complete SQL CREATE TABLE DDL for All Supported Databases

The SQL scripts below are generated directly by `go-flowAPI -print-ddl <dialect>` using the default `dbo` schema and table names. To generate identical scripts with your own custom schema or table names, run `go-flowAPI -tables-config tables.json -print-ddl <dialect>`.

### 7.1 Microsoft SQL Server / Azure SQL (sqlserver)

```sql
-- SQL Server DDL generated by ETL Madness Flow
IF OBJECT_ID('dbo.flow_pipeline_content', 'U') IS NULL
CREATE TABLE dbo.flow_pipeline_content (
    ID          INT IDENTITY(1,1) PRIMARY KEY,
    Name        NVARCHAR(255) NOT NULL UNIQUE,
    Description NVARCHAR(MAX) NULL,
    PipelineXML NVARCHAR(MAX) NULL,
    CreatedAt   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

IF OBJECT_ID('dbo.flow_options_content', 'U') IS NULL
CREATE TABLE dbo.flow_options_content (
    ID          INT IDENTITY(1,1) PRIMARY KEY,
    Name        NVARCHAR(255) NOT NULL UNIQUE,
    Description NVARCHAR(MAX) NULL,
    OptionsXML  NVARCHAR(MAX) NULL,
    CreatedAt   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

IF OBJECT_ID('dbo.flow_config_content', 'U') IS NULL
CREATE TABLE dbo.flow_config_content (
    ID          INT IDENTITY(1,1) PRIMARY KEY,
    Name        NVARCHAR(255) NOT NULL UNIQUE,
    Description NVARCHAR(MAX) NULL,
    ConfigXML   NVARCHAR(MAX) NULL,
    CreatedAt   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

IF OBJECT_ID('dbo.pipeline_runs', 'U') IS NULL
CREATE TABLE dbo.pipeline_runs (
    run_id           NVARCHAR(64)  NOT NULL PRIMARY KEY,
    file_path        NVARCHAR(512) NULL,
    config_path      NVARCHAR(512) NULL,
    status           NVARCHAR(32)  NOT NULL,
    started_at       DATETIME2     NOT NULL,
    finished_at      DATETIME2     NOT NULL,
    duration_ms      BIGINT        NOT NULL,
    task_count       INT           NOT NULL,
    user_name        NVARCHAR(255) NULL,
    os_user_name     NVARCHAR(255) NULL,
    db_user_name     NVARCHAR(255) NULL,
    db_server        NVARCHAR(255) NULL,
    spid             BIGINT        NULL,
    application_name NVARCHAR(255) NULL,
    hostname         NVARCHAR(255) NULL,
    options_path     NVARCHAR(512) NULL,
    error_class      NVARCHAR(128) NULL,
    error_message    NVARCHAR(MAX) NULL
);
GO

IF OBJECT_ID('dbo.pipeline_events', 'U') IS NULL
CREATE TABLE dbo.pipeline_events (
    id               BIGINT IDENTITY(1,1) PRIMARY KEY,
    run_id           NVARCHAR(64)  NOT NULL,
    execution_id     NVARCHAR(64)  NULL,
    sequence_num     BIGINT        NOT NULL,
    occurred_at      DATETIME2     NOT NULL,
    event_type       NVARCHAR(64)  NOT NULL,
    node_kind        NVARCHAR(64)  NULL,
    node_id          NVARCHAR(255) NULL,
    status           NVARCHAR(64)  NULL,
    user_name        NVARCHAR(255) NULL,
    os_user_name     NVARCHAR(255) NULL,
    db_user_name     NVARCHAR(255) NULL,
    db_server        NVARCHAR(255) NULL,
    spid             NVARCHAR(64)  NULL,
    application_name NVARCHAR(255) NULL,
    hostname         NVARCHAR(255) NULL,
    options_path     NVARCHAR(512) NULL,
    error_message    NVARCHAR(MAX) NULL,
    rows_read        BIGINT        NULL,
    rows_written     BIGINT        NULL,
    rows_affected    BIGINT        NULL,
    node_output      NVARCHAR(MAX) NULL
);
GO

IF OBJECT_ID('dbo.flow_api_events', 'U') IS NULL
CREATE TABLE dbo.flow_api_events (
    event_id      NVARCHAR(64)  NOT NULL PRIMARY KEY,
    occurred_at   DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    event_type    NVARCHAR(128) NOT NULL,
    http_method   NVARCHAR(16)  NOT NULL,
    path          NVARCHAR(512) NOT NULL,
    artifact_type NVARCHAR(64)  NULL,
    artifact_name NVARCHAR(255) NULL,
    run_id        NVARCHAR(64)  NULL,
    auth_user     NVARCHAR(255) NULL,
    remote_addr   NVARCHAR(128) NULL,
    status_code   INT           NOT NULL,
    status        NVARCHAR(32)  NOT NULL,
    duration_ms   BIGINT        NOT NULL,
    error_message NVARCHAR(MAX) NULL,
    details_json  NVARCHAR(MAX) NULL
);
GO

IF OBJECT_ID('dbo.flow_api_users', 'U') IS NULL
CREATE TABLE dbo.flow_api_users (
    username      NVARCHAR(255) NOT NULL PRIMARY KEY,
    password_hash NVARCHAR(512) NOT NULL,
    permission    NVARCHAR(128) NOT NULL,
    is_active     BIT           NOT NULL DEFAULT 1,
    description   NVARCHAR(512) NULL,
    created_at    DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    updated_at    DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

IF OBJECT_ID('dbo.flow_api_groups', 'U') IS NULL
CREATE TABLE dbo.flow_api_groups (
    id          INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    name        NVARCHAR(128)     NOT NULL CONSTRAINT UQ_flow_api_groups_name UNIQUE,
    description NVARCHAR(512)     NULL,
    created_at  DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME(),
    updated_at  DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

IF OBJECT_ID('dbo.flow_api_user_groups', 'U') IS NULL
CREATE TABLE dbo.flow_api_user_groups (
    group_name NVARCHAR(128) NOT NULL,
    username   NVARCHAR(255) NOT NULL,
    created_at DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_flow_api_user_groups PRIMARY KEY CLUSTERED (group_name, username)
);
GO

IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = 'IX_flow_api_user_groups_username' AND object_id = OBJECT_ID('dbo.flow_api_user_groups'))
CREATE NONCLUSTERED INDEX IX_flow_api_user_groups_username ON dbo.flow_api_user_groups (username);
GO

IF OBJECT_ID('dbo.flow_pipeline_groups', 'U') IS NULL
CREATE TABLE dbo.flow_pipeline_groups (
    id           INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    name         NVARCHAR(128)     NOT NULL CONSTRAINT UQ_flow_pipeline_groups_name UNIQUE,
    description  NVARCHAR(512)     NULL,
    name_pattern NVARCHAR(255)     NULL,
    created_at   DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME(),
    updated_at   DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME()
);
GO

IF OBJECT_ID('dbo.flow_pipeline_group_members', 'U') IS NULL
CREATE TABLE dbo.flow_pipeline_group_members (
    group_name    NVARCHAR(128) NOT NULL,
    pipeline_name NVARCHAR(255) NOT NULL,
    created_at    DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_flow_pipeline_group_members PRIMARY KEY CLUSTERED (group_name, pipeline_name)
);
GO

IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = 'IX_flow_pipeline_group_members_pipeline' AND object_id = OBJECT_ID('dbo.flow_pipeline_group_members'))
CREATE NONCLUSTERED INDEX IX_flow_pipeline_group_members_pipeline ON dbo.flow_pipeline_group_members (pipeline_name);
GO

IF OBJECT_ID('dbo.flow_pipeline_acl', 'U') IS NULL
CREATE TABLE dbo.flow_pipeline_acl (
    id             INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    principal_type NVARCHAR(32)      NOT NULL,
    principal_name NVARCHAR(255)     NOT NULL,
    target_type    NVARCHAR(32)      NOT NULL,
    target_name    NVARCHAR(255)     NOT NULL,
    permissions    NVARCHAR(128)     NOT NULL,
    effect         NVARCHAR(16)      NOT NULL CONSTRAINT DF_flow_pipeline_acl_effect DEFAULT N'allow',
    description    NVARCHAR(512)     NULL,
    created_at     DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME(),
    updated_at     DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT CK_flow_pipeline_acl_principal_type CHECK (principal_type IN (N'user', N'group')),
    CONSTRAINT CK_flow_pipeline_acl_target_type    CHECK (target_type IN (N'pipeline', N'pipeline_group', N'*')),
    CONSTRAINT CK_flow_pipeline_acl_effect         CHECK (effect IN (N'allow', N'deny')),
    CONSTRAINT UQ_flow_pipeline_acl_rule           UNIQUE NONCLUSTERED (principal_type, principal_name, target_type, target_name, effect)
);
GO

IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = 'IX_flow_pipeline_acl_target' AND object_id = OBJECT_ID('dbo.flow_pipeline_acl'))
CREATE NONCLUSTERED INDEX IX_flow_pipeline_acl_target ON dbo.flow_pipeline_acl (target_type, target_name);
GO

IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = 'IX_flow_pipeline_acl_principal' AND object_id = OBJECT_ID('dbo.flow_pipeline_acl'))
CREATE NONCLUSTERED INDEX IX_flow_pipeline_acl_principal ON dbo.flow_pipeline_acl (principal_type, principal_name);
GO

-- 13. Reusable Pipeline / Options / Config Templates Table (go-flowAPI v1.4.1+)
IF OBJECT_ID('dbo.flow_template_content', 'U') IS NULL
CREATE TABLE dbo.flow_template_content (
    ID          INT IDENTITY(1,1) PRIMARY KEY,
    Type        NVARCHAR(32)      NOT NULL,
    Name        NVARCHAR(255)     NOT NULL,
    Description NVARCHAR(MAX)     NULL,
    TemplateXML NVARCHAR(MAX)     NULL,
    CreatedBy   NVARCHAR(255)     NOT NULL DEFAULT N'',
    UpdatedBy   NVARCHAR(255)     NOT NULL DEFAULT N'',
    CreatedAt   DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt   DATETIME2         NOT NULL DEFAULT SYSUTCDATETIME(),
    CONSTRAINT UQ_flow_template_type_name_owner UNIQUE (Type, Name, CreatedBy)
);
GO
CREATE NONCLUSTERED INDEX IX_flow_template_content_owner
    ON dbo.flow_template_content (CreatedBy, Type);
GO
```

### 7.2 PostgreSQL (postgres)

```sql
-- PostgreSQL DDL generated by ETL Madness Flow
CREATE SCHEMA IF NOT EXISTS dbo;

CREATE TABLE IF NOT EXISTS dbo.flow_pipeline_content (
    ID          SERIAL       PRIMARY KEY,
    Name        VARCHAR(255) NOT NULL UNIQUE,
    Description TEXT,
    PipelineXML TEXT,
    CreatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dbo.flow_options_content (
    ID          SERIAL       PRIMARY KEY,
    Name        VARCHAR(255) NOT NULL UNIQUE,
    Description TEXT,
    OptionsXML  TEXT,
    CreatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dbo.flow_config_content (
    ID          SERIAL       PRIMARY KEY,
    Name        VARCHAR(255) NOT NULL UNIQUE,
    Description TEXT,
    ConfigXML   TEXT,
    CreatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dbo.pipeline_runs (
    run_id           VARCHAR(64)  PRIMARY KEY,
    file_path        VARCHAR(512),
    config_path      VARCHAR(512),
    status           VARCHAR(32)  NOT NULL,
    started_at       TIMESTAMPTZ  NOT NULL,
    finished_at      TIMESTAMPTZ  NOT NULL,
    duration_ms      BIGINT       NOT NULL,
    task_count       INT          NOT NULL,
    user_name        VARCHAR(255),
    os_user_name     VARCHAR(255),
    db_user_name     VARCHAR(255),
    db_server        VARCHAR(255),
    spid             BIGINT,
    application_name VARCHAR(255),
    hostname         VARCHAR(255),
    options_path     VARCHAR(512),
    error_class      VARCHAR(128),
    error_message    TEXT
);

CREATE TABLE IF NOT EXISTS dbo.pipeline_events (
    id               BIGSERIAL    PRIMARY KEY,
    run_id           VARCHAR(64)  NOT NULL,
    execution_id     VARCHAR(64),
    sequence_num     BIGINT       NOT NULL,
    occurred_at      TIMESTAMPTZ  NOT NULL,
    event_type       VARCHAR(64)  NOT NULL,
    node_kind        VARCHAR(64),
    node_id          VARCHAR(255),
    status           VARCHAR(64),
    user_name        VARCHAR(255),
    os_user_name     VARCHAR(255),
    db_user_name     VARCHAR(255),
    db_server        VARCHAR(255),
    spid             VARCHAR(64),
    application_name VARCHAR(255),
    hostname         VARCHAR(255),
    options_path     VARCHAR(512),
    error_message    TEXT,
    rows_read        BIGINT,
    rows_written     BIGINT,
    rows_affected    BIGINT,
    node_output      TEXT
);

CREATE TABLE IF NOT EXISTS dbo.flow_api_events (
    event_id      VARCHAR(64)  PRIMARY KEY,
    occurred_at   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    event_type    VARCHAR(128) NOT NULL,
    http_method   VARCHAR(16)  NOT NULL,
    path          VARCHAR(512) NOT NULL,
    artifact_type VARCHAR(64),
    artifact_name VARCHAR(255),
    run_id        VARCHAR(64),
    auth_user     VARCHAR(255),
    remote_addr   VARCHAR(128),
    status_code   INT          NOT NULL,
    status        VARCHAR(32)  NOT NULL,
    duration_ms   BIGINT       NOT NULL,
    error_message TEXT,
    details_json  TEXT
);

CREATE TABLE IF NOT EXISTS dbo.flow_api_users (
    username      VARCHAR(255) PRIMARY KEY,
    password_hash VARCHAR(512) NOT NULL,
    permission    VARCHAR(128) NOT NULL,
    is_active     BOOLEAN      NOT NULL DEFAULT TRUE,
    description   VARCHAR(512),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dbo.flow_api_groups (
    id          SERIAL       PRIMARY KEY,
    name        VARCHAR(128) NOT NULL UNIQUE,
    description VARCHAR(512),
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dbo.flow_api_user_groups (
    group_name VARCHAR(128) NOT NULL,
    username   VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (group_name, username)
);
CREATE INDEX IF NOT EXISTS ix_flow_api_user_groups_username ON dbo.flow_api_user_groups (username);

CREATE TABLE IF NOT EXISTS dbo.flow_pipeline_groups (
    id           SERIAL       PRIMARY KEY,
    name         VARCHAR(128) NOT NULL UNIQUE,
    description  VARCHAR(512),
    name_pattern VARCHAR(255),
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS dbo.flow_pipeline_group_members (
    group_name    VARCHAR(128) NOT NULL,
    pipeline_name VARCHAR(255) NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (group_name, pipeline_name)
);
CREATE INDEX IF NOT EXISTS ix_flow_pipeline_group_members_pipeline ON dbo.flow_pipeline_group_members (pipeline_name);

CREATE TABLE IF NOT EXISTS dbo.flow_pipeline_acl (
    id             SERIAL       PRIMARY KEY,
    principal_type VARCHAR(32)  NOT NULL,
    principal_name VARCHAR(255) NOT NULL,
    target_type    VARCHAR(32)  NOT NULL,
    target_name    VARCHAR(255) NOT NULL,
    permissions    VARCHAR(128) NOT NULL,
    effect         VARCHAR(16)  NOT NULL DEFAULT 'allow',
    description    VARCHAR(512),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_flow_pipeline_acl_rule UNIQUE (principal_type, principal_name, target_type, target_name, effect)
);
CREATE INDEX IF NOT EXISTS ix_flow_pipeline_acl_target ON dbo.flow_pipeline_acl (target_type, target_name);
CREATE INDEX IF NOT EXISTS ix_flow_pipeline_acl_principal ON dbo.flow_pipeline_acl (principal_type, principal_name);

CREATE TABLE IF NOT EXISTS dbo.flow_template_content (
    ID          SERIAL       PRIMARY KEY,
    Type        VARCHAR(32)  NOT NULL,
    Name        VARCHAR(255) NOT NULL,
    Description TEXT,
    TemplateXML TEXT,
    CreatedBy   VARCHAR(255) NOT NULL DEFAULT '',
    UpdatedBy   VARCHAR(255) NOT NULL DEFAULT '',
    CreatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   TIMESTAMPTZ  NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (Type, Name, CreatedBy)
);
CREATE INDEX IF NOT EXISTS ix_flow_template_content_owner ON dbo.flow_template_content (CreatedBy, Type);
```

### 7.3 MySQL / MariaDB (mysql)

```sql
-- MySQL / MariaDB DDL generated by ETL Madness Flow
CREATE TABLE IF NOT EXISTS flow_pipeline_content (
    ID          INT AUTO_INCREMENT PRIMARY KEY,
    Name        VARCHAR(255) NOT NULL UNIQUE,
    Description LONGTEXT,
    PipelineXML LONGTEXT,
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_options_content (
    ID          INT AUTO_INCREMENT PRIMARY KEY,
    Name        VARCHAR(255) NOT NULL UNIQUE,
    Description LONGTEXT,
    OptionsXML  LONGTEXT,
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_config_content (
    ID          INT AUTO_INCREMENT PRIMARY KEY,
    Name        VARCHAR(255) NOT NULL UNIQUE,
    Description LONGTEXT,
    ConfigXML   LONGTEXT,
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS pipeline_runs (
    run_id           VARCHAR(64) PRIMARY KEY,
    file_path        VARCHAR(512),
    config_path      VARCHAR(512),
    status           VARCHAR(32) NOT NULL,
    started_at       DATETIME NOT NULL,
    finished_at      DATETIME NOT NULL,
    duration_ms      BIGINT NOT NULL,
    task_count       INT NOT NULL,
    user_name        VARCHAR(255),
    os_user_name     VARCHAR(255),
    db_user_name     VARCHAR(255),
    db_server        VARCHAR(255),
    spid             BIGINT,
    application_name VARCHAR(255),
    hostname         VARCHAR(255),
    options_path     VARCHAR(512),
    error_class      VARCHAR(128),
    error_message    LONGTEXT
);

CREATE TABLE IF NOT EXISTS pipeline_events (
    id               BIGINT AUTO_INCREMENT PRIMARY KEY,
    run_id           VARCHAR(64) NOT NULL,
    execution_id     VARCHAR(64),
    sequence_num     BIGINT NOT NULL,
    occurred_at      DATETIME NOT NULL,
    event_type       VARCHAR(64) NOT NULL,
    node_kind        VARCHAR(64),
    node_id          VARCHAR(255),
    status           VARCHAR(64),
    user_name        VARCHAR(255),
    os_user_name     VARCHAR(255),
    db_user_name     VARCHAR(255),
    db_server        VARCHAR(255),
    spid             VARCHAR(64),
    application_name VARCHAR(255),
    hostname         VARCHAR(255),
    options_path     VARCHAR(512),
    error_message    LONGTEXT,
    rows_read        BIGINT,
    rows_written     BIGINT,
    rows_affected    BIGINT,
    node_output      LONGTEXT
);

CREATE TABLE IF NOT EXISTS flow_api_events (
    event_id      VARCHAR(64) PRIMARY KEY,
    occurred_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    event_type    VARCHAR(128) NOT NULL,
    http_method   VARCHAR(16) NOT NULL,
    path          VARCHAR(512) NOT NULL,
    artifact_type VARCHAR(64),
    artifact_name VARCHAR(255),
    run_id        VARCHAR(64),
    auth_user     VARCHAR(255),
    remote_addr   VARCHAR(128),
    status_code   INT NOT NULL,
    status        VARCHAR(32) NOT NULL,
    duration_ms   BIGINT NOT NULL,
    error_message LONGTEXT,
    details_json  LONGTEXT
);

CREATE TABLE IF NOT EXISTS flow_api_users (
    username      VARCHAR(255) PRIMARY KEY,
    password_hash VARCHAR(512) NOT NULL,
    permission    VARCHAR(128) NOT NULL,
    is_active     TINYINT(1) NOT NULL DEFAULT 1,
    description   VARCHAR(512),
    created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_api_groups (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(128) NOT NULL UNIQUE,
    description VARCHAR(512),
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_api_user_groups (
    group_name VARCHAR(128) NOT NULL,
    username   VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (group_name, username),
    INDEX ix_flow_api_user_groups_username (username)
);

CREATE TABLE IF NOT EXISTS flow_pipeline_groups (
    id           INT AUTO_INCREMENT PRIMARY KEY,
    name         VARCHAR(128) NOT NULL UNIQUE,
    description  VARCHAR(512),
    name_pattern VARCHAR(255),
    created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_pipeline_group_members (
    group_name    VARCHAR(128) NOT NULL,
    pipeline_name VARCHAR(255) NOT NULL,
    created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (group_name, pipeline_name),
    INDEX ix_flow_pipeline_group_members_pipeline (pipeline_name)
);

CREATE TABLE IF NOT EXISTS flow_pipeline_acl (
    id             INT AUTO_INCREMENT PRIMARY KEY,
    principal_type VARCHAR(32) NOT NULL,
    principal_name VARCHAR(255) NOT NULL,
    target_type    VARCHAR(32) NOT NULL,
    target_name    VARCHAR(255) NOT NULL,
    permissions    VARCHAR(128) NOT NULL,
    effect         VARCHAR(16) NOT NULL DEFAULT 'allow',
    description    VARCHAR(512),
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uq_flow_pipeline_acl_rule (principal_type, principal_name, target_type, target_name, effect),
    INDEX ix_flow_pipeline_acl_target (target_type, target_name),
    INDEX ix_flow_pipeline_acl_principal (principal_type, principal_name)
);

CREATE TABLE IF NOT EXISTS flow_template_content (
    ID          INT AUTO_INCREMENT PRIMARY KEY,
    Type        VARCHAR(32)  NOT NULL,
    Name        VARCHAR(255) NOT NULL,
    Description LONGTEXT,
    TemplateXML LONGTEXT,
    CreatedBy   VARCHAR(255) NOT NULL DEFAULT '',
    UpdatedBy   VARCHAR(255) NOT NULL DEFAULT '',
    CreatedAt   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uq_flow_template_type_name_owner (Type, Name, CreatedBy),
    KEY ix_flow_template_content_owner (CreatedBy, Type)
);
```

### 7.4 SQLite (sqlite)

```sql
-- SQLite DDL generated by ETL Madness Flow
CREATE TABLE IF NOT EXISTS flow_pipeline_content (
    ID          INTEGER PRIMARY KEY AUTOINCREMENT,
    Name        TEXT NOT NULL UNIQUE,
    Description TEXT,
    PipelineXML TEXT,
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_options_content (
    ID          INTEGER PRIMARY KEY AUTOINCREMENT,
    Name        TEXT NOT NULL UNIQUE,
    Description TEXT,
    OptionsXML  TEXT,
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_config_content (
    ID          INTEGER PRIMARY KEY AUTOINCREMENT,
    Name        TEXT NOT NULL UNIQUE,
    Description TEXT,
    ConfigXML   TEXT,
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS pipeline_runs (
    run_id           TEXT PRIMARY KEY,
    file_path        TEXT,
    config_path      TEXT,
    status           TEXT NOT NULL,
    started_at       DATETIME NOT NULL,
    finished_at      DATETIME NOT NULL,
    duration_ms      INTEGER NOT NULL,
    task_count       INTEGER NOT NULL,
    user_name        TEXT,
    os_user_name     TEXT,
    db_user_name     TEXT,
    db_server        TEXT,
    spid             INTEGER,
    application_name TEXT,
    hostname         TEXT,
    options_path     TEXT,
    error_class      TEXT,
    error_message    TEXT
);

CREATE TABLE IF NOT EXISTS pipeline_events (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id           TEXT NOT NULL,
    execution_id     TEXT,
    sequence_num     INTEGER NOT NULL,
    occurred_at      DATETIME NOT NULL,
    event_type       TEXT NOT NULL,
    node_kind        TEXT,
    node_id          TEXT,
    status           TEXT,
    user_name        TEXT,
    os_user_name     TEXT,
    db_user_name     TEXT,
    db_server        TEXT,
    spid             TEXT,
    application_name TEXT,
    hostname         TEXT,
    options_path     TEXT,
    error_message    TEXT,
    rows_read        INTEGER,
    rows_written     INTEGER,
    rows_affected    INTEGER,
    node_output      TEXT
);

CREATE TABLE IF NOT EXISTS flow_api_events (
    event_id      TEXT PRIMARY KEY,
    occurred_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    event_type    TEXT NOT NULL,
    http_method   TEXT NOT NULL,
    path          TEXT NOT NULL,
    artifact_type TEXT,
    artifact_name TEXT,
    run_id        TEXT,
    auth_user     TEXT,
    remote_addr   TEXT,
    status_code   INTEGER NOT NULL,
    status        TEXT NOT NULL,
    duration_ms   INTEGER NOT NULL,
    error_message TEXT,
    details_json  TEXT
);

CREATE TABLE IF NOT EXISTS flow_api_users (
    username      TEXT PRIMARY KEY,
    password_hash TEXT NOT NULL,
    permission    TEXT NOT NULL,
    is_active     INTEGER NOT NULL DEFAULT 1,
    description   TEXT,
    created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_api_groups (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT NOT NULL UNIQUE,
    description TEXT,
    created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_api_user_groups (
    group_name TEXT NOT NULL,
    username   TEXT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (group_name, username)
);
CREATE INDEX IF NOT EXISTS ix_flow_api_user_groups_username ON flow_api_user_groups (username);

CREATE TABLE IF NOT EXISTS flow_pipeline_groups (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    name         TEXT NOT NULL UNIQUE,
    description  TEXT,
    name_pattern TEXT,
    created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS flow_pipeline_group_members (
    group_name    TEXT NOT NULL,
    pipeline_name TEXT NOT NULL,
    created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (group_name, pipeline_name)
);
CREATE INDEX IF NOT EXISTS ix_flow_pipeline_group_members_pipeline ON flow_pipeline_group_members (pipeline_name);

CREATE TABLE IF NOT EXISTS flow_pipeline_acl (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    principal_type TEXT NOT NULL,
    principal_name TEXT NOT NULL,
    target_type    TEXT NOT NULL,
    target_name    TEXT NOT NULL,
    permissions    TEXT NOT NULL,
    effect         TEXT NOT NULL DEFAULT 'allow',
    description    TEXT,
    created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (principal_type, principal_name, target_type, target_name, effect)
);
CREATE INDEX IF NOT EXISTS ix_flow_pipeline_acl_target ON flow_pipeline_acl (target_type, target_name);
CREATE INDEX IF NOT EXISTS ix_flow_pipeline_acl_principal ON flow_pipeline_acl (principal_type, principal_name);

CREATE TABLE IF NOT EXISTS flow_template_content (
    ID          INTEGER PRIMARY KEY AUTOINCREMENT,
    Type        TEXT     NOT NULL,
    Name        TEXT     NOT NULL,
    Description TEXT,
    TemplateXML TEXT,
    CreatedBy   TEXT     NOT NULL DEFAULT '',
    UpdatedBy   TEXT     NOT NULL DEFAULT '',
    CreatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (Type, Name, CreatedBy)
);
CREATE INDEX IF NOT EXISTS ix_flow_template_content_owner ON flow_template_content (CreatedBy, Type);
```

### 7.5 Oracle Database (oracle)

```sql
-- Oracle DDL generated by ETL Madness Flow
CREATE TABLE dbo.flow_pipeline_content (
    ID          NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    Name        VARCHAR2(255) NOT NULL UNIQUE,
    Description CLOB,
    PipelineXML CLOB,
    CreatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    UpdatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL
);

CREATE TABLE dbo.flow_options_content (
    ID          NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    Name        VARCHAR2(255) NOT NULL UNIQUE,
    Description CLOB,
    OptionsXML  CLOB,
    CreatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    UpdatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL
);

CREATE TABLE dbo.flow_config_content (
    ID          NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    Name        VARCHAR2(255) NOT NULL UNIQUE,
    Description CLOB,
    ConfigXML   CLOB,
    CreatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    UpdatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL
);

CREATE TABLE dbo.pipeline_runs (
    run_id           VARCHAR2(64) PRIMARY KEY,
    file_path        VARCHAR2(512),
    config_path      VARCHAR2(512),
    status           VARCHAR2(32) NOT NULL,
    started_at       TIMESTAMP WITH TIME ZONE NOT NULL,
    finished_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    duration_ms      NUMBER(19) NOT NULL,
    task_count       NUMBER(10) NOT NULL,
    user_name        VARCHAR2(255),
    os_user_name     VARCHAR2(255),
    db_user_name     VARCHAR2(255),
    db_server        VARCHAR2(255),
    spid             NUMBER(19),
    application_name VARCHAR2(255),
    hostname         VARCHAR2(255),
    options_path     VARCHAR2(512),
    error_class      VARCHAR2(128),
    error_message    CLOB
);

CREATE TABLE dbo.pipeline_events (
    id               NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    run_id           VARCHAR2(64) NOT NULL,
    execution_id     VARCHAR2(64),
    sequence_num     NUMBER(19) NOT NULL,
    occurred_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    event_type       VARCHAR2(64) NOT NULL,
    node_kind        VARCHAR2(64),
    node_id          VARCHAR2(255),
    status           VARCHAR2(64),
    user_name        VARCHAR2(255),
    os_user_name     VARCHAR2(255),
    db_user_name     VARCHAR2(255),
    db_server        VARCHAR2(255),
    spid             VARCHAR2(64),
    application_name VARCHAR2(255),
    hostname         VARCHAR2(255),
    options_path     VARCHAR2(512),
    error_message    CLOB,
    rows_read        NUMBER(19),
    rows_written     NUMBER(19),
    rows_affected    NUMBER(19),
    node_output      CLOB
);

CREATE TABLE dbo.flow_api_events (
    event_id      VARCHAR2(64) PRIMARY KEY,
    occurred_at   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    event_type    VARCHAR2(128) NOT NULL,
    http_method   VARCHAR2(16) NOT NULL,
    path          VARCHAR2(512) NOT NULL,
    artifact_type VARCHAR2(64),
    artifact_name VARCHAR2(255),
    run_id        VARCHAR2(64),
    auth_user     VARCHAR2(255),
    remote_addr   VARCHAR2(128),
    status_code   NUMBER(10) NOT NULL,
    status        VARCHAR2(32) NOT NULL,
    duration_ms   NUMBER(19) NOT NULL,
    error_message CLOB,
    details_json  CLOB
);

CREATE TABLE dbo.flow_api_users (
    username      VARCHAR2(255) PRIMARY KEY,
    password_hash VARCHAR2(512) NOT NULL,
    permission    VARCHAR2(128) NOT NULL,
    is_active     NUMBER(1) DEFAULT 1 NOT NULL,
    description   VARCHAR2(512),
    created_at    TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    updated_at    TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL
);

CREATE TABLE dbo.flow_api_groups (
    id          NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name        VARCHAR2(128) NOT NULL UNIQUE,
    description VARCHAR2(512),
    created_at  TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    updated_at  TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL
);

CREATE TABLE dbo.flow_api_user_groups (
    group_name VARCHAR2(128) NOT NULL,
    username   VARCHAR2(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    PRIMARY KEY (group_name, username)
);

CREATE TABLE dbo.flow_pipeline_groups (
    id           NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name         VARCHAR2(128) NOT NULL UNIQUE,
    description  VARCHAR2(512),
    name_pattern VARCHAR2(255),
    created_at   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    updated_at   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL
);

CREATE TABLE dbo.flow_pipeline_group_members (
    group_name    VARCHAR2(128) NOT NULL,
    pipeline_name VARCHAR2(255) NOT NULL,
    created_at    TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    PRIMARY KEY (group_name, pipeline_name)
);

CREATE TABLE dbo.flow_pipeline_acl (
    id             NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    principal_type VARCHAR2(32) NOT NULL,
    principal_name VARCHAR2(255) NOT NULL,
    target_type    VARCHAR2(32) NOT NULL,
    target_name    VARCHAR2(255) NOT NULL,
    permissions    VARCHAR2(128) NOT NULL,
    effect         VARCHAR2(16) DEFAULT 'allow' NOT NULL,
    description    VARCHAR2(512),
    created_at     TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    updated_at     TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    CONSTRAINT uq_flow_pipeline_acl_rule UNIQUE (principal_type, principal_name, target_type, target_name, effect)
);

CREATE TABLE dbo.flow_template_content (
    ID          NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    Type        VARCHAR2(32)  NOT NULL,
    Name        VARCHAR2(255) NOT NULL,
    Description CLOB,
    TemplateXML CLOB,
    CreatedBy   VARCHAR2(255) DEFAULT '' NOT NULL,
    UpdatedBy   VARCHAR2(255) DEFAULT '' NOT NULL,
    CreatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    UpdatedAt   TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
    CONSTRAINT UQ_FLOW_TEMPLATE_OWNER UNIQUE (Type, Name, CreatedBy)
);
CREATE INDEX IX_FLOW_TEMPLATE_OWNER ON dbo.flow_template_content (CreatedBy, Type);
```

---

## Related Documentation

- [**API Database Schema Reference**](API_DATABASE_SCHEMA.md)
- [**API Compilation & Build Guide**](API_COMPILATION_AND_BUILD_GUIDE.md)
- [**API Docker Deployment Guide**](API_DOCKER_DEPLOYMENT_GUIDE.md)
- [**Flow Go Package Overview (`flow.TableConfig`)**](PACKAGE_OVERVIEW_AND_USE.md)
