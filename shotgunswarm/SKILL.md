---
name: shotgunswarm
description: "Swarm a codebase with cheap read-only scouts and return verified improvements. Use when the user says shotgunswarm or asks for a seed-driven parallel audit."
---

# Shotgunswarm

Take the seeds below and any the user pasted or attached. Group the ones that fit the target into parallel lenses and swarm them with cheap read-only scouts.
Drop false positives and return a ranked list of concrete improvement proposals.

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

## How to run

### 1. Glance

Use 1–2 commands to look at the top-level layout or README. Default the target to the current directory.
Start with all seeds plus any additions. Drop only individual seeds that clearly do not apply, such as
coyote time or hitstop on a backend API. Narrow the set only if the user says `only ...`.
Merge overlaps into 5–10 focused lenses that name real parts of the stack.

### 2. Swarm cheap scouts

Dispatch every lens in one parallel turn before waiting for results. Select a cheap, fast model explicitly.

- **T3.** When `delegate_task` is available, use it for the swarm. Check `orchestrator_capabilities` once before
  the first delegation and use any known repo routing from `models.toml`. Call `delegate_task` in async mode for
  each lens with the cheapest capable provider and model set explicitly in `target`, such as DeepSeek Flash,
  Flash, or Haiku. Keep the parent Sol or Opus model for coordination or verification.
- **Claude Code.** Use parallel `Agent` calls with `model: "haiku"`.
- **Other harnesses.** Use parallel read-only subagents on the lightest available model, such as Flash Lite, Flash, or mini.

If the harness cannot dispatch cheap scouts, report the missing coverage. Keep frontier models for verification.
Give each scout the target path and one lens. Use this brief.

- Read current files directly. Keep the target read-only and run no builds or tests.
- Cite exact `path:line` and describe the reachable failure or concrete cost.
- Skip what's already solid and drop generic advice.
- Return short P0/P1/P2 findings with concrete fixes. Return no findings when nothing holds up.

### 3. Verify before proposing

Send the top P0/P1/P2 claims to 1–2 independent frontier verifiers, or check the citations yourself if the list is small.
Read the current code and its guards without running builds or tests. Drop false positives, duplicates and already-solved items. Recheck severity.

### 4. Report

Return the verified proposals in chat, ranked by impact relative to effort. For each, give `path:line`, the problem and a concrete fix.
Stop read-only unless the user asks to act or run `$gavel`.
