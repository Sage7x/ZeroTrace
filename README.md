# ZeroTrace

**Enterprise Multi-Platform Data Loss Prevention (DLP) & Exfiltration Detection Platform**

> Detecting and preventing data exfiltration even when attackers leave no trace.

ZeroTrace unifies **content-aware DLP inspection**, **behavioral process/file/network lineage**, and **distributed cross-host correlation** into one open-source, enterprise-ready platform covering **Linux, macOS, and Windows** endpoints plus a horizontally scalable streaming & lakehouse backend.

> **Project Status:** Pre-implementation **Architecture Baseline v2.0**. This repository currently defines the complete enterprise specification, ADRs, API contract, security model, and operational runbooks.

---

## Core Capabilities

- **Multi-Platform Unified Agent (`zerotrace-agent`):** Shared Go `1.23+` runtime paired with OS-native sensors & inline enforcement:
  - **Linux (`5.15+`):** eBPF CO-RE + `fanotify` + policy-scoped TLS `uprobes`
  - **macOS (`13+`):** Endpoint Security Framework (ESF) + Network Extension
  - **Windows (`10/11`, `Server 2019+`):** Signed Minifilter + ETW + WFP Callout
- **On-Agent Content-Aware DLP:** Streaming `Vectorscan`/`RE2` regex (ReDoS-proof), archive/document unpacking, Luhn/Mod-97/secret validators, Shannon entropy, **EDM** (salted HMAC/Bloom), and **IDM** (SimHash) fingerprinting.
- **Zero-Leakage Evidence Vault:** Telemetry, ClickHouse, Iceberg, and SIEM exports carry **tokenized/masked** matches by default. Optional raw snippets live in a network-isolated, **KMS envelope-encrypted Evidence Vault** with dual-control break-glass access.
- **Distributed Pipeline & Data Lake:** Zero-trust mTLS edge (`zerotrace-ingest`) → **Kafka / Redpanda** → **Apache Flink** cross-host correlation → **ClickHouse** hot OLAP + **Apache Iceberg** lakehouse (WORM Object Lock) + **PostgreSQL 16 HA** (RLS).
- **Enterprise Control Plane:** OpenAPI 3.1 REST + gRPC API, OCSF v1.3+ events, CEL/Sigma signed rule bundles, SSO (OIDC/SAML 2.0), SCIM 2.0, RBAC/ABAC, ring-based fleet rollouts (`Canary → Pilot → GA`), and SIEM/SOAR/webhook integrations.

```mermaid
flowchart LR
    A["Linux / macOS / Windows<br/>zerotrace-agent + DLP + WAL"] -- "gRPC mTLS<br/>(SPIFFE)" --> B["zerotrace-ingest"]
    A -. "Opt-In Encrypted Blobs" .-> V["Evidence Vault<br/>(KMS CMK)"]
    B --> C["Kafka / Redpanda"]
    C --> D["Apache Flink<br/>Cross-Host CEP"]
    D --> E["ClickHouse (Hot)<br/>Iceberg (Cold/WORM)"]
    D --> F["SIEM / SOAR / Webhooks"]
    G["zerotrace-api / Fleet / UI / ztctl"] <--> E
    G -- "Dual-Control Break-Glass" --> V
```

---

## Documentation Index

Start at the **[Documentation Hub](docs/README.md)** for persona-based reading paths and glossary, or jump directly to:

| Area | Documents |
| --- | --- |
| **Product & Architecture** | [PRD](docs/PRD.md) · [TDD](docs/TDD.md) · [ADRs](docs/adr/0001-multi-platform-fleet-architecture.md) · [Supported Platforms](docs/Supported-Platforms.md) |
| **Security & Privacy** | [Threat Model](docs/Threat-Model.md) · [Security & Compliance](docs/Security-Compliance.md) · [SECURITY.md](SECURITY.md) |
| **Operations & Quality** | [Infrastructure & Deployment](docs/Infrastructure-Deployment.md) · [Observability & SLOs](docs/Observability-Monitoring.md) · [DR & IR Runbooks](docs/DR-IR-Runbooks.md) · [QA Test Plan](docs/QA-Test-Plan.md) |
| **Experience & API** | [UI/UX Spec](docs/UI-UX-Spec.md) · [OpenAPI 3.1](docs/openapi.yaml) |
| **Community & Governance** | [Contributing](CONTRIBUTING.md) · [Governance](GOVERNANCE.md) · [Support](SUPPORT.md) · [Code of Conduct](CODE_OF_CONDUCT.md) |

---

## License

Apache License 2.0 — see [LICENSE](LICENSE).
