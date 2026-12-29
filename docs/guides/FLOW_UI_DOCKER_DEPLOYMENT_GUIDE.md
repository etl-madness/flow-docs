# Flow-UI Docker & Docker Compose Guide (`v1.3.1`)

> **Version:** `1.3.1` | **Target Runtime:** `.NET 10.0` (`net10.0`) | **Companion Backend:** `Flow-API v1.3.2`

This guide explains how to build, configure, and run **Flow-UI** in Docker using either **Linux containers** (default) or **Windows containers**, across all supported deployment topologies.

> **Architecture Note:** `Flow-UI` communicates **strictly via `Flow-API`** (`FlowApiClient`) to load, save, upload, delete, and execute pipelines, configs, and options. `Flow-UI` has **no direct database connection** and **no internal database**.

---

## 1. Overview of Docker Files

All Flow-UI Docker, Docker Compose, environment, and SQL initialization files are stored with a unique `flowui.*` prefix under `docs/guides/docker/flowui/` so they remain completely distinct from the `Flow-API` container files (`docs/guides/docker/api/api.*` in the [API Docker Deployment Guide](API_DOCKER_DEPLOYMENT_GUIDE.md)).

| Repository File (`Flow-UI/`) | Unique Reference File in `flow-docs` | Target OS | Services Included | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Dockerfile` | [`flowui.Dockerfile`](docker/flowui/flowui.Dockerfile) | **Linux** (Default) | `Flow-UI` | Multi-stage build using `mcr.microsoft.com/dotnet/sdk:10.0` and `mcr.microsoft.com/dotnet/aspnet:10.0` (runs as non-root `$APP_UID`). |
| `Dockerfile.windows` | [`flowui.Dockerfile.windows`](docker/flowui/flowui.Dockerfile.windows) | **Windows** (`ltsc2022`) | `Flow-UI` | Multi-stage build using `windowsservercore-ltsc2022` for Windows Integrated Authentication (`FLOW_UI_AUTH_MODE=Windows`). |
| `docker-compose.yml` | [`flowui.docker-compose.yml`](docker/flowui/flowui.docker-compose.yml) | Linux (or Windows via env) | `Flow-UI` | **Combination 1 (Default)**: Runs `Flow-UI` only; connects to an existing external `Flow-API`. |
| `docker-compose.api.yml` | [`flowui.docker-compose.api.yml`](docker/flowui/flowui.docker-compose.api.yml) | Linux | `Flow-UI` + `Flow-API` | **Combination 2**: Builds and runs both `Flow-UI` and `../Flow-API` (with `../Flow` build context); `Flow-API` connects to an external SQL Server. |
| `docker-compose.full.yml` | [`flowui.docker-compose.full.yml`](docker/flowui/flowui.docker-compose.full.yml) | Linux | `Flow-UI` + `Flow-API` + `sqlserver` + `sqlserver-init` | **Combination 3 (Full Stack)**: Self-contained stack with SQL Server 2022, automatic `EXAMPLE_DB` database & table initialization for `Flow-API`, `Flow-API`, and `Flow-UI`. |
| `docker-compose.windows.yml` | [`flowui.docker-compose.windows.yml`](docker/flowui/flowui.docker-compose.windows.yml) | Windows | `Flow-UI` | **Windows Container Mode**: Builds `Dockerfile.windows` with `FLOW_UI_AUTH_MODE=Windows`. |
| `docker/init/sqlserver-init.sql` | [`flowui.sqlserver-init.sql`](docker/flowui/flowui.sqlserver-init.sql) | SQL Server | `sqlserver-init` | Idempotent SQL script that creates the `EXAMPLE_DB` database and all 12 `dbo.*` (`flow_*` / `pipeline_*` / ACL) tables for `Flow-API v1.3.1` on startup. |
| `.env.example` | [`flowui.env.example`](docker/flowui/flowui.env.example) | Both | All | Template environment variables file for Docker Compose. |

---

## 2. Environment Variables Reference

Copy `.env.example` ([`flowui.env.example`](docker/flowui/flowui.env.example)) to `.env` in the `Flow-UI` repository root before running `docker compose` to customize ports and API settings:

```powershell
Copy-Item .env.example .env
```

### Example `.env.example` ([`flowui.env.example`](docker/flowui/flowui.env.example))

```ini
# =============================================================================
# Flow-UI Docker Compose Environment Configuration (.env)
# Copy this file to .env and adjust values for your environment:
#   cp .env.example .env
# =============================================================================

# --- Container OS Override (Dockerfile or Dockerfile.windows) ---
FLOW_UI_DOCKERFILE=Dockerfile
ASPNETCORE_ENVIRONMENT=Production

# --- Ports ---
FLOW_UI_PORT=5185
FLOW_API_PORT=8080
MSSQL_HOST_PORT=1433

# --- Flow-UI Authentication ---
# Options: ApiBasic, Windows
FLOW_UI_AUTH_MODE=ApiBasic

# --- Flow-API Connection ---
FLOW_API_HOST=http://host.docker.internal
FLOW_API_PORT=8080

# --- Flow-API Bootstrap User & SQL Server Settings (used only in api/full compose files) ---
FLOW_UI_ADMIN_USER=admin
FLOW_UI_ADMIN_PASSWORD=Admin123!
FLOW_DB_SERVER=dbserver.example.com
FLOW_DB_NAME=EXAMPLE_DB
FLOW_DB_USER=sa
FLOW_DB_PASSWORD=YourStrong!Passw0rd
```

### `Flow-UI` Environment Variables

| Variable | Default in Compose | Description |
| :--- | :--- | :--- |
| `FLOW_UI_PORT` | `5185` | Host and container port for `Flow-UI`. |
| `FLOW_UI_SCHEME` | `https` (`http` when `ASPNETCORE_URLS=http://+:5185`) | URL scheme used when binding via `FLOW_UI_PORT` if `ASPNETCORE_URLS` is not explicitly set. |
| `FLOW_API_HOST` | `http://host.docker.internal` | Base scheme + hostname for `Flow-API` (`http://Flow-API` in `api`/`full` compose files). |
| `FLOW_API_PORT` | `8080` (`5180` in default compose) | Port for `Flow-API`. |
| `FLOW_API_URL` | *(optional)* | Full URL override for `Flow-API` (overrides `FLOW_API_HOST` + `FLOW_API_PORT` if set). |
| `FLOW_UI_AUTH_MODE` | `ApiBasic` | Default authentication provider (`ApiBasic` or `Windows`). In `ApiBasic` mode, API requests use the credentials entered by the user at login. |

### `Flow-API` & `sqlserver` Variables (Used in `docker-compose.api.yml` & `docker-compose.full.yml`)

| Variable           | Default in Compose     | Description                                                                |
| :----------------- | :--------------------- | :------------------------------------------------------------------------- |
| `FLOW_DB_SERVER`   | `host.docker.internal` | SQL Server hostname for `Flow-API` DSN in `docker-compose.api.yml`.      |
| `FLOW_DB_NAME`     | `EXAMPLE_DB`           | Target SQL Server database name for `Flow-API`.                          |
| `FLOW_DB_PASSWORD` | `YourStrong!Passw0rd`  | SQL Server password used by `Flow-API` and `sqlserver` container.        |
| `MSSQL_HOST_PORT`  | `1433`                 | Host port mapped to the SQL Server container in `docker-compose.full.yml`. |

---

## 3. Usage & Examples by Deployment Scenario

### Scenario 1: `Flow-UI` Only (Default — External `Flow-API`)

Use `docker-compose.yml` ([`flowui.docker-compose.yml`](docker/flowui/flowui.docker-compose.yml)) when `Flow-API` is already running on your host machine or another server on your network.

#### `docker-compose.yml` ([`flowui.docker-compose.yml`](docker/flowui/flowui.docker-compose.yml))

```yaml
# =============================================================================
# Combination 1 (Default): Flow-UI Only (Linux Container)
# Connects strictly to an existing external Flow-API (no direct DB connection).
#
# Usage:
#   docker compose up -d --build
# =============================================================================

services:
  Flow-UI:
    build:
      context: .
      dockerfile: ${FLOW_UI_DOCKERFILE:-Dockerfile}
    image: Flow-UI:latest
    container_name: Flow-UI
    restart: unless-stopped
    ports:
      - "${FLOW_UI_PORT:-5185}:5185"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      ASPNETCORE_ENVIRONMENT: "${ASPNETCORE_ENVIRONMENT:-Production}"
      ASPNETCORE_URLS: "http://+:5185"
      FLOW_UI_PORT: "5185"
      FLOW_API_HOST: "${FLOW_API_HOST:-http://host.docker.internal}"
      FLOW_API_PORT: "${FLOW_API_PORT:-5180}"
      FLOW_UI_AUTH_MODE: "${FLOW_UI_AUTH_MODE:-ApiBasic}"
      FLOW_WINDOWS_USER: "${FLOW_WINDOWS_USER:-}"
      FLOW_WINDOWS_GROUPS: "${FLOW_WINDOWS_GROUPS:-}"
      HOST_USERDOMAIN: "${USERDOMAIN:-DOMAINNAME}"
      HOST_USERNAME: "${USERNAME:-USERNAME}"
```

#### Example: Connect to `Flow-API` on port `8085` on the host machine

```powershell
# PowerShell
$env:FLOW_API_HOST = "http://host.docker.internal"
$env:FLOW_API_PORT = "8085"
$env:FLOW_UI_AUTH_MODE = "ApiBasic"

docker compose up -d --build
```

Open **`http://localhost:5185`** in your browser.

---

### Scenario 2: `Flow-UI` + `Flow-API` (External SQL Server)

Use `docker-compose.api.yml` ([`flowui.docker-compose.api.yml`](docker/flowui/flowui.docker-compose.api.yml)) to containerize both the Blazor UI (`Flow-UI`) and the Go backend (`Flow-API`) while `Flow-API` connects to an existing SQL Server instance.

> **Note:** Expects the sibling repositories `../Flow-API` and `../Flow` to exist alongside `Flow-UI` (`etl-madness/Flow-API` and `etl-madness/Flow`).

#### `docker-compose.api.yml` ([`flowui.docker-compose.api.yml`](docker/flowui/flowui.docker-compose.api.yml))

```yaml
# =============================================================================
# Combination 2: Flow-UI + Flow-API (Linux Containers)
# Flow-UI connects only to Flow-API; Flow-API connects to an external DB.
#
# Usage:
#   docker compose -f docker-compose.api.yml up -d --build
# =============================================================================

services:
  Flow-API:
    build:
      context: ../Flow-API
      dockerfile: Dockerfile
      additional_contexts:
        Flow: ../Flow
    image: Flow-API:latest
    container_name: flow-api
    restart: unless-stopped
    ports:
      - "${FLOW_API_PORT:-8080}:8080"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      FLOW_API_ADDR: ":8080"
      FLOW_API_DSN: "${FLOW_API_DSN:-sqlserver://sa:${FLOW_DB_PASSWORD:-YourStrong!Passw0rd}@${FLOW_DB_SERVER:-host.docker.internal}:1433?database=${FLOW_DB_NAME:-EXAMPLE_DB}&trustServerCertificate=true}"
      FLOW_API_BOOTSTRAP_USER: "${FLOW_UI_ADMIN_USER:-admin}"
      FLOW_API_BOOTSTRAP_PASS: "${FLOW_UI_ADMIN_PASSWORD:-Admin123!}"
      FLOW_API_BOOTSTRAP_PERM: "all"
      FLOW_SECURE_KEY: "${FLOW_SECURE_KEY:-}"
      FLOW_API_DEBUG: "${FLOW_API_DEBUG:-false}"

  Flow-UI:
    build:
      context: .
      dockerfile: ${FLOW_UI_DOCKERFILE:-Dockerfile}
    image: Flow-UI:latest
    container_name: Flow-UI
    restart: unless-stopped
    depends_on:
      - Flow-API
    ports:
      - "${FLOW_UI_PORT:-5185}:5185"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      ASPNETCORE_ENVIRONMENT: "${ASPNETCORE_ENVIRONMENT:-Production}"
      ASPNETCORE_URLS: "http://+:5185"
      FLOW_UI_PORT: "5185"
      FLOW_API_HOST: "http://Flow-API"
      FLOW_API_PORT: "8080"
      FLOW_UI_AUTH_MODE: "${FLOW_UI_AUTH_MODE:-ApiBasic}"
```

#### Example: Run UI + API against external SQL Server

```powershell
# PowerShell
$env:FLOW_DB_SERVER = "dbserver.example.com"
$env:FLOW_DB_NAME = "EXAMPLE_DB"
$env:FLOW_DB_PASSWORD = "YourStrong!Passw0rd"
$env:FLOW_UI_ADMIN_USER = "admin"
$env:FLOW_UI_ADMIN_PASSWORD = "Admin123!"

docker compose -f docker-compose.api.yml up -d --build
```

- **Flow-UI Studio:** `http://localhost:5185`
- **Flow-API Endpoint:** `http://localhost:8080/api/v1/health`

---

### Scenario 3: Full Stack (`Flow-UI` + `Flow-API` + SQL Server 2022)

Use `docker-compose.full.yml` ([`flowui.docker-compose.full.yml`](docker/flowui/flowui.docker-compose.full.yml)) to spin up a complete, self-contained environment from scratch:

1. **`sqlserver`** starts Microsoft SQL Server 2022 Developer Edition and waits until healthy.
2. **`sqlserver-init`** executes `docker/init/sqlserver-init.sql` ([`flowui.sqlserver-init.sql`](docker/flowui/flowui.sqlserver-init.sql)) to create the `EXAMPLE_DB` database and all `flow_*` / `pipeline_*` tables for `Flow-API`.
3. **`Flow-API`** starts on port `8080` connected to `sqlserver` and bootstraps the admin API user.
4. **`Flow-UI`** starts on port `5185` and connects exclusively to `Flow-API`.

#### `docker-compose.full.yml` ([`flowui.docker-compose.full.yml`](docker/flowui/flowui.docker-compose.full.yml))

```yaml
# =============================================================================
# Combination 3: Full Stack (Flow-UI + Flow-API + SQL Server 2022)
# Automatically provisions SQL Server 2022, initializes the EXAMPLE_DB database
# schema for Flow-API, starts Flow-API, and launches Flow-UI connected
# exclusively to Flow-API.
#
# Usage:
#   docker compose -f docker-compose.full.yml up -d --build
# =============================================================================

services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: flow-sqlserver
    restart: unless-stopped
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "${FLOW_DB_PASSWORD:-YourStrong!Passw0rd}"
      MSSQL_PID: "Developer"
    ports:
      - "${MSSQL_HOST_PORT:-1433}:1433"
    volumes:
      - flow_sqlserver_data:/var/opt/mssql
    healthcheck:
      test:
        [
          "CMD-SHELL",
          '/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$$MSSQL_SA_PASSWORD" -C -Q "SELECT 1" || /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P "$$MSSQL_SA_PASSWORD" -Q "SELECT 1"',
        ]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 15s

  sqlserver-init:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: flow-sqlserver-init
    depends_on:
      sqlserver:
        condition: service_healthy
    environment:
      MSSQL_SA_PASSWORD: "${FLOW_DB_PASSWORD:-YourStrong!Passw0rd}"
    volumes:
      - ./docker/init/sqlserver-init.sql:/init/sqlserver-init.sql:ro
    entrypoint:
      - /bin/bash
      - -c
      - |
        echo "[sqlserver-init] Provisioning EXAMPLE_DB database and Flow tables..."
        if [ -x /opt/mssql-tools18/bin/sqlcmd ]; then
          /opt/mssql-tools18/bin/sqlcmd -S sqlserver -U sa -P "$$MSSQL_SA_PASSWORD" -C -i /init/sqlserver-init.sql
        else
          /opt/mssql-tools/bin/sqlcmd -S sqlserver -U sa -P "$$MSSQL_SA_PASSWORD" -i /init/sqlserver-init.sql
        fi
        echo "[sqlserver-init] Schema initialization complete."
    restart: "no"

  Flow-API:
    build:
      context: ../Flow-API
      dockerfile: Dockerfile
      additional_contexts:
        Flow: ../Flow
    image: Flow-API:latest
    container_name: flow-api
    restart: unless-stopped
    depends_on:
      sqlserver-init:
        condition: service_completed_successfully
    ports:
      - "${FLOW_API_PORT:-8080}:8080"
    environment:
      FLOW_API_ADDR: ":8080"
      FLOW_API_DSN: "sqlserver://sa:${FLOW_DB_PASSWORD:-YourStrong!Passw0rd}@sqlserver:1433?database=${FLOW_DB_NAME:-EXAMPLE_DB}&trustServerCertificate=true"
      FLOW_API_BOOTSTRAP_USER: "${FLOW_UI_ADMIN_USER:-admin}"
      FLOW_API_BOOTSTRAP_PASS: "${FLOW_UI_ADMIN_PASSWORD:-Admin123!}"
      FLOW_API_BOOTSTRAP_PERM: "all"
      FLOW_SECURE_KEY: "${FLOW_SECURE_KEY:-}"
      FLOW_API_DEBUG: "${FLOW_API_DEBUG:-false}"

  Flow-UI:
    build:
      context: .
      dockerfile: ${FLOW_UI_DOCKERFILE:-Dockerfile}
    image: Flow-UI:latest
    container_name: Flow-UI
    restart: unless-stopped
    depends_on:
      Flow-API:
        condition: service_started
    ports:
      - "${FLOW_UI_PORT:-5185}:5185"
    environment:
      ASPNETCORE_ENVIRONMENT: "${ASPNETCORE_ENVIRONMENT:-Production}"
      ASPNETCORE_URLS: "http://+:5185"
      FLOW_UI_PORT: "5185"
      FLOW_API_HOST: "http://Flow-API"
      FLOW_API_PORT: "8080"
      FLOW_UI_AUTH_MODE: "${FLOW_UI_AUTH_MODE:-ApiBasic}"

volumes:
  flow_sqlserver_data:
```

#### Example: Launch the full stack

```powershell
# PowerShell
docker compose -f docker-compose.full.yml up -d --build
```

Check container status and initialization logs:

```powershell
docker compose -f docker-compose.full.yml ps
docker compose -f docker-compose.full.yml logs -f Flow-UI Flow-API
```

Access the stack:
- **Flow-UI Web UI:** `http://localhost:5185` (Login via `ApiBasic` with `admin` / `Admin123!`)
- **Flow-API Health:** `http://localhost:8080/api/v1/health`

---

### Scenario 4: Windows Containers (`Dockerfile.windows` & Windows Integrated Auth)

Use `Dockerfile.windows` ([`flowui.Dockerfile.windows`](docker/flowui/flowui.Dockerfile.windows)) and `docker-compose.windows.yml` ([`flowui.docker-compose.windows.yml`](docker/flowui/flowui.docker-compose.windows.yml)) when running on Windows Server or Docker Desktop in **Windows containers** mode with `FLOW_UI_AUTH_MODE=Windows`.

#### `docker-compose.windows.yml` ([`flowui.docker-compose.windows.yml`](docker/flowui/flowui.docker-compose.windows.yml))

```yaml
# =============================================================================
# Combination 4: Flow-UI Windows Container (Windows Integrated Authentication)
# Requires Docker Desktop in Windows containers mode or Windows Server host.
#
# Usage:
#   docker compose -f docker-compose.windows.yml up -d --build
# =============================================================================

services:
  Flow-UI:
    build:
      context: .
      dockerfile: Dockerfile.windows
    image: Flow-UI:windows
    container_name: Flow-UI-Windows
    restart: unless-stopped
    ports:
      - "${FLOW_UI_PORT:-5185}:5185"
    environment:
      ASPNETCORE_ENVIRONMENT: "${ASPNETCORE_ENVIRONMENT:-Production}"
      ASPNETCORE_URLS: "http://+:5185"
      FLOW_UI_PORT: "5185"
      FLOW_API_HOST: "${FLOW_API_HOST:-http://host.docker.internal}"
      FLOW_API_PORT: "${FLOW_API_PORT:-5180}"
      FLOW_UI_AUTH_MODE: "Windows"
      FLOW_API_BASIC_AUTH: "${FLOW_API_BASIC_AUTH:-}"
      HOST_USERDOMAIN: "${USERDOMAIN:-DOMAINNAME}"
      HOST_USERNAME: "${USERNAME:-USERNAME}"
```

#### Example: Build and run with Windows Compose

```powershell
# Ensure Docker Desktop is switched to Windows containers mode
docker compose -f docker-compose.windows.yml up -d --build
```

---

## 4. Dockerfiles & SQL Initialization Script Reference

### Linux `Dockerfile` ([`flowui.Dockerfile`](docker/flowui/flowui.Dockerfile))

```dockerfile
# syntax=docker/dockerfile:1
# =============================================================================
# Flow-UI - Linux Container Dockerfile (Default)
# Target Framework: .NET 10.0 (ASP.NET Core Interactive Server Blazor)
# Build from repository root:
#   docker build -t Flow-UI:latest -f Dockerfile .
# =============================================================================

ARG DOTNET_VERSION=10.0

# Stage 1: Restore & Publish
FROM mcr.microsoft.com/dotnet/sdk:${DOTNET_VERSION} AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

COPY ["Flow-UI/Flow-UI.csproj", "Flow-UI/"]
RUN dotnet restore "Flow-UI/Flow-UI.csproj"

COPY ["Flow-UI/", "Flow-UI/"]
WORKDIR "/src/Flow-UI"
RUN dotnet publish "Flow-UI.csproj" \
    -c ${BUILD_CONFIGURATION} \
    -o /app/publish \
    /p:UseAppHost=false

# Stage 2: Runtime Image
FROM mcr.microsoft.com/dotnet/aspnet:${DOTNET_VERSION} AS final
WORKDIR /app

# Default UI port and API connection settings inside container
ENV ASPNETCORE_ENVIRONMENT=Production \
    DOTNET_RUNNING_IN_CONTAINER=true \
    FLOW_UI_PORT=5185 \
    ASPNETCORE_URLS=http://+:5185 \
    FLOW_API_HOST=http://host.docker.internal \
    FLOW_API_PORT=8080 \
    FLOW_UI_AUTH_MODE=ApiBasic

EXPOSE 5185

COPY --from=build /app/publish .

USER $APP_UID
ENTRYPOINT ["dotnet", "Flow-UI.dll"]
```

### Windows `Dockerfile.windows` ([`flowui.Dockerfile.windows`](docker/flowui/flowui.Dockerfile.windows))

```dockerfile
# escape=`
# =============================================================================
# Flow-UI - Windows Container Dockerfile
# Supports Windows Integrated Authentication (SSPI / Active Directory / gMSA)
# and Trusted_Connection=True against SQL Server.
# Build from repository root (requires Docker Desktop in Windows containers mode):
#   docker build -t Flow-UI:windows -f Dockerfile.windows .
# =============================================================================

ARG SDK_IMAGE=mcr.microsoft.com/dotnet/sdk:10.0-windowsservercore-ltsc2022
ARG RUNTIME_IMAGE=mcr.microsoft.com/dotnet/aspnet:10.0-windowsservercore-ltsc2022

# Stage 1: Restore & Publish
FROM ${SDK_IMAGE} AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR C:\src

COPY ["Flow-UI/Flow-UI.csproj", "Flow-UI/"]
RUN dotnet restore "Flow-UI/Flow-UI.csproj"

COPY ["Flow-UI/", "Flow-UI/"]
WORKDIR C:\src\Flow-UI
RUN dotnet publish "Flow-UI.csproj" `
    -c %BUILD_CONFIGURATION% `
    -o C:\app\publish `
    /p:UseAppHost=false

# Stage 2: Windows Server Core Runtime (includes SSPI/Kerberos for Windows Auth)
FROM ${RUNTIME_IMAGE} AS final
WORKDIR C:\app

ENV ASPNETCORE_ENVIRONMENT=Production `
    DOTNET_RUNNING_IN_CONTAINER=true `
    FLOW_UI_PORT=5185 `
    ASPNETCORE_URLS=http://+:5185 `
    FLOW_UI_AUTH_MODE=Windows

EXPOSE 5185

COPY --from=build C:\app\publish .

ENTRYPOINT ["dotnet", "Flow-UI.dll"]
```

### SQL Server Schema Initialization ([`flowui.sqlserver-init.sql`](docker/flowui/flowui.sqlserver-init.sql))

Used by the `sqlserver-init` service in `docker-compose.full.yml` ([`flowui.docker-compose.full.yml`](docker/flowui/flowui.docker-compose.full.yml)) to create the `EXAMPLE_DB` database and all **12 `dbo.*` tables** (`dbo.flow_pipeline_content`, `dbo.flow_options_content`, `dbo.flow_config_content`, `dbo.pipeline_runs`, `dbo.pipeline_events`, `dbo.flow_api_events`, `dbo.flow_api_users`, `dbo.flow_api_groups`, `dbo.flow_api_user_groups`, `dbo.flow_pipeline_groups`, `dbo.flow_pipeline_group_members`, and `dbo.flow_pipeline_acl`).

---

## 5. Standalone `docker build` & `docker run` Examples

If you prefer running `docker` directly without Docker Compose:

### Build & Run Linux Container

```powershell
# 1. Build the image
docker build -t Flow-UI:latest -f Dockerfile .

# 2. Run the container connected to Flow-API
docker run -d --name Flow-UI `
  -p 5185:5185 `
  --add-host=host.docker.internal:host-gateway `
  -e FLOW_API_HOST="http://host.docker.internal" `
  -e FLOW_API_PORT="8080" `
  -e FLOW_UI_AUTH_MODE="ApiBasic" `
  Flow-UI:latest
```

### Build & Run Linux Container with Explicit `FLOW_API_URL`

```bash
docker run -d --name Flow-UI \
  -p 5185:5185 \
  -e FLOW_API_URL="http://10.0.0.25:8080" \
  -e FLOW_UI_AUTH_MODE="ApiBasic" \
  Flow-UI:latest
```

---

## 6. Common Operations

### View Live Logs

```powershell
# Default compose
docker compose logs -f Flow-UI

# Full stack
docker compose -f docker-compose.full.yml logs -f
```

### Stop & Clean Up Containers

```powershell
# Stop containers (preserves SQL Server data volume)
docker compose -f docker-compose.full.yml down

# Stop containers AND delete the SQL Server persistent volume (full reset)
docker compose -f docker-compose.full.yml down -v
```

---

## Related Documentation

- [**Flow-UI Compilation & Build Guide**](FLOW_UI_COMPILATION_AND_BUILD_GUIDE.md)
- [**Flow-API Docker & Container Deployment Guide**](API_DOCKER_DEPLOYMENT_GUIDE.md)
- [**Database Schema Reference (`12 Tables`)**](API_DATABASE_SCHEMA.md)
- [**Flow-API Cross-Platform Compilation & Build Guide**](API_COMPILATION_AND_BUILD_GUIDE.md)
- [**Complete API Endpoints & RBAC Reference**](API_ENDPOINTS_REFERENCE.md)
