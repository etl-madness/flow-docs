# The Flow Ecosystem (`flow go package`, `flow.exe`, `flow-cli.exe`, `FlowAPI`, `FlowUI`)

## Overview

The **Flow Ecosystem** is a complete, lightweight, and high-performance data integration, ETL (Extract, Transform, Load), and workflow orchestration platform. Designed as a modern, zero-bloat alternative to legacy tools like SSIS and heavy code-based orchestrators like Apache Airflow, the ecosystem spans four modular projects across Go and .NET 10.

This ecosystem enables developers and data engineers to design, execute, and monitor complex ETL pipelines and workflows with minimal overhead, leveraging the strengths of both Go and .NET 10 for performance, flexibility, and a rich user experience.

---
## High-Level list of Components

Each option and feature is covered in detail in the left navigation pane of this documentation repository. A quick overview of the main components is [here](guides/SUMMARY_OF_AVAILABLE_OPTIONS.md).

### Available Products

| Project | Path | Language / Stack | Primary Role |
| :--- | :--- | :--- | :--- |
| **`flow`** | [`flow/`](https://github.com/etl-madness/flow) | Go (`1.27`) Library (`v1.5.2`) | Core embeddable pipeline AST parser, XSD/semantic validator, thread-isolated state [`Registry`](https://github.com/etl-madness/flow/registry.go), polyglot script & control-flow [`Executor`](https://github.com/etl-madness/flow/executor.go), distributed `<lock>`, pure-Go Hadoop/HDFS/Hive/Trino & Apache Kafka (`<kafka>`) integration, and cross-database streaming ETL engine. |
| **`flow.exe`** | [`go-flow/`](https://github.com/etl-madness/go-flow) | Go (`1.27`) CLI & Packages (`v1.3.3`) | Standalone single-binary CLI engine (`flow.exe` / `go-flow.exe`), cryptographic security via [`flow/flowcrypto`](https://github.com/etl-madness/flow/tree/main/flowcrypto), embedded local HTMX builder ([`builder/`](https://github.com/etl-madness/go-flow/blob/main/builder)), Mermaid diagram generator, XSLT 3.0 processor, and helper tools (`crypto_tool`, `db_importer`). |
| **`flow-cli.exe`** | [`flow-cli/`](https://github.com/etl-madness/flow-cli) | Go (`1.27`) CLI & Packages (`v1.0.0`) | Standalone single-binary CLI engine (`flow-cli.exe` ), cryptographic security via [`flow/flowcrypto`](https://github.com/etl-madness/flow/tree/main/flowcrypto), no embedded UI, Mermaid diagram generator, XSLT 3.0 processor, and helper tools (`crypto_tool`, `db_importer`). |
| **`FlowAPI`** | [`go-flowAPI/`](https://github.com/etl-madness/go-flowAPI) | Go (`1.27`) HTTP Server (`v1.5.2`) | Unified REST & Server-Sent Events (SSE) API wrapping `flow` and `go-flow`. Provides multi-dialect database artifact & template CRUD (`pipelines`, `options`, `configs`, `templates`), synchronous and live-streamed execution with per-run cancellation, cryptographic endpoints, RBAC + default-strict granular pipeline/group ACLs (BasicAuth & Windows/AD), OpenAPI/Swagger UI, and full API/pipeline audit telemetry. |
| **`FlowUI`** | [`flowUI/`](https://github.com/etl-madness/flowUI) | .NET 10 / Blazor Server (`v1.5.2`) | Rich web-based visual IDE ("Flow Builder Studio") built with Radzen Blazor. Communicates **strictly via `go-flowAPI`** (zero direct DB dependencies) to design pipelines (all 31 `v1.5.0` components), manage templates, assign pipeline groups, manage users/groups/ACLs, sign/encrypt payloads, run & stream jobs, and inspect telemetry logs. |

---

### Standalone Execution with `flow` and `flow-cli`

The `flow` and `flow-cli` binaries are independent executables. `flow` comes with a built-in (optional) UI `-builder` for local, lightweight web-based pipeline design and monitoring. They can be run locally or deployed in server environments for distributed execution. `flow-cli` is a lightweight alternative for command-line only usage without the embedded UI.

- **Unified Audit & Observability:** It optionally logs to the same tables as the governance API (`go-flowAPI`) for unified audit and observability.
- **Pipeline & Workflow Access:** It can optionally access and run the same pipelines and workflows defined in the database tables used by API (`go-flowAPI`), and UI (`flowUI`) or call the API directly.
- **See: [Flow Executable Documentation](flow_executable.md)**

### Centralized Management and Execution

The `flowUI` and `go-flowAPI` rely on a shared database for managing artifacts such as pipelines, workflows, and execution logs. This ensures that all components have a consistent view of the system state and can participate in unified audit and observability.
**`flowUI` and `go-flowAPI`**
The `flowUI` provides an enterprise-grade visual interface for designing, monitoring, and managing ETL pipelines and workflows. It interacts with the `go-flowAPI` for governance, authentication, and centralized orchestration. The `go-flowAPI` exposes RESTful endpoints for CRUD operations on artifacts, execution control, and audit logging, ensuring a unified and secure orchestration environment.

### Documentation is managed through this repository

All documentation for the Flow Ecosystem, including usage guides, architecture overviews, and component-specific details, is maintained within this repository. This ensures that users and developers have a single source of truth for understanding and working with the ecosystem.

---

## 1. High-Level Architecture & Component Relationships

The four projects form a layered architecture—from the embeddable core execution library up to the standalone CLI/runner, the central REST API & governance tier, and the enterprise Blazor Studio UI:

```mermaid
flowchart TD
    subgraph Presentation["Presentation & Authoring Tier"]
        FUI["<b>FlowUI</b> (.NET 10 / Blazor Server)<br/>Enterprise Visual Studio,<br/> Designer, Runner & Logs"]
        HTMX["<b>flow.exe/flow-cli.exe</b> <br/>CLI with (Optional Embedded HTMX)<br/>Local Lightweight Web Builder"]
    end

    subgraph Service["API & Governance Tier"]
        FAPI["<b>FlowAPI</b> <br/>(Go REST Service)<br/>Artifact CRUD, <br/>SSE Execution, Auth/RBAC,<br/> Crypto & Audit API"]
    end

    subgraph CLI["CLI & Standalone Tooling Tier"]
        GFLOW["<b>flow</b> <br/>(Go CLI & Packages) CLI Runner,<br/> flowcrypto <br/>(AES/PGP/PKCS#7/X.509),<br/> Mermaid & XSLT 3.0"]
    end

    subgraph Core["Core Execution Engine"]
        FLOW["<b>flow (package)</b><br/> (Go Library)<br/>AST Parser,<br/> XSD/Semantic Validator,<br/> Isolated Registry,<br/>Polyglot Executor & Stream ETL"]
    end

    subgraph Storage["Storage & Target Data Engines"]
        META[("<b>Central Metadata & Audit DB (14 Tables)</b><br/>flow_pipeline_content, flow_options_content,<br/>flow_config_content, flow_template_content,<br/>pipeline_runs, pipeline_events, flow_api_events,<br/>flow_api_users, flow_api_groups,<br/>flow_api_user_groups, flow_pipeline_groups,<br/>flow_pipeline_group_members, flow_pipeline_acl,<br/>flow_locks")]
        LOCALDB[("<b>Local SQLite</b><br/>flow_builder.db")]
        TARGETS[("<b>Target SQL, KV, Kafka & Hadoop Engines</b><br/>SQL Server/Azure SQL, Postgres, MySQL,<br/>Oracle, SQLite, Redis/Valkey, etcd,<br/>BadgerDB, bbolt, Apache Kafka,<br/>HDFS/WebHDFS/Knox, Hive/Impala/SparkSQL,<br/>Trino, Livy/YARN")]
    end

    FUI -->|"HTTP REST / SSE (FlowApiClient)"| FAPI
    FAPI -->|"Imports pkg/flowcrypto & CLI parity"| GFLOW
    FAPI -->|"Embeds Executor & Registry"| FLOW
    GFLOW -->|"Embeds Core Engine"| FLOW
    HTMX -.->|"Part of go-flow binary"| GFLOW

    HTMX --> LOCALDB
    FAPI --> META
    GFLOW --> META
    FLOW --> TARGETS
```

## 2. Implementation and Runtime Options

**C2 Systems Diagram: Components & Connections**
```mermaid
flowchart TB
    user["<b>Person</b><br/><i>[Person]</i><br/><br/>Interacts via web UI or<br/>triggers CLI pipelines."]
    scheduler["<b>OS Task Scheduler / Autosys</b><br/><i>[External System]</i><br/><br/>Triggers scheduled API calls<br/>and CLI pipeline runs."]

    subgraph flow_ecosystem ["Flow Eco System [System Boundary]"]
        direction TB
        flow_ui["<b>FlowUI</b><br/><i>[Container: Web App / Optional K8s]</i><br/><br/>Provides the UI for managing<br/>and running flows."]
        goflow_api["<b>goFlowAPI</b><br/><i>[Container: API / Optional K8s + Kerberos]</i><br/><br/>Handles core logic, Logging, RBAC,<br/>Pipelines and external integrations."]
        config_db[("<b>Configuration DB</b><br/><i>[Container: SQL Server]</i><br/><br/>Stores Pipelines<br/>Logs and RBAC data.")]
        flow_cli["<b>flow.exe</b><br/><i>[Container: CLI Executable]</i><br/><br/>Independently executes<br/>pipeline.xml workflows."]
        flow_pkg["<b>flow</b><br/><i>[Shared Package / Library]</i><br/><br/>Imported during development of<br/>goFlowAPI and flow.exe."]
    end

    ext_systems["<b>External Systems & Resources</b><br/><i>[External System]</i><br/><br/>Target DBs, web services,<br/>code execution, and files."]
    log_db[("<b>Logging Database</b><br/><i>[External Database]</i><br/><br/>Optionally stores execution<br/>audit trail logs from CLI runs.<br/>May be same as Configuration DB.")]

    user -->|"Uses [HTTPS]"| flow_ui
    user -->|"Executes w/ pipeline.xml [CLI]"| flow_cli
    scheduler -->|"Triggers [HTTPS]"| goflow_api
    scheduler -->|"Triggers w/ pipeline.xml [CLI]"| flow_cli

    flow_ui -->|"Makes API calls to [HTTPS]"| goflow_api
    goflow_api -->|"Reads/writes content & RBAC [SQL]"| config_db
    flow_cli -.->|"Optionally calls [HTTPS]"| goflow_api

    goflow_api -.->|"Imports [Dev Dependency]"| flow_pkg
    flow_cli -.->|"Imports [Dev Dependency]"| flow_pkg

    goflow_api -.->|"Optionally connects to"| ext_systems
    flow_cli -.->|"Optionally connects to"| ext_systems
    flow_cli -.->|"Optionally writes logs to [SQL]"| log_db

    classDef person fill:#08427b,stroke:#6b6b6b,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef package fill:#2b8a3e,stroke:#1b5e20,stroke-dasharray: 4 4,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class user person
    class flow_ui,goflow_api,config_db,flow_cli container
    class flow_pkg package
    class scheduler,ext_systems,log_db external
    style flow_ecosystem fill:none,stroke:#444444,stroke-dasharray: 5 5
```


## 2. Deep Dive by Component

### 2.1 `flow` — Core Orchestration & Stream ETL Library
**Location:** [`flow/`](https://github.com/etl-madness/flow) | **Module:** `github.com/etl-madness/flow`

`flow` is the foundational Go package that defines the declarative XML pipeline language and executes the Abstract Syntax Tree (AST).

* **Zero Global State ([`registry.go`](https://github.com/etl-madness/flow/blob/main/pkg/registry.go)):** All variable values (`string`, `int`, `bool`, `float`, `datetime`, `date`) and database connection pools are encapsulated inside a thread-safe [`Registry`](https://github.com/etl-madness/flow/blob/main/pkg/registry.go) instance. Multiple pipelines can run concurrently in the same OS process without interference.
* **Parsing & Multi-Stage Validation ([`config.go`](https://github.com/etl-madness/flow/blob/main/config.go), [`validator.go`](https://github.com/etl-madness/flow/blob/main/validator.go), [`schema.go`](https://github.com/etl-madness/flow/blob/main/schema.go)):**
  * [`ParseXMLConfig`](https://github.com/etl-madness/flow/blob/main/config.go) decodes UTF-8 and UTF-16 XML configurations into `<variables>`, `<databases>`, `<preflight>`, and `<flow>` AST nodes.
  * [`ValidateXSD`](https://github.com/etl-madness/flow/blob/main/validator.go) validates XML structure against the embedded [`xsd/pipeline.xsd`](https://github.com/etl-madness/flow/blob/main/xsd/pipeline.xsd) schema.
  * [`ValidateAST`](https://github.com/etl-madness/flow/blob/main/validator.go) performs semantic validation (ID uniqueness, database handle reference integrity, loop bounds).
* **Multi-Dialect Relational, Key-Value & Hadoop Support ([`etl.go`](https://github.com/etl-madness/flow/blob/main/etl.go), [`hdfs.go`](https://github.com/etl-madness/flow/blob/main/hdfs.go), [`hive_driver.go`](https://github.com/etl-madness/flow/blob/main/hive_driver.go), [`executor.go`](https://github.com/etl-madness/flow/blob/main/executor.go)):**
  * **Relational & SQL-on-Hadoop Engines:** Microsoft SQL Server (`sqlserver`/`mssql`), Azure SQL / Entra (`azuresql`), PostgreSQL (`postgres`), MySQL/MariaDB (`mysql`), Oracle (`oracle`), SQLite (`sqlite`), Apache Hive / Spark SQL / Impala (`hive`/`hive2`/`impala`/`sparksql`), and Trino (`trino`). Automatically translates parameter placeholders (`$1`, `@p1`, `:1`, `?`) across dialects.
  * **High-Speed Streaming Bulk Copy (`<sql_bulk>`):** Uses native TDS `mssql.CopyIn` streaming when targeting SQL Server (supporting `tablock`, `check_constraints`, `fire_triggers`, `keep_nulls`), constant-memory HDFS staging + `LOAD DATA INPATH` (`stage_store`) when targeting Hive/Impala, and multi-row parameterized `INSERT` statements with prepared statement reuse and a pre-allocated 1D batch arena for other engines while respecting dialect-specific parameter limits (`65,535` for PostgreSQL/MySQL, `32,767` for Oracle, `32,766` for SQLite, `2,100` fallback).
  * **Key-Value Engines (`<kv>`, `<kv_bulk>`):** Native support for `bbolt`, `badger`, `redis`/`valkey`, and `etcd` for rapid state lookups, caching, and SQL-to-KV bulk streaming.
  * **Pure-Go Hadoop & Cluster Compute (`<hdfs>`, `<hadoop_job>`, `<livy>`, `<yarn_job>`):** Native HDFS RPC (NameNode HA + Kerberos SASL) and WebHDFS / Apache Knox (HTTP/HTTPS + SPNEGO) file operations, plus Apache Livy Spark batch and YARN ResourceManager REST submission, polling, and automatic cancellation cleanup.
* **Control Flow & Task Primitives ([`executor.go`](https://github.com/etl-madness/flow/blob/main/executor.go)):**
  * **Control Flow:** `<preflight>`, `<flow>`, `<parallel>` (semaphore-throttled via `max_threads`, cloned worker registries, dirty-variable tracking, and `WORKER_<id>_<var>` collision namespacing), `<lock>` (distributed mutual exclusion backed by Redis, etcd, PostgreSQL, SQL Server, MySQL, SQLite, or Oracle), `<if>`/`<then>`/`<else>`, `<foreach>` (SQL-driven row iteration), `<while>` (bounded condition loops), `<group>` (optional database transaction wrapping with nested savepoints or `session="true"` connection pinning), and `<assert>` (with `<on_failure>` fallback nodes).
  * **Node-Level Retries (`RetryPolicy`):** Built-in `retries`, `retry_delay`, `retry_backoff` (`exponential`, `linear`, `fixed`), `retry_max_delay`, and `retry_on` across SQL, KV, HTTP, script, HDFS, and Hadoop job steps.
  * **Polyglot `<script>` Execution:**
    * **Embedded Go (`language="go"`):** Powered by [Yaegi](https://github.com/traefik/yaegi) with injected `host/vars` and `host/db` bridges and optional `WorkDir` sandbox confinement.
    * **Embedded Lua (`language="lua"`):** Powered by [Gopher-Lua](https://github.com/yuin/gopher-lua) with a global `vars` table (`vars.Get`, `vars.Set`, etc.) and stdout capture.
    * **C# Scripts (`language="csx"` / `dotnet-script`):** Inline or file-sourced C# execution with NuGet package support.
    * **OS Shells:** `shell`, `cmd`, `powershell`/`pwsh`, `bash`, `git-bash`, `zsh`, `ksh`, `csh`, `tcsh`, `dash`, `fish`, `sh`.
  * **Data, Messaging & File Nodes:** `<kafka>` (bounded consumer-group reads to JSON variables or SQL tables with deferred transaction offset commits, and idempotent all-ISR producer writes over TLS/SASL), `<http_client>` (full TLS, proxy, redirect, cookie jar, and header/status capture), `<file_read>`, `<file_save>`, `<excel_read>`, `<excel_write>` (via `excelize`), `<template>` (`text/template`), `<template_html>` (`html/template`), `<json_path>` (`ajson`), `<yaml_path>` (`yaml.v3`), and `<xml_xpath>` (`xmlquery`).
* **Observability & Event Sinks ([`observability.go`](https://github.com/etl-madness/flow/blob/main/observability.go)):** Emits structured [`ExecutionEvent`](https://github.com/etl-madness/flow/blob/main/observability.go) (including live `node.progress` throughput heartbeats) and [`RunResult`](https://github.com/etl-madness/flow/blob/main/observability.go) telemetry to pluggable `EventSink` implementations, including `DatabaseSink`, `JSONLineSink`, zero-dependency `PrometheusSink` ([`guides/prometheus.md`](guides/prometheus.md)), and `OTelTraceSink`.

---

### 2.2 `flow.exe` — Standalone CLI Runner, Security Engine & Local Builder
**Location:** [`flow.exe/`](https://github.com/etl-madness/go-flow) | **Module:** `github.com/etl-madness/go-flow`

`flow.exe` wraps the `flow` library into a production-ready single-binary CLI executable (`flow.exe` ) and provides reusable sub-packages consumed by `FlowAPI`.

* **Hierarchical Configuration & Resource Loading ([`main.go`](https://github.com/etl-madness/go-flow/blob/main/main.go), [`cli_loader.go`](https://github.com/etl-madness/go-flow/blob/main/cli_loader.go), [`resource_loader.go`](https://github.com/etl-madness/go-flow/blob/main/resource_loader.go)):**
  * Loads pipelines (`-file`), environment overrides (`-config`), and pre-baked CLI option profiles (`-options`, validated via [`xsd/options.xsd`](https://github.com/etl-madness/go-flow/xsd/options.xsd)) from either local disk or database URIs (`sql://...` / `db:...`).
  * Applies a strict override hierarchy: **Base Pipeline XML -> `-options` XML -> `-config` XML -> CLI `-vars`**.
  * Expands nested variables in database connection strings up to 3 levels deep.
* **Cryptographic Security & Digital Signatures ([`pkg/flowcrypto/`](https://github.com/etl-madness/go-flow/blob/main/pkg/flowcrypto)):**
  * **Encryption (`FLOWENC:v1:`):** Pure-Go AES-256-GCM authenticated encryption with PBKDF2-HMAC-SHA256 key derivation. Supports key resolution via `-key-file`, `-secure-key`, or `FLOW_SECURE_KEY`.
  * **Multi-Standard Digital Signatures (`FLOWSIGNED:v1:` & `FLOWSIG:v1:`):** Pure-Go signature creation and verification across:
    1. **OpenSSL / PEM:** RSA (PKCS#1v1.5 & PSS), ECDSA (P-256, P-384), and Ed25519 keys and X.509 certificates.
    2. **PKCS#7 / CMS (`.p7s`):** Detached signatures with X.509 certificate and Root CA chain validation.
    3. **OpenPGP / GPG (`.asc`, `.sig`):** Armored detached signatures and keyrings via `gopenpgp/v2`.
  * Enforces a strict **Verify -> Decrypt -> Parse -> Execute** lifecycle.
* **Self-Documenting Pipelines ([`mermaid.go`](https://github.com/etl-madness/go-flow/blob/main/mermaid.go), [`xslt_processing.go`](https://github.com/etl-madness/go-flow/blob/main/xslt_processing.go), [`autodoc/`](https://github.com/etl-madness/go-flow/blob/main/autodoc)):**
  * Automatically converts pipeline ASTs into Mermaid.js `flowchart TD` diagrams.
  * Integrates an XSLT 3.0 processor (`lestrrat-go/helium/xslt3`) and built-in stylesheets ([`autodoc_html.xslt`](https://github.com/etl-madness/go-flow/autodoc/autodoc_html.xslt), [`autodoc_md.xslt`](https://github.com/etl-madness/go-flow/autodoc/autodoc_md.xslt), [`pipeline-to-csv.xslt`](https://github.com/etl-madness/go-flow/autodoc/pipeline-to-csv.xslt)) for automated HTML/Markdown/CSV documentation generation.
* **Multi-Format Output ([`formating.go`](https://github.com/etl-madness/go-flow/blob/main/formating.go)):** Supports `csv`, `json`, `jsonpretty`, `markdown`, `text`, and live `stream` output formats.
* **Embedded HTMX Web Builder ([`builder/`](https://github.com/etl-madness/go-flow/blob/main/builder)):** Invoking `flow -builder` starts a self-contained local web UI backed by SQLite (`flow_builder.db`) for standalone visual pipeline editing without external servers.
* **Companion Utilities:**
  * [`crypto_tool/`](https://github.com/etl-madness/go-flow/blob/main/crypto_tool): Standalone CLI for key generation, file encryption/decryption, and digital signing/verification.
  * [`db_importer/`](https://github.com/etl-madness/go-flow/blob/main/db_importer): Utility for importing/exporting pipelines, options, and configs into database tables.

---
### 2.3 `flow-cli.exe` — Standalone CLI Runner, Security Engine
**Location:** [`flow-cli.exe/`](https://github.com/etl-madness/flow-cli) | **Module:** `github.com/etl-madness/flow-cli`
Similar to `flow`, the `flow-cli.exe` executable provides a command-line interface for running and managing pipelines with the same hierarchical configuration and security features. The main difference is that `flow-cli.exe` does not have a built-in web builder like `flow.exe`.

`flow-cli.exe` wraps the `flow` library into a production-ready single-binary CLI executable (`flow-cli.exe` ) and provides reusable sub-packages consumed by `FlowAPI`.

* **Hierarchical Configuration & Resource Loading ([`main.go`](https://github.com/etl-madness/flow-cli/blob/main/main.go), [`cli_loader.go`](https://github.com/etl-madness/flow-cli/blob/main/cli_loader.go), [`resource_loader.go`](https://github.com/etl-madness/flow-cli/blob/main/resource_loader.go)):**
  * Loads pipelines (`-file`), environment overrides (`-config`), and pre-baked CLI option profiles (`-options`, validated via [`xsd/options.xsd`](https://github.com/etl-madness/flow-cli/xsd/options.xsd)) from either local disk or database URIs (`sql://...` / `db:...`).
  * Applies a strict override hierarchy: **Base Pipeline XML -> `-options` XML -> `-config` XML -> CLI `-vars`**.
  * Expands nested variables in database connection strings up to 3 levels deep.
* **Cryptographic Security & Digital Signatures ([`pkg/flowcrypto/`](https://github.com/etl-madness/flow-cli/blob/main/pkg/flowcrypto)):**
  * **Encryption (`FLOWENC:v1:`):** Pure-Go AES-256-GCM authenticated encryption with PBKDF2-HMAC-SHA256 key derivation. Supports key resolution via `-key-file`, `-secure-key`, or `FLOW_SECURE_KEY`.
  * **Multi-Standard Digital Signatures (`FLOWSIGNED:v1:` & `FLOWSIG:v1:`):** Pure-Go signature creation and verification across:
    1. **OpenSSL / PEM:** RSA (PKCS#1v1.5 & PSS), ECDSA (P-256, P-384), and Ed25519 keys and X.509 certificates.
    2. **PKCS#7 / CMS (`.p7s`):** Detached signatures with X.509 certificate and Root CA chain validation.
    3. **OpenPGP / GPG (`.asc`, `.sig`):** Armored detached signatures and keyrings via `gopenpgp/v2`.
  * Enforces a strict **Verify -> Decrypt -> Parse -> Execute** lifecycle.
* **Self-Documenting Pipelines ([`mermaid.go`](https://github.com/etl-madness/flow-cli/blob/main/mermaid.go), [`xslt_processing.go`](https://github.com/etl-madness/flow-cli/blob/main/xslt_processing.go), [`autodoc/`](https://github.com/etl-madness/flow-cli/blob/main/autodoc)):**
  * Automatically converts pipeline ASTs into Mermaid.js `flowchart TD` diagrams.
  * Integrates an XSLT 3.0 processor (`lestrrat-go/helium/xslt3`) and built-in stylesheets ([`autodoc_html.xslt`](https://github.com/etl-madness/flow-cli/autodoc/autodoc_html.xslt), [`autodoc_md.xslt`](https://github.com/etl-madness/flow-cli/autodoc/autodoc_md.xslt), [`pipeline-to-csv.xslt`](https://github.com/etl-madness/flow-cli/autodoc/pipeline-to-csv.xslt)) for automated HTML/Markdown/CSV documentation generation.
* **Multi-Format Output ([`formating.go`](https://github.com/etl-madness/flow-cli/blob/main/formating.go)):** Supports `csv`, `json`, `jsonpretty`, `markdown`, `text`, and live `stream` output formats.
* **Companion Utilities:**
  * [`crypto_tool/`](https://github.com/etl-madness/flow-cli/blob/main/crypto_tool): Standalone CLI for key generation, file encryption/decryption, and digital signing/verification.
  * [`db_importer/`](https://github.com/etl-madness/flow-cli/blob/main/db_importer): Utility for importing/exporting pipelines, options, and configs into database tables.

---
### 2.4 `FlowAPI` (`v1.5.2`) — Unified REST, Execution, Security & Audit API
**Location:** [`go-flowAPI/`](https://github.com/etl-madness/go-flowAPI) | **Module:** `github.com/etl-madness/go-flowAPI`

`FlowAPI` exposes the full capabilities of `flow` and `go-flow` as a centralized, multi-tenant HTTP service and acts as the sole backend for `flowUI`.

* **5 Supported Metadata & Audit Database Dialects ([`db.go`](https://github.com/etl-madness/go-flowAPI/blob/main/db.go), [`store.go`](https://github.com/etl-madness/go-flowAPI/blob/main/store.go), [`tables.go`](https://github.com/etl-madness/go-flowAPI/blob/main/tables.go)):**
  * Connects at startup (`-dsn` / `FLOW_API_DSN`) to **SQL Server**, **PostgreSQL**, **MySQL/MariaDB**, **SQLite**, or **Oracle**.
  * Automatically adapts SQL dialect syntax and schema prefixes (`DefaultSchema = "dbo."` on SQL Server/Postgres, stripped automatically on SQLite/MySQL/Oracle).
* **Artifact Management & Upload ([`handlers.go`](https://github.com/etl-madness/go-flowAPI/blob/main/handlers.go), [`store.go`](https://github.com/etl-madness/go-flowAPI/blob/main/store.go)):**
  * Full CRUD, file upload (`POST /api/v1/upload/{type}`), and raw XML export across three artifact repositories:
    1. `pipelines` -> `flow_pipeline_content` (with explicit & glob-matched pipeline group memberships)
    2. `options` -> `flow_options_content`
    3. `configs` -> `flow_config_content`
  * Supports addressing artifacts by either unique `Name` or database `ID`, with on-the-fly decryption (`?decrypt=true`).
* **Synchronous & Live SSE Pipeline Execution ([`executor.go`](https://github.com/etl-madness/go-flowAPI/blob/main/executor.go)):**
  * Full parity with `go-flow` CLI flags: supports inline XML or `db:<name>` / artifact ID references, `-config` and `-options` merging, runtime `vars`, XSD/AST validation (`/api/v1/validate`), preflight-only execution, XSLT transformations, signature verification, and decryption.
  * **Synchronous Execution:** `POST /api/v1/execute` and `POST /api/v1/execute/{type}/{id}`.
  * **Real-Time Server-Sent Events (SSE):** `POST /api/v1/execute/stream` and `POST|GET /api/v1/execute/stream/{type}/{id}` stream live `node_event` updates as each AST node starts and completes, followed by a final `done` event.
* **Cryptographic REST Endpoints ([`handlers_crypto.go`](https://github.com/etl-madness/go-flowAPI/blob/main/handlers_crypto.go)):**
  * `/api/v1/crypto/keygen`: Generates AES-256 keys, RSA-2048/4096, ECDSA-P256/P384, Ed25519 keypairs (with optional self-signed X.509 certificates), and OpenPGP keypairs.
  * `/api/v1/crypto/encrypt` & `/api/v1/crypto/decrypt`: Wraps/unwraps `FLOWENC:v1:` payloads.
  * `/api/v1/crypto/sign` & `/api/v1/crypto/verify`: Supports `OPENSSL`, `PKCS7`, and `PGP` schemes with `none`, `sign-then-encrypt`, and `encrypt-then-sign` envelope modes.
* **Authentication, Role-Based Access Control & Granular Pipeline ACLs ([`auth.go`](https://github.com/etl-madness/go-flowAPI/blob/main/auth.go), [`handlers_acl.go`](https://github.com/etl-madness/go-flowAPI/blob/main/handlers_acl.go), [`win_groups_windows.go`](https://github.com/etl-madness/go-flowAPI/blob/main/win_groups_windows.go)):**
  * **Database-Backed BasicAuth & API Groups:** Validates users against `flow_api_users` and resolves group memberships from `flow_api_user_groups` (`/api/v1/groups`).
  * **Windows / Active Directory Integrated Auth:** Supports `DOMAIN\user` and `DOMAIN\group` resolution via `X-Flow-Windows-User` / `X-Flow-Windows-Groups` headers and native Windows group lookup so AD groups can be authorized in `flow_api_users` and `flow_pipeline_acl`.
  * **Global Roles:** `scoped` (zero global baseline rights — strictly governed by ACLs), `read-only`, `execution-only`, `write` / `upload`, and `all`.
  * **Default-Strict Granular Pipeline & Pipeline-Group ACLs (`-strict-acl=true` by default):** Fine-grained user/group `allow` and `deny` rules (`create`, `read`, `update`, `delete`, `execute`, `all`) across individual pipelines, logical pipeline groups (`flow_pipeline_groups` with explicit memberships + `name_pattern` globs), or `*`. By default, non-admin accounts have **zero access to pipelines** unless granted via explicit ACLs, with live evaluation exposed at `/api/v1/permissions/effective` (`/api/v1/me/permissions`).
* **Comprehensive Telemetry & OpenAPI ([`telemetry.go`](https://github.com/etl-madness/go-flowAPI/blob/main/telemetry.go), [`swagger.go`](https://github.com/etl-madness/go-flowAPI/blob/main/swagger.go)):**
  * Every API request is audited to `flow_api_events` (`/api/v1/audit`).
  * Every pipeline run logs summaries to `pipeline_runs` (`/api/v1/runs`) and step-level metrics + 64 KB UTF-8 truncated & secret-redacted `node_output` to `pipeline_events` (`/api/v1/events`).
  * Built-in interactive Swagger UI at `/swagger/` (and `/docs`) backed by an OpenAPI 3.0.3 spec (`/api/v1/openapi.json`).

---

### 2.5 `FlowUI` (`v1.5.2`) — Enterprise Blazor Visual Studio
**Location:** [`flowUI/`](https://github.com/etl-madness/flowUI) | **Solution:** [`FlowUI.sln`](https://github.com/etl-madness/flowUI/blob/main/FlowUI.sln) (.NET 10 / Blazor Interactive Server)

`flowUI` is a modern, stateless web IDE ("Flow Builder Studio") built with ASP.NET Core 10 Razor Components and Radzen Blazor.

> [!IMPORTANT]
> **Strict API-Driven Architecture:** `flowUI` has **no direct database connection** and **no internal database**. All artifact persistence, validation, execution, cryptography, authentication, ACL evaluation, and log queries flow exclusively through [`FlowApiClient`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/FlowApiClient.cs) to `go-flowAPI`.

* **Workspace Tabs ([`Components/Tabs/`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs)):**
  1. **Pipeline Designer ([`PipelineDesignerTab.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs/PipelineDesignerTab.razor)):** Visual drag-and-drop/card-based AST builder for Variables, Databases, Preflight steps, and Flow nodes (including nested `<parallel>`, `<if>`, `<foreach>`, `<while>`, `<group>`, and `<assert>` blocks), paired with pipeline group assignment on save/upload, bidirectional XML generation ([`XmlGeneratorService.cs`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/XmlGeneratorService.cs)), XML import ([`XmlImporterService.cs`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/XmlImporterService.cs)), and live Mermaid.js diagram rendering.
  2. **Config ([`ConfigTab.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs/ConfigTab.razor)):** Visual and XML editor for environment override `<Configuration>` artifacts (`flow_config_content`).
  3. **Options ([`OptionsTab.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs/OptionsTab.razor)):** Editor for reusable `<cli_options>` execution profiles (`flow_options_content`).
  4. **Runner ([`RunnerTab.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs/RunnerTab.razor)):** Interactive execution console supporting artifact selection, runtime variable overrides, validation/preflight toggles, cryptographic key/certificate inputs, and live SSE event streaming from `go-flowAPI`.
  5. **Logs ([`LogsTab.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs/LogsTab.razor)):** Unified telemetry explorer for `pipeline_runs`, step-level `pipeline_events` (with detailed `node_output` inspection via [`EventDetailModal.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Shared/EventDetailModal.razor)), and `flow_api_events` API audit trails.
  6. **Settings ([`SettingsTab.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Tabs/SettingsTab.razor)):** API connectivity diagnostics, database connection testing (`/api/v1/db/test`), and a 5-sub-tab **Access Control** workspace (**API Users**, **User Groups**, **Pipeline Groups**, **Pipeline ACL Rules**, and **Effective Permissions Inspector** with admin user/AD-group "what-if" simulation).
  7. **Handbook ([`Handbook.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Pages/Handbook.razor) & [`DocsService.cs`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/DocsService.cs)):** Embedded searchable component reference guide rendered from [`FlowUI/Docs/*.md`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Docs) via Markdig.
* **Integrated Cryptographic Studio ([`CryptoSignVerifyModal.razor`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Components/Shared/CryptoSignVerifyModal.razor) & [`FlowCryptoService.cs`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/FlowCryptoService.cs)):** Interactive UI for generating keys/certificates, encrypting/decrypting artifacts (`FLOWENC:v1:`), and signing/verifying payloads (`FLOWSIGNED:v1:`).
* **Pluggable UI Authentication ([`Services/Auth/`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/Auth)):**
  * [`FlowApiPassthroughAuthProvider`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/Auth/FlowApiPassthroughAuthProvider.cs) (`ApiBasic`): Authenticates directly against `go-flowAPI` using HTTP Basic Auth credentials entered at login and hydrates live effective pipeline permissions from `/api/v1/permissions/effective`.
  * [`WindowsIntegratedUiAuthProvider`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/Auth/WindowsIntegratedUiAuthProvider.cs) (`Windows`) & [`WindowsCredentialsUiAuthProvider`](https://github.com/etl-madness/flowUI/blob/main/FlowUI/Services/Auth/WindowsIntegratedUiAuthProvider.cs) (`WindowsCredentials`): Resolves OS/Active Directory identity (`DOMAIN\user`) and group memberships (`DOMAIN\group`) via Windows `advapi32.dll` `LogonUser` / `WindowsIdentity` and maps permissions against `flow_api_users` and `flow_pipeline_acl` in `go-flowAPI`.

---

## 3. Shared Database Schema & Storage Model

Across `flow.exe`, `go-flowAPI`, and `flowUI`, a defined **14-table schema** (defaulting to schema `dbo.` on SQL Server and PostgreSQL; full multi-dialect DDL in the [API Database Schema Reference](guides/API_DATABASE_SCHEMA.md)) powers artifact & template storage, distributed locking, granular security, and observability:

| Table Name | Used By | Purpose |
| :--- | :--- | :--- |
| `flow_pipeline_content` | `flow.exe`, `go-flowAPI`, `flowUI` | Stores named `<pipeline>` XML definitions (plaintext, `FLOWENC:v1:` encrypted, or `FLOWSIGNED:v1:` signed). |
| `flow_options_content` | `flow.exe`, `go-flowAPI`, `flowUI` | Stores reusable `<cli_options>` execution profiles. |
| `flow_config_content` | `flow.exe`, `go-flowAPI`, `flowUI` | Stores environment-specific `<Configuration>` override profiles (variables & database connections). |
| `flow_template_content` | `go-flowAPI`, `flowUI` | Stores reusable non-runnable `pipeline`, `options`, and `config` XML starter templates with authorship metadata. |
| `pipeline_runs` | `flow.exe`, `go-flow.exe`, `go-flowAPI`, `flowUI` | Run-level execution summary (`run_id`, `status`, `started_at`, `finished_at`, `duration_ms`, `task_count`, `user_name`, `hostname`, `db_server`, `spid`, `error_class`, `error_message`). |
| `pipeline_events` | `flow.exe`, `go-flow.exe`, `go-flowAPI`, `flowUI` | Granular step-level audit trail (`sequence_num`, `node_kind`, `node_id`, `status`, `rows_read`, `rows_written`, `rows_affected`, `db_server`, `spid`, `node_output`). |
| `flow_api_events` | `go-flowAPI`, `flowUI` | HTTP API audit trail recording every REST operation, authenticated user, status code, duration, and JSON details. |
| `flow_api_users` | `go-flowAPI`, `flowUI` | Users, Active Directory groups, password hashes (bcrypt/SHA-256), and global role permissions (`scoped`, `read-only`, `execution-only`, `write`, `upload`, `template-viewer`, `template-admin`, `all`). |
| `flow_api_groups` | `go-flowAPI`, `flowUI` | Named API user groups (`name`, `description`) for group-based pipeline ACL management. |
| `flow_api_user_groups` | `go-flowAPI`, `flowUI` | Many-to-many membership mapping between `flow_api_users` and `flow_api_groups`. |
| `flow_pipeline_groups` | `go-flowAPI`, `flowUI` | Logical pipeline groups supporting both explicit pipeline memberships and case-insensitive `name_pattern` globs (e.g., `fin_*`). |
| `flow_pipeline_group_members` | `go-flowAPI`, `flowUI` | Explicit many-to-many mapping of stored pipelines into `flow_pipeline_groups`. |
| `flow_pipeline_acl` | `go-flowAPI`, `flowUI` | Granular `allow` / `deny` ACL rules granting or denying `create`, `read`, `update`, `delete`, `execute`, or `all` to users/groups on pipelines, pipeline groups, or `*`. |
| `flow_locks` | `flow.exe`, `go-flowAPI`, `flowUI` | Lease-backed distributed mutual-exclusion lock table used by `<lock>` when targeting `sqlite` or `oracle` databases. |

---

## 4. End-to-End Execution & Security Lifecycle

Whether a pipeline is triggered from the **CLI** (`go-flow`), via **REST/SSE** (`go-flowAPI`), or interactively from **Flow Builder Studio** (`flowUI`), the ecosystem executes a deterministic 6-stage pipeline lifecycle:

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Scheduler
    participant UI as flowUI (Blazor Studio)
    participant API as go-flowAPI (REST / SSE)
    participant Crypto as go-flow/pkg/flowcrypto
    participant Engine as flow (Registry & Executor)
    participant DB as Metadata & Target DBs

    User->>UI: Click "Run Pipeline" (or invoke CLI / API)
    UI->>API: POST /api/v1/execute/stream (Basic / Windows Auth)
    API->>DB: Authenticate User/Groups & Authorize Pipeline ACL (flow_api_users + flow_pipeline_acl)
    API->>DB: Load Pipeline, Options & Config XML (flow_*_content)
    API->>Crypto: 1. Verify Signature (FLOWSIGNED:v1: / .sig / .p7s / .asc)
    API->>Crypto: 2. Decrypt Payload (FLOWENC:v1: AES-256-GCM)
    API->>Engine: 3. ParseXMLConfig + Apply Overrides (Options -> Config -> Vars)
    API->>Engine: 4. ValidateXSD & ValidateAST
    API->>Engine: 5. InitVariables & InitDatabases (3-level conn string expansion)
    loop For each AST Node in <preflight> and <flow>
        Engine->>DB: Execute SQL / Bulk Stream / KV / Script / HTTP
        Engine-->>API: Emit ExecutionEvent (rows read/written, node_output)
        API-->>DB: Insert into pipeline_events
        API-->>UI: Stream SSE event: node_event
    end
    Engine-->>API: Return RunResult
    API->>DB: Insert summary into pipeline_runs & flow_api_events
    API-->>UI: Stream SSE event: done (Final Run Summary)
```

---

## 5. Deployment Topologies

The ecosystem supports flexible deployment models ranging from zero-dependency single-binary CLI execution to full containerized microservices (detailed in [`go-flowAPI/DOCKER.md`](https://github.com/etl-madness/go-flowAPI/blob/main/DOCKER.md) and [`flowUI/DOCKER.md`](https://github.com/etl-madness/flowUI/blob/main/DOCKER.md)):

1. **Standalone CLI / Batch Agent (`go-flow` only):**
   * Deploy the single `flow.exe` / `go-flow` binary on any Windows, Linux, macOS, or FreeBSD host (e.g., via Cron, Autosys JIL, or Windows Task Scheduler) using local XML files or `sql://` database URIs.
2. **Local Developer Mode (`flow.exe -builder`):**
   * Run `flow.exe -builder -builder-port 8080` to use the embedded HTMX visual builder backed by a local `flow_builder.db` SQLite file.
3. **Headless API Server (`go-FlowAPI` + Database):**
   * Run `go-flowAPI` via binary or Docker Compose ([`docker-compose.sqlserver.yml`](https://github.com/etl-madness/go-flowAPI/blob/main/docker-compose.sqlserver.yml), [`docker-compose.postgres.yml`](https://github.com/etl-madness/go-flowAPI/blob/main/docker-compose.postgres.yml), [`docker-compose.sqlite.yml`](https://github.com/etl-madness/go-flowAPI/blob/main/docker-compose.sqlite.yml)) for CI/CD artifact publishing, remote job triggering, and centralized auditing.
4. **Full Enterprise Studio Stack (`FlowUI` + `go-flowAPI` + Database):**
   * Orchestrated via [`flowUI/docker-compose.full.yml`](https://github.com/etl-madness/flowUI/blob/main/docker-compose.full.yml) (self-contained with SQL Server 2022 and automatic schema initialization), [`flowUI/docker-compose.api.yml`](https://github.com/etl-madness/flowUI/blob/main/docker-compose.api.yml) (UI + API containers against an external DB), or Windows Containers (`Dockerfile.windows`) for native Active Directory / Windows Integrated Authentication.
