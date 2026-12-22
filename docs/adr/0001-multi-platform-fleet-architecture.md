# ADR 0001: Multi-Platform Fleet Architecture From Day One

- **Status:** Accepted
- **Date:** 2026-12-22
- **Supersedes:** Original `0001-mvp-local-correlation.md` (local-only Linux MVP)
- **Deciders:** ZeroTrace Architecture & Security Engineering

## Context

Enterprise data exfiltration does not stop at a single Linux server. Regulated organizations operate heterogeneous fleets across Linux cloud/production workloads, macOS developer laptops, and Windows corporate endpoints. Attackers routinely pivot from a developer workstation to staging infrastructure, collect sensitive data, and exfiltrate via SaaS, encrypted tunnels, or removable media.

A local-only single-OS agent cannot provide cross-host correlation, centralized policy governance, unified DLP management, fleet-wide incident response, or audit-grade retention. Designing these as an afterthought forces breaking changes to event schemas, agent identities, transport protocols, and rule engines.

## Decision

ZeroTrace will be architected from day one as a **multi-platform fleet platform** composed of:

1. **Unified endpoint agent (`zerotrace-agent`)**: A shared Go `1.23+` runtime core paired with thin OS-native telemetry, DLP, and enforcement adapters for **Linux**, **macOS**, and **Windows**.
2. **Zero-trust ingestion edge (`zerotrace-ingest`)**: Stateless gRPC/HTTP2 mTLS gateway accepting compressed Protobuf batches from enrolled endpoints.
3. **Distributed streaming and lakehouse backend**: Kafka/Redpanda event backbone, stateful stream correlation, ClickHouse hot OLAP store, Apache Iceberg warm/cold lakehouse on object storage, PostgreSQL HA control store, and an isolated Evidence Vault.
4. **Central control plane (`zerotrace-api`, `zerotrace-fleet`, `zerotrace-ui`, `ztctl`)**: Multi-tenant policy orchestration, ring-based rollouts, RBAC/SSO/SCIM, case management, and SIEM/SOAR integration.

Single-node / air-gapped evaluation remains supported via a packaged Docker Compose deployment reusing the exact same contracts and binaries.

## Rationale

- Locks tenant identity, host lineage, agent enrollment, and schema contracts before implementation begins.
- Enables cross-host and low-and-slow correlation (multi-day windows) alongside sub-second local detection.
- Supports enterprise deployment realities: mixed OS fleets, offline/intermittent endpoints (via durable on-agent WAL), regulated retention, and centralized compliance auditing.

## Consequences

**Positive**
- Consistent detection, DLP, and enforcement posture across Linux, macOS, and Windows.
- Clean horizontal scaling path (reference cell target: `100,000` endpoints).
- Unified OCSF-aligned telemetry simplifies SIEM/SOAR and auditor workflows.

**Negative / Tradeoffs**
- Higher initial engineering complexity (platform-specific drivers/extensions, signing/notarization pipelines, distributed backend operations).
- Requires strict resource and cost governance (compression, tiering, backpressure shedding) from day one.
- Stricter release engineering gates due to kernel/system-extension risk across three operating systems.

## Follow-Up

- Maintain platform-specific adapter boundaries defined in [ADR 0006](0006-os-native-telemetry-and-enforcement.md).
- Track cell sizing and operational runbooks in [TDD.md](../TDD.md) and [Infrastructure-Deployment.md](../Infrastructure-Deployment.md).
