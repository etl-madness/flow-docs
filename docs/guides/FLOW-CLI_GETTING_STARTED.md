# `flow-cli` Getting Started
`ASD-STE100`
This guide gives the prerequisites, dependencies, build, and runtime decisions for the Flow CLI project.

## Ecosystem Products

| Product | Description | Dependency | Intended audience |
| --- | --- | --- | --- |
| **flow** | Shared Go package used by all Go-based Flow ecosystem products. It provides common data structures and shared Flow functionality. | Go 1.27 | Developers who build Go-based Flow products or extend the Flow ecosystem. |
| **flow-cli** | This product gives a command-line interface for the Flow ecosystem. It does not include a graphical interface. It is for terminal use and script-based workflow automation. | Go 1.27 | Use this product if you prefer terminal operations. Use this product if you want to automate tasks and workflows with scripts. |
| **go-flow** | This product gives a command-line interface for the Flow ecosystem. It includes a graphical interface and internal SQLite database storage. It develops pipelines, options, and configuration files for a Flow package. It can operate alone for local development and testing. It can also operate with the Flow API and Flow UI. | Go 1.27 | Use this product if you do not plan to implement the Flow API and Flow UI. Use this product if you need local graphical development and testing. |
| **flowAPI** | This product gives programmatic access to the Flow resources. | Go 1.27 | Use this product if an application must access Flow resources through an API. |
| **FlowUI** | This product gives a graphical interface to manage Flow resources. It shows pipelines, configurations, and related resources. | .NET 10 | Use this product if you prefer a graphical interface. Use this product if you do not use a command line. |

FlowUI depends on go-flowAPI. You can implement all other components separately.

You can deploy only go-flowAPI when you want to develop a different user interface. You can install flow-cli or go-flow. Each command-line product can use go-flowAPI or operate independently.

Windows, Linux, macOS, FreeBSD, OpenBSD, and other BSD variations support all Flow ecosystem products.

## Getting the Flow CLI (`flow-cli`) Source Code

```bash
# Get the `flow-cli` source code
git clone https://github.com/etl-madness/flow-cli.git
cd flow-cli
```

## Major decision points

Flow ecosystem products can operate together or separately. Use the same database schema rules for all components. Use the same logging format for all components. Use the same installation rules for all components.

### Customizable database schema objects

- **Target database schema:** Use a consistent schema for logging and pipeline storage across all Flow components. The default schema for a source build is `dbo`. You can change the schema at build time with linker parameters. You can also change the schema at runtime with a table configuration file. Use the same configured schema and table names in all components. This prevents naming conflicts and data errors.
You can change database schema names and table names in one of these ways:

- Use `-ldflags "-X ..."` when you build the application.
- Use `-tables-config` or `FLOW_TABLES_CONFIG` when you start the application.
- Use `-print-ddl <dialect>` to generate SQL.

The `schema` value is the default prefix. A value that contains a dot, such as `audit_schema.flow_api_events`, overrides the prefix for that table only. SQLite, MySQL, SQL Server, PostgreSQL, and Oracle use different rules for qualified names.

You can generate the SQL statements for creating the necessary tables and schema using the `-print-ddl` option with the appropriate SQL dialect. This helps ensure that the database schema matches the expected structure for the Flow components.

See [Database Schema and Table Name Overrides](https://etl-madness.github.io/flow-docs/guides/DATABASE_SCHEMA_AND_TABLE_OVERRIDES/).

| Object | JSON/YAML key | Build-time `-ldflags` symbol | Default | Impacted products | How it is customized |
| --- | --- | --- | --- | --- | --- |
| Default schema | `schema` | `github.com/etl-madness/flow.DefaultSchema` | `dbo` | flow-cli, go-flow, db_importer, go-flowAPI, FlowUI | Set the default prefix for all unqualified tables. Use `""` to remove the prefix. |
| Pipeline artifacts | `pipeline_content` | `github.com/etl-madness/flow.DefaultTablePipelineContent` | `flow_pipeline_content` | flow-cli, go-flow, db_importer, go-flowAPI, FlowUI | Change the table that stores pipeline XML definitions. |
| Options artifacts | `options_content` | `github.com/etl-madness/flow.DefaultTableOptionsContent` | `flow_options_content` | flow-cli, go-flow, db_importer, go-flowAPI, FlowUI | Change the table that stores execution-options XML. |
| Configuration artifacts | `config_content` | `github.com/etl-madness/flow.DefaultTableConfigContent` | `flow_config_content` | flow-cli, go-flow, db_importer, go-flowAPI, FlowUI | Change the table that stores configuration XML profiles. |
| Pipeline run summaries | `pipeline_runs` | `github.com/etl-madness/flow.DefaultTablePipelineRuns` | `pipeline_runs` | go-flow, go-flowAPI, FlowUI | Change the table that stores high-level pipeline run data. |
| Pipeline events | `pipeline_events` | `github.com/etl-madness/flow.DefaultTablePipelineEvents` | `pipeline_events` | go-flow, go-flowAPI, FlowUI | Change the table that stores node events and node output. |
| API audit events | `api_events` | `github.com/etl-madness/flow.DefaultTableAPIAuditEvents` | `flow_api_events` | go-flowAPI, FlowUI | Change the table that stores API HTTP audit records. |
| API users | `api_users` | `github.com/etl-madness/flow.DefaultTableAPIUsers` | `flow_api_users` | go-flowAPI, FlowUI | Change the table that stores API and Basic Authentication users. |
| API groups | `api_groups` | `github.com/etl-madness/flow.DefaultTableAPIGroups` | `flow_api_groups` | go-flowAPI, FlowUI | Change the table that stores API groups. |
| API user memberships | `api_user_groups` | `github.com/etl-madness/flow.DefaultTableAPIUserGroups` | `flow_api_user_groups` | go-flowAPI, FlowUI | Change the table that associates API users with groups. |
| Pipeline groups | `pipeline_groups` | `github.com/etl-madness/flow.DefaultTablePipelineGroups` | `flow_pipeline_groups` | go-flowAPI, FlowUI | Change the table that stores pipeline groups and glob patterns. |
| Pipeline group memberships | `pipeline_group_members` | `github.com/etl-madness/flow.DefaultTablePipelineGroupMembers` | `flow_pipeline_group_members` | go-flowAPI, FlowUI | Change the table that associates pipelines with pipeline groups. |
| Pipeline ACL rules | `pipeline_acl` | `github.com/etl-madness/flow.DefaultTablePipelineACL` | `flow_pipeline_acl` | go-flowAPI, FlowUI | Change the table that stores user and group allow rules and deny rules. |
| API templates | _API only_ | `main.DefaultTableTemplateContent` | `flow_template_content` | go-flowAPI, FlowUI | Change the `go-flowAPI` table that stores reusable pipeline, options, and configuration templates. |

#### Compile with Custom Schema

Compile flow-cli with `etl` as the default schema:

```sh
CGO_ENABLED=0 go build -trimpath \
  -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" \
  -o flow-cli .
```

#### Generate SQL Server Creation Commands

Generate SQL Server creation commands:

```sh
./flow-cli -print-ddl sqlserver
```

The command generates DDL statements for the default `etl` schema and the configured Flow database objects.

<!-- Comment: The DDL output from any Flow ecosystem component includes all related schema objects, not only the objects used by that component. For example, flow-cli -print-ddl sqlserver includes the objects used by flow-cli, go-flowAPI, and FlowUI. Use the same build-time or runtime table configuration in every component. -->

Save the SQL Server creation commands to a file:

```sh
./flow-cli -print-ddl sqlserver > create-flow-objects.sql
```

### Compile and Install with a Custom Default Schema

The default database schema is `dbo`. Use the `github.com/etl-madness/flow.DefaultSchema` linker symbol to change the default database schema to `etl`. This example does not change the table names.

#### Compile flow-cli suite

Compile the flow-cli suite, including `crypto_tool` and `db_importer`, with the custom default schema.
Run this command on Linux, macOS, FreeBSD, OpenBSD, or another supported BSD variation:

To compile all three flow-cli executables, run:

Using Bash on Unix variants:

```sh
CGO_ENABLED=0 go build -trimpath \
  -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" \
  -o flow-cli .

CGO_ENABLED=0 go build -trimpath \
  -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" \
  -o crypto_tool ./crypto_tool

CGO_ENABLED=0 go build -trimpath \
  -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" \
  -o db_importer ./db_importer
```

Run this command in Windows PowerShell:

```powershell
$env:CGO_ENABLED = "0"
go build -trimpath -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" -o flow-cli.exe .
go build -trimpath -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" -o crypto_tool.exe ./crypto_tool
go build -trimpath -ldflags="-s -w -X github.com/etl-madness/flow.DefaultSchema=etl" -o db_importer.exe ./db_importer
```

#### Optional: Build an OS Package for Installation and Distribution

Set `FLOW_EXTRA_LDFLAGS` before you build an OS package. The package build scripts pass this value to the Go linker.

```sh
export FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl"

sh ./packaging/scripts/build-all.sh host
```

To build one Linux package type, use:

```sh
export FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl"

sh ./packaging/scripts/build-deb.sh amd64
sh ./packaging/scripts/build-rpm.sh amd64
sh ./packaging/scripts/build-arch.sh amd64
```

Use the applicable build script for macOS, FreeBSD, or OpenBSD:

```sh
export FLOW_EXTRA_LDFLAGS="-X github.com/etl-madness/flow.DefaultSchema=etl"

sh ./packaging/scripts/build-macos-pkg.sh universal
sh ./packaging/scripts/build-freebsd-pkg.sh amd64
sh ./packaging/scripts/build-openbsd-pkg.sh amd64
```

On Windows, set the environment variable before you build the packages:

```powershell
$env:FLOW_EXTRA_LDFLAGS = "-X github.com/etl-madness/flow.DefaultSchema=etl"
.\packaging\scripts\Build-Packages.ps1 -Target windows -Arch amd64
```

#### Install the Package

The package installs the executables in `/opt/flow-cli/bin`.

Use this command on Debian or Ubuntu:

```sh
sudo apt install ./packaging/dist/flow-cli_*_amd64.deb
```

Use this command on RHEL, Fedora, or Rocky Linux:

```sh
sudo dnf install ./packaging/dist/flow-cli-*.x86_64.rpm
```

Use this command on Arch Linux:

```sh
sudo pacman -U ./packaging/dist/flow-cli-*.pkg.tar.zst
```

Use the applicable package command for macOS, FreeBSD, or OpenBSD:

```sh
# macOS
sudo installer -pkg ./packaging/dist/flow-cli-*-darwin-universal.pkg -target /

# FreeBSD
sudo pkg add ./packaging/dist/flow-cli-*-freebsd-amd64.pkg

# OpenBSD
doas pkg_add -D unsigned ./packaging/dist/openbsd-amd64/flow-cli-*.tgz
```

On Windows, install the MSI file with Administrator permissions:

```powershell
msiexec /i .\packaging\dist\flow-cli-*-windows-amd64.msi /qn /norestart
```

Open a new terminal. Run:

```sh
/opt/flow-cli/bin/flow-cli -help
```

To generate SQL that uses the active schema and table names, run:

```sh
/opt/flow-cli/bin/flow-cli -tables-config /path/to/tables.json -print-ddl sqlserver
```

Replace `/path/to/tables.json` with the path to the table configuration file.
