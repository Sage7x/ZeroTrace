# ZeroTrace Security & Compliance Architecture

- **Document Status:** Enterprise Design Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22

> **Note:** Compliance mappings describe how ZeroTrace's architecture is **engineered to support** customer audits and certification readiness. ZeroTrace does not claim active third-party certifications until formal audits are completed against production deployments.

---

## 1. Zero-Trust Security Architecture

1. **Identity everywhere:** Every endpoint holds a short-lived X.509 certificate (`TTL <= 7d`) encoding `spiffe://zerotrace.<tenant_id>/agent/<agent_id>`. Every human user authenticates via corporate SSO (OIDC / SAML 2.0) + mandatory MFA. Every microservice authenticates via workload identity (mTLS / SPIFFE / cloud IRSA).
2. **Least privilege & separation of duties:**
   - Core Go agent runtime separated from minimal OS-native sensor shims.
   - Fine-grained **RBAC + ABAC** roles: `Viewer`, `SOC Analyst`, `DLP Engineer`, `Fleet Operator`, `Evidence Approver`, `Tenant Admin`, `Auditor` (read-only audit export), with host-group and environment scoping.
   - **Dual-control (four-eyes)** required for unmasked Evidence Vault access, uninstall-token generation on protected groups, and Ring 2 GA rollouts.
3. **Immutable audit trail:** Every control-plane mutation, policy edit, evidence decryption request, host isolation, and RBAC change writes a signed, **hash-chained audit record** (`prev_hash` + `SHA-256`) exported to WORM Object Lock storage (`Compliance Mode`).

---

## 2. Cryptography & Key Management

| Layer | Standard / Algorithm | Key Storage & Rotation |
| --- | --- | --- |
| **Transport (External & East-West)** | TLS `1.3` only (TLS `1.2` disabled for new cells; AEAD suites only: `TLS_AES_256_GCM_SHA384`, `ChaCha20-Poly1305`) | cert-manager / SPIFFE CA; leaf rotation at 50% TTL (`3.5 d`) |
| **Agent WAL Spool at Rest** | `AES-256-GCM` with per-chunk nonce & integrity tag | OS-sealed key (TPM 2.0 / macOS Keychain / Windows DPAPI+TPM) |
| **Evidence Vault Objects** | Envelope encryption: per-object 256-bit DEK (`AES-256-GCM`, AAD bound to `tenant_id\|agent_id\|alert_id`) wrapped by tenant CMK | AWS KMS / GCP Cloud KMS / Azure Key Vault / HashiCorp Vault Transit (**BYOK / HYOK** supported); annual CMK rotation |
| **Offline Evidence Upload** | `HPKE` (X25519 + HKDF-SHA256 + AES-256-GCM) to tenant public key | Unwrapped only inside KMS-gated Evidence Service |
| **Policy & Rule Bundles** | `Ed25519` / Sigstore Cosign signatures + monotonic `bundle_seq` | HSM/KMS-backed release signing keys; rotated annually & on incident |
| **Webhooks** | `HMAC-SHA256` with timestamp replay protection (`<= 5 min`) | Per-destination CSPRNG secret (`>= 256-bit`) |
| **EDM Fingerprints** | Normalized `HMAC-SHA256` with tenant-unique secret salt | Salt stored exclusively in customer vault / KMS |
| **FIPS 140-3 Readiness** | Go FIPS 140-3 cryptographic module mode + BoringCrypto/OpenSSL FIPS provider build profile | Dedicated `fips` build flavor for federal/regulated customers |

---

## 3. Content-Aware DLP Privacy Engineering

Full content inspection raises legitimate employee-privacy and regulatory obligations. ZeroTrace enforces strict guardrails:

1. **Default redaction/tokenization:** Raw sensitive values never enter Kafka, ClickHouse, Iceberg, operational logs, or SIEM streams. Format-preserving masks (`4111-****-****-1111`) + salted one-way correlation tokens (`zt_tok_…`) satisfy triage and dedupe.
2. **Policy-scoped inspection:** Tenants configure explicit inclusions/exclusions (e.g., exclude HR health folders, privileged legal directories, personal banking domains, password manager vaults).
3. **Purpose-limited Evidence Vault:** Opt-in per rule; bounded snippet window (`<= 64 KB`); configurable TTL (`7–365 d`); automatic expiration unless placed under active **Legal Hold**.
4. **Hard prohibitions:** No keystroke logging, no continuous screenshots, no ambient microphone/camera access, no arbitrary kernel memory dumping.
5. **Data Subject Rights (GDPR / CCPA / CPRA):**
   - **Access/Export:** API/UI exports all records linked to a user/subject identifier.
   - **Right to Erasure:** Automated workflow triggers **crypto-shredding** of subject-linked Evidence Vault DEKs, anonymization of identity fields in ClickHouse/Iceberg (subject to legal-hold override), and auditable completion receipts.
6. **Data Residency:** Regional deployment cells (`US`, `EU`, `UK`, `APAC`, `IN`) pin all telemetry, Iceberg buckets, KMS keys, and backups strictly within the selected jurisdiction.

---

## 4. Multi-Tenant Isolation Model

| Tier | Deployment | Isolation Guarantees |
| --- | --- | --- |
| **Standard Multi-Tenant (SaaS)** | Shared cell | Cryptographic mTLS `tenant_id`, PostgreSQL RLS, ClickHouse row policies, Iceberg prefix partitioning, dedicated per-tenant KMS CMK, logical Kafka quotas |
| **Dedicated Silo / Regulated Tier** | Dedicated K8s namespace/cluster | Dedicated brokers/DBs/buckets, customer-owned VPC peering / PrivateLink, BYOK/HYOK |
| **Self-Hosted / Air-Gapped** | Customer-operated K8s / bare-metal | Zero external phone-home; offline signed bundle & license sync |

---

## 5. Regulatory & Framework Alignment

| Framework | Key Controls | ZeroTrace Architectural Mapping |
| --- | --- | --- |
| **SOC 2 Type II** | CC6 (Access), CC7 (Ops/Monitoring), CC8 (Change Mgmt) | SSO/MFA/RBAC/SCIM, mTLS, immutable hash-chained audit logs, ring rollouts + PR approvals, continuous SLO alerting |
| **ISO/IEC 27001:2022** | A.5.12 (Classification), A.8.12 (DLP), A.8.15 (Logging), A.8.24 (Crypto) | Core content-aware DLP, EDM/IDM classification, OCSF telemetry + WORM logs, TLS 1.3 + KMS envelope encryption |
| **NIST SP 800-53 Rev. 5** | AC, AU, CM, SC, SI families | Dual-control access, tamper-evident audit, signed baseline configs, FIPS crypto build, continuous vuln scanning |
| **PCI-DSS v4.0** | Req. 3 (Protect Stored Data), Req. 4 (Transit), Req. 7/10 (Access/Log) | PAN Luhn+BIN DLP prevents sprawl; tokenization keeps ClickHouse/SIEM **out of CDE scope**; KMS + WORM logs |
| **HIPAA / HITECH** | Minimum Necessary, Encryption, Audit Controls, BAA | Policy-scoped PHI inspection, tokenized telemetry, isolated encrypted Evidence Vault, regional residency, full access audit |
| **GDPR / CCPA / DPDP** | Art. 25 (Privacy by Design), Art. 32 (Security), Art. 17 (Erasure) | On-agent scanning avoids raw data transit, configurable exclusions, retention TTLs, crypto-shredding erasure API |

---

## 6. Software Supply-Chain Security

1. **Build Provenance:** Target **SLSA Level 3** — isolated, ephemeral CI builders, pinned commit SHAs for all actions/dependencies, signed provenance attestations generated automatically.
2. **SBOM & Vulnerability Management:** Every release ships **SPDX** and **CycloneDX** SBOMs; CI runs `govulncheck`, `cargo audit`/native SCA, Trivy/Grype container scans, Semgrep/CodeQL SAST, and Gitleaks secret scanning.
3. **Artifact & Driver Signing:**
   - Container images & CLI/Linux binaries: **Sigstore Cosign** keyless OIDC + Rekor transparency log.
   - macOS packages & SysExt: **Apple Developer ID** + Notarization + Hardened Runtime.
   - Windows binaries & drivers: **EV Code Signing** + **WHQL/HLK** attestation.
4. **Vulnerability SLA Targets:**
   - `Critical` (CVSS `9.0–10.0`): Mitigation/hotfix within `48 h` (patch release `<= 7 d`).
   - `High` (CVSS `7.0–8.9`): Fix within `30 d`.
   - `Medium` (CVSS `4.0–6.9`): Fix within `90 d`.
   - `Low`: Best-effort next minor release.
5. **External Testing:** Annual independent third-party penetration test (agent, drivers, API, tenant isolation) plus continuous bug-bounty/CVD program documented in [SECURITY.md](../SECURITY.md).
