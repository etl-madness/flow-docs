# `<kafka>` — Apache Kafka Node Reference

`<kafka>` reads a bounded batch of records from an Apache Kafka topic into a pipeline variable or a registered SQL database table, or publishes messages from a pipeline variable or database `SELECT` query to a Kafka topic.

Built in pure Go (`CGO_ENABLED=0`) on [`franz-go`](https://github.com/twmb/franz-go), the node supports consumer groups with explicit offset commits, non-committing peeks or groupless direct reads (`commit_offsets="false"`), clean empty-poll timeouts (`idle_timeout`), and an idempotent producer that waits for acknowledgments from all in-sync replicas (ISRs) for writes. Clients connect directly to Kafka bootstrap brokers—no ZooKeeper connection is required regardless of whether the cluster uses KRaft or ZooKeeper.

---

## 1. Architecture & Operating Modes

Each `<kafka>` node performs either a bounded **`read`** or **`write`** operation with exactly one data destination or source:

```mermaid
flowchart LR
    subgraph Sources["Write Sources (operation='write')"]
        IN_VAR["Pipeline Variable<br/>(input_variable — JSON Array)"]
        IN_DB[("Registered SQL DB<br/>(db + inline SELECT)")]
    end

    subgraph KafkaNode["&lt;kafka&gt; Node"]
        PROD["Idempotent Producer<br/>(All-ISR Acks, TLS/SASL)"]
        TOPIC[["Kafka Topic<br/>(brokers + topic)"]]
        CONS["Consumer Poll<br/>(group / direct, commit_offsets, idle_timeout)"]
    end

    subgraph Destinations["Read Destinations (operation='read')"]
        OUT_VAR["Pipeline Variable + LAST_OUTPUT<br/>(output_variable — JSON Array)"]
        OUT_DB[("Registered SQL Table<br/>(db + target_table + Tx Offset Commit)")]
    end

    IN_VAR --> PROD --> TOPIC
    IN_DB --> PROD
    TOPIC --> CONS --> OUT_VAR
    CONS --> OUT_DB
```

| Mode | Required Combination | Behavior | `LAST_OUTPUT` Value |
| :--- | :--- | :--- | :--- |
| **Read to Variable** | `operation="read"` + (`group` or `commit_offsets="false"`) + `output_variable` | Polls up to `max_messages` / `max_batch_bytes`, serializes envelopes as a JSON array into `output_variable` (`"[]"` on `idle_timeout`), then commits offsets when `commit_offsets="true"`. | JSON message array |
| **Read to Database** | `operation="read"` + (`group` or `commit_offsets="false"`) + `db` + `target_table` | Polls a batch, inserts rows into `target_table` using parameterized SQL, and commits offsets **after** the SQL transaction commits when `commit_offsets="true"`. | Read message count (e.g., `"42"`, or `"0"` on `idle_timeout`) |
| **Write from Variable** | `operation="write"` + `input_variable` | Decodes a JSON array of message envelopes from `input_variable` and publishes synchronously to `topic`. | Published message count |
| **Write from SQL Query** | `operation="write"` + `db` + inline `SELECT` | Executes a single `SELECT` returning `key`, `value`, `headers`, and `timestamp` columns and publishes synchronously to `topic`. | Published message count |

> [!IMPORTANT]
> Supply **exactly one** read destination (`output_variable` **or** `db` + `target_table`) when `operation="read"`, and **exactly one** write source (`input_variable` **or** `db` + an inline `SELECT` query) when `operation="write"`. Mixing read attributes (`group`, `start_offset`, `commit_offsets`, `idle_timeout`, `output_variable`, `target_table`) on a `write` node—or write inputs (`input_variable`, inline SQL) on a `read` node—fails validation.

---

## 2. Complete Attribute Specification

### 2.1 Core Operation & Routing Attributes

| Attribute | Type | Mandatory | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `xs:string` | No | Auto (`kafka_N`) | Optional unique node identifier used in execution results, AST validation, and observability events. |
| `operation` | `xs:string` | **Yes** | — | Operation direction: `read` or `write`. |
| `brokers` | `xs:string` | **Yes** | — | Comma-separated `host:port` Kafka bootstrap addresses (ports `1`–`65535`). Supports `{{VariableName}}` interpolation. |
| `topic` | `xs:string` | **Yes** | — | Target Kafka topic name to consume from or produce to. Supports `{{VariableName}}` interpolation. |
| `group` | `xs:string` | Conditional | — | *(Read only)* Consumer group ID used for partition assignment and offset tracking. **Required when `commit_offsets` is `true` (default)**; optional when `commit_offsets="false"`. Supports `{{VariableName}}` interpolation. |
| `start_offset` | `xs:string` | No | `earliest` | *(Read only)* Starting position (`earliest` or `latest`) when no committed offset exists for `group`, when the committed offset is out of range, or when `group` is omitted. |
| `commit_offsets` | `xs:boolean` | No | `true` | *(Read only)* Commits consumed offsets on success. Set to `false` to peek at a consumer group's uncommitted messages without advancing offsets, or omit `group` to read partitions directly. |

### 2.2 Source & Destination Attributes

| Attribute / Body | Type | Mandatory | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `output_variable` | `xs:string` | Conditional | — | *(Read destination)* Pipeline variable receiving the consumed batch as a JSON array of message envelopes (also written to `LAST_OUTPUT`). Mutually exclusive with `db`. |
| `input_variable` | `xs:string` | Conditional | — | *(Write source)* Pipeline variable containing a JSON array of message envelopes (`string`, `[]byte`, or `json.RawMessage`). Mutually exclusive with `db` and element body text. |
| `db` | `xs:string` | Conditional | — | Name of a registered `<database>` handle used as a read destination (with `target_table`) or write query source (with inline `SELECT`). |
| `target_table` | `xs:string` | Conditional | — | *(Read destination with `db`)* Pre-existing SQL destination table name. Supports `{{VariableName}}` interpolation and SQL identifier validation. |
| Element body (`SELECT ...`) | `xs:string` | Conditional | — | *(Write source with `db`)* Single `SELECT` statement returning `key`, `value`, `headers`, and `timestamp` columns. |

### 2.3 Timeout & Batch Sizing Limits

| Attribute | Type | Default | Maximum | Description |
| :--- | :--- | :---: | :---: | :--- |
| `timeout` | `xs:string` | `30s` | — | Overall operation timeout parsed as a positive Go duration (e.g., `10s`, `30s`, `2m`). Reaching `timeout` fails the node. |
| `idle_timeout` | `xs:string` | Optional | `<= timeout` | *(Read only)* Clean poll wait duration parsed as a positive Go duration (`<= timeout`). Starts **after** broker/topic metadata verification and any consumer-group partition assignment succeed; when no records arrive before `idle_timeout`, the node completes cleanly with `0` messages instead of failing. |
| `max_messages` | `xs:nonNegativeInteger` | `100` | `10000` | Maximum number of messages read or published in a single node execution. |
| `max_message_bytes` | `xs:nonNegativeInteger` | `1048576` (`1 MiB`) | `<= max_batch_bytes` | Maximum accounted byte size permitted for any single decoded message. |
| `max_batch_bytes` | `xs:nonNegativeInteger` | `4194304` (`4 MiB`) | `67108864` (`64 MiB`) | Maximum accounted byte size across the entire batch (`max_message_bytes` must not exceed `max_batch_bytes`). |

### 2.4 TLS & SASL Security Attributes

| Attribute | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `tls` | `xs:boolean` | `false` | Enables TLS (`MinVersion: TLS 1.2`) with server certificate verification. Required whenever any `tls_*` or `sasl_*` attribute is set. |
| `tls_ca_file` | `xs:string` | Optional | Path to a PEM CA certificate bundle appended to the OS system root pool. Supports `{{VariableName}}` interpolation and obeys Flow working-directory confinement. |
| `tls_cert_file` | `xs:string` | Optional | Path to a PEM client certificate for mutual TLS (mTLS). Must be paired with `tls_key_file`. Supports `{{VariableName}}` interpolation and working-directory confinement. |
| `tls_key_file` | `xs:string` | Optional | Path to a PEM client private key for mutual TLS (mTLS). Must be paired with `tls_cert_file`. Supports `{{VariableName}}` interpolation and working-directory confinement. |
| `tls_server_name` | `xs:string` | Optional | Optional TLS SNI and hostname verification override. Supports `{{VariableName}}` interpolation. |
| `sasl_mechanism` | `xs:string` | Optional | SASL authentication mechanism: `PLAIN`, `SCRAM-SHA-256`, or `SCRAM-SHA-512`. **SASL requires `tls="true"`**. Supports `{{VariableName}}` interpolation. |
| `sasl_username` | `xs:string` | Optional | SASL username (required when `sasl_mechanism` is set; redacted from node error messages). Supports `{{VariableName}}` interpolation. |
| `sasl_password` | `xs:string` | Optional | SASL password (required when `sasl_mechanism` is set; redacted from node error messages). Supports `{{VariableName}}` interpolation. |

> [!TIP]
> **Secret Management & Path Confinement**: Supply `sasl_username` and `sasl_password` via runtime registry variables (`-config`, encrypted configurations, or `-vars`) rather than committing credentials into pipeline XML. When `Executor.SetWorkDir(...)` is configured, `tls_ca_file`, `tls_cert_file`, and `tls_key_file` are resolved via `ResolveConfinedPath` and cannot escape the configured working directory.

### 2.5 Size Accounting & Compressed Batches

Accounted message sizes include key, value, and header bytes plus a per-record (`64` bytes) and per-header (`64` bytes) structural allowance:

$$\text{record\_bytes} = 64 + |\text{key}| + |\text{value}| + \sum_{h \in \text{headers}} \left(64 + |h.\text{key}| + |h.\text{value}|\right)$$

Kafka brokers can return compressed record batches whose uncompressed payload exceeds fetch byte hints, so the client may temporarily buffer more than `max_batch_bytes` in memory while decoding a fetch. Flow validates every decoded record against `max_message_bytes` and `max_batch_bytes` and **rejects oversized messages or batches before storing output or committing consumer offsets**.

---

## 3. JSON Envelope Format (`input_variable` & `output_variable`)

Variable reads (`output_variable`) and variable writes (`input_variable`) exchange messages as a JSON array of envelope objects:

```json
[
  {
    "topic": "events",
    "partition": 0,
    "offset": 42,
    "timestamp": "2026-12-11T12:00:00Z",
    "key": "a2V5",
    "value": "aGVsbG8=",
    "headers": [
      {
        "key": "source",
        "value": "Zmxvdw=="
      }
    ]
  }
]
```

### Envelope Field Semantics

- **Base64 Byte Encoding**: `key`, `value`, and each header's `value` are **base64-encoded byte slices** (standard Go `[]byte` JSON encoding).
- **`null` vs. Empty Bytes (`""`)**: JSON `null` (`nil` byte slice) and `""` (zero-length `[]byte{}`) are distinct and preserved round-trip.
- **Ordered Headers**: `headers` is an ordered array of `{"key": "...", "value": "..."}` objects, preserving duplicate header keys and exact header order.
- **Timestamps**: Formatted and parsed using RFC 3339 (`time.RFC3339` / `time.RFC3339Nano`).
- **Write Routing & Tombstones**:
  - On `operation="write"`, messages are always published to the node's configured `topic` attribute; envelope `topic`, `partition`, and `offset` fields in the input JSON are ignored by the producer.
  - Every input envelope object **must explicitly include the `"value"` property**. Use `"value": null` to publish a Kafka **tombstone** record.

---

## 4. Database Integration (`db`)

### 4.1 Reading from Kafka into a SQL Table (`operation="read"`)

When `db` and `target_table` are specified on a `read` node, Flow inserts one row per consumed message using dialect-aware identifier quoting and parameterized SQL placeholders (`$1`, `@p1`, `:1`, `?`).

Both the `<database>` connection and `target_table` must already exist, with the following 7 columns (`topic`, `partition`, `offset`, `timestamp`, `key`, `value`, `headers`):

```sql
-- Example schema for SQLite (use equivalent native types for PostgreSQL, SQL Server, MySQL, or Oracle)
CREATE TABLE kafka_events (
  "topic"     TEXT NOT NULL,
  "partition" INTEGER NOT NULL,
  "offset"    INTEGER NOT NULL,
  "timestamp" TEXT NOT NULL,
  "key"       BLOB,
  "value"     BLOB,
  "headers"   TEXT NOT NULL,
  UNIQUE ("topic", "partition", "offset")
);
```

- `timestamp` is written as an RFC 3339 nanosecond string (`time.RFC3339Nano`).
- `headers` contains the serialized JSON header array (e.g., `[{"key":"source","value":"Zmxvdw=="}]` or `[]`).
- Defining a `UNIQUE ("topic", "partition", "offset")` constraint detects duplicate deliveries by failing the insert; it does not automatically ignore duplicates.

### 4.2 Publishing to Kafka from a SQL `SELECT` (`operation="write"`)

When `db` is specified on a `write` node, place a **single `SELECT` statement** in the `<kafka>` element body. The query **must return exact column names `key`, `value`, `headers`, and `timestamp`** (in any column order, with no extra or duplicate columns):

| Column | Required | Accepted SQL / Go Types | Notes |
| :--- | :---: | :--- | :--- |
| `key` | **Yes** | Nullable binary (`BLOB` / `BYTEA` / `VARBINARY`) or text | `NULL` produces a keyless message. |
| `value` | **Yes** | Nullable binary (`BLOB` / `BYTEA` / `VARBINARY`) or text | `NULL` publishes a Kafka tombstone. |
| `headers` | **Yes** | Nullable JSON array text/bytes | Must be `NULL` or a JSON array of `{"key": "...", "value": "<base64>"}` objects. |
| `timestamp` | **Yes** | Nullable database `TIMESTAMP`/`DATETIME` (`time.Time`) or RFC 3339 text | `NULL` lets the client/broker assign the record timestamp. |

> [!WARNING]
> **Use Read-Only Database Credentials for Outbox / Query Sources**: Even though Flow verifies that the body is a single `SELECT` statement before running it, a `SELECT` can still invoke database functions with side effects. SQL syntax checks are not a substitute for least-privilege database permissions.

---

## 5. Delivery Guarantees & Transaction Semantics

### 5.1 Consumer Offset Commits & Idle Poll Semantics (`operation="read"`)

Consumer auto-commit is **disabled** on all `<kafka operation="read">` nodes:

1. **Variable Output (`output_variable`, `commit_offsets="true"` default)**:
   - Flow marshals the JSON array into `output_variable` (and `LAST_OUTPUT`) **before** committing offsets to the broker.
   - Because pipeline variables live in memory and are not durable, a failure in a later downstream node can lose unprocessed data after offsets have already been committed.
   - A failed multi-partition offset commit may have succeeded for a subset of partitions, so retrying a failed batch is not guaranteed to replay every partition from the start of that batch.

2. **Database Output (`db` + `target_table`, `commit_offsets="true"` default)**:
   - **Standalone `<kafka>`**: Flow opens a database transaction (using an active `<group session="true">` pinned connection if present), inserts all rows, commits the SQL transaction, and **then** commits the Kafka offsets.
   - **Inside `<group transaction="true" db="...">` on the Same Database**: Flow inserts into the active transaction and registers a **post-commit transaction callback**. Offsets are **deferred until the outermost matching SQL transaction commits**—including across nested `<group transaction="true">` savepoints. If an inner or outer transaction rolls back, the consumer is closed (`CloseAllowingRebalance`) **without** committing offsets.
   - **Post-Commit Timeout Window**: Deferred offset commits receive a fresh `timeout` window after the SQL transaction commits, bounded by the enclosing group/pipeline context.
   - **At-Least-Once Boundary (No Distributed XA)**: Kafka and SQL do not share an atomic two-phase commit. A process crash, consumer-group rebalance, or offset-commit error *after* the SQL commit succeeds will cause Kafka to redeliver those messages on the next run. Design downstream tables or consumers idempotently where duplicates matter, and keep transactions short enough not to exceed the broker's consumer-group rebalance timeout.
   - **Different Databases & Rebalance Contention**:
     - Wrapping `<kafka db="db_a">` inside `<group transaction="true" db="db_b">` does **not** coordinate Kafka offsets with `db_b`.
     - **Avoid multiple `<kafka operation="read">` steps sharing the same `group` (with `commit_offsets="true"`) inside a single `<group transaction="true">`**: the first read keeps its consumer group assignment open until the transaction finishes, which can block the second read's group join until timeout.
     - Like `<sql>`, a `<kafka>` node inside `<parallel>` cannot share an active transaction or pinned session on the same `db` (`ValidateAST` rejects this).

3. **Read Without Commit (`commit_offsets="false"`)**:
   - **Group Peek (`group` specified)**: Joins `group` to start from its committed offsets (or `start_offset` if none exist), delivers the batch to `output_variable` or `db`/`target_table`, and closes cleanly without calling `CommitRecords`—leaving the group's committed position unchanged.
   - **Direct / Groupless Read (`group` omitted)**: Consumes all partitions of `topic` directly from `start_offset` (`earliest` default, or `latest`) without consumer-group coordination, rebalance heartbeats, or `__consumer_offsets` writes.
   - **Inside `<group transaction="true">`**: Rows are inserted into the active SQL transaction and the Kafka consumer closes immediately rather than holding partition state open until SQL commit.

4. **Clean Empty-Topic Timeout (`idle_timeout`)**:
   - Without `idle_timeout`, `PollRecords` blocks until at least one record arrives or `timeout` expires (which fails the node).
   - When `idle_timeout` is configured (`0 < idle_timeout <= timeout`), Flow first verifies broker reachability, topic metadata (`AllowAutoTopicCreation = false`), and—when `group` is set—consumer-group partition assignment under the outer `timeout`.
   - Only after readiness succeeds does the `idle_timeout` poll timer start. Unreachable brokers, TLS/SASL errors, missing or unauthorized topics, fatal group errors, or outer `timeout` expirations still **fail** the node, whereas an empty/caught-up topic cleanly succeeds with `0` messages (`[]` in `output_variable` or `"0"` in `LAST_OUTPUT`).

### 5.2 Producer Acknowledgments (`operation="write"`)

- **Idempotence & All-ISR Durability**: The producer enables Kafka idempotence for client-level network retries and waits for acknowledgments from **all in-sync replicas**. Failed or ambiguous broker acknowledgments fail the node.
- **Cancellation & Application-Level Retries**: Context cancellation is permitted for in-flight records (`AllowIdempotentProduceCancellation`), so re-running a canceled or failed `<kafka operation="write">` step at the application/pipeline level may duplicate records already accepted by the broker, and partial messages in a failed batch may already have been acknowledged.
- **No SQL Rollback for Published Messages**: Publishing to Kafka inside a `<group transaction="true">` **cannot** be rolled back if a later step rolls back the database transaction. Use a transactional outbox table pattern when database state and published events must stay consistent.
- **Ordering**: Message ordering is guaranteed only within a single Kafka partition.

---

## 6. Pipeline Examples

### 6.1 Variable Read & Write

Read a bounded batch into `EVENTS` and republish that batch to `events-copy`:

```xml
<pipeline xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/etl-madness/flow/main/xsd/pipeline.xsd">
    <flow>
        <kafka id="read_events"
               operation="read"
               brokers="{{KAFKA_BROKERS}}"
               topic="events"
               group="flow-consumer"
               start_offset="earliest"
               output_variable="EVENTS"
               timeout="30s" />

        <kafka id="write_events"
               operation="write"
               brokers="{{KAFKA_BROKERS}}"
               topic="events-copy"
               input_variable="EVENTS" />
    </flow>
</pipeline>
```

### 6.2 Authenticated TLS + SCRAM-SHA-512 Connection

```xml
<kafka id="secure_read"
       operation="read"
       brokers="{{KAFKA_BROKERS}}"
       topic="payments.v1"
       group="flow-payments-loader"
       tls="true"
       tls_ca_file="certs/ca.pem"
       tls_cert_file="certs/client.pem"
       tls_key_file="certs/client.key"
       sasl_mechanism="SCRAM-SHA-512"
       sasl_username="{{KAFKA_USER}}"
       sasl_password="{{KAFKA_PASSWORD}}"
       max_messages="500"
       max_batch_bytes="8388608"
       timeout="45s"
       output_variable="PAYMENT_BATCH" />
```

### 6.3 Consuming Directly into a SQL Table

```xml
<kafka id="load_events"
       operation="read"
       brokers="{{KAFKA_BROKERS}}"
       topic="events"
       group="flow-loader"
       db="app_db"
       target_table="kafka_events" />
```

### 6.4 Publishing Rows from a SQL Outbox Query

```xml
<kafka id="publish_events"
       operation="write"
       brokers="{{KAFKA_BROKERS}}"
       topic="events-copy"
       db="app_db">
    SELECT "key", "value", "headers", "timestamp" FROM kafka_events
</kafka>
```

### 6.5 Non-Committing Peek & Clean Empty Poll (`commit_offsets` & `idle_timeout`)

Drain available messages from a consumer group without failing when caught up (`idle_timeout="2s"`), or inspect a topic from the beginning without joining a consumer group or committing offsets (`commit_offsets="false"`):

```xml
<flow>
    <!-- Returns [] cleanly if no unread records arrive within 2s after group assignment -->
    <kafka id="drain_available"
           operation="read"
           brokers="{{KAFKA_BROKERS}}"
           topic="events"
           group="flow-consumer"
           idle_timeout="2s"
           timeout="30s"
           output_variable="AVAILABLE_EVENTS" />

    <!-- Direct groupless inspection from earliest offset without committing -->
    <kafka id="peek_earliest"
           operation="read"
           brokers="{{KAFKA_BROKERS}}"
           topic="events"
           start_offset="earliest"
           commit_offsets="false"
           idle_timeout="1s"
           max_messages="25"
           output_variable="SAMPLE_EVENTS" />
</flow>
```

---

## 7. Runnable Local Examples

Three self-contained example pipelines targeting a local plaintext Kafka broker on `localhost:9092` are included under [`examples/kafka/`](examples/kafka/variable-roundtrip.xml):

- **[Variable Round Trip](examples/kafka/variable-roundtrip.xml)**: Publishes a JSON message variable and reads it back into `RECEIVED_MESSAGES`, then prints it from an embedded Go `<script>`.
- **[Kafka to SQLite](examples/kafka/kafka-to-sqlite.xml)**: Publishes a message and loads it into an in-memory SQLite table inside `<group transaction="true" db="local">`, deferring the offset commit until the SQLite transaction commits.
- **[SQLite to Kafka](examples/kafka/sqlite-to-kafka.xml)**: Seeds an in-memory `kafka_outbox` table, publishes rows via an inline `SELECT`, and reads the resulting Kafka message into a variable.

### Running Locally from the `flow` Repository

From a checkout of [`github.com/etl-madness/flow`](https://github.com/etl-madness/flow) with Go, Docker, and a local Kafka broker on `localhost:9092`:

1. *(Optional)* Start a local Kafka container if you do not already have a broker running:
   ```powershell
   docker compose -p flow -f .\private\docker-compose-kafka.yml up -d
   ```

2. Create the three example topics if they do not already exist:
   ```powershell
   $topics = @('flow-example-variable', 'flow-example-to-sqlite', 'flow-example-from-sqlite')
   foreach ($topic in $topics) {
       docker exec kafka bash -lc "cd opt; cd kafka; cd bin; bash kafka-topics.sh --bootstrap-server localhost:9092 --create --if-not-exists --topic $topic --partitions 1 --replication-factor 1"
   }
   ```

3. Execute each pipeline with the example runner (or via `flow -file ...`):
   ```powershell
   go run .\docs\examples\kafka .\docs\examples\kafka\variable-roundtrip.xml
   go run .\docs\examples\kafka .\docs\examples\kafka\kafka-to-sqlite.xml
   go run .\docs\examples\kafka .\docs\examples\kafka\sqlite-to-kafka.xml
   ```

> [!NOTE]
> The broker address (`KAFKA_BROKERS`), topic (`KAFKA_TOPIC`), and consumer group (`KAFKA_GROUP`) are declared in `<variables>` at the top of each XML file so you can override them via `-vars` or `-config`. These local examples use plaintext without authentication strictly for local testing. Topics, messages, and committed consumer-group offsets persist on the broker across runs, whereas each pipeline's `:memory:` SQLite database exists only for the duration of that run.

---

## 8. Unit & Broker Integration Tests (`flow` Library)

Unit tests in `github.com/etl-madness/flow` run offline without a Kafka broker (`go test ./...`).

- **Broker & Database Integration Tests**: Set `FLOW_KAFKA_TEST_BROKERS` and `FLOW_KAFKA_TEST_TOPIC` to a plaintext broker and a dedicated pre-existing topic (with fewer than `1,000` existing messages), then run:
  ```powershell
  go test -run '^TestKafkaBroker(Integration|DatabaseIntegration|ReadWithoutCommitAndIdleTimeoutIntegration)$' .
  ```
- **Live Example Pipeline Test**: Set `FLOW_KAFKA_TEST_BROKERS` and `FLOW_KAFKA_EXAMPLE_TEST_TOPIC_PREFIX`, pre-create the three `<prefix>-variable`, `<prefix>-to-sqlite`, and `<prefix>-from-sqlite` topics, and run:
  ```powershell
  go test -run '^TestKafkaExamplePipelinesLive$' .
  ```

---

## 9. Related Documentation

- **[Sequential & Transactional Grouping (`<group>`)](group.md)**: Wrapping `<kafka operation="read" db="...">` inside `<group transaction="true">` for deferred offset commits.
- **[Database Transactions](guides/DATABASE_TRANSACTIONS.md)**: Savepoint semantics, single-connection cursor rules, and transaction callbacks.
- **[Timeout & Duration Reference](guides/TIMEOUTS.md)**: How `timeout` and `idle_timeout` govern Kafka polls, readiness checks, synchronous writes, and post-commit offset commits.
- **[JSONPath Extraction (`<json_path>`)](json_path.md)**: Extracting fields or base64 payloads from `output_variable` message arrays.
