# ZeroTrace Disaster Recovery & Incident Response Runbooks

- **Document Status:** Enterprise Design Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22

---

## 1. Recovery Objectives (RPO / RTO)

| Component | RPO Target | RTO Target | Strategy |
| --- | --- | --- | --- |
| **Acknowledged Alerts & Audit Logs** | **`0`** | `<= 15 min` | Kafka `acks=all` RF=3 + multi-AZ Iceberg WORM sync |
| **Control Plane DB (PostgreSQL HA)** | `<= 5 min` | `<= 15 min` | Sync/async streaming replica + continuous WAL archive PITR |
| **Ingestion & API Tier** | `0` (stateless) | `<= 5 min` | Multi-AZ auto-healing + warm cross-region IaC |
| **ClickHouse Hot Analytics** | `<= 15 min` | `<= 30 min` | Replicated shards + replayable from Kafka (`72h–7d`) / Iceberg |
| **Flink Cross-Host State** | `<= 5 min` | `<= 15 min` | Incremental RocksDB checkpoints on S3/GCS/Azure |
| **Regional Failover (Full Cell)** | `<= 5 min` | `<= 30 min` | Active-passive DR region via Route53/GSLB + agent fallback list |

---

## 2. Severity Matrix & Escalation

| Severity | Definition | Ack SLA | Update Cadence | Primary Roles |
| --- | --- | --- | --- | --- |
| **SEV-0 (Critical Security/Data)** | Confirmed cross-tenant leak, compromised signing key/CA, Evidence Vault breach, or silent fleet-wide outage | `<= 10 min` | Every `15 min` | IC, CISO, SecOps Lead, Legal/DPO, Comms |
| **SEV-1 (Major Outage)** | Ingestion/API outage (`> 5%` errors), bad driver causing crashes/BSOD/panics, acknowledged alert loss | `<= 15 min` | Every `30 min` | IC, Platform Lead, Endpoint Lead, Support |
| **SEV-2 (Degraded)** | Elevated alert latency (`> 10 s`), Kafka/ClickHouse lag, DLP FP storm in one tenant, SIEM export down | `<= 30 min` | Every `2 h` | On-call SRE / Detection Eng |
| **SEV-3 (Minor)** | Single non-critical bug, Ring 0 canary warning, cosmetic UI issue | Next business day | Daily | Owning team |

*On-Call Rotation:* Primary/Secondary SRE, Endpoint Engineer, Security Incident Responder, plus Executive Sponsor for SEV-0/1.

---

## 3. Operational Runbooks

### RB-01: Faulty Agent or Kernel Driver Rollout (Crash / BSOD / Panic)
- **Trigger:** Ring 0/1 crash-loop rate `> 0.5%`, `fail_open` surge, or customer endpoint instability report.
- **Immediate Steps:**
  1. Freeze active rollout immediately via `ztctl fleet rollout pause <rollout_id>`.
  2. Trigger rollback target to last known-good version (`ztctl fleet rollout rollback <rollout_id>`).
  3. On hosts stuck in boot/crash loop, verify watchdog auto-revert activated; if OS-level recovery needed, publish Safe Mode disable instructions (signed driver unload / LaunchDaemon disable / `systemctl mask zerotrace-agent`).
  4. Verify crash rate returns to baseline (`< 0.1%`) across affected OS matrix before resuming postmortem.

### RB-02: DLP False-Positive Storm / User Disruption (`block` or `warn` Surge)
- **Trigger:** `zt_detection_alerts_total` or `zt_dlp_user_override_total` spikes `> 5x` baseline.
- **Immediate Steps:**
  1. Identify offending `rule_id` / `classifier_id` and `bundle_seq` via DLP Quality dashboard.
  2. Demote offending rule from `block`/`warn` to `monitor` (shadow mode) via hot policy patch or roll back to `bundle_seq - 1`.
  3. Push emergency signed bundle; verify adoption across affected tenant (`zt_agent_bundle_version_info`).
  4. Bulk-tag generated FP alerts with disposition `false_positive` to keep MTTD/MTTR metrics accurate.
  5. Add negative test fixture from redacted sample to CI before re-enabling rule.

### RB-03: Agent DLP CPU Spike / ReDoS / Malicious Archive
- **Trigger:** `zt_agent_cpu_percent > 5%` or `zt_agent_dlp_scan_duration_ms` p99 spikes across hosts.
- **Immediate Steps:**
  1. Confirm `Vectorscan`/`RE2` engine active (no unsupported regex path) and inspect `timeout`/`circuit_breaker` counters.
  2. Temporarily lower `max_file_size_mb` or `max_archive_depth`, or add targeted path exclusion for looping workload.
  3. Collect `ztctl diag collect` (metadata/timing only—never raw files).
  4. File parser/fuzz regression ticket with safe reproduction characteristics.

### RB-04: Kafka Lag / Backpressure / Edge `RESOURCE_EXHAUSTED`
- **Trigger:** Consumer lag `> 15 min` on `zt.telemetry.raw.v1` or edge returning elevated `RESOURCE_EXHAUSTED`.
- **Immediate Steps:**
  1. Check downstream health (Flink checkpoints, ClickHouse merges, disk usage) before scaling Kafka blindly.
  2. Confirm whether lag originates from a single noisy tenant → apply temporary per-tenant rate quota cap.
  3. Scale `zerotrace-export` / Flink TaskManagers; remember agents safely buffer inside their `2 GB` encrypted WAL (`shed_order` preserves alerts/tamper events).
  4. Monitor lag burn-down; verify zero DLQ spikes after recovery.

### RB-05: ClickHouse Shard Failure / High Merge Pressure
- **Trigger:** Replication queue lag `> 10 min`, `parts > 300`, or query timeouts.
- **Immediate Steps:**
  1. Verify ClickHouse Keeper quorum and NVMe free space (`> 20%`).
  2. Pause heavy ad-hoc console/compliance queries via query quotas; prioritize alert ingestion.
  3. Replace unhealthy replica node and allow replica sync; if unrecoverable beyond retention, rebuild partition range from **Apache Iceberg**.
  4. Validate query latency p99 and row counts against Kafka offsets.

### RB-06: Agent WAL Disk Exhaustion
- **Trigger:** `zt_agent_wal_usage_ratio > 0.90` on fleet segment.
- **Immediate Steps:**
  1. Verify network/proxy/mTLS reachability to `ingest` endpoints and certificate expiration.
  2. Confirm priority shedding is actively dropping `debug`/`low_telemetry` while keeping alerts/audit/tamper events in reserved 15% ring.
  3. Fix upstream connectivity or raise `max_disk_mb` temporarily on high-throughput servers.

### RB-07: Compromised Endpoint Agent / Tamper Alert
- **Trigger:** `agent.tamper_detected`, unexpected binary hash, or suspicious cert reuse across IPs.
- **Immediate Steps:**
  1. Revoke the agent's mTLS certificate serial immediately via `ztctl agents revoke <agent_id>` (propagates to Valkey CRL within seconds).
  2. Mark host quarantined/untrusted in inventory; trigger external network isolation if authorized by customer SOC.
  3. Preserve last Iceberg/ClickHouse events and Evidence Vault objects under **Legal Hold**.
  4. Re-image host and re-enroll with a fresh hardware-backed keypair and one-time token.

### RB-08: Compromised Control Plane / Signing Key or CA Rotation (SEV-0)
- **Trigger:** Suspected CI/CD compromise, signing key leak, or unauthorized admin session.
- **Immediate Steps:**
  1. Declare **SEV-0**; freeze all deployments and fleet rollouts; revoke suspect SSO/API sessions.
  2. Execute emergency **Root/Intermediate CA or Bundle Signing Key rotation** (pre-staged secondary trust anchor shipped inside agents enables seamless rollover without stranding fleet).
  3. Re-sign verified last-known-good rule bundles and binaries from clean isolated builder.
  4. Audit WORM hash-chained logs for unauthorized policy pushes, uninstall tokens, or Evidence Vault reads; trigger legal/breach notification workflow per contractual SLAs.

### RB-09: Suspected Evidence Vault Unauthorized Access / Breach (SEV-0)
- **Trigger:** Unexpected break-glass event, KMS anomaly, or IAM denial spike on Evidence Vault bucket.
- **Immediate Steps:**
  1. Disable Evidence Vault reader IAM role / break-glass endpoint immediately (keep agent write-only path queued or fail safely).
  2. Preserve CloudTrail/KMS/audit logs under WORM lock; verify hash-chain integrity.
  3. Identify exact `evidence_ref` objects accessed, owning tenants, and approving identities.
  4. Rotate affected tenant KMS grants/CMKs if warranted; notify affected tenant DPOs/CISOs per regulatory deadlines (e.g., GDPR 72h).

### RB-10: Cross-Tenant Isolation Incident (SEV-0)
- **Trigger:** Automated canary check failure or customer report of foreign tenant data visibility.
- **Immediate Steps:**
  1. Take affected API endpoint / query path offline immediately (maintenance response).
  2. Verify scope across PostgreSQL RLS policies, ClickHouse row policies, Kafka routing, and cache keys (`zt:<tenant_id>:*`).
  3. Invalidate Valkey caches and active JWTs if cache poisoning suspected.
  4. Preserve forensic query logs, ship root-cause fix with permanent regression test, execute regulatory/customer notifications.

---

## 4. Backup, Restore & DR Drills

- **PostgreSQL:** Continuous WAL archiving + daily encrypted base snapshots (`35 d` retention, cross-region replicated).
- **Iceberg & Evidence Vault:** Cross-region replication (subject to data-residency contract; otherwise multi-AZ within jurisdiction) + Object Lock (`Compliance Mode` for audit logs).
- **Secrets/KMS:** Key policies backed by versioned IaC; break-glass recovery shards held offline under M-of-N quorum.
- **Scheduled Drills:**
  - *Quarterly:* PostgreSQL PITR restore + ClickHouse partition rebuild from Iceberg.
  - *Semi-Annual:* Full regional cell failover drill validating `RPO <= 5 min` and `RTO <= 30 min`.
  - *Annual:* Signing-key rotation tabletop + SEV-0 breach simulation.

---

## 5. Blameless Postmortem Template

Every SEV-0, SEV-1, and recurring SEV-2 requires a published postmortem within `5 business days`:

1. **Incident Summary:** Severity, duration, affected tenants/OS/services, customer impact.
2. **Timeline (UTC):** Detection, triage, mitigations, resolution, communications.
3. **Root Cause & Contributing Factors:** Technical + process (no individual blame).
4. **What Worked / What Didn't:** Detection speed, dashboards, runbook accuracy, rollback safety.
5. **Action Items:** Owner, priority, measurable prevention/detection fix, target date.
