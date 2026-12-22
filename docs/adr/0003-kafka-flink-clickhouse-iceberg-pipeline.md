# ADR 0003: Kafka, Flink, ClickHouse, and Apache Iceberg Data Platform

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** ZeroTrace Platform & Data Engineering

## Context

A `100,000`-endpoint enterprise cell generates on the order of `150,000` sustained events/sec (`500,000` peak burst) and `~5 TB/day` of compressed telemetry, DLP findings, alerts, and audit events. Analytical workloads span three incompatible access patterns:

1. **Real-time stateful correlation** (sub-second to multi-day sliding windows across hosts).
2. **Interactive hot investigation** (sub-second aggregations and drill-downs over 30–90 days).
3. **Immutable long-term compliance storage** (1–7 years, cost-efficient columnar scans, WORM audit guarantees).

No single datastore optimizes all three patterns reliably at enterprise scale.

## Decision

ZeroTrace adopts a decoupled streaming and lakehouse architecture:

1. **Event Backbone**: **Apache Kafka** (or wire-compatible **Redpanda** for reduced ops footprint in self-hosted cells), Protobuf-encoded, Zstd-compressed, RF=3, `acks=all`, partitioned by `(tenant_id, host_id)` with Schema Registry compatibility enforcement (`BACKWARD_TRANSITIVE`).
2. **Stream Processing**: **Apache Flink** (managed checkpointing to object storage, RocksDB state backend) for cross-host correlation, enrichment, identity/asset joins, risk scoring, deduplication, and alert materialization.
3. **Hot OLAP Store**: **ClickHouse** cluster (sharded + replicated) for 30–90 day interactive alert, DLP finding, and telemetry queries with tenant-prefixed sorting keys.
4. **Warm/Cold Lakehouse**: **Apache Iceberg** tables on S3-compatible object storage (Parquet + Zstd) for 1–7 year retention, automated compaction, time travel, legal holds, and WORM Object Lock for audit logs.
5. **Control & Metadata Store**: **PostgreSQL 16+ HA** (CloudNativePG/Patroni) with Row-Level Security (RLS) for tenants, policies, inventory, incidents, RBAC, and hash-chained audit metadata.
6. **Cache & Ephemeral State**: **Valkey** (Redis-compatible) cluster for revocation lists, rate limiting, presence, and policy ETags.

## Rationale

- Strict decoupling lets ingestion absorb ClickHouse maintenance or Flink job upgrades without dropping endpoint events.
- Iceberg eliminates vendor lock-in for long-term archives and lets enterprise customers query ZeroTrace data directly via Trino/Spark/Athena/Snowflake.
- ClickHouse delivers order-of-magnitude better ingestion throughput and compression than inverted-index-only search clusters for structured security telemetry.

## Consequences

**Positive**
- Linear horizontal scaling for ingestion, correlation, and analytics independently.
- Clear replayability from Kafka (72h–7d) and Iceberg (years) for rule backtesting and incident forensics.
- Predictable multi-tier storage economics.

**Negative / Tradeoffs**
- Operating multiple distributed stateful systems increases SRE complexity for self-hosted deployments.
- Requires disciplined schema evolution, compaction, and tenant-isolation testing.
- Mitigated in small/PoC installs via the single-node Docker Compose profile (Redpanda + ClickHouse single-node + MinIO + PostgreSQL).

## Follow-Up

- Validate sustained ingestion and failover SLOs in [QA-Test-Plan.md](../QA-Test-Plan.md) and [DR-IR-Runbooks.md](../DR-IR-Runbooks.md).
