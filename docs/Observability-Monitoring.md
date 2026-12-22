# ZeroTrace Observability, Telemetry & SLO Specification

- **Document Status:** Enterprise Design Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22

---

## 1. Strict Telemetry Separation Principle

ZeroTrace maintains an absolute boundary between **platform observability** and **customer security/DLP telemetry**:

| Stream | Contents | Storage / Destination | Sensitive Data Allowed? |
| --- | --- | --- | --- |
| **Platform Observability** | Service CPU/RAM, latencies, Kafka lag, queue depth, collector health, DLP scan duration, error codes | OpenTelemetry → Prometheus/Mimir, Loki, Tempo, Grafana | **Never** (zero filenames, cmdlines, paths, emails, tokens, or payloads) |
| **Security & DLP Telemetry** | Normalized OCSF endpoint events, tokenized DLP findings, alerts, incidents | Kafka → Flink → ClickHouse / Iceberg / SIEM | Tokenized/masked only |
| **Evidence Vault** | Policy-scoped raw DLP match snippets | Isolated encrypted bucket (KMS CMK) | Yes (envelope-encrypted, dual-control gated) |

CI runs automated canary-secret tests asserting that injected fake PANs/AWS keys/SSNs **never** appear in platform logs, metrics labels, or distributed traces.

---

## 2. OpenTelemetry-Native Stack

- **Metrics:** OpenTelemetry SDK → **Prometheus / Grafana Mimir** (high-cardinality label guardrails: never use `agent_id`, `user_id`, or `file_path` as Prometheus labels).
- **Logs:** Structured JSON (`zerotrace.log.v1`) → **Grafana Loki / OpenSearch** with `trace_id`, `span_id`, `service`, `tenant_hash`, `version`, `component`, `error_code`.
- **Traces:** **OpenTelemetry Collector → Grafana Tempo** (`1–5%` head sampling on healthy gRPC/API calls; `100%` tail sampling on errors, latency `> 500 ms`, and break-glass requests).
- **Dashboards & Alerting:** Version-controlled Grafana dashboards + Alertmanager routing to PagerDuty/Slack/Teams.

---

## 3. Core Metrics Catalog

### 3.1 Endpoint Agent Metrics (Reported via Periodic Heartbeat, Aggregated Per Tenant/OS/Version)
- `zt_agent_heartbeat_total{os,arch,version,ring}`
- `zt_agent_cpu_percent{os,version}` / `zt_agent_rss_bytes{os,version}`
- `zt_agent_sensor_status{os,collector,state}` (`healthy`, `degraded`, `failed`)
- `zt_agent_events_dropped_total{collector,reason}` (`ringbuf_full`, `wal_shed`, `quota`)
- `zt_agent_wal_usage_ratio{os}`
- `zt_agent_dlp_scans_total{outcome}` (`clean`, `match`, `timeout`, `bypassed`, `error`)
- `zt_agent_dlp_scan_duration_ms` (histogram)
- `zt_agent_enforce_latency_ms{action}` (histogram: `allow`, `warn`, `block`)
- `zt_agent_hook_fail_open_total{hook}`
- `zt_agent_tamper_events_total{os,type}`
- `zt_agent_bundle_version_info{bundle_seq}` (drift detection)

### 3.2 Edge, Streaming & Data Plane Metrics
- **Edge (`zerotrace-ingest`):** `zt_ingest_rpc_duration_ms`, `zt_ingest_bytes_total`, `zt_ingest_rejected_total{reason}` (`mtls_invalid`, `schema`, `rate_limit`, `tenant_mismatch`), `zt_ingest_active_streams`.
- **Kafka / Redpanda:** Under-replicated partitions, consumer group lag per topic (`zt.telemetry.raw.v1`, `zt.dlp.findings.v1`, `zt.alerts.v1`), ISR shrink events, disk utilization.
- **Apache Flink:** Checkpoint duration & failure count, RocksDB compaction latency, backpressure ratio, watermark lag (`event_time` vs `processing_time`), dedupe drop count.
- **ClickHouse:** Insert batch latency, active merges, parts-per-partition (`> 300` warning), query p99 latency, replication queue lag, disk usage.
- **Iceberg:** Snapshot age, small-file count pending compaction, commit failure count.
- **Evidence Vault & KMS:** Upload latency/errors, KMS decrypt latency/errors, break-glass access count, expired-object deletion count.

### 3.3 Detection Quality Metrics
- `zt_detection_alerts_total{rule_id,severity,action}` (spikes flag FP storms)
- `zt_detection_analyst_disposition_total{rule_id,disposition}` (`true_positive`, `false_positive`, `benign_expected`)
- `zt_dlp_user_override_total{policy_id,justification_category}` (tracks `warn` prompt friction)
- `zt_export_delivery_lag_seconds{integration_type}` & `zt_export_dlq_total`

---

## 4. SLIs, SLOs & Error-Budget Burn Alerts

| Service / Capability | SLI Definition | SLO Target | Monthly Error Budget | Fast Burn Page |
| --- | --- | --- | --- | --- |
| **Ingestion Availability** | Valid mTLS batches accepted (`OK` or valid `RESOURCE_EXHAUSTED` not caused by platform fault) | `99.95%` | `21.6 min` | `> 14.4x` for `5 m` (SEV-1) |
| **Control Plane API** | Non-5xx HTTP/gRPC responses under rate limit | `99.95%` | `21.6 min` | `> 14.4x` for `5 m` (SEV-1) |
| **Alert Delivery Latency** | Event timestamp → queryable alert in ClickHouse/Console (`p99`) | `< 5 s` | `99.9%` windows | `> 10 s` for `10 m` (SEV-2) |
| **Alert Durability** | Acknowledged alerts persisted to Kafka + Iceberg | `99.999%` | `0.43 min` | Any `acks` loss (SEV-0) |
| **Inline Enforcement Latency** | Endpoint sync DLP/policy decision (`p99`) | `< 50 ms` | `99%` heartbeats | `> 100 ms` across `> 5%` ring (SEV-2) |
| **Agent Health Ratio** | Enrolled active hosts with all Tier-1 collectors healthy | `>= 98%` | `2%` fleet | `< 95%` in Ring 0/1 (halt rollout) |
| **SIEM Export Freshness** | Alert creation → delivered to customer webhook/HEC (`p95`) | `< 30 s` | `99.5%` | Lag `> 5 min` (SEV-2) |

*Error-Budget Policy:* When a service exhausts `> 50%` of its monthly error budget, non-security feature launches freeze until reliability actions are landed.

---

## 5. Required Operational Dashboards

1. **Executive Fleet & Posture:** Active hosts by OS, collector coverage %, policy enforcement breakdown (`monitor`/`warn`/`block`), top triggered DLP classifiers, open High/Critical incidents, MTTD/MTTR.
2. **Agent Rollout & Ring Health:** Crash rates, CPU/RAM p50/p95/p99, DLP scan latency, `fail_open` rates, bundle drift comparing Ring 0 vs Ring 1 vs Ring 2.
3. **Ingestion & Streaming Pipeline:** EPS sustained/burst, edge rejections, Kafka lag, Flink checkpointing/backpressure, ClickHouse insert & query latency, Iceberg compaction lag.
4. **DLP Quality & Friction:** Classifier hit rates, analyst TP/FP ratios, `warn`-mode user override rates, top bypassed/circuit-broken paths.
5. **Security, Audit & Evidence Vault:** Failed mTLS/auth spikes, break-glass requests, denied cross-tenant checks, KMS latency, agent tamper alerts, SIEM export DLQ depth.

---

## 6. Diagnostic Bundle (`ztctl diag collect`)

When troubleshooting an endpoint, operators run `ztctl diag collect` (or trigger remotely via Fleet Action). It produces a signed, encrypted tarball containing:
- Agent/sensor versions, OS/kernel/driver metadata, capability check output.
- Redacted effective config (all secrets, tokens, salt references stripped).
- Collector health, WAL usage counters, DLP timing histograms, recent operational JSON logs.
- Optional self-test verification results — **zero user file contents or match values**.
