# ADR 0002: Content-Aware DLP Inspection With Privacy-by-Design Controls

- **Status:** Accepted
- **Date:** 2026-12-22
- **Supersedes:** Original `0002-telemetry-minimization.md` (metadata-only default)
- **Deciders:** ZeroTrace Architecture, Privacy & Security Engineering

## Context

Behavioral metadata alone (process trees, file paths, archive creation, outbound connections) detects many smash-and-grab attacks, but misses high-impact exfiltration where legitimate tools move sensitive content through normal channels: pasting secrets into web apps, uploading misnamed CSVs of customer PAN/SSN data to cloud storage, copying source code to USB media, or sending credentials inside benign HTTP requests.

Enterprise customers require **content-aware Data Loss Prevention (DLP)** as a core capability—not an optional bolt-on—while still meeting strict privacy regulations (GDPR, CCPA/CPRA, HIPAA, PCI-DSS) and minimizing insider-risk exposure from the security tool itself.

## Decision

ZeroTrace will implement a **streaming, on-agent content-aware DLP inspection engine** as a first-class core subsystem, paired with strict privacy-by-design safeguards:

1. **Multi-stage inspection pipeline**: MIME/magic-byte detection → bounded archive/document unpacking (anti-zip-bomb limits) → SIMD multi-pattern matching (`Vectorscan`/`Hyperscan` with `RE2` fallback to prevent ReDoS) → structural validators (Luhn, Mod-97, secret checksums) → entropy & contextual proximity scoring → Exact Data Matching (EDM) & Indexed Document Matching (IDM) via salted cryptographic fingerprints.
2. **Scoped payload inspection**: Policy-scoped inspection covers configured sensitive file operations, archive staging, clipboard/removable-media transfers, and outbound HTTP/TLS/network streams (via OS-native hooks / user-space TLS uprobes / proxy filters where enabled by policy).
3. **Zero-leakage evidence handling**:
   - Raw matched values are **redacted/tokenized by default** in events, alerts, SIEM exports, and operational logs (e.g., `tok_sha256:…` + masked preview `AKIA****MPLE`).
   - Full match snippets or sample artifacts are stored **only** when policy explicitly enables Evidence Capture, and are written exclusively to the tenant-isolated **Evidence Vault** under KMS envelope encryption with dual-control RBAC break-glass access and immutable audit logging.
4. **Hard operational exclusions**: Keystroke logging, continuous screenshots, and arbitrary kernel memory dumps remain permanently prohibited.
5. **Reversible & auditable privacy controls**: Per-path/per-app/per-user exclusions (e.g., healthcare/HR/privileged legal scopes), configurable retention TTLs, and GDPR crypto-shredding via per-tenant/per-subject DEK destruction.

## Rationale

- Performing inspection **on the endpoint** avoids shipping raw corporate files and packet payloads across the network into the data lake, reducing both bandwidth cost and blast radius.
- Separating tokenized telemetry (ClickHouse/Iceberg) from encrypted raw evidence (Evidence Vault) delivers full DLP fidelity without turning the analytics lake into a toxic PII honeypot.
- Enforcing `Vectorscan`/`RE2` guarantees linear-time scanning and eliminates catastrophic backtracking (ReDoS) DoS risks on endpoints.

## Consequences

**Positive**
- High-precision detection of secrets, PII, PCI, PHI, source code, and custom intellectual property across renamed, archived, and encrypted-in-transit channels.
- Strong regulatory alignment (GDPR Art. 25 privacy by design, PCI-DSS scope containment, HIPAA minimum necessary).
- Supports policy-driven Warn/Block enforcement prior to egress.

**Negative / Tradeoffs**
- Higher agent CPU/memory ceiling than metadata-only monitoring (addressed by streaming limits, circuit breakers, and explicit exclusions).
- Requires ongoing curation of classifier libraries, validators, and false-positive benchmarks.
- Adds cryptographic key-management and break-glass workflow complexity for the Evidence Vault.

## Follow-Up

- Maintain DLP classifier accuracy gates (`precision` / `recall`) in [QA-Test-Plan.md](../QA-Test-Plan.md).
- Govern Evidence Vault access and crypto-shredding procedures in [Security-Compliance.md](../Security-Compliance.md).
