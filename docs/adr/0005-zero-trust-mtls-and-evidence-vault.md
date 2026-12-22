# ADR 0005: Zero-Trust mTLS Identity and Isolated Evidence Vault

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** ZeroTrace Security & Cryptography Engineering

## Context

ZeroTrace handles exceptionally sensitive assets: privileged endpoint agents across corporate fleets, enterprise DLP policies containing secret/PII fingerprints, and optionally captured raw DLP evidence snippets. Static bearer API keys shared across hosts, unencrypted spools, or flat RBAC access to captured evidence represent unacceptable enterprise risk.

## Decision

1. **Endpoint Identity & Transport**:
   - All agent-to-platform communication uses **gRPC over HTTP/2 with mutual TLS (TLS 1.3)** and short-lived X.509 leaf certificates (`TTL <= 7d`, auto-rotated at 50% lifetime via CSR/EST).
   - Every certificate encodes a SPIFFE-formatted SAN URI: `spiffe://zerotrace.<tenant_id>/agent/<agent_id>`.
   - Initial bootstrap uses single-use, short-lived, scope-bound **enrollment tokens** (or cloud instance identity attestation: AWS IMDSv2/Nitro, GCP GCE identity token, Azure MSI) that are revoked immediately after CSR issuance.
   - Private keys are stored in OS hardware-backed stores where available (Linux TPM 2.0, macOS Secure Enclave/Keychain, Windows TPM/CNG).
2. **Evidence Vault Isolation & Envelope Encryption**:
   - Optional raw DLP evidence blobs are written to a **dedicated, network-isolated object store**—never into Kafka, ClickHouse, or operational logs.
   - Each evidence object is envelope-encrypted with a unique DEK wrapped by a **per-tenant KMS CMK** (AWS KMS, GCP KMS, Azure Key Vault, or HashiCorp Vault Transit; BYOK/HYOK supported).
   - Reading unmasked evidence requires an explicit **break-glass workflow** with `evidence:read_unmasked` permission, mandatory ticket/justification, optional **dual-control approval** (four-eyes principle), time-bound access token (`<= 15m`), and immutable hash-chained audit record.
3. **Human Identity & Auditability**:
   - Enterprise SSO (OIDC / SAML 2.0), SCIM 2.0, MFA enforcement, RBAC + ABAC scoping (tenant, host group, environment), and signed immutable audit logs retained in WORM storage.

## Rationale

- Eliminates long-lived static secrets on endpoints and supports instant per-agent revocation.
- Prevents compromise of analytics dashboards or SIEM forwarding pipelines from exposing raw secrets or PII.
- Satisfies SOC 2 CC6/CC7, ISO 27001 A.9/A.10, PCI-DSS Req. 3/7/10, and HIPAA audit/access controls.

## Consequences

**Positive**
- Strong cryptographic tenant and agent isolation from the network edge to storage.
- Clear regulatory story for GDPR right-to-erasure via crypto-shredding.

**Negative / Tradeoffs**
- Adds PKI/CA lifecycle management (mitigated with automated cert-manager / step-ca / internal CA Helm templates).
- Dual-control workflows introduce deliberate friction during high-urgency investigations (mitigated via break-glass emergency override with immediate SecOps/CISO alert).
