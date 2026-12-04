---
name: shotgunswarm
description: "Swarm a codebase with cheap read-only scouts and return verified improvements. Use when the user says shotgunswarm or asks for a seed-driven parallel audit."
---

1. Glance at the target, defaulting to the current directory. Use the seeds below plus any user additions, drop irrelevant seeds, and honor explicit limits.
2. Group the seeds into 5–10 focused lenses and launch all scouts in parallel on fast, cheap models.
3. Keep the audit read-only. Read current files without builds or tests. Scouts return short P0/P1/P2 findings with `path:line` and concrete fixes.
4. Have one or two independent reviewers use a stronger model to check the code, or verify a short list yourself. Drop false positives, duplicates, and resolved issues.
5. Rank verified proposals by impact and effort. Report `path:line`, the problem, and the fix in chat. Stop unless asked to act or run `$gavel`.

## Seeds

- **Backend & architecture.** Effect TS, capabilities and context layers, composable primitives, audit logs, local-first,
  durable state, Cloudflare Durable Objects, feature flags, observability, event sourcing, authn vs authz,
  chaos engineering, anomaly detection, PII and secret redaction, schema versioning, batching DB queries,
  NSA CNSA Suite 2.0 and modern cryptography, explicit state machines, durable workflow orchestration,
  preemptive pluralization, control plane vs data plane, I/O-bound vs compute-bound work.
- **Invariants & TigerStyle.** Liveness, deadlock freedom, linearizability, idempotency, fencing,
  vacuously true tests, verifiers and CI gates, explicit upper bounds on loops, queues, retries, buffers and allocations,
  paired positive- and negative-space assertions, compile-time assertions, split compound conditions and explicit `else` branches,
  units in names and fixed-width types, no unbounded recursion, preallocated hot paths, fail-closed backpressure,
  small readable functions, deterministic simulation and state-invariant checks.
- **UX, DX & feel.** Perceived latency, optimistic UI, graceful degradation, progressive disclosure, information scent,
  error recovery and diagnostics, coyote time, hitstop, impact frames, input buffering, client-side prediction and reconciliation,
  degradation under high RTT, packet loss or FPS drops.
