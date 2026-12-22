# ZeroTrace Documentation Hub

ZeroTrace is an enterprise-grade, open-source, multi-platform **Data Loss Prevention (DLP) and Exfiltration Detection & Response** platform. This documentation set is the authoritative pre-implementation architecture baseline.

> **Status:** Design Baseline v2.0 (pre-implementation). All documents use clean relative links and align to the six accepted Architecture Decision Records (ADRs).

---

## Reading Paths by Persona

- **Architects / Tech Leads:** [PRD](PRD.md) → [TDD](TDD.md) → [ADRs](#architecture-decision-records) → [Threat Model](Threat-Model.md)
- **Endpoint Engineers (Linux / macOS / Windows):** [TDD](TDD.md) → [ADR 0006](adr/0006-os-native-telemetry-and-enforcement.md) → [Supported Platforms](Supported-Platforms.md) → [QA Test Plan](QA-Test-Plan.md)
- **Backend / Data Engineers:** [TDD](TDD.md) → [ADR 0003](adr/0003-kafka-flink-clickhouse-iceberg-pipeline.md) → [OpenAPI 3.1](openapi.yaml) → [Observability](Observability-Monitoring.md)
- **Security / DLP / Compliance:** [Security & Compliance](Security-Compliance.md) → [Threat Model](Threat-Model.md) → [ADR 0002](adr/0002-content-aware-dlp-with-privacy-controls.md) → [ADR 0005](adr/0005-zero-trust-mtls-and-evidence-vault.md)
- **SRE / Platform Operators:** [Infrastructure & Deployment](Infrastructure-Deployment.md) → [Observability & Monitoring](Observability-Monitoring.md) → [DR & IR Runbooks](DR-IR-Runbooks.md)
- **Product / UX / SOC Analysts:** [PRD](PRD.md) → [UI/UX Spec](UI-UX-Spec.md) → [OpenAPI 3.1](openapi.yaml)

---

## Complete Document Index

| Document | Purpose |
| --- | --- |
| [PRD.md](PRD.md) | Vision, personas, P0/P1/P2 requirements, DLP/enforcement scope, roadmap, KPIs, and GA exit criteria. |
| [TDD.md](TDD.md) | Master technical architecture: multi-platform agent, DLP engine, OCSF schema, Kafka/Flink/ClickHouse/Iceberg, sizing math, failure modes. |
| [Supported-Platforms.md](Supported-Platforms.md) | Linux, macOS, Windows endpoint matrix, driver signing, Kubernetes/backend versions, browser & deprecation policy. |
| [Threat-Model.md](Threat-Model.md) | STRIDE & MITRE ATT&CK threat register, trust boundaries, DLP/ReDoS/parser risks, tenant isolation, residual risks. |
| [Security-Compliance.md](Security-Compliance.md) | Zero-trust identity, cryptography/KMS/BYOK, DLP privacy engineering, SOC 2/ISO 27001/PCI/HIPAA/GDPR mapping, SLSA L3 supply chain. |
| [Infrastructure-Deployment.md](Infrastructure-Deployment.md) | Multi-AZ K8s reference topology, 100k-host sizing, ports, MDM/MSI/DEB/RPM packaging, PKI, air-gapped & CI/CD. |
| [Observability-Monitoring.md](Observability-Monitoring.md) | OpenTelemetry stack, telemetry separation, metrics catalog, SLIs/SLOs/error budgets, dashboards, diagnostics. |
| [DR-IR-Runbooks.md](DR-IR-Runbooks.md) | RPO/RTO targets, SEV matrix, 10 operational & security runbooks, DR drills, blameless postmortem template. |
| [QA-Test-Plan.md](QA-Test-Plan.md) | Testing pyramid, kernel/driver matrix, fuzzing, DLP precision/recall benchmark, canary leak checks, 100k load & chaos testing. |
| [UI-UX-Spec.md](UI-UX-Spec.md) | Web Console IA, lineage graph, break-glass Evidence Vault UX, DLP Studio, native `warn`/`block` prompts, `ztctl` CLI. |
| [openapi.yaml](openapi.yaml) | Complete OpenAPI 3.1.0 contract for the enterprise control-plane REST API. |

---

## Architecture Decision Records

| ADR | Decision |
| --- | --- |
| [0001-multi-platform-fleet-architecture.md](adr/0001-multi-platform-fleet-architecture.md) | Multi-platform fleet architecture (Linux/macOS/Windows + distributed backend) from day one. |
| [0002-content-aware-dlp-with-privacy-controls.md](adr/0002-content-aware-dlp-with-privacy-controls.md) | Core on-agent content-aware DLP with default tokenization and isolated Evidence Vault. |
| [0003-kafka-flink-clickhouse-iceberg-pipeline.md](adr/0003-kafka-flink-clickhouse-iceberg-pipeline.md) | Kafka/Redpanda + Apache Flink + ClickHouse + Apache Iceberg + PostgreSQL HA data platform. |
| [0004-ocsf-event-model-and-cel-sigma-rules.md](adr/0004-ocsf-event-model-and-cel-sigma-rules.md) | OCSF v1.3+ canonical schema and dual non-Turing-complete CEL/Sigma rule engine. |
| [0005-zero-trust-mtls-and-evidence-vault.md](adr/0005-zero-trust-mtls-and-evidence-vault.md) | Short-lived SPIFFE mTLS identity, envelope encryption, and dual-control break-glass Evidence Vault. |
| [0006-os-native-telemetry-and-enforcement.md](adr/0006-os-native-telemetry-and-enforcement.md) | Shared Go runtime over Linux eBPF CO-RE, macOS ESF/NE, and Windows Minifilter/ETW/WFP. |

---

## Root Project Documents

| File | Purpose |
| --- | --- |
| [README.md](../README.md) | Repository overview and quick navigation. |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Contributor workflow, SIG areas, engineering & security review standards. |
| [SECURITY.md](../SECURITY.md) | Vulnerability disclosure policy, SLA targets, and DLP/evidence boundaries. |
| [SUPPORT.md](../SUPPORT.md) | Support expectations, tiers, and issue reporting guidelines. |
| [GOVERNANCE.md](../GOVERNANCE.md) | Maintainer model, SIGs, RFC/ADR process, and release stewardship. |
| [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) | Community standards and enforcement. |

---

## Glossary

- **CEL:** Common Expression Language — deterministic, bounded expression evaluator.
- **CO-RE:** Compile Once – Run Everywhere (Linux eBPF portability using BTF).
- **DEK / CMK:** Data Encryption Key / Customer-Managed Key (envelope encryption).
- **EDM / IDM:** Exact Data Matching (salted hash/Bloom) / Indexed Document Matching (SimHash).
- **ESF / NE:** macOS Endpoint Security Framework / Network Extension.
- **OCSF:** Open Cybersecurity Schema Framework (`v1.3+`).
- **RLS:** PostgreSQL Row-Level Security (tenant isolation).
- **SPIFFE:** Secure Production Identity Framework for Everyone (`spiffe://...` SAN URI).
- **WAL:** Write-Ahead Log (encrypted disk-backed agent buffer).
- **WFP:** Windows Filtering Platform.
- **WORM:** Write Once, Read Many (Object Lock immutable storage).
