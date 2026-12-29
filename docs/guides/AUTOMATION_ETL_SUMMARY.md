# Flow Automation and ETL Summary

**`flow.exe`** and **`flow-cli.exe`** are cross-platform Go ETL runtimes that execute the same declarative XML pipeline format. Both provide the same core parser, execution engine, configuration hierarchy, database access, scripting, security, and observability capabilities. `flow.exe` additionally provides an embedded HTMX visual builder and SQLite builder database management; `flow-cli.exe` is terminal-only.

Use Flow for interactive local pipeline authoring and scheduled standalone execution. Use Flow-CLI for headless automation, containers, CI/CD, AutoSys, cron, and Windows Task Scheduler.

## `flow.exe` vs `flow-cli.exe` ETL Support

| ETL and automation capability | `flow.exe` | `flow-cli.exe` |
| --- | --- | --- |
| Execute XML pipelines | Yes | Yes |
| Load pipelines from local XML | Yes | Yes |
| Load pipelines from database/file resources | Yes | Yes |
| Environment overrides through `-config` | Yes | Yes |
| CLI option profiles through `-options` | Yes | Yes |
| Runtime variable overrides through `-vars` | Yes | Yes |
| XSD and AST validation through `-validate` | Yes | Yes |
| Preflight-only execution through `-preflight` | Yes | Yes |
| Structured output and live streams through `-format` | Yes | Yes |
| XSLT 3.0 transformation through `-xslt` / `-out` | Yes | Yes |
| Database audit and `-node-output` logging | Yes | Yes |
| Relational, key-value, Kafka, HDFS/Hadoop, scripting, and retry nodes | Yes | Yes |
| Encryption and digital-signature verification | Yes | Yes |
| Custom table/schema configuration through `-tables-config` | Yes | Yes |
| Embedded HTMX visual builder through `-builder` | Yes | **No** |
| SQLite builder database through `-builder-db` | Yes | **No** |
| Purge builder data through `-purge-db` | Yes | **No** |
| Builder/import/export operations through `-import-*`, `-export-*`, and `-dsn` | Yes | **No** |
| Terminal/CI/CD/cron/Task Scheduler execution | Yes | Yes |

In short:

- **Use `flow.exe`** when pipeline execution, scheduled automation, and the optional local visual builder are all required.
- **Use `flow-cli.exe`** for headless, terminal-only automation. It has the complete ETL engine but intentionally excludes the visual builder and SQLite builder database.

## Pipeline Model

Every pipeline is an XML document containing optional `<variables>`, `<databases>`, `<preflight>`, and `<flow>` sections.

- `<variables>` defines typed pipeline variables.
- `<databases>` defines named relational, key-value, and Hadoop-backed connection handles.
- `<preflight>` defines readiness and validation tasks that run before the main flow.
- `<flow>` defines sequential or nested pipeline execution.

The runtime parses XML, validates the XSD and abstract syntax tree, initializes variables and database pools, executes the preflight section, and then executes the main flow.

## Shared ETL Automation Interfaces

The following options are supported by both `flow.exe` and `flow-cli.exe`:

| Option | Default | Purpose |
| --- | --- | --- |
| `-file` | `scripts.xml` | Base pipeline XML or supported database/file resource. |
| `-config` | `""` | Environment override XML or database resource. |
| `-options` | `""` | XML CLI option profile; explicit command-line values take precedence. |
| `-vars` | `""` | Comma-separated runtime `key=value` overrides. |
| `-validate` | `false` | Validate XML structure and AST semantics without executing the pipeline. |
| `-preflight` | `false` | Execute only the `<preflight>` section. |
| `-format` | `csv` | Render results as `csv`, `json`, `jsonpretty`, `text`, `markdown`, or `stream`. |
| `-debug` | `false` | Enable verbose console logging. |
| `-xsd` | `""` | Optional alternate XSD file. |
| `-xslt` | `""` | XSLT 3.0 stylesheet for output transformation. |
| `-out` | `""` | Destination file for transformed output. |
| `-node-output` | `false` | Persist redacted node output to `pipeline_events.node_output`. |
| `-gopath` | `$GOPATH` | Go package search path for dynamic Go scripts. |
| `-tables-config` | `""` | JSON/YAML table-name and schema mapping file, or `FLOW_TABLES_CONFIG`. |
| `-print-ddl` | `""` | Print dialect DDL and exit. |

The following options are supported only by `flow.exe`:

| Option | Default | Purpose |
| --- | --- | --- |
| `-builder` | `false` | Start the embedded HTMX visual builder. |
| `-builder-port` | `0` | Builder listening port; `0` selects an ephemeral port. |
| `-builder-db` | `flow_builder.db` | SQLite file used by the visual builder. |
| `-purge-db` | `false` | Purge the builder database and exit. |
| `-import-file` | `""` | Import pipeline, options, or config XML. |
| `-export-file` | `""` | Export pipeline, options, or config XML. |
| `-dsn` | `""` | External database DSN for builder import/export operations. |

The following security options are also supported by both executables:

| Option | Purpose |
| --- | --- |
| `-encrypted` | Treat pipeline/config/options resources as encrypted, or encrypt supported export operations. |
| `-key-file` | Read the AES-256-GCM key or passphrase from a file. |
| `-secure-key` | Supply the key directly; prefer `-key-file` or `FLOW_SECURE_KEY` for automation. |
| `-verify-signature` | Verify a signature before decrypting or executing a resource. |
| `-public-key` | Supply a PEM or OpenPGP public key for signature verification. |
| `-cert` | Supply an X.509 certificate for signature verification. |
| `-ca-cert` | Supply a root CA certificate for certificate-chain validation. |
| `-keyring` | Supply an OpenPGP armored public keyring. |
| `-signature` | Supply a detached signature file or companion `.sig`, `.asc`, or `.p7s` file. |

## Configuration and Resource Precedence

Configuration is merged in this order:

1. Base pipeline XML.
2. XML `-options` profile.
3. XML `-config` overrides.
4. CLI `-vars` runtime overrides.

File paths and database URIs can supply pipeline and override resources. Nested `{{VariableName}}` references in connection strings and configuration values are resolved without exposing secrets in logs.

## Orchestration Nodes

| XML Node | Automation Capability |
| --- | --- |
| `<preflight>` | Run readiness checks before the main flow. |
| `<group>` | Group steps, apply timeouts, pin a database session, and optionally wrap database transactions. |
| `<if>` / `<then>` / `<else>` | Evaluate variables or expressions and route execution. |
| `<foreach>` | Iterate over SQL rows, files, or in-memory values with bounded streaming or buffering. |
| `<while>` | Repeat child nodes until a bounded condition is satisfied. |
| `<parallel>` | Run child branches concurrently with worker limits and isolated variable registries. |
| `<lock>` | Coordinate distributed mutual exclusion with Redis, etcd, SQL, or other supported lock backends. |
| `<assert>` | Enforce data-quality or pipeline conditions and optionally invoke failure fallback nodes. |
| `<sql>` | Execute parameterized SQL statements or queries. |
| `<sql_bulk>` | Stream rows into another database or stage bulk loads to Hadoop/Hive targets. |
| `<kv>` / `<kv_bulk>` | Perform key-value lookup, set, delete, or bulk operations. |
| `<script>` | Execute embedded Go, Lua, C#, PowerShell, Bash, or other supported shell runtimes. |
| `<http_client>` | Perform authenticated HTTP requests with headers, payloads, redirects, and TLS controls. |
| `<file_read>` / `<file_save>` | Read and write local or remote file content. |
| `<excel_read>` / `<excel_write>` | Import worksheets or export styled Excel workbooks. |
| `<template>` / `<template_html>` | Render text or safely escaped HTML from pipeline variables and SQL results. |
| `<json_path>` / `<yaml_path>` / `<xml_xpath>` | Extract values from JSON, YAML, and XML documents. |
| `<kafka>` | Read bounded Kafka records or publish JSON, variable, or SQL-backed messages. |
| `<hdfs>` / `<hadoop_job>` / `<livy>` / `<yarn_job>` | Move files and submit, monitor, or cancel Hadoop cluster workloads. |

SQL, key-value, HTTP, script, HDFS, and Hadoop operations support node-level retry settings such as `retries`, `retry_delay`, `retry_backoff`, `retry_max_delay`, and `retry_on`.

## Data and Integration Support

### Relational databases

Flow supports SQL Server and Azure SQL, PostgreSQL, MySQL/MariaDB, Oracle, SQLite, Hive, Impala, Spark SQL, and Trino. Placeholder syntax is normalized across dialects:

| Dialect | Placeholder Style |
| --- | --- |
| SQL Server / Azure SQL | `@p1`, `@p2`, ... |
| PostgreSQL | `$1`, `$2`, ... |
| Oracle | `:1`, `:2`, ... |
| MySQL / SQLite | `?`, `?`, ... |

`<sql_bulk>` uses dialect-aware bulk copy and batching. SQL Server native copy, HDFS-staged Hive/Impala loads, and parameterized prepared-statement inserts are used where supported.

### Key-value and distributed stores

The engine supports Redis/Valkey, etcd, `bbolt`, and `badger` for state, caching, distributed locks, and key-value streaming.

### Messaging and cluster computing

Kafka nodes support TLS/SASL, consumer offsets, JSON variables, and SQL-backed writes. Hadoop nodes support HDFS RPC, WebHDFS, Apache Knox, Livy Spark jobs, Hive/Impala/Spark SQL, Trino, and YARN applications.

## Scripts

`<script>` supports embedded and process-based runtimes:

- Embedded Go through Yaegi.
- Embedded Lua through Gopher-Lua.
- C# through `dotnet-script`.
- PowerShell and Windows PowerShell.
- Bash and other POSIX shells.
- `cmd`, Git Bash, Zsh, Ksh, Csh, Tcsh, Dash, Fish, and supported shell variants.

Script registries expose pipeline variables and named database handles to supported runtimes.

## Security

Both binaries support:

- AES-256-GCM encryption with PBKDF2 key derivation using `FLOWENC:v1:` envelopes.
- Key resolution through `-key-file`, `-secure-key`, or `FLOW_SECURE_KEY`.
- RSA, ECDSA, Ed25519, PKCS#7/CMS, and OpenPGP verification.
- Self-contained `FLOWSIGNED:v1:` packages and `FLOWSIG:v1:` envelopes.
- Companion signature files with `.sig`, `.asc`, or `.p7s` extensions.
- Secret redaction in database node output.

Encrypted and signed resources follow a verification-before-execution lifecycle. Automation should prefer `-key-file` or environment variables over process-visible `-secure-key` values.

## Observability and Audit

When a `log_db` database connection is configured, execution events are sent to `DatabaseSink` and standard output. The primary tables are:

| Table | Purpose |
| --- | --- |
| `pipeline_runs` | Run-level status, timing, task count, identity, database session, and error summary. |
| `pipeline_events` | Step-level state, node kind and ID, row counts, database identity, error details, and optional node output. |

Optional `node_output` logging is enabled by `-node-output` and is limited to `node.finished` events with secret redaction and a 64 KB safety cap. Table names and schemas can be customized through `-tables-config` or `FLOW_TABLES_CONFIG`.

Supported output sinks include database telemetry, JSON lines, console text, Prometheus/OpenTelemetry integration where configured, and live execution streams.

## Flow-API Automation Examples

`Flow-API` can expose centralized pipeline management and remote execution to CI/CD systems and applications. API examples use `https://api1.example.com:8444`; replace it with your deployed API URL and trust/mTLS settings.

### curl

Login and obtain a short-lived Bearer token:

```sh
API_URL="https://api1.example.com:8444"
TLS_OPTS="--cacert /path/to/example-ca.crt"
# Add --cert and --key when mTLS is required.

TOKEN=$(curl -sS $TLS_OPTS -X POST "$API_URL/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"etl_bot","password":"StrongLocalPassword!","provider":"local"}' \
  | jq -r '.token')
```

List pipelines, validate and run one, follow live execution events, then inspect and revoke:

```sh
curl -sS $TLS_OPTS -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v1/artifacts/pipeline"

curl -sS $TLS_OPTS -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"file":"daily_etl","validate":true}' \
  "$API_URL/api/v1/validate"

curl -sS $TLS_OPTS -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"file":"daily_etl","format":"json","vars":{"RUN_DATE":"2026-12-18"},"node_output":true}' \
  "$API_URL/api/v1/execute"

curl -N -sS $TLS_OPTS -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"file":"daily_etl","format":"json","node_output":true}' \
  "$API_URL/api/v1/execute/stream"

curl -sS $TLS_OPTS -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v1/runs?status=failed&limit=20"

curl -sS $TLS_OPTS -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v1/events?run_id=<run-id>&limit=500"

curl -sS $TLS_OPTS -X POST \
  -H "Authorization: Bearer $TOKEN" \
  "$API_URL/api/v1/auth/logout"
```

Upload pipeline XML directly:

```sh
curl -sS $TLS_OPTS -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/xml" \
  --data-binary @daily_etl.xml \
  "$API_URL/api/v1/upload/pipeline?name=daily_etl&description=Daily%20ETL&group=operations"
```

Windows AD credentials can use `provider:"ad"` and the same Bearer workflow. Passwordless Kerberos uses `curl --negotiate -u :`.

### C# (.NET 10)

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;

using var http = new HttpClient
{
    BaseAddress = new Uri("https://api1.example.com:8444")
};

using var login = await http.PostAsJsonAsync("/api/v1/auth/login", new
{
    username = "etl_bot",
    password = "StrongLocalPassword!",
    provider = "local"
});
login.EnsureSuccessStatusCode();

var loginJson = await login.Content.ReadFromJsonAsync<LoginResult>();
http.DefaultRequestHeaders.Authorization =
    new AuthenticationHeaderValue("Bearer", loginJson!.token);

using var execution = await http.PostAsJsonAsync("/api/v1/execute", new
{
    file = "daily_etl",
    format = "json",
    vars = new Dictionary<string, string>
    {
        ["RUN_DATE"] = "2026-12-18"
    },
    node_output = true
});
execution.EnsureSuccessStatusCode();
Console.WriteLine(await execution.Content.ReadAsStringAsync());

await http.PostAsync("/api/v1/auth/logout", null);

record LoginResult(string token);
```

For Enterprise CA trust and optional mTLS, configure `SocketsHttpHandler.SslOptions`. For Windows Integrated SSO, set `UseDefaultCredentials = true` and `Credentials = CredentialCache.DefaultNetworkCredentials`.

### Go

```go
loginBody := bytes.NewBufferString(`{
  "username":"etl_bot",
  "password":"StrongLocalPassword!",
  "provider":"local"
}`)

login, err := http.Post(
    "https://api1.example.com:8444/api/v1/auth/login",
    "application/json",
    loginBody,
)
if err != nil {
    panic(err)
}
defer login.Body.Close()

var auth struct {
    Token string `json:"token"`
}
if err := json.NewDecoder(login.Body).Decode(&auth); err != nil {
    panic(err)
}

executeBody := bytes.NewBufferString(`{
  "file":"daily_etl",
  "format":"json",
  "vars":{"RUN_DATE":"2026-12-18"},
  "node_output":true
}`)

request, err := http.NewRequest(
    http.MethodPost,
    "https://api1.example.com:8444/api/v1/execute",
    executeBody,
)
if err != nil {
    panic(err)
}
request.Header.Set("Authorization", "Bearer "+auth.Token)
request.Header.Set("Content-Type", "application/json")

response, err := http.DefaultClient.Do(request)
if err != nil {
    panic(err)
}
defer response.Body.Close()
io.Copy(os.Stdout, response.Body)
```

The complete Go example should use a TLS client that trusts the Enterprise CA and optionally presents an mTLS client certificate.

### Python

```python
import requests

api_url = "https://api1.example.com:8444"
session = requests.Session()
session.verify = "/path/to/example-ca.crt"

login = session.post(
    f"{api_url}/api/v1/auth/login",
    json={
        "username": "etl_bot",
        "password": "StrongLocalPassword!",
        "provider": "local",
    },
    timeout=30,
)
login.raise_for_status()
session.headers["Authorization"] = f"Bearer {login.json()['token']}"

execution = session.post(
    f"{api_url}/api/v1/execute",
    json={
        "file": "daily_etl",
        "format": "json",
        "vars": {"RUN_DATE": "2026-12-18"},
        "node_output": True,
    },
    timeout=300,
)
execution.raise_for_status()
print(execution.json())

stream = session.post(
    f"{api_url}/api/v1/execute/stream",
    json={"file": "daily_etl", "format": "json", "node_output": True},
    stream=True,
    timeout=300,
)
stream.raise_for_status()
for line in stream.iter_lines(decode_unicode=True):
    if line:
        print(line)

session.post(f"{api_url}/api/v1/auth/logout", timeout=15).raise_for_status()
```

Set `session.cert = ("client.crt", "client.key")` when `Flow-API` requires mTLS. The complete authentication, Kerberos, certificate, and troubleshooting examples are documented in [API Client Examples](API_CLIENT_EXAMPLES.md).

## Scheduled Execution Examples

Use `flow-cli.exe` for most unattended scheduling. `flow.exe` can also run unattended; it additionally supports `-builder`, while `flow-cli.exe` remains the smaller terminal-only choice.

Scheduled jobs should normally use absolute paths, a dedicated service account, environment variables or `-key-file` for secrets, and log redirection. The examples use `-format json` or `-format csv` and return the executable's process exit status to the scheduler.

### Cron

Run a pipeline every day at 1:30 AM on Linux, macOS, FreeBSD, or OpenBSD:

```sh
# /etc/cron.d/daily-etl
SHELL=/bin/sh
PATH=/usr/local/bin:/usr/bin:/bin

30 1 * * * flow-etl /opt/flow/bin/flow-cli -file /opt/flow/pipelines/daily_etl.xml -config /opt/flow/config/production.xml -vars "RUN_DATE=$(date +\%Y-\%m-\%d),TARGET_SCHEMA=dw" -format json >> /var/log/flow/daily_etl.log 2>&1
```

For a pipeline that has to run under a specific working directory, use a wrapper script:

```sh
#!/bin/sh
set -eu

cd /opt/flow
RUN_DATE=$(date -u +%Y-%m-%d)

/opt/flow/bin/flow-cli \
  -file /opt/flow/pipelines/daily_etl.xml \
  -config /opt/flow/config/production.xml \
  -vars "RUN_DATE=$RUN_DATE,TARGET_SCHEMA=dw" \
  -format json \
  -node-output \
  >> /var/log/flow/daily_etl.log 2>&1
```

Install the wrapper as a cron entry:

```sh
crontab -e
```

```cron
30 1 * * * /opt/flow/run-daily-etl.sh
```

The wrapper can pass a secret through `FLOW_SECURE_KEY` or `-key-file`:

```sh
FLOW_SECURE_KEY="$(cat /opt/flow/secrets/flow.key)" \
  /opt/flow/bin/flow-cli -encrypted -file /opt/flow/pipelines/daily_etl.xml.enc -format json
```

Use `-key-file` instead whenever the secret should not be placed in an environment for child jobs:

```sh
/opt/flow/bin/flow-cli -encrypted -key-file /opt/flow/secrets/flow.key -file /opt/flow/pipelines/daily_etl.xml.enc
```

### Windows Task Scheduler

Create a wrapper batch file so Task Scheduler starts `flow-cli.exe` with a stable working directory and command-line quoting:

```bat
@echo off
setlocal

set "FLOW_HOME=C:\Tools\Flow"
set "FLOW_PIPELINE=C:\Flow\pipelines\daily_etl.xml"
set "FLOW_CONFIG=C:\Flow\config\production.xml"
set "FLOW_LOG=C:\Flow\logs\daily_etl.log"

for /f "tokens=* delims=" %%D in ('powershell -NoProfile -Command "(Get-Date).ToString('yyyy-MM-dd')"') do set "RUN_DATE=%%D"

cd /d "%FLOW_HOME%"
flow-cli.exe ^
  -file "%FLOW_PIPELINE%" ^
  -config "%FLOW_CONFIG%" ^
  -vars "RUN_DATE=%RUN_DATE%,TARGET_SCHEMA=dw" ^
  -format json ^
  -node-output ^
  >> "%FLOW_LOG%" 2>&1

exit /b %ERRORLEVEL%
```

Create a daily task for the wrapper with `schtasks.exe`:

```bat
schtasks.exe /Create ^
  /TN "Flow Daily ETL" ^
  /TR "\"C:\Tools\Flow\run-daily-etl.cmd\"" ^
  /SC DAILY ^
  /ST 01:30 ^
  /RL LIMITED ^
  /RU "DOMAIN\FlowService"
```

The service account needs read access to the pipeline/config/secret files and write access to the log and any pipeline output directories. If `-secure-key` is required, prefer `FLOW_SECURE_KEY` or `-key-file`:

```bat
flow-cli.exe -encrypted -key-file "C:\Flow\secrets\flow.key" -file "C:\Flow\pipelines\daily_etl.xml.enc"
```

For `flow.exe`, replace `flow-cli.exe` in the wrapper when the visual builder runtime or its companion utilities are required:

```bat
flow.exe -file "C:\Flow\pipelines\daily_etl.xml" -config "C:\Flow\config\production.xml"
```

Task Scheduler can also run `flow.exe -validate` or `flow-cli.exe -validate` as a separate validation task before deployment.

### AutoSys

Create a command job that calls `flow-cli.exe` through a wrapper script. Keep the JIL job independent of host-specific shell variables so the wrapper owns environment setup and logging.

JIL example for Linux/Unix:

```jil
/* Daily Flow ETL */
insert_job: daily_flow_etl
job_type: c
box_name: flow_nightly_etl
command: /opt/flow/run-daily-etl.sh
machine: flowbatch01
owner: flow-etl
std_out_file: /var/log/flow/daily_etl.out
std_err_file: /var/log/flow/daily_etl.err
start_times: "01:30"
days_of_week: all
date_conditions: 1
alarm_if_fail: 1
```

The corresponding wrapper uses the pipeline and config paths, computes `RUN_DATE`, and verifies the executable's exit code:

```sh
#!/bin/sh
set -eu

RUN_DATE=$(date -u +%Y-%m-%d)

/opt/flow/bin/flow-cli \
  -file /opt/flow/pipelines/daily_etl.xml \
  -config /opt/flow/config/production.xml \
  -vars "RUN_DATE=$RUN_DATE,TARGET_SCHEMA=dw" \
  -format json \
  2>> /var/log/flow/daily_etl.err
```

Create or update the job through `autorep`/`sendevent` according to your AutoSys environment:

```sh
jil < daily_flow_etl.jil
sendevent -E FORCE_STARTJOB -J daily_flow_etl
autorep -J daily_flow_etl -q
```

For Windows AutoSys agents, use a `.cmd` wrapper and set `command` to its absolute path:

```jil
insert_job: daily_flow_etl_windows
job_type: c
box_name: flow_nightly_etl_windows
command: C:\Tools\Flow\run-daily-etl.cmd
machine: winflow01
owner: DOMAIN\FlowService
std_out_file: C:\Flow\logs\daily_etl.out
std_err_file: C:\Flow\logs\daily_etl.err
start_times: "01:30"
days_of_week: all
date_conditions: 1
alarm_if_fail: 1
```

## Validation and Self-Documentation

- `-validate` runs structural XSD and semantic AST validation without touching target data.
- `-preflight` executes only readiness checks and prerequisite tasks.
- `-format stream` emits live execution events during a run.
- Mermaid.js flowcharts describe pipeline structure, variables, databases, branches, loops, and parallel nodes.
- XSLT 3.0 transforms pipeline XML and generated diagrams into HTML, Markdown, CSV, or custom reports.

The same pipeline XML and runtime behavior can therefore support local visual authoring in Flow, headless execution in Flow-CLI, CI/CD automation, scheduled batch jobs, and API-driven execution through the Flow platform.
