# Security Policy

ZeroTrace processes privileged endpoint signals and content-aware DLP inspection. Security reports are treated with top priority.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

1. Use **GitHub Private Vulnerability Reporting** (Security tab → *Report a vulnerability*) if enabled.
2. Otherwise contact the maintainers privately before any public disclosure (`TBD:` publish dedicated security email + PGP fingerprint prior to v1.0 GA).

Please include affected component/version, OS/kernel/environment, reproduction steps or PoC, potential impact, and any suggested mitigation.

## In-Scope Security Issues

- Privilege escalation, RCE, or memory corruption in `zerotrace-agent`, kernel drivers, SysExt, or file/archive DLP parsers.
- Cross-tenant data exposure in API, Kafka, Flink, ClickHouse, Iceberg, PostgreSQL RLS, or Valkey.
- Unauthorized access, KMS bypass, or leakage from the **Evidence Vault**.
- Raw secret/PII leakage into telemetry, operational logs, traces, or SIEM exports outside configured masking.
- mTLS, SPIFFE identity, SSO/SCIM, RBAC/ABAC, or dual-control break-glass bypasses.
- Supply-chain, signing, update-path, or rollback-protection compromise.
- Reliable agent tamper/evasion bypasses violating documented guarantees.
- ReDoS, zip-bomb, or SSRF vulnerabilities.

## Supported Versions

- **Pre-1.0:** Best-effort security support on `main` and the latest tagged pre-release.
- **Post-1.0 GA:** Latest minor release `N` and previous `N-1` (security backports for critical/high issues).

## Response & Remediation SLA Targets

| Severity (CVSS v3.1) | Initial Ack | Mitigation / Fix Target |
| --- | --- | --- |
| **Critical (`9.0–10.0`)** | `<= 24 h` | Hotfix/mitigation `<= 48 h`; release `<= 7 d` |
| **High (`7.0–8.9`)** | `<= 48 h` | `<= 30 d` |
| **Medium (`4.0–6.9`)** | `<= 5 business days` | `<= 90 d` |
| **Low (`< 4.0`)** | `<= 10 business days` | Next minor release |

## Safe Harbor & Coordinated Disclosure

Good-faith security research conducted on your own test instances/data without harming other users or accessing foreign tenant data is welcomed. Please allow maintainers reasonable time to patch and publish advisories (GHSA + CVE where applicable) before public disclosure.

## Hard Security Boundaries

Even with content-aware DLP enabled, ZeroTrace **must never** perform keystroke logging, continuous screenshots, or arbitrary kernel memory dumps. Any PR proposing to expand data capture beyond documented boundaries in [docs/Security-Compliance.md](docs/Security-Compliance.md) requires formal Threat Model review.
