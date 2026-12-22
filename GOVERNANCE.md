# Governance

## Project Model

ZeroTrace is a maintainer-led open-source project governed transparently through Special Interest Groups (SIGs), RFCs, and Architecture Decision Records (ADRs).

## Roles

- **Contributors:** Submit issues, RFCs, docs, tests, rules, and pull requests.
- **Reviewers:** Trusted domain experts with triage and code-review authority in a SIG area.
- **Maintainers:** Own architecture integrity, security boundaries, release signing, and final merge decisions.
- **Security Maintainers:** Hold veto authority over changes affecting cryptography, kernel/driver privilege, DLP privacy boundaries, tenant isolation, or signing infrastructure.

## Special Interest Groups (SIGs)

1. **SIG-Agent:** Go runtime, Linux eBPF CO-RE/`fanotify`, macOS ESF/NE, Windows Minifilter/ETW/WFP, tamper resistance.
2. **SIG-DLP-Detection:** Content-aware DLP engine, EDM/IDM, CEL/Sigma compilers, rule packs, accuracy benchmarks.
3. **SIG-Platform-Data:** Ingestion gateway, Kafka/Redpanda, Flink, ClickHouse, Iceberg, PostgreSQL RLS, API/Fleet, Helm/Terraform.
4. **SIG-Security:** Threat model, Evidence Vault, mTLS/PKI, compliance mappings, fuzzing, SLSA L3 supply chain.

## Decision-Making & RFC/ADR Process

1. **Routine changes:** Single maintainer/reviewer approval (two approvals for `native/` drivers, `crypto/`, `audit/`, multi-tenant isolation, and CI release pipelines).
2. **Material architectural changes:** Require a written RFC / issue discussion and a new or superseding ADR under `docs/adr/`.
3. **Consensus:** Decisions favor lazy consensus with documented tradeoffs; unresolved deadlocks are resolved by maintainer majority vote (with Security Maintainer veto on security regressions).

## Release Stewardship

- All releases are built from protected tags via hermetic CI pipelines with SLSA L3 provenance, SBOMs, and signed artifacts.
- Breaking schema, API, or platform-support changes require advance deprecation notice per [docs/Supported-Platforms.md](docs/Supported-Platforms.md).

## Governance Evolution

Changes to this document require maintainer approval and a clear rationale in the pull request history.
