# ADR 0006: OS-Native Telemetry, DLP Hooks, and Enforcement Adapters

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** ZeroTrace Endpoint Engineering

## Context

Supporting Linux, macOS, and Windows with enterprise-grade detection, content-aware DLP, and optional inline blocking (`monitor`, `warn`, `block`, `contain`) requires deep kernel and OS visibility while avoiding unstable kernel hacks, brittle screen-scraping, or vendor-locked closed APIs.

## Decision

Keep core correlation, DLP scanning, WAL, policy evaluation, and transport logic in a single **Go `1.23+` runtime**, and bind to strictly supported OS-native subsystems via minimal adapter interfaces:

| Platform | Process & Lineage | File, Archive & Media | Network & TLS Egress | Inline Enforcement |
| --- | --- | --- | --- | --- |
| **Linux** (`5.15+`) | eBPF CO-RE (BTF) tracepoints (`sched_process_exec`/`fork`/`exit`); `auditd` fallback | eBPF LSM/kprobes + `fanotify` (`FAN_OPEN_PERM`/`FAN_ACCESS_PERM`); `udev` USB events | eBPF `cgroup/sock_ops`, `tcp_sendmsg`, `udp_sendmsg`, DNS parser; OpenSSL/Go `uprobes` for policy-scoped TLS inspection | eBPF LSM hooks / `fanotify` permission decisions / `tc`+cgroup egress drop |
| **macOS** (`13+`) | Endpoint Security Framework (ESF) System Extension (Swift/C → XPC) | ESF `AUTH_OPEN`/`RENAME`/`UNLINK`, pasteboard/USB hooks, TCC-compliant scopes | Network Extension (`NEFilterDataProvider` + `NETransparentProxyProvider`) | ESF `AUTH_*` deny + NE socket drop + native user prompt (`warn`) |
| **Windows** (`10/11`, `Server 2019+`) | ETW Threat-Intelligence & Kernel-Process providers + Driver callbacks (`PsSetCreateProcessNotifyRoutineEx`) | Signed Kernel **Minifilter** driver (file I/O, staging, USB/MTP) + clipboard API monitor | **WFP** (Windows Filtering Platform) callout driver (TCP/UDP/QUIC) + optional local TLS inspection proxy | Minifilter deny + WFP drop + toast/dialog justification (`warn`) |

## Rationale

- **CO-RE eBPF** eliminates compiling kernel modules per Linux distro/kernel version, eliminating kernel-panic risk associated with out-of-tree DKMs.
- **macOS ESF + Network Extension** is Apple's only supported, notarizable, SIP-safe architecture (kexts are deprecated).
- **Windows Minifilter + ETW + WFP** is Microsoft's supported, WHQL-certifiable model used by tier-1 enterprise EDR/DLP products.
- Shared Go core keeps business logic, DLP parsing, policy evaluation, and transport behavior consistent and testable across platforms.

## Consequences

**Positive**
- Upgrade resilience across OS patch cycles with minimal kernel surface area.
- Native inline blocking without breaking user-space apps or relying on fragile `LD_PRELOAD`/DLL injection.
- Clear privilege separation: small native sensor process/extension feeds a sandboxed/restricted Go runtime over local IPC/XPC/ring buffer.

**Negative / Tradeoffs**
- Requires dedicated OS engineering expertise and signing infrastructure (Apple Developer ID + ESF entitlement + notarization; Windows EV cert + WHQL/HLK).
- Requires strict fail-open / fail-closed policy configuration per hook so adapter faults never brick production hosts.
- On Linux, TLS inspection via `uprobes` requires version-offset maintenance for OpenSSL/BoringSSL/Go TLS and is gated by explicit tenant policy.
