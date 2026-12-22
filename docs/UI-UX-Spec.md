# ZeroTrace UI/UX Specification (Web Console, Endpoint Prompts & CLI)

- **Document Status:** Enterprise Design Baseline (Pre-Implementation)
- **Version:** `2.0.0`
- **Last Updated:** 2026-12-22

---

## 1. Experience Surfaces

ZeroTrace serves four distinct user experiences:
1. **Enterprise Web Console (`zerotrace-ui`)** — React/TypeScript SPA for CISOs, SOC analysts, DLP engineers, fleet operators, and auditors.
2. **Endpoint User Prompts (macOS / Windows)** — Respectful, low-friction native notifications and justification dialogs when DLP `warn` or `block` triggers.
3. **Operator & CI/CD CLI (`ztctl`)** — Automation-friendly JSON/table CLI for policy validation, EDM compilation, diagnostics, rollouts, and air-gapped operations.
4. **Local Agent Diagnostics** — Compact status/self-test output for endpoint engineers debugging installs directly on hosts.

---

## 2. Web Console Information Architecture

```text
ZeroTrace Console
├── Overview                 # Executive posture, MTTD/MTTR, fleet coverage, top exfil channels
├── Incidents & Alerts       # Correlated cross-host cases, SLA timers, triage queue
│   └── Investigation View   # Process→File/DLP→Taint→Network graph + Evidence Vault break-glass
├── Fleet & Rollouts         # Multi-OS inventory (Linux/macOS/Windows), health, Ring 0/1/2 rollouts
├── DLP Studio               # Classifiers, custom rules, live dry-run sandbox, shadow-mode metrics
│   ├── EDM / IDM Datasets   # Salted fingerprint bundle status, expiry, coverage, upload CLI helper
│   └── Policies             # Scope, channels (file/archive/clipboard/USB/egress), monitor/warn/block
├── Detection Rules          # Sigma + CEL bundles, signed version history, Iceberg backtest runner
├── Evidence Vault           # Break-glass approval queue, active time-bound grants, Legal Holds
├── Audit & Compliance       # Immutable hash-chained audit explorer, GDPR erasure, framework reports
└── Settings                 # SSO/SCIM, RBAC/ABAC roles, KMS/BYOK, SIEM/SOAR exports, enrollment tokens
```

---

## 3. Critical Enterprise Workflows

### 3.1 Incident Triage & Lineage Graph
- **Unified Timeline:** Displays correlated events across multiple hosts sorted by UTC (with local-timezone toggle), showing OCSF class badges (`Process`, `File`, `DLP`, `Archive`, `Network`, `USB`, `Clipboard`).
- **Interactive Lineage Graph:** Visualizes `User → Process Tree → Tainted File → Archive → Outbound Destination`, highlighting blocked edges in red and warned edges in amber.
- **Triage Actions:** Assign owner, change status (`new`, `investigating`, `contained`, `resolved`, `false_positive`), isolate/unisolate host (RBAC gated), attach notes/ticket link (Jira/ServiceNow), export sanitized OCSF JSON.

### 3.2 Evidence Vault Dual-Control Break-Glass Flow
1. Analyst views **masked preview** by default (`AKIA****MPLE`, `zt_tok_9f8a…`).
2. Clicking **Request Unmasked Evidence** opens a modal requiring:
   - Linked incident/ticket ID
   - Concise business justification
   - Requested TTL (`5–15 min`, default `15 min`)
3. Request enters `pending_approval` queue; an independent **Evidence Approver** (cannot be the requester) approves or denies with MFA step-up.
4. Once approved, UI renders the decrypted snippet in a **non-persistent, watermarked viewer** (copy/download disabled by default; audited view event emitted on open).
5. Grant auto-expires at TTL; viewer immediately clears memory.

### 3.3 DLP Policy Studio & Live Dry-Run Sandbox
- Split-pane editor combining Sigma/CEL syntax highlighting, live validation (`RE2`/`Vectorscan` safety check rejects backtracking regexes inline), and instant test against pasted **synthetic** sample text or uploaded test fixtures (client-side scan preview when possible—never persisted).
- Displays estimated **shadow-mode impact** across historical telemetry before allowing promotion from `monitor` → `warn` → `block`.
- Enforces **dual-approval confirmation** before flipping any policy covering `> 100` hosts to `block`.

### 3.4 Ring-Based Fleet Rollouts
- Visual funnel comparing **Ring 0 (Canary 1%) → Ring 1 (Pilot 10%) → Ring 2 (GA 100%)** side-by-side on CPU p95, RAM p95, crash rate, `fail_open` rate, and DLP latency.
- One-click **Pause** and **Rollback** buttons persistently pinned on active rollouts.

---

## 4. Endpoint End-User UX (`warn` / `block`)

- **Tone:** Clear, helpful, non-punitive—explains *what* was flagged (classifier category, never raw secrets echoed in screenshots), *why* policy applies, and *what to do next*.
- **`warn` Dialog (Business Justification):**
  - Options: *Cancel Transfer* (default safe action) or *Proceed With Justification* (structured dropdown: Approved Vendor, Customer Request, Internal Backup, False Positive + optional note).
  - Keyboard accessible, dark/light OS-native theme, automatically records override disposition for DLP tuning.
- **`block` Notification:** States destination/channel blocked, policy name, short correlation reference ID for IT helpdesk tickets, and optional *Report False Positive* button.

---

## 5. `ztctl` CLI Specification

Consistent JSON (`--output json|table|yaml`), exit codes (`0` ok, `1` error, `2` validation/policy fail, `3` auth fail, `4` conflict), shell completion, and no interactive prompts when `--non-interactive` is set.

```text
ztctl auth login | status | logout
ztctl agents list | get <id> | isolate <id> | unisolate <id> | revoke <id> | uninstall-token <id>
ztctl fleet rollouts list | create | pause <id> | promote <id> | rollback <id>
ztctl rules validate <dir> | test <dir> | backtest <rule-id> | publish <dir>
ztctl dlp test --policy <file> --input <sample>
ztctl edm compile --input <csv> --salt-env <VAR> --out <bundle.zt>
ztctl edm upload <bundle.zt>
ztctl incidents list | get <id> | resolve <id> --disposition <tp|fp|benign>
ztctl evidence request <evidence_id> --ticket <id> --reason <text>
ztctl audit verify-chain --from <date> --to <date>
ztctl diag collect --out <diag.tar.zst>
ztctl self-test                         # Runs benign synthetic exfil/DLP check on local host
```

---

## 6. Design System & Accessibility

- **Accessibility:** Target **WCAG 2.2 AA** compliance — full keyboard navigation, visible focus rings, ARIA landmarks, `>= 4.5:1` contrast, never convey severity by color alone (always pair color + icon + text label).
- **Theme:** Light & Dark mode support with semantic severity tokens (`Critical`, `High`, `Medium`, `Low`, `Info`) and monospace tabular numerals for hashes, PIDs, timestamps, and metrics.
- **Density:** Comfortable & Compact table modes for SOC analysts triaging high-volume queues; persistent column/filter state synced to URL query parameters for shareable investigation links.
- **Security Hygiene:** Strict Content Security Policy (CSP), zero inline HTML rendering of attacker-controlled filenames/cmdlines/headers, ANSI escape stripping in log/CLI viewers, masked secrets by default everywhere.
