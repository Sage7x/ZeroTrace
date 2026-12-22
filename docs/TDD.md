# ZeroTrace Technical Design Document (TDD)

- **Document Status:** Master Architecture Specification (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22
- **Related ADRs:** [0001](adr/0001-multi-platform-fleet-architecture.md) · [0002](adr/0002-content-aware-dlp-with-privacy-controls.md) · [0003](adr/0003-kafka-flink-clickhouse-iceberg-pipeline.md) · [0004](adr/0004-ocsf-event-model-and-cel-sigma-rules.md) · [0005](adr/0005-zero-trust-mtls-and-evidence-vault.md) · [0006](adr/0006-os-native-telemetry-and-enforcement.md)

> **Status Note:** No production source code exists yet in this repository. Interfaces, package layouts, schemas, ports, topic names, and capacity figures below represent the authoritative target design.

---

## 1. System Architecture Overview

ZeroTrace is organized into four strictly decoupled planes:

1. **Endpoint Plane (`zerotrace-agent`)** — Multi-platform Go `1.23+` runtime with thin OS-native adapters for Linux, macOS, and Windows, executing streaming content-aware DLP inspection, local behavioral correlation, inline enforcement, and encrypted WAL buffering.
2. **Ingestion & Streaming Plane** — Zero-trust mTLS gRPC edge gateway (`zerotrace-ingest`), Apache Kafka / Redpanda event backbone, and Apache Flink stateful cross-host correlation & enrichment.
3. **Data & Evidence Plane** — ClickHouse hot OLAP cluster, Apache Iceberg warm/cold lakehouse, PostgreSQL 16+ HA control store, Valkey cache, and a network-isolated, KMS-envelope-encrypted **Evidence Vault**.
4. **Control & Presentation Plane** — API server (`zerotrace-api`), Fleet & Policy Orchestrator (`zerotrace-fleet`), Export Workers (`zerotrace-export`), React/TypeScript Web Console (`zerotrace-ui`), and `ztctl` CLI.

```mermaid
flowchart TB
    subgraph Endpoints["Endpoint Plane (Linux / macOS / Windows)"]
        L["Linux Agent<br/>eBPF CO-RE + fanotify + uprobes"]
        M["macOS Agent<br/>ESF SysExt + Network Extension"]
        W["Windows Agent<br/>Minifilter + ETW + WFP"]
    end

    subgraph Edge["Ingestion Edge"]
        LB["L7 LB / Envoy<br/>TLS 1.3 + mTLS"]
        ING["zerotrace-ingest<br/>gRPC/HTTP2 + Quota + Schema Val"]
    end

    subgraph Streaming["Streaming & Correlation Plane"]
        KF["Kafka / Redpanda<br/>RF=3, Zstd, Schema Registry"]
        FL["Apache Flink<br/>Enrichment + Cross-Host CEP + Risk"]
        EXP["zerotrace-export<br/>SIEM / SOAR / Webhooks"]
    end

    subgraph Storage["Data & Evidence Plane"]
        CH["ClickHouse Cluster<br/>Hot OLAP (30-90d)"]
        ICE["Apache Iceberg<br/>S3/GCS/Azure/MinIO (1-7y WORM)"]
        PG["PostgreSQL 16 HA<br/>Control, RBAC, RLS, Audit"]
        VK["Valkey Cluster<br/>Revocation, Rate Limits, ETags"]
        EV["Evidence Vault<br/>Isolated Bucket + Per-Tenant KMS CMK"]
    end

    subgraph Control["Control & Presentation Plane"]
        API["zerotrace-api<br/>OpenAPI 3.1 / gRPC"]
        FLT["zerotrace-fleet<br/>Ring Rollouts + Signed Bundles"]
        UI["zerotrace-ui<br/>Web Console"]
        CLI["ztctl CLI"]
    end

    L & M & W -- "gRPC mTLS (443/8443)<br/>SPIFFE SAN" --> LB
    L & M & W -. "Pre-signed PUT (opt-in<br/>envelope-encrypted blobs)" .-> EV
    LB --> ING --> KF
    KF --> FL
    FL --> CH & ICE & EXP
    FL --> PG
    API <--> PG & CH & VK
    API -- "Break-Glass (Dual Control)" --> EV
    FLT <--> PG & VK
    FLT -- "Signed Bundles / Actions" --> ING
    UI & CLI <--> API
```

---

## 2. Repository & Monorepo Layout

Planned canonical Go/multi-language monorepo structure:

```text
ZeroTrace/
├── api/
│   ├── proto/zerotrace/v1/        # gRPC & Protobuf contracts (buf managed)
│   └── openapi/                   # Source specs matching docs/openapi.yaml
├── cmd/
│   ├── zerotrace-agent/           # Cross-platform agent daemon entrypoint
│   ├── zerotrace-ingest/          # mTLS gRPC ingestion gateway
│   ├── zerotrace-api/             # REST + gRPC control-plane API server
│   ├── zerotrace-fleet/           # Policy compiler, signer & ring orchestrator
│   ├── zerotrace-export/          # SIEM / SOAR / webhook delivery workers
│   └── ztctl/                     # Operator & CI/CD CLI
├── internal/
│   ├── agent/
│   │   ├── core/                  # Runtime lifecycle, watchdog, health, config
│   │   ├── collector/             # Collector interfaces + platform adapters
│   │   │   ├── linux/             # eBPF CO-RE (bpf/ C sources), fanotify, uprobe TLS
│   │   │   ├── darwin/            # XPC bridge to macOS ESF/NE Swift extension
│   │   │   └── windows/           # Named-pipe/ALPC bridge to Minifilter/WFP/ETW
│   │   ├── dlp/                   # Streaming MIME, unpackers, Vectorscan/RE2, EDM/IDM
│   │   ├── taint/                 # Inode/process data-taint propagation tracker
│   │   ├── correlate/             # Local bounded lineage graph + CEP window store
│   │   ├── policy/                # CEL evaluator, compiled Sigma engine, enforcer
│   │   ├── wal/                   # Encrypted disk-backed WAL + priority shedder
│   │   ├── vaultclient/           # Client-side DEK envelope encryption uploader
│   │   └── transport/             # gRPC mTLS client, CSR rotation, retry/jitter
│   ├── schema/                    # OCSF v1.3+ mappers & Protobuf validators
│   ├── control/                   # Tenants, RBAC/ABAC, SSO/SCIM, cases, break-glass
│   ├── audit/                     # Hash-chained signed audit logger
│   └── crypto/                    # Envelope encryption, Ed25519/Sigstore verify, KMS
├── native/
│   ├── linux-bpf/                 # libbpf/CO-RE C programs & BTF test harnesses
│   ├── macos-sysext/              # Swift EndpointSecurity + NetworkExtension appex
│   └── windows-drivers/           # KMDF/Minifilter & WFP callout C/C++ drivers
├── jobs/
│   └── flink-correlator/          # Apache Flink stateful enrichment & cross-host CEP
├── web/                           # React + TypeScript + Vite console (zerotrace-ui)
├── deploy/
│   ├── helm/zerotrace/            # Umbrella Helm chart (HA + air-gapped values)
│   ├── terraform/                 # AWS / GCP / Azure reference modules
│   ├── compose/                   # Single-node PoC / dev lab stack
│   └── packaging/                 # deb, rpm, pkg/MDM, msi/Intune templates
├── rules/                         # Built-in DLP classifiers & Sigma correlation packs
└── docs/                          # Architecture, ops, security, QA & OpenAPI specs
```

---

## 3. Unified Endpoint Agent (`zerotrace-agent`)

### 3.1 Privilege-Separated Process Model

Every OS runs two trust domains:
1. **Minimal Native Sensor (`zt-sensor` / SysExt / Drivers):** Holds kernel/OS privileges, emits raw metadata + bounded content-stream slices over local authenticated IPC (ring buffer / XPC / ALPC / Unix domain socket with peer-cred check), and enforces synchronous `ALLOW`/`WARN`/`DENY` verdicts.
2. **Core Go Runtime (`zerotrace-agent`):** Runs unprivileged where supported (dedicated `zerotrace` user/sandbox with strict seccomp/sandbox profiles), executes DLP scanning, taint tracking, CEL/Sigma correlation, WAL persistence, envelope encryption, and mTLS streaming.

```mermaid
flowchart LR
    K["Kernel / OS Hooks<br/>(eBPF / ESF / Minifilter+WFP)"] --> S["Native Sensor Shim<br/>(Minimal C/Swift/Kernel)"]
    S -- "Zero-copy RingBuf / XPC / IPC" --> N["Normalizer<br/>(OCSF v1.3+)"]
    N --> T["Taint Tracker<br/>(PID + Inode Lineage)"]
    N --> D["Streaming DLP Engine<br/>(Vectorscan + RE2 + EDM/IDM)"]
    D --> T
    T --> C["Local CEP Correlator<br/>& CEL/Sigma Evaluator"]
    C -- "Sync Verdict (<50ms p99)" --> S
    C --> EVU["Evidence Encryptor<br/>(Opt-In DEK + KMS)"]
    C --> WAL["Encrypted WAL Spool<br/>(AES-256-GCM, 2GB cap)"]
    WAL --> GRPC["gRPC/mTLS Sender<br/>(Zstd Batches)"]
    EVU -. "Direct HTTPS PUT" .-> VAULT["Evidence Vault"]
```

### 3.2 OS-Native Collector & Enforcement Matrix

| Capability | Linux (`5.15+`) | macOS (`13+`) | Windows (`10/11`, `Server 2019+`) |
| --- | --- | --- | --- |
| **Process Exec / Lineage** | eBPF CO-RE `sched_process_exec`/`fork`/`exit` (`auditd` fallback) | ESF `NOTIFY_EXEC`/`FORK`/`EXIT` | `PsSetCreateProcessNotifyRoutineEx` + ETW Kernel-Process |
| **File Read / Write / Rename** | eBPF LSM `file_open`/`rename`, `fanotify` (`FAN_OPEN_PERM`) | ESF `AUTH_OPEN`/`RENAME`/`UNLINK` | Signed Minifilter driver (`IRP_MJ_CREATE`/`WRITE`/`SET_INFORMATION`) |
| **Archive & Staging Detection** | Process tool attribution (`tar`, `zip`, `7z`, `gzip`, `xz`, `bzip2`) + magic-byte header scan | Same + ESF file-write events | Same + Minifilter post-write events |
| **Clipboard & USB / Removable Media** | `udev`/mount-flag events + X11/Wayland scoped clipboard broker (opt-in workstation profile) | `DiskArbitration` + `NSPasteboard` change monitor | Minifilter volume attach + Win32 clipboard sequence monitor |
| **Network & DNS** | eBPF `cgroup/sock_ops`, `tcp_sendmsg`, `udp_sendmsg`, DNS parser | `NEFilterDataProvider` (socket/flow metadata + DNS) | WFP callout driver (TCP/UDP/QUIC flows + DNS) |
| **Policy-Scoped TLS / HTTP Egress DLP** | OpenSSL/BoringSSL/Go `crypto/tls` `uprobes` or optional local transparent proxy | `NETransparentProxyProvider` (root-CA trust via MDM) | WFP redirect to local TLS inspection proxy (root-CA trust via GPO/Intune) |
| **Inline Enforcement** | eBPF LSM / `fanotify` deny; `tc`/cgroup socket drop | ESF `AUTH_*` deny; NE flow drop; native user dialog (`warn`) | Minifilter deny; WFP drop; toast/modal justification (`warn`) |
| **Container / K8s Context** | cgroup v2 ID, PID/MNT/NET namespace, CRI socket metadata | Docker/Colima VM socket metadata (best-effort) | Windows Container / Hyper-V silo metadata |

**Fail-Open / Fail-Closed Contract:** Each enforcement hook exposes an explicit `on_timeout` and `on_sensor_fault` policy (`fail_open` default for production servers to protect availability; `fail_closed` opt-in for high-assurance classified/air-gapped endpoints). Synchronous hook timeout default is `50 ms` (configurable `10–250 ms`).

### 3.3 Core Go Interfaces

```go
// SensorAdapter bridges OS-native hooks into the shared Go runtime.
type SensorAdapter interface {
    Name() string
    Capabilities() CapabilitySet
    Start(ctx context.Context, events chan<- RawEvent, verdicts <-chan Verdict) error
    Stop(ctx context.Context) error
    Health() ComponentHealth
}

// DLPScanner executes bounded, linear-time streaming content inspection.
type DLPScanner interface {
    Scan(ctx context.Context, input ScanRequest) (ScanResult, error)
    ReloadPack(ctx context.Context, pack CompiledDLPPack) error
    Stats() DLPStats
}

// RuleEvaluator evaluates compiled, signed CEL/Sigma policy bundles.
type RuleEvaluator interface {
    BundleVersion() string
    Evaluate(ctx context.Context, win *ActivityWindow, ev *Event) ([]Match, error)
    Reload(ctx context.Context, bundle VerifiedBundle) error
}

// WALStore provides crash-safe encrypted buffering with priority shedding.
type WALStore interface {
    Append(priority EventPriority, batch []byte) (seq uint64, err error)
    ReadBatch(afterSeq uint64, maxBytes int) ([]WALRecord, error)
    Commit(seq uint64) error
    Usage() WALUsage
}
```

### 3.4 Tamper Resistance & Self-Protection

- **Cryptographic signing:** Authenticode EV + WHQL driver signing (Windows), Developer ID + Notarization + ESF entitlement (macOS), signed `.deb`/`.rpm` + IMA/dm-verity compatibility (Linux).
- **Protected state & config:** Root/SYSTEM/admin-only ACLs (`0700` dirs, `0600` files); agent refuses unsigned or downgraded policy bundles (`monotonic bundle_seq`).
- **Authenticated uninstall/stop:** Disabling enforcement or uninstalling in managed mode requires a time-bound, host-specific **uninstall token** issued via `zerotrace-api` (logged in audit trail).
- **Watchdog & tamper alerts:** OS watchdog restarts crashed runtime with exponential backoff; attempts to unload drivers, revoke hooks, kill the daemon, or alter protected configs emit high-priority `agent.tamper_detected` alerts over a fast-path channel.

---

## 4. Content-Aware DLP Engine

### 4.1 Multi-Stage Streaming Pipeline

```mermaid
flowchart LR
    A["Input Slice<br/>(File / Archive / Clipboard / Egress)"] --> B["1. Scope & Size Gate<br/>(Exclusions, <=50MB default,<br/>Circuit Breaker)"]
    B --> C["2. Magic-Byte MIME<br/>& Text Extractor<br/>(PDF, OOXML, CSV, Code)"]
    C --> D["3. Bounded Unpacker<br/>(zip/tar/7z/gz/xz,<br/>max depth=3, ratio<=100x)"]
    D --> E["4. Parallel Matchers<br/>Vectorscan/RE2 · EDM Bloom/HMAC<br/>IDM SimHash · Shannon Entropy"]
    E --> F["5. Validators & Context<br/>Luhn · Mod-97 · Checksums<br/>Proximity Keywords · Confidence"]
    F --> G["6. Action & Redaction<br/>Tokenize/Mask · CEL Policy<br/>Optional Evidence Vault"]
```

### 4.2 Safety & Resource Bounds

| Safeguard | Default Limit | Rationale |
| --- | --- | --- |
| Regex Engine | `Vectorscan`/`Hyperscan` (SIMD); `RE2` fallback | Eliminates catastrophic backtracking (ReDoS) |
| Max Scan Size | `50 MB` per file (`16 MB` per HTTP body) | Bounds latency & memory; oversized files generate metadata + partial-scan tag |
| Streaming Chunk | `256 KB` with `4 KB` overlap window | Detects patterns crossing chunk boundaries with constant memory |
| Archive Recursion Depth | `3` levels | Prevents nested-archive exhaustion |
| Decompression Ratio Cap | `100:1` (max `256 MB` expanded total) | Defeats zip bombs |
| Per-File Scan Timeout | `250 ms` sync / `2 s` async | Protects OS responsiveness |
| Benign Churn Circuit Breaker | Auto-bypass known noisy paths / signed build tools | Prevents CPU starvation during `npm`/`cargo`/backup jobs |

### 4.3 Exact Data Matching (EDM) & Indexed Document Matching (IDM)

- **EDM:** Customer runs an offline `ztctl edm compile` job against their authoritative CSV/SQL export **inside their own VPC**. Raw values are normalized, combined with a tenant-specific cryptographic salt, hashed via `HMAC-SHA256`, and encoded into a compact **Bloom filter + sorted truncated-hash table**. Only the digest bundle is uploaded and distributed to agents—zero raw PII ever enters ZeroTrace.
- **IDM:** Sensitive reference documents (board decks, source repos, contracts) are sharded into rolling n-gram **SimHash / Winnowing fingerprints**. Agents compute matching fingerprint overlap (e.g., `>= 40%` similarity) to detect renamed, copied, or partially edited leaks.

### 4.4 Zero-Leakage Evidence Handling

- **Default output (all telemetry, ClickHouse, Iceberg, SIEM):** Matched substrings are replaced with deterministic format-preserving masks and tenant-salted tokens:
  - `matched_preview`: `AKIA****MPLE`
  - `match_token`: `zt_tok_9f8a3c12…` (allows counting unique leaked secrets across hosts without revealing the secret).
- **Optional Evidence Vault capture:** Only when a policy sets `capture_evidence: true`:
  1. Agent generates a random 256-bit `DEK`.
  2. Encrypts the bounded snippet (`<= 64 KB` context window) with `AES-256-GCM` (AAD = `tenant_id|agent_id|alert_id`).
  3. Requests a KMS-wrapped `DEK` (or uses cached tenant public key for offline encryption via ECIES/HPKE).
  4. Uploads ciphertext directly to the isolated Evidence Vault via short-lived pre-signed URL.
  5. Writes only the opaque `evidence_ref` URI and SHA-256 digest into the alert record.

---

## 5. Correlation, Taint Tracking & Rule Engine

### 5.1 On-Agent Taint Propagation

To detect multi-step exfiltration even when filenames are changed or processes fork:
- When the DLP engine classifies a file/clipboard buffer as sensitive (e.g., `classification=pci.pan`, `severity=high`), the **Taint Tracker** attaches a bounded taint label to the `(device, inode)` tuple and to any reading `process_tree_id`.
- Subsequent writes/copies/archive creations by a tainted process propagate taint labels (with decay TTL `30 min` and max lineage depth `8`).
- When a tainted process (or a process reading a tainted archive) opens an external network connection, writes to USB, or hits an unapproved SaaS domain, correlation confidence escalates automatically.

### 5.2 Dual-Layer Detection Architecture

| Layer | Engine | Window | Typical Detections |
| --- | --- | --- | --- |
| **On-Agent Local CEP** | Compiled CEL + Sigma sequence graphs in bounded ring memory | `1 s – 30 min` | Synchronous DLP block, sensitive-read → archive → egress, key-material theft, clipboard → browser paste, USB copy |
| **Streaming Fleet CEP** | Apache Flink (`RocksDB` state + object-store checkpoints) | `5 min – 30 days` | Low-and-slow drip uploads, cross-host staging → exfil, impossible-user + bulk DLP surge, compromised-identity egress |

### 5.3 Rule Compilation & Signing

1. Authors write **Sigma-compatible YAML** + **CEL expressions** in `zerotrace-ui` or Git.
2. `zerotrace-fleet` validates syntax, type-checks CEL, verifies regex `RE2`/Vectorscan compatibility (rejecting backreferences/lookarounds), and runs unit fixtures + optional Iceberg historical backtest.
3. Compiled bundle is signed with **Ed25519 / Sigstore Cosign** and assigned a monotonic `bundle_seq`.
4. Agents and Flink workers verify signature + monotonicity before atomic hot-reload (keeping the previous bundle warm for instant rollback).

---

## 6. Event & Alert Schema (OCSF v1.3+)

### 6.1 Wire & Storage Format
- **Agent → Gateway:** Protobuf v3 (`zerotrace.v1.TelemetryBatch`), Zstd-compressed.
- **Kafka Topics:** Protobuf v3 with Confluent-compatible Schema Registry (`BACKWARD_TRANSITIVE`).
- **ClickHouse / Iceberg / SIEM Export:** Canonical **OCSF v1.3+** JSON/Parquet:
  - `1001` File System Activity · `1007` Process Activity · `4001` Network Activity · `4002` HTTP Activity · `4003` DNS Activity · `2001` Security Finding · `2004` Detection Finding · `ext_zt_dlp` Data Security / DLP extension namespace.

### 6.2 Canonical Alert Example (Tokenized, Zero-Leakage)

```json
{
  "metadata": {
    "version": "1.3.0",
    "product": { "name": "ZeroTrace", "vendor_name": "ZeroTrace OSS", "version": "1.0.0" },
    "uid": "alt_01K2M9A8B7C6D5E4F3G2H1J0K9",
    "tenant_uid": "tnt_acme_prod",
    "bundle_version": "2026.12.22.4",
    "correlation_uid": "inc_01K2M9Z7Y6X5W4V3U2T1S0R9Q8"
  },
  "class_uid": 2004,
  "class_name": "Detection Finding",
  "category_uid": 2,
  "activity_id": 1,
  "severity_id": 4,
  "severity": "High",
  "confidence_id": 3,
  "confidence": "High",
  "status_id": 1,
  "status": "New",
  "time": 1797908400000,
  "finding_info": {
    "uid": "zt.exfil.dlp_archive_then_egress",
    "title": "DLP-classified data staged into archive and uploaded to external destination",
    "types": ["Data Exfiltration", "DLP Violation"],
    "analytic": { "name": "ZeroTrace Sequence Correlator", "type": "Behavioral + DLP" }
  },
  "device": {
    "uid": "agt_01K0H8G7F6E5D4C3B2A1",
    "hostname": "dev-mbp-042.corp.internal",
    "os": { "name": "macOS", "version": "15.2", "cpu_bits": 64 }
  },
  "actor": {
    "user": { "name": "jdoe", "uid": "501", "email_addr": "jdoe@acme.example" },
    "process": { "pid": 8412, "name": "curl", "parent_process": { "pid": 8301, "name": "zsh" } }
  },
  "action": { "name": "block", "enforcement_mode": "block", "decision_latency_ms": 18 },
  "ext_zt_dlp": {
    "classifiers": [
      { "id": "pci.credit_card.pan", "count": 47, "validator": "luhn+bin", "confidence": 0.99 },
      { "id": "secret.aws.access_key", "count": 2, "validator": "prefix+checksum", "confidence": 0.98 }
    ],
    "match_tokens": ["zt_tok_9f8a3c12e4b1", "zt_tok_4d20aa8871c9"],
    "masked_previews": ["4111-****-****-1111", "AKIA****MPLE"],
    "taint_chain": ["customers_q4.csv", "/tmp/export.tar.gz", "https://upload.unapproved.example/put"],
    "evidence_ref": "ev://tnt_acme_prod/2026/12/22/ev_01K2M9A8B7.enc",
    "evidence_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  },
  "attacks": [
    { "technique": { "uid": "T1005", "name": "Data from Local System" } },
    { "technique": { "uid": "T1560.001", "name": "Archive via Utility" } },
    { "technique": { "uid": "T1041", "name": "Exfiltration Over C2 Channel" } }
  ]
}
```

---

## 7. Distributed Ingestion, Streaming & Data Lake

### 7.1 Zero-Trust Ingestion Edge (`zerotrace-ingest`)

- Terminates **TLS 1.3 + mTLS**; extracts immutable `tenant_id` and `agent_id` from the certificate SPIFFE SAN (`spiffe://zerotrace.<tenant_id>/agent/<agent_id>`). Request-body tenant IDs are rejected if mismatched.
- Validates Protobuf payload size (`<= 4 MB` compressed batch), schema version, and clock skew (`> 5m` flagged for enrichment, never silently dropped).
- Enforces token-bucket rate limits per agent and per tenant (backed by local memory + periodic Valkey sync). Over-quota requests return gRPC `RESOURCE_EXHAUSTED` with `retry-after` jitter metadata so agents retain data in their WAL.
- Sends bidirectional control hints (policy bundle ETag, pending fleet action notification, certificate renewal signal).

### 7.2 Kafka / Redpanda Topics

| Topic | Key | Partitions (100k Cell) | Retention | Purpose |
| --- | --- | --- | --- | --- |
| `zt.telemetry.raw.v1` | `tenant_id:host_id` | `128` | `72 h` | Process, file, DNS, network, clipboard/USB telemetry |
| `zt.dlp.findings.v1` | `tenant_id:host_id` | `64` | `7 d` | Tokenized DLP classifier/EDM/IDM findings |
| `zt.alerts.v1` | `tenant_id:host_id` | `32` | `14 d` | Correlated endpoint + fleet alerts |
| `zt.audit.v1` | `tenant_id` | `16` | `30 d` | Immutable platform, RBAC, and break-glass audit events |
| `zt.actions.v1` | `tenant_id:agent_id` | `16` | `24 h` | Fleet commands (isolate, collect diag, force sync) |
| `zt.dlq.v1` | `source_topic` | `8` | `14 d` | Malformed / poison-pill records for inspection |

Producer defaults: `acks=all`, `enable.idempotence=true`, `compression.type=zstd`, RF=`3`, `min.insync.replicas=2`.

### 7.3 Stream Processing (`jobs/flink-correlator`)

1. **Deduplication & Ordering:** Idempotent dedupe by `(tenant_id, event_id)` inside RocksDB state (`1 h` TTL) with bounded out-of-orderness watermarks (`30 s`).
2. **Enrichment Joins:** Broadcast state refreshed from PostgreSQL/Valkey for host metadata, cloud tags, IdP user risk, approved SaaS destinations, and GeoIP/ASN.
3. **Cross-Host Correlation:** Keyed by `(tenant_id, user_identity)` and `(tenant_id, match_token)` and `(tenant_id, destination_domain)` with sliding windows (`15 m` to `30 d`) to catch distributed staging and repeated exfil of the same secret/file hash.
4. **Incident Grouping:** Clusters related alerts sharing actors, taint tokens, or destinations into correlated `incidents` with computed composite risk scores (`0–100`).
5. **Dual Sinks:** Writes hot rows to ClickHouse (async batched `10k` rows or `1 s`), appends Iceberg Parquet files (`64–256 MB` target, `5 min` commit interval), emits alerts to `zt.alerts.v1` for `zerotrace-export`.

### 7.4 Multi-Tier Storage Architecture

| Store | Data | Retention | Partition / Key Strategy | Isolation |
| --- | --- | --- | --- | --- |
| **ClickHouse** | Telemetry, DLP findings, alerts | `30–90 d` hot (TTL tier to S3 optional) | `PARTITION BY (tenant_id, toYYYYMM(event_time))`, `ORDER BY (tenant_id, class_uid, event_time, device_uid)` | Row policy per tenant + dedicated DB option for silo tier |
| **Apache Iceberg** | All OCSF history, audit logs | `1–7 yr` (WORM Object Lock for audit) | Hidden partitioning `(tenant_id, day(event_time), class_uid)` + Z-order compaction | Prefix + IAM policy / customer-managed bucket option |
| **PostgreSQL 16 HA** | Tenants, agents, policies, cases, RBAC, audit index | Persistent + `35 d` PITR | B-tree indexes prefixed with `tenant_id` | Mandatory Row-Level Security (RLS) enforced on app role |
| **Valkey Cluster** | Revoked cert serials, rate limits, hot ETags, sessions | Ephemeral (`TTL` driven) | Namespaced `zt:<tenant_id>:*` | Logical ACL + TLS |
| **Evidence Vault** | Envelope-encrypted raw DLP snippets | Policy TTL (`7–365 d`), legal hold | `ev/<tenant_id>/YYYY/MM/DD/<uuid>.enc` | Isolated VPC/account boundary, per-tenant CMK, dual-control |

### 7.5 Reference Cell Sizing & Capacity Math (`100,000` Endpoints)

*Assumptions:* Avg `1.5` events/sec/host sustained (`150,000` EPS), `3.3x` burst (`500,000` EPS), avg `1.8 KB` raw JSON / `~380 B` Zstd-compressed Protobuf on wire.

- **Sustained Ingestion:** `150,000 × 380 B ≈ 57 MB/s` (`~4.9 TB/day` compressed on wire).
- **Kafka Disk (72h raw, RF=3):** `4.9 TB × 3 days × 3 replicas ≈ 44 TB` usable SSD/NVMe (provision `~60 TB` with 25% headroom).
- **ClickHouse Hot (30d, ~8x columnar Zstd compression vs JSON):** `150,000 × 86,400 × 30 × 1.8 KB / 8 ≈ 87 TB` raw compressed → `~174 TB` replicated (`RF=2`) across e.g. `12` shards × `2` replicas (`~8 TB` NVMe/node).
- **Iceberg Cold (1 yr, Parquet+Zstd):** `~1 PB` object storage (standard → IA/Glacier tiering drastically reduces cost; high-volume benign file-read events downsampled/aggregated by policy).
- **Edge Gateway (`zerotrace-ingest`):** `12–16` stateless pods (`4 vCPU / 8 GB RAM`) sustained, HPA up to `40` pods for burst.
- **Flink Correlator:** `16–32` TaskManagers (`8 vCPU / 32 GB RAM`, local NVMe for RocksDB state) with `2x` burst headroom.

---

## 8. Control Plane & Fleet Orchestration

- **`zerotrace-api`:** OpenAPI 3.1 REST + gRPC management plane. Enforces OIDC/SAML 2.0 JWT validation, RBAC/ABAC middleware, PostgreSQL RLS session variable (`app.tenant_id`), rate limits, `Idempotency-Key`, and `ETag`/`If-Match`.
- **`zerotrace-fleet`:** Manages ring-based staged rollouts:
  - **Ring 0 (Internal/Canary):** `1%` or designated lab hosts (`min 24h` soak).
  - **Ring 1 (Pilot):** `10%` of fleet across OS tiers (`min 48h` soak).
  - **Ring 2 (General Availability):** `100%` progressive wave rollout (`25%`/hr).
  - **Automatic Rollback Triggers:** Crash-loop rate `> 0.5%`, agent CPU `> 5%` p95 regression, dropped-event rate `> 2%`, or DLP block-error surge.
- **`zerotrace-export`:** Fan-out workers reading `zt.alerts.v1` and `zt.audit.v1` with per-destination exponential backoff, circuit breakers, DLQ, and HMAC-SHA256 webhook signing (`X-ZeroTrace-Signature-256`, `X-ZeroTrace-Timestamp`).

---

## 9. Agent Configuration Specification

```yaml
schema_version: "2.0"

agent:
  mode: managed                    # managed | standalone
  log_level: info
  log_format: json
  state_dir: /var/lib/zerotrace    # macOS: /Library/Application Support/ZeroTrace; Win: %ProgramData%\ZeroTrace
  resource_limits:
    max_cpu_pct: 5
    max_memory_mb: 300

identity:
  ca_cert_path: /etc/zerotrace/certs/ca.pem
  use_hardware_keystore: true      # TPM 2.0 / Secure Enclave / CNG
  cert_rotation_ratio: 0.5

transport:
  ingest_endpoints:
    - ingest.zerotrace.acme.example:443
  compression: zstd
  batch_max_events: 500
  batch_max_wait: 2s
  wal:
    enabled: true
    max_disk_mb: 2048
    encryption: aes-256-gcm
    shed_order: [debug, low_telemetry, medium_telemetry] # never shed alerts/audit/tamper

collectors:
  process: { enabled: true, backend: auto, cmdline_mode: redacted }
  file:
    enabled: true
    backend: auto
    include_paths: ["/", "/home", "/Users", "C:\\Users"]
    exclude_paths: ["/proc", "/sys", "**/.cache/**", "**/node_modules/**"]
  network:
    enabled: true
    tls_uprobe_inspection: policy_scoped
    classify_rfc1918_as_internal: true
  clipboard_usb:
    enabled: true
    clipboard_inspection: true
    usb_enforcement: true

dlp:
  enabled: true
  engine: vectorscan               # vectorscan | re2
  max_file_size_mb: 50
  max_http_body_mb: 16
  max_archive_depth: 3
  max_compression_ratio: 100
  sync_timeout_ms: 50
  default_on_timeout: fail_open
  evidence_vault_enabled: true     # requires explicit policy flag capture_evidence: true

enforcement:
  allow_block: true
  allow_warn_prompt: true
  allow_host_isolate: true
  require_uninstall_token: true
```

---

## 10. Failure Modes & Graceful Degradation

| Failure Mode | Impact | Automated Mitigation |
| --- | --- | --- |
| **Control plane / network unreachable** | Cannot fetch new policies or deliver alerts live | Agents continue local DLP + enforcement using last signed bundle; buffer telemetry/alerts in encrypted WAL; catch up with jittered backoff |
| **WAL disk quota reached** | Risk of losing telemetry | Priority shedding drops debug/low-value file reads first; alerts, DLP blocks, and tamper events retained in reserved 15% ring |
| **OS sensor fault / hook timeout** | Potential app stall or blind spot | `fail_open` default restores OS call immediately; emits `collector.degraded` health event + local watchdog restart |
| **Bad rule / DLP classifier bundle** | False-positive storm or CPU spike | Atomic shadow-mode check, monotonic version guard, fleet auto-rollback to `bundle_seq - 1` |
| **Kafka broker / ClickHouse outage** | Delayed console analytics | Edge returns `RESOURCE_EXHAUSTED` (if Kafka unavailable) pushing buffer to agent WAL; Kafka retains 72h–7d during ClickHouse outage |
| **Flink job restart / crash** | Brief correlation pause | Resumes from latest object-storage checkpoint with RocksDB incremental state; idempotent sinks prevent duplicates |
| **KMS unavailable** | Cannot unwrap/encrypt new Evidence Vault blobs | Agents buffer encrypted blobs using cached tenant public key (HPKE) or mark `evidence_pending`; alerts still deliver normally |

---

## 11. Security & Performance Verification Targets

- **Agent CPU:** `< 2%` steady state, `< 5%` DLP scan burst.
- **Agent Memory:** `< 150 MB` RSS baseline, `300 MB` hard OS limit.
- **Sync Enforcement:** `< 50 ms` p99 hook latency.
- **End-to-End Alert Latency:** `< 5 s` p99 (agent event → Flink → ClickHouse/Console).
- **Parser Fuzzing:** Continuous OSS-Fuzz/libFuzzer coverage over archive unpackers, OOXML/PDF extractors, Protobuf decoders, and CEL parser.
- **Supply Chain:** SLSA Level 3, signed container images/binaries/drivers (Cosign + keyless OIDC / EV cert / Apple Notarization), SPDX + CycloneDX SBOMs per release.
