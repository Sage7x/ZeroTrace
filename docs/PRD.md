# ZeroTrace Product Requirements Document (PRD)

- **Document Status:** Approved Architecture Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22
- **License Model:** Apache 2.0 Core / Enterprise Self-Hosted & Multi-Tenant Cloud Ready

> **Status Note:** ZeroTrace is currently in a pre-implementation design phase. All capabilities, scale targets, SLAs, and release gates in this document define the engineering contract for implementation and qualification.

---

## 1. Executive Summary

**ZeroTrace** is an enterprise-grade, multi-platform **Data Loss Prevention (DLP) and Exfiltration Detection & Response** platform. It combines a lightweight unified endpoint agent (`zerotrace-agent`) for **Linux, macOS, and Windows** with a horizontally scalable **distributed ingestion, streaming correlation, and analytical data lake** (`zerotrace-ingest`, Kafka/Redpanda, Apache Flink, ClickHouse, Apache Iceberg, PostgreSQL HA) and an isolated **Evidence Vault**.

Unlike legacy DLP suites (heavy proxy appliances, brittle content-only regex alerts, poor developer UX) or pure behavioral EDRs (blind to legitimate-tool exfiltration of secrets and regulated data), ZeroTrace unifies:

1. **Content-aware DLP inspection** on the endpoint (secrets, PII, PCI, PHI, EDM/IDM fingerprints, archive/document unpacking, clipboard/USB/egress inspection).
2. **Behavioral sequence & lineage correlation** across both single hosts (sub-second local CEP) and entire fleets (multi-day cross-host Flink correlation).
3. **Policy-driven enforcement** (`monitor`, `warn`, `block`, `contain`) with zero-leakage tokenized telemetry and KMS-encrypted break-glass evidence handling.

---

## 2. Problem Statement

Modern data exfiltration crosses endpoint OS boundaries, legitimate SaaS tools, and time horizons:

- **Post-compromise smash-and-grab:** An attacker lands on a Linux server or macOS developer laptop, enumerates credentials/DB dumps, stages an archive, and pushes it out over HTTPS/S3/Rclone/QUIC.
- **Insider & accidental leakage:** An employee copies customer SSN/PAN records into a spreadsheet, renames it, pastes snippets into a browser AI/chat app, or writes it to a personal USB drive.
- **Low-and-slow multi-host campaigns:** Data is collected across multiple endpoints over days, chunked, encrypted, and exfiltrated below single-host volume thresholds.

Existing tools leave three critical gaps:
1. Fragmented point solutions (separate Windows DLP, Linux EDR, cloud CASB) with incompatible schemas and blind spots across OSes.
2. High false-positive rates from unvalidated regex rules lacking process lineage, destination context, and content validation (Luhn, checksums, proximity, EDM).
3. Toxic centralized data lakes where raw customer secrets and PII end up copied into SIEMs and analyst dashboards.

```mermaid
flowchart LR
    A[Sensitive Data Access / Clipboard / USB] --> B[On-Agent DLP Inspection & Tainting]
    B --> C[Archive / Staging / Encoding]
    C --> D[Outbound Network / SaaS / TLS Egress]
    D --> E{Enforcement Policy}
    E -- monitor/warn --> F[Tokenized OCSF Telemetry + Optional Encrypted Evidence]
    E -- block/contain --> G[Inline Deny / Host Isolate]
    F --> H[Distributed Pipeline & Cross-Host Correlation]
    G --> H
    H --> I[Correlated Incident + SIEM/SOAR + Audit Trail]
```

---

## 3. Target Users & Personas

| Persona | Primary Goals | Key Requirements |
| --- | --- | --- |
| **CISO / Security Leader** | Reduce exfiltration risk across mixed fleets; satisfy auditors (SOC 2, ISO 27001, PCI, HIPAA, GDPR) | Executive posture dashboards, immutable audit logs, measurable DLP precision, clear data-residency & retention controls |
| **DLP / Data Protection Engineer** | Author, test, and tune policies without flooding analysts or breaking developer workflows | Live dry-run policy studio, EDM/IDM dataset management, shadow mode, contextual allowlists, user justification prompts (`warn`) |
| **SOC Analyst / Incident Responder** | Triage real exfiltration incidents in minutes with full cross-host lineage | Process-to-file-to-network graph, cross-host correlation, MITRE ATT&CK mapping, one-click host isolation, break-glass evidence viewer |
| **Platform / SRE / Endpoint Engineer** | Deploy and maintain agents across 10k–100k+ hosts safely with minimal overhead | Native installers (`.deb`, `.rpm`, `.pkg`/MDM, `.msi`/Intune), ring rollouts, auto-rollback, `< 2%` CPU baseline, fail-open safety |
| **Compliance Auditor / Legal / DPO** | Verify access controls, retention, and right-to-erasure | WORM audit trails, dual-control evidence access logs, tenant KMS CMK / BYOK, GDPR crypto-shredding, RBAC exports |

---

## 4. Product Principles

1. **Multi-platform parity from day one:** Linux servers/containers, macOS workstations, and Windows corporate endpoints share one policy language, schema, and control plane.
2. **Content + behavior together:** Content-aware DLP without process/egress context creates noise; behavioral metadata without content inspection misses legitimate-channel leaks.
3. **Zero-leakage by default:** Telemetry, alerts, and SIEM exports carry masked/tokenized matches only. Raw evidence is opt-in, isolated, envelope-encrypted, and dual-control gated.
4. **Safe production ergonomics:** Ring-based rollouts, shadow mode, deterministic CEL/Sigma execution, `RE2`/`Vectorscan` linear-time scanning, and explicit fail-open/fail-closed controls.
5. **Open standards & zero lock-in:** OCSF v1.3+ events, OpenAPI 3.1, OpenTelemetry, Apache Iceberg lakehouse, Sigstore/Cosign supply chain.

---

## 5. Functional Requirements

### 5.1 Priority Legend
- **P0 (GA Blocker):** Required for v1.0 enterprise general availability.
- **P1 (Fast Follow / v1.1–v1.2):** Required for broad regulated-enterprise expansion.
- **P2 (Future / v2.0+):** Strategic roadmap capabilities.

### 5.2 Endpoint Agent (`zerotrace-agent`)

| ID | Priority | Requirement |
| --- | --- | --- |
| `AGT-01` | P0 | Unified Go runtime supporting Linux (`5.15+`, `amd64`/`arm64`), macOS (`13+`, `arm64`/`amd64`), and Windows (`10/11 22H2+`, `Server 2019+`, `amd64`/`arm64`). |
| `AGT-02` | P0 | OS-native telemetry collection: Linux eBPF CO-RE (`fanotify`/`auditd` fallback); macOS ESF + Network Extension; Windows Minifilter + ETW + WFP. |
| `AGT-03` | P0 | Process lineage tracking (parent-child trees, user/identity, container/cgroup/namespace context, command-line redaction rules). |
| `AGT-04` | P0 | On-agent file, archive (`tar`, `zip`, `7z`, `gzip`, `xz`, `bzip2`), clipboard, and removable media (USB/MTP) monitoring. |
| `AGT-05` | P0 | Outbound network & DNS telemetry with internal/external classification, SNI/domain attribution, and policy-scoped TLS/HTTP egress inspection. |
| `AGT-06` | P0 | On-agent encrypted durable WAL spool (`AES-256-GCM`, OS keychain/TPM-sealed key, configurable quota default `2 GB`) with priority-based backpressure shedding. |
| `AGT-07` | P0 | Anti-tamper self-protection: signed binaries/drivers, protected service/directories, authenticated uninstall tokens, tamper-event emission. |
| `AGT-08` | P0 | Short-lived mTLS identity (`SPIFFE` SAN URI, `TTL <= 7d`), automated CSR rotation, and proxy-aware HTTPS/443 fallback. |
| `AGT-09` | P1 | Offline cached policy operation with seamless catch-up replay and local `ztctl` diagnostics/self-test. |
| `AGT-10` | P2 | Extended cloud-storage client SDK hooks and browser-extension collaboration for granular SaaS DOM/form uploads. |

### 5.3 Content-Aware DLP Engine

| ID | Priority | Requirement |
| --- | --- | --- |
| `DLP-01` | P0 | Streaming multi-stage scanner: magic-byte/MIME detection, bounded archive/document unpacking (anti-zip-bomb), `Vectorscan`/`Hyperscan` SIMD + `RE2` fallback (ReDoS-proof). |
| `DLP-02` | P0 | Built-in validated classifier packs: API/cloud secrets (AWS, GCP, Azure, GitHub, Slack, Stripe, private keys, JWTs), PCI (PAN + Luhn + BIN), PII (SSN, IBAN/Mod-97, national IDs, emails/phones with proximity), and healthcare/PHI markers. |
| `DLP-03` | P0 | Custom tenant classifiers combining regex, keywords, proximity distance, match count thresholds, Shannon entropy, and CEL boolean logic. |
| `DLP-04` | P0 | **Exact Data Matching (EDM)** using salted HMAC-SHA256 / Bloom-filter digests compiled centrally and pushed as signed compact artifacts (raw records never leave customer DB). |
| `DLP-05` | P0 | **Indexed Document Matching (IDM)** using rolling-hash / SimHash fingerprints to detect partial/modified copies of sensitive templates and source code. |
| `DLP-06` | P0 | Default tokenization/masking of matched values in all telemetry/alerts; optional policy-gated encrypted capture to the isolated **Evidence Vault**. |
| `DLP-07` | P0 | Policy enforcement modes: `monitor` (alert only), `warn` (end-user notification + business justification prompt on macOS/Windows), `block` (synchronous deny), `contain` (process suspend / host isolate). |
| `DLP-08` | P1 | File-type-agnostic OCR text extraction for image-based PDFs/PNGs (opt-in policy with dedicated CPU budget). |
| `DLP-09` | P2 | On-device quantized ML classifier for unstructured IP/source-code classification and multilingual PII. |

### 5.4 Distributed Pipeline, Correlation & Data Lake

| ID | Priority | Requirement |
| --- | --- | --- |
| `DAT-01` | P0 | Horizontally scalable stateless mTLS ingestion edge (`zerotrace-ingest`) validating Protobuf schemas and enforcing per-tenant/per-agent quotas. |
| `DAT-02` | P0 | Kafka/Redpanda event backbone (`acks=all`, RF=3, Schema Registry) with DLQ handling and 72h–7d replay window. |
| `DAT-03` | P0 | Stateful Flink stream correlation across hosts and multi-day windows (low-and-slow exfil, lateral-collect-egress, identity risk enrichment). |
| `DAT-04` | P0 | OCSF v1.3+ canonical normalization, alert deduplication, suppression, and automatic incident grouping. |
| `DAT-05` | P0 | Multi-tier storage: ClickHouse hot store (30–90 days), Apache Iceberg lakehouse on S3/GCS/Azure/MinIO (1–7 years, Parquet+Zstd), PostgreSQL 16+ HA control store with RLS. |
| `DAT-06` | P0 | Isolated Evidence Vault with per-tenant KMS CMK envelope encryption (BYOK/HYOK), dual-control break-glass workflow, legal hold, and GDPR crypto-shredding. |
| `DAT-07` | P1 | Rule backtesting & historical replay directly against Apache Iceberg partitions before promoting new rules. |
| `DAT-08` | P1 | Customer-managed external Iceberg catalog federation (Trino/Athena/Snowflake zero-copy read access). |

### 5.5 Control Plane, Governance & Integrations

| ID | Priority | Requirement |
| --- | --- | --- |
| `CTL-01` | P0 | Multi-tenant REST (OpenAPI 3.1) + gRPC APIs with RFC 9457 errors, cursor pagination, idempotency keys, and optimistic concurrency (`ETag`). |
| `CTL-02` | P0 | Enterprise SSO (OIDC / SAML 2.0), SCIM 2.0 provisioning, MFA enforcement, fine-grained RBAC + ABAC (tenant, host group, environment, evidence permissions). |
| `CTL-03` | P0 | Ring-based staged rollouts (Canary → Pilot → GA) for agents, drivers, rule packs, and DLP bundles with automatic health-gated rollback. |
| `CTL-04` | P0 | Signed immutable hash-chained audit logs covering policy edits, evidence access, host isolations, RBAC changes, and break-glass events. |
| `CTL-05` | P0 | SIEM/SOAR/ITSM integrations: Splunk HEC, Microsoft Sentinel, Elastic, QRadar, Datadog, Syslog RFC 5424, signed webhooks (HMAC-SHA256), Jira, ServiceNow, PagerDuty, Slack, Teams. |
| `CTL-06` | P0 | Web Console (`zerotrace-ui`, WCAG 2.2 AA) and automation CLI (`ztctl`). |
| `CTL-07` | P1 | Self-service tenant onboarding, Terraform provider, and GitOps-friendly declarative policy export/import. |
| `CTL-08` | P1 | Automated compliance evidence reports (SOC 2, ISO 27001, PCI-DSS, HIPAA, GDPR activity summaries). |

---

## 6. Non-Functional Requirements & Design Targets

| Category | Metric | Design Target |
| --- | --- | --- |
| **Agent Performance** | Average CPU (steady state / DLP scan burst) | `< 2%` avg / `< 5%` burst |
| **Agent Memory** | RSS baseline / hard OS cap (with DLP) | `< 150 MB` baseline / `300 MB` hard cap |
| **Inline Enforcement** | Synchronous `block`/`warn` decision latency (p99) | `< 50 ms` (local file/socket path) |
| **Alert Latency** | End-to-end event-to-console latency (p99) | `< 5 s` (streaming hot path) |
| **Cell Scale** | Concurrent endpoints / sustained EPS / burst EPS | `100,000` hosts / `150,000` EPS / `500,000` burst |
| **Ingestion Volume** | Raw compressed telemetry throughput | `~5 TB/day` per reference cell |
| **Availability SLO** | Ingestion & Control Plane API availability | `99.95%` (monthly rolling) |
| **Durability** | Acknowledged alert durability | `99.999%` (zero acknowledged loss) |
| **Recovery** | Regional RPO / RTO | `RPO <= 5 min` (`0` ack'd alerts) / `RTO <= 30 min` |
| **DLP Quality** | Curated benchmark precision / recall (P0 packs) | `>= 97%` precision / `>= 93%` recall |
| **False Positives** | High-severity FP rate on clean baseline fleet | `<= 0.2` per 100 hosts/day |

---

## 7. Explicit Non-Goals

- Keystroke logging, continuous desktop screenshots, or arbitrary live kernel memory dumps.
- General-purpose antivirus/anti-malware signature replacement or OS patch management.
- Full network-tap NDR / passive full-packet pcap archiving across corporate backbones.
- Replacing customer IdPs, SIEMs, or KMS/HSM roots of trust (ZeroTrace integrates with them).

---

## 8. Phased Delivery Roadmap

| Milestone | Scope | Exit Gate |
| --- | --- | --- |
| **M0 — Architecture & Foundation** | Finalized specs/ADRs, Protobuf/OCSF schemas, monorepo scaffold, CI/CD, SLSA L3 signing skeleton | Docs approved; schema compatibility checks & lint gates green |
| **M1 — Linux Agent + Core DLP + PoC Stack** | Linux eBPF CO-RE agent, DLP engine (Vectorscan/validators/archive), Docker Compose stack, mTLS ingest, ClickHouse, basic CLI/UI | Linux kernel matrix passing; DLP benchmark harness green |
| **M2 — Distributed Pipeline & Enterprise Control Plane** | Kafka/Flink cross-host correlation, Iceberg lakehouse, PostgreSQL RLS, Evidence Vault + KMS break-glass, SSO/SCIM/RBAC, OpenAPI 3.1, SIEM exports | 25k simulated-agent soak test; tenant-isolation audit passed |
| **M3 — macOS & Windows Parity** | macOS ESF + NE notarized extension, Windows WHQL Minifilter + ETW + WFP, clipboard/USB/warn prompts, EDM/IDM | OS signing/notarization complete; cross-OS Atomic Red Team suite passing |
| **M4 — Enterprise GA (v1.0)** | 100k-host cell load validation, Helm/Terraform/air-gapped bundles, DR failover drill, external penetration test, SOC 2 readiness audit | All P0 exit criteria satisfied |

---

## 9. Release Exit Criteria (v1.0 GA)

1. All `P0` requirements implemented and passing automated unit, integration, fuzz, and adversary-emulation tests.
2. External third-party penetration test completed with zero open Critical/High findings.
3. Tenant-isolation verification passing across gRPC edge, Kafka topics, ClickHouse, Iceberg, PostgreSQL RLS, and Evidence Vault.
4. Load test sustains `100,000` simulated endpoints (`150,000` EPS, `500,000` burst) within SLOs for `24h`.
5. Regional failover DR drill achieves `RPO <= 5 min` and `RTO <= 30 min`.
6. Signed release artifacts, SBOMs (SPDX/CycloneDX), SLSA L3 provenance, EV/WHQL drivers, and Apple-notarized extensions published.
7. Runbooks, compliance mapping, and administrator documentation verified by an independent operator walkthrough.

---

## 10. Key Risks & Mitigations

| Risk | Severity | Mitigation |
| --- | --- | --- |
| Kernel/driver instability on Windows or macOS updates | High | Minimal kernel surface, WHQL/Apple beta CI testing, ring rollouts, hardware watchdog auto-rollback, fail-open hooks |
| DLP scanning CPU spikes / ReDoS on large archives | High | Linear-time `Vectorscan`/`RE2` only, max-file/depth/ratio limits, cgroup/JobObject caps, circuit breakers |
| TLS inspection breaking pinned corporate apps | Medium | Policy-scoped allow/bypass lists (certificate-pinned apps, banking/health domains), explicit per-tenant opt-in |
| Data lake privacy / toxic-data exposure | High | Tokenized default telemetry, isolated Evidence Vault with KMS CMK, dual-control break-glass, GDPR crypto-shredding |
| Self-hosted operational complexity | Medium | Opinionated Helm/Terraform modules, Redpanda option, automated monitoring/runbooks, Docker Compose lab profile |
| Cross-tenant leakage in shared SaaS cells | Critical | Cryptographic tenant identity from mTLS cert, RLS, tenant-prefixed ClickHouse/Iceberg keys, dedicated silo cell tier |

---

## 11. Related Documents

- [Technical Design Document (TDD)](TDD.md)
- [Supported Platforms](Supported-Platforms.md)
- [Threat Model](Threat-Model.md)
- [Security & Compliance](Security-Compliance.md)
- [UI/UX Specification](UI-UX-Spec.md)
- [OpenAPI 3.1 Contract](openapi.yaml)
- [QA & Test Plan](QA-Test-Plan.md)
- [Infrastructure & Deployment](Infrastructure-Deployment.md)
- [Observability & Monitoring](Observability-Monitoring.md)
- [DR & IR Runbooks](DR-IR-Runbooks.md)
