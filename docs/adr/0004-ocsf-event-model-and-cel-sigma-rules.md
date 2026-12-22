# ADR 0004: OCSF v1.3 Event Model and Dual CEL/Sigma Rule Engine

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** ZeroTrace Detection Engineering & Architecture

## Context

Enterprise SOC teams already operate SIEMs, data lakes, and detection pipelines. Inventing a proprietary event format creates mapping debt, while a closed or Turing-complete scripting language for detection rules introduces sandboxing, performance, and reliability hazards on endpoints and stream workers.

## Decision

1. **Canonical Event Schema**: Align all internal normalized events, alerts, and SIEM exports to **OCSF (Open Cybersecurity Schema Framework) v1.3+** classes (e.g., Process Activity `1007`, File System Activity `1001`, Network Activity `4001`, DNS Activity `4003`, HTTP Activity `4002`, Security Finding `2001`, Detection Finding `2004`, Data Security Finding extensions), carried internally as **Protobuf v3** over the wire and serialized as **JSON/Parquet** at rest/export.
2. **Rule & Policy Engine**: Use a **dual, non-Turing-complete, deterministic engine**:
   - **CEL (Common Expression Language)** compiled at bundle load time for fast, type-safe, bounded-execution predicates, DLP policy conditions, allowlists, and enforcement actions on both agents (Go) and stream workers.
   - **Sigma-compatible correlation YAML** compiled ahead of time by the control plane into versioned, signed execution graphs (sequence stages, time windows, thresholds, aggregations) so SOC teams can reuse community and internal detections seamlessly.
3. **Signed Versioned Rule Bundles**: Rules and DLP policies ship as immutable, Ed25519/Sigstore-signed OCI/tar bundles with semantic versions, dry-run/shadow mode flags, and staged ring deployment.

## Rationale

- OCSF eliminates brittle custom parsers for Splunk, Sentinel, Datadog, Elastic, and Security Lake integrations.
- CEL guarantees termination, memory safety, and nanosecond-scale evaluation without dynamic code execution (`eval`/Lua/WASM sandbox overhead) in the hot path.
- Sigma compatibility drastically lowers onboarding friction for enterprise detection engineers.

## Consequences

**Positive**
- Drop-in interoperability with modern enterprise security ecosystems.
- Provably safe rule execution on endpoints and Flink clusters.
- Rules can be linted, unit-tested, backtested against Iceberg history, and promoted safely through rings.

**Negative / Tradeoffs**
- Strict OCSF compliance requires careful schema extensions (`unmapped` or registered `ext_` namespaces) for specialized DLP metadata.
- Complex multi-step detections that cannot be expressed cleanly in CEL/Sigma require built-in native correlation operators maintained in core code.
