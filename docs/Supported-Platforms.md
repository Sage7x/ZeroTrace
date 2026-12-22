# ZeroTrace Supported Platforms & Compatibility Matrix

- **Document Status:** Enterprise Design Target (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22

---

## 1. Support Tiers

| Tier | Definition | Support & Release Gate |
| --- | --- | --- |
| **Tier 1 (Full Support)** | Tested continuously in CI, performance benchmarked, signed drivers/extensions, full DLP + enforcement | Blocks GA releases; full patch & security backport SLA |
| **Tier 2 (Best-Effort / Emerging)** | Validated on release candidates; may use fallback collectors where OS hooks differ | Does not block GA; issues triaged after Tier 1 |
| **Unsupported** | Not tested; no security or compatibility guarantees | Best-effort community feedback only |

---

## 2. Endpoint Agent Matrix (`zerotrace-agent`)

### 2.1 Linux

| Distribution | Version | Arch | Min Kernel | Telemetry & DLP Backend | Enforcement | Tier |
| --- | --- | --- | --- | --- | --- | --- |
| Ubuntu LTS | `22.04`, `24.04` | `amd64`, `arm64` | `5.15+` (BTF) | eBPF CO-RE + `fanotify` + TLS `uprobes` | eBPF LSM / `fanotify` / `tc` | **Tier 1** |
| Debian Stable | `12` (Bookworm) | `amd64`, `arm64` | `6.1+` (BTF) | eBPF CO-RE + `fanotify` + TLS `uprobes` | eBPF LSM / `fanotify` / `tc` | **Tier 1** |
| RHEL / Rocky / AlmaLinux | `9.x` | `amd64`, `arm64` | `5.14` (RH backports) / `5.15+` | eBPF CO-RE + `fanotify` (`auditd` fallback) | eBPF LSM / `fanotify` | **Tier 1** |
| Amazon Linux | `2023` | `amd64`, `arm64` | `6.1+` (BTF) | eBPF CO-RE + `fanotify` + TLS `uprobes` | eBPF LSM / `fanotify` | **Tier 1** |
| SUSE Linux Enterprise | `15 SP5+` | `amd64` | `5.14+` | eBPF CO-RE + `fanotify` | `fanotify` | Tier 2 |
| RHEL / Rocky | `8.x` | `amd64` | `4.18` (no full LSM) | `auditd` + `fanotify` fallback | `fanotify` (`warn`/`block` limited) | Tier 2 |
| Fedora | Latest 2 releases | `amd64`, `arm64` | Current | eBPF CO-RE | eBPF LSM | Tier 2 |
| Alpine / musl hosts | `3.19+` | `amd64`, `arm64` | `6.1+` | eBPF CO-RE (static binary) | `fanotify` | Tier 2 |

**Container & Kubernetes Support:** Host-level DaemonSet deployment supporting **containerd**, **CRI-O**, and **Docker Engine** with namespace/cgroup-v2 attribution and pod/label enrichment (Kubernetes `1.28+`, OpenShift `4.14+`).

**Linux Capabilities (Preferred over unrestricted root where supported):** `CAP_BPF`, `CAP_PERFMON`, `CAP_SYS_ADMIN` (for `fanotify`/`mount` & legacy kernels), `CAP_NET_ADMIN` (for `tc`/cgroup drop), `CAP_SYS_PTRACE` (for `/proc` lineage enrichment), `CAP_DAC_READ_SEARCH` (policy-scoped DLP file inspection).

### 2.2 macOS

| OS Version | Arch | Subsystems & Entitlements | Packaging / MDM | Tier |
| --- | --- | --- | --- | --- |
| macOS `14` Sonoma | `arm64` (Apple Silicon), `amd64` | ESF System Extension + `NEFilterDataProvider` + `NETransparentProxyProvider` | Signed & Notarized `.pkg` + MDM profiles (Jamf, Kandji, Mosyle, Intune) | **Tier 1** |
| macOS `15` Sequoia | `arm64`, `amd64` | Same | Same | **Tier 1** |
| macOS `13` Ventura | `arm64`, `amd64` | Same (legacy support window) | Same | Tier 2 |

**Required MDM Payloads:** System Extension approval, Full Disk Access (TCC/PPPC) for DLP scanning, Network Extension content-filter approval, Notifications permission (for `warn` prompts), and optional managed root-CA trust profile when TLS inspection is enabled.

### 2.3 Windows

| OS Version | Arch | Subsystems & Drivers | Packaging / MDM | Tier |
| --- | --- | --- | --- | --- |
| Windows `11` (`22H2+`, `24H2`) | `amd64`, `arm64` | Signed Minifilter + ETW + WFP Callout | EV-signed `.msi` (Intune, SCCM/MECM, GPO) | **Tier 1** |
| Windows `10` (`22H2` / LTSC) | `amd64` | Signed Minifilter + ETW + WFP Callout | EV-signed `.msi` | **Tier 1** |
| Windows Server `2022` / `2025` | `amd64` | Signed Minifilter + ETW + WFP Callout | EV-signed `.msi` | **Tier 1** |
| Windows Server `2019` | `amd64` | Signed Minifilter + ETW + WFP Callout | EV-signed `.msi` | Tier 2 |

**Driver Signing & Compatibility:** All kernel drivers are EV code-signed, **WHQL/HLK-certified** for Secure Boot & HVCI (Hypervisor-Protected Code Integrity / Core Isolation) compatibility, and validated against Patch Tuesday cumulative updates in Ring 0 before general rollout.

### 2.4 Explicitly Unsupported Endpoints
- End-of-life OS releases without vendor security updates.
- FreeBSD/OpenBSD/Solaris, iOS/iPadOS/Android, ChromeOS.
- WSL1/WSL2 as standalone agent targets (monitor the Windows host instead).
- Linux kernels `< 4.18` without BTF/fanotify support.

---

## 3. Control Plane & Backend Infrastructure Matrix

| Component | Supported Versions | Notes |
| --- | --- | --- |
| **Kubernetes** | `1.29 – 1.32` (EKS, GKE, AKS, OpenShift `4.15+`, bare-metal) | Helm v3.14+, multi-AZ required for HA SLA |
| **Kafka / Redpanda** | Apache Kafka `3.6+` (KRaft) · Redpanda `24.1+` | TLS + SCRAM/mTLS; RF=3 |
| **Apache Flink** | `1.19+` (Flink Kubernetes Operator) | RocksDB state backend + S3/GCS/Azure checkpoints |
| **ClickHouse** | `24.8+` LTS (with ClickHouse Keeper) | ReplicatedMergeTree, Zstd |
| **Apache Iceberg** | Format v2 (REST / Hive / AWS Glue catalog) | S3, GCS, Azure Blob, MinIO (Object Lock for audit) |
| **PostgreSQL** | `16+` (CloudNativePG / Patroni / RDS / Cloud SQL) | RLS mandatory |
| **Valkey / Redis** | Valkey `7.2+` / `8.x` | TLS enabled |
| **KMS / HSM** | AWS KMS, GCP Cloud KMS, Azure Key Vault, HashiCorp Vault Transit | BYOK / HYOK supported |
| **Identity (SSO/SCIM)** | Okta, Microsoft Entra ID, Google Workspace, Ping, Keycloak | OIDC, SAML 2.0, SCIM 2.0 |

---

## 4. Web Console (`zerotrace-ui`) & CLI (`ztctl`)

- **Browsers:** Latest 2 major releases of Chrome, Edge, Firefox, and Safari (`>= 1280px` desktop optimal; responsive read-only triage down to `768px`).
- **`ztctl` CLI:** Static binaries for Linux (`amd64`/`arm64`), macOS (`arm64`/`amd64`), and Windows (`amd64`/`arm64`).

---

## 5. Deprecation & Lifecycle Policy

1. **OS/Kernel deprecation:** Minimum `6 months` advance notice before dropping a Tier 1 OS release (aligned with vendor EOL).
2. **Agent-to-API skew:** Ingestion gateway supports current minor release `N` and previous `N-2` agent minors seamlessly.
3. **API deprecation:** `/api/v1` endpoints follow RFC 8594 (`Sunset` / `Deprecation` headers) with at least `12 months` migration window for breaking changes.
