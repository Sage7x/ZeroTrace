# Support

## Support Tiers

- **Open-Source Community (Current):** Best-effort support via GitHub Issues and Discussions. No commercial SLA is implied by this repository.
- **Enterprise / Commercial Deployments (`Future / Downstream`):** Managed SaaS SLAs (`99.95%` availability, `24x7` SEV-0/1 paging, driver certification assistance, BAA/DPA support) are governed solely by applicable enterprise agreements.

## Where to Get Help

1. **Bugs & feature requests:** Open a GitHub Issue with reproduction steps and version metadata.
2. **Architecture & policy discussions:** Use GitHub Discussions for design questions, rule tuning, and deployment advice.
3. **Security vulnerabilities:** Follow [SECURITY.md](SECURITY.md) — never post exploits or unredacted sensitive data publicly.

## What to Include in a Bug Report

1. ZeroTrace component(s) and version / commit SHA.
2. Deployment topology (Multi-AZ K8s, Air-Gapped, Docker Compose) and endpoint OS/kernel/arch.
3. Sanitized config excerpt and `ztctl diag collect` metadata summary (**remove all secrets, tokens, PII, and raw samples**).
4. Expected vs observed behavior and relevant JSON operational logs.
5. For detection/DLP bugs: anonymized synthetic sample demonstrating the FP/FN (never real customer secrets/PII).

## Current Scope Boundaries

- Pre-implementation **v2.0 Architecture Baseline**; code modules land incrementally per the roadmap in [docs/PRD.md](docs/PRD.md).
- Supported target matrix is defined in [docs/Supported-Platforms.md](docs/Supported-Platforms.md).

## Triage Priority

1. Security & cross-tenant isolation defects
2. Crash/BSOD/panic, data-loss, or acknowledged-alert loss bugs
3. Tier-1 OS collector / driver regressions
4. High false-positive / false-negative DLP & correlation issues
5. Performance regressions, deployment blockers, and docs gaps
