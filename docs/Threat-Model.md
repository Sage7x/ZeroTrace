# ZeroTrace Enterprise Threat Model

- **Document Status:** Enterprise Design Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22
- **Methodology:** STRIDE + MITRE ATT&CK (Collection, Exfiltration, Defense Evasion) + Supply-Chain Analysis

---

## 1. System Data Flow & Trust Boundaries

```mermaid
flowchart LR
    subgraph TB1["Trust Boundary 1: Monitored Host (Untrusted Workloads)"]
        USR["Users / Processes / Attackers"]
        SEN["Native Sensor / Drivers<br/>(Privileged)"]
        AGT["zerotrace-agent Core<br/>(Sandboxed Go + DLP + WAL)"]
    end

    subgraph TB2["Trust Boundary 2: Edge / DMZ"]
        ING["L7 LB + zerotrace-ingest<br/>(mTLS + SPIFFE + Quotas)"]
    end

    subgraph TB3["Trust Boundary 3: Streaming & Multi-Tenant Data Plane"]
        KF["Kafka / Redpanda"]
        FL["Flink Correlator"]
        CH["ClickHouse & Iceberg"]
        PG["PostgreSQL HA (RLS)"]
    end

    subgraph TB4["Trust Boundary 4: Isolated Evidence Vault"]
        EV["Evidence Vault Object Store<br/>(Per-Tenant KMS CMK)"]
    end

    subgraph TB5["Trust Boundary 5: Control Plane & Operators"]
        API["zerotrace-api / Fleet<br/>(OIDC/SAML, RBAC/ABAC)"]
        ADM["Admins / SOC / Auditors"]
    end

    USR --> SEN
    SEN -- "Local IPC / RingBuf" --> AGT
    AGT -- "gRPC mTLS (TLS 1.3)" --> ING
    AGT -. "HPKE/DEK Ciphertext PUT" .-> EV
    ING --> KF --> FL --> CH
    FL --> PG
    ADM -- "SSO + MFA + HTTPS" --> API
    API --> PG & CH
    API -- "Dual-Control Break-Glass" --> EV
```

---

## 2. Protected Assets

| Asset | Confidentiality | Integrity | Availability | Notes |
| --- | --- | --- | --- | --- |
| Raw DLP Evidence Vault blobs | **Critical** | Critical | High | Contains captured PII/PCI/secrets snippets; strictly isolated |
| Cryptographic keys (CA, signing, KMS DEKs/CMKs) | **Critical** | Critical | Critical | Root of trust for mTLS, signed bundles, and evidence |
| Tenant telemetry, alerts & audit logs | High | **Critical** | High | Forensic record; tampering hides breaches |
| Detection rule / DLP / EDM-IDM bundles | High | **Critical** | High | Unsigned/poisoned bundle could disable detection or deploy DoS |
| Agent binary, drivers & system extensions | Low | **Critical** | High | Kernel-level execution across entire fleet |
| Customer PII/IP on monitored endpoints | **Critical** | High | High | Must never be corrupted or leaked by the DLP scanner |

---

## 3. Threat Actors

1. **External attacker with endpoint RCE / local admin** — attempts to tamper with, blind, or bypass the agent while exfiltrating data.
2. **Malicious insider / compromised employee** — uses authorized apps, renames/encrypts files, pastes secrets to browser SaaS, or abuses console/evidence access.
3. **Cross-tenant attacker (SaaS / shared control plane)** — attempts to spoof tenant identity, poison Kafka topics, or bypass RLS/ClickHouse isolation.
4. **Hostile content / payload sender** — crafts malicious archives (zip bombs), malformed PDFs/OOXML, or ReDoS strings to crash/compromise the DLP engine.
5. **Network adversary (MitM / rogue proxy)** — intercepts agent-to-cloud traffic, attempts cert downgrade, replay, or forged fleet commands.
6. **Supply-chain adversary** — targets CI/CD, third-party dependencies, signing keys, or update pipelines.

---

## 4. STRIDE & Attack-Surface Threat Register

| ID | Surface | Threat (STRIDE) | Impact | Mitigation Controls |
| --- | --- | --- | --- | --- |
| `T-01` | Endpoint Agent | **Tampering / Evasion:** Local admin kills agent, unloads driver, deletes WAL, or downgrades policy bundle | Critical | Authenticated uninstall token, kernel self-protection callbacks, watchdog restart, monotonic `bundle_seq` signature check, instant `agent.tamper_detected` fast-path alert |
| `T-02` | Endpoint Agent | **Exfiltration Evasion:** Encrypted/passworded archive, renamed extension, living-off-the-land (`curl`, `rclone`, PowerShell), chunked drip | High | Magic-byte sniffing (ignores extension), inode/process taint tracking, TLS/HTTP egress DLP where enabled, entropy alerts on opaque archives + cross-host Flink low-and-slow windows |
| `T-03` | DLP Engine | **DoS / RCE (Parser Exploits & Zip Bombs):** Crafted PDF/OOXML/7z exploits parser or exhausts RAM/CPU | Critical | Memory-safe Go parsers where possible; sandboxed low-priv worker with seccomp/JobObject hard limits; max depth (`3`), ratio (`100:1`), size (`50 MB`), timeout (`250 ms`/`2 s`); continuous OSS-Fuzz |
| `T-04` | DLP Engine | **DoS (ReDoS):** Tenant custom regex triggers exponential backtracking on endpoints | High | Compile-time rejection of backtracking constructs; strictly `Vectorscan`/`Hyperscan` SIMD + `RE2` fallback (guaranteed linear time) |
| `T-05` | Agent Privacy | **Information Disclosure:** Raw secrets/PII leak into ClickHouse, SIEM, or debug logs | Critical | Default tokenization/masking before emitting any event; automated CI leak tests checking logs/OCSF output for canary secrets; raw capture isolated to Evidence Vault |
| `T-06` | Edge / Transport | **Spoofing / MitM / Replay:** Forged agent submits fake telemetry or replays old telemetry | High | TLS 1.3 mTLS, SPIFFE SAN identity verification, short-lived certs (`<= 7d`) in TPM/Secure Enclave, server rejects mismatched `tenant_id`, event ID dedupe |
| `T-07` | Edge / Pipeline | **DoS (Telemetry Flood):** Compromised host or runaway loop floods gateway/Kafka | High | Per-agent & per-tenant token buckets, `4 MB` max batch, gRPC `RESOURCE_EXHAUSTED` with jittered backoff, Flink backpressure isolation, per-tenant Kafka quotas |
| `T-08` | Data Plane | **Cross-Tenant Elevation / Leakage:** Bug in SQL/API exposes another tenant's alerts or evidence | Critical | Immutable `tenant_id` from verified JWT/mTLS; mandatory PostgreSQL RLS; ClickHouse row policies; Iceberg prefix isolation; automated cross-tenant negative test suite |
| `T-09` | Evidence Vault | **Insider Abuse / Repudiation:** Rogue SOC analyst downloads unmasked secrets/PII silently | Critical | Network-isolated bucket, per-tenant KMS CMK, `evidence:read_unmasked` RBAC, mandatory ticket + justification, dual-control approval, `<= 15 m` pre-signed URLs, WORM hash-chained audit logs |
| `T-10` | Fleet Orchestrator | **Escalation / Mass Outage:** Compromised operator account pushes malicious `block` policy or bad driver to 100% of fleet | Critical | Dual-approval for Ring 2 GA rollouts and `contain`/`block` policy flips; signed policy bundles; ring canary soak + auto-rollback; emergency fleet kill-switch |
| `T-11` | API / Webhooks | **SSRF / Log Injection / XSS:** Attacker supplies internal URL for webhook or injects markup/ANSI into filename/cmdline | High | Outbound webhook egress allowlist blocking RFC1918/link-local/metadata (`169.254.169.254`); strict CSP & output escaping in React console; JSON-escaped structured logs |
| `T-12` | Supply Chain | **Tampering:** Compromised CI runner or dependency injects backdoor into agent/drivers | Critical | SLSA Level 3 hermetic builds, pinned dependencies + `govulncheck`/Dependabot/OpenSSF Scorecard, signed Cosign/EV/WHQL/notarized artifacts, SBOMs, two-person PR review on signing/driver paths |
| `T-13` | TLS Inspection | **Information Disclosure / App Breakage:** Misconfigured TLS proxy decrypts banking/health traffic or weakens TLS validation | High | Explicit opt-in policy, strict domain bypass categories (healthcare, banking, pinned apps), upstream cert verification preserved (never skip TLS verify), root CA scoped via MDM/GPO |

---

## 5. Residual Risks & Honest Limitations

1. **Kernel-level rootkit / firmware attacker:** A fully privileged kernel adversary (Ring 0 / hypervisor) can subvert user-space and kernel sensors alike. Mitigation: remote attestation hooks (TPM), heartbeat gap alerting, and out-of-band cloud/network telemetry correlation.
2. **Encrypted, password-protected payloads with external key exchange:** Content inside strong user-encrypted archives cannot be scanned directly. Mitigation: behavioral taint tracking + archive entropy + outbound destination risk rules flag the transfer for investigation.
3. **Out-of-band physical exfiltration:** Photographing a screen with a mobile phone cannot be prevented by endpoint software (screen watermarking is outside current scope).
4. **Zero-day OS parser/driver bugs:** Kernel drivers expand attack surface; mitigated via minimal driver surface, WHQL/Apple verification, ring rollouts, and continuous fuzzing.

---

## 6. Security Review Triggers

A mandatory threat-model review is required before merging changes that:
- Add or modify a kernel driver, eBPF program, ESF/NE hook, or Linux capability.
- Introduce a new file parser, archive unpacker, or DLP matcher backend.
- Alter TLS inspection, Evidence Vault access controls, KMS wrapping, or crypto primitives.
- Change multi-tenant isolation logic (mTLS claims, Kafka routing, RLS, ClickHouse/Iceberg policies).
- Modify signing keys, CI/CD release workflows, or fleet rollout gates.
