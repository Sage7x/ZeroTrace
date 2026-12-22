# Contributing to ZeroTrace

ZeroTrace is an open-source, enterprise-grade multi-platform DLP and exfiltration detection platform. Thank you for helping build it.

## Before You Start

1. Read [README.md](README.md) and the [Documentation Hub](docs/README.md).
2. Read [docs/PRD.md](docs/PRD.md), [docs/TDD.md](docs/TDD.md), and the relevant ADRs under `docs/adr/` before proposing architectural changes.
3. Read [SECURITY.md](SECURITY.md) before discussing vulnerabilities, parser exploits, or bypasses publicly.

## Contribution Areas (SIGs)

| SIG / Area | Scope |
| --- | --- |
| **Endpoint Agents** | Go core runtime, Linux eBPF CO-RE/`fanotify`, macOS ESF/NE, Windows Minifilter/ETW/WFP, WAL |
| **DLP & Detection** | `Vectorscan`/`RE2` engine, unpackers, validators, EDM/IDM, CEL/Sigma rules & benchmark corpus |
| **Platform & Data** | `zerotrace-ingest`, Kafka/Flink, ClickHouse, Iceberg, PostgreSQL RLS, `zerotrace-api`/Fleet |
| **Console & DX** | React/TypeScript UI (`zerotrace-ui`), accessibility, `ztctl` CLI, Helm/Terraform/Compose |
| **Security & Reliability** | Threat modeling, fuzzing, tenant isolation tests, supply-chain hardening, runbooks |

## Workflow

1. Open an issue or RFC before major schema, kernel/driver, cryptography, or DLP-scope changes.
2. Material architecture changes require an ADR in `docs/adr/`.
3. Keep PRs focused, well-scoped, and signed off (`git commit -s` / DCO recommended).
4. Include unit/integration tests and update affected docs/OpenAPI specs in the same PR.

## Engineering & Security Standards

1. **Zero-leakage by default:** Never log or emit raw matched secrets/PII outside the isolated, envelope-encrypted Evidence Vault path.
2. **Linear-time DLP only:** All pattern rules must compile under `Vectorscan` or `RE2` — backtracking regexes are rejected.
3. **Tenant isolation:** Every query, topic key, cache key, and API handler must enforce verified `tenant_id` boundaries.
4. **Safe OS hooks:** Kernel/extension changes require explicit `fail_open`/`fail_closed` behavior, resource caps, and OS-matrix test plans.
5. **Backward compatibility:** Protobuf schemas must pass `BACKWARD_TRANSITIVE`; REST changes must match [docs/openapi.yaml](docs/openapi.yaml).
6. **Rule PRs:** Require `>= 2` positive, `>= 2` negative, and evasion test fixtures.

## Review Priorities

Correctness → Security & Privacy Boundaries → Tenant Isolation → Performance & Fail-Open Safety → Detection Quality → Maintainability.
