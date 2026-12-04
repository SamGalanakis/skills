# Seed packs

Choose a pack that fits the target, or mix the groups that apply. Use the questions to inspect actual code paths. A term that cannot name a project mechanism can be dropped.

## Backend & Distributed Systems

This pack riffs on swyx's magic-words list.

| Seeds | What to look for |
| --- | --- |
| Capabilities, effects, context layers | Where does a caller get authority or access to IO? Trace which context data crosses the boundary and which layer owns the effect. |
| Secret and PII redaction, authentication, authorization, audit log | Follow a normal request through identity, permission checks, logs, traces, and error reporting. Check whether each entry point applies the same policy and whether the audit trail records the actor and action. |
| Modern cryptography, CNSA 2.0 boundaries | Identify who owns algorithm selection, key lifecycle, and version negotiation. Establish what policy actually applies before proposing changes. |
| Control plane vs. data plane, IO vs. compute, preemptive pluralization, feature flags | Check whether admin work or blocking IO can stall user work. Find which supposedly single accounts, workers, or regions already need distinct identities, and who owns flag rollout and removal. |
| Durable state, schema versioning, query batching, local-first | Trace reads and writes across upgrades, retries, and offline edits. Find the schema owner, query fan-out, and which state wins on reconnect. |
| Explicit state machines, durable workflows, event sourcing | Name who commits each transition. Check what happens after interruption, replay, or duplicate delivery and how derived views are rebuilt. |
| Observability, anomaly detection, chaos engineering | Follow one failure from the source through existing telemetry and alerts. Read the existing fault-injection coverage and identify what would be visible if a named dependency failed. |

## Invariants & Formal Hygiene

| Seeds | What to look for |
| --- | --- |
| Liveness, deadlock freedom | Find who can make progress when a task waits, which resources it holds, and who can wake or cancel it. |
| Linearizability, idempotency, fencing | Find the instant a write takes effect, who owns the retry key, and where stale owners are refused. Trace one competing write or repeated delivery. |
| Vacuously true checks, tests, and CI gates | Check whether the asserted path runs. Look for an empty selection, a filtered case, an early return, or an oracle that computes its answer from the same implementation. |
| Backpressure | Follow a producer that outruns its consumer. Find where work queues, what bounds it, and what the caller sees at the limit. |

## TigerStyle

Use TigerBeetle's systems-engineering discipline where the target needs predictable resource use and explicit invariants. [TigerStyle guide](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) · [Deterministic simulation](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/internals/vopr.md)

| Seeds | What to look for |
| --- | --- |
| Explicit upper bounds, NASA Power of Ten | Find the enforced upper bound on every loop, queue, retry sequence, and buffer in the scoped path. For a deliberate event loop, find the bound on work per iteration. Check what happens when each limit is reached. |
| Paired assertions, positive and negative space, static assertions | Trace the same invariant on both sides of a boundary, such as a write and a later read. Check the valid and forbidden cases. Find relationships between constants or layout sizes that could be asserted at compile time. |
| Simple conditions, explicit `else` branches | Find compound conditions or assertions that hide which case failed. Check whether each branch handles or asserts the complementary case. |
| Fixed-width types, units in names | Trace sizes, durations, counts, and limits through their declarations and conversions. Look for unitless names and platform-sized types such as bare `usize` in serialized fields or limits. |
| No unbounded recursion, static or preallocated hot paths | Follow direct and indirect recursion to see what bounds depth. Trace hot-path allocation back to initialization or a fixed-capacity pool, including behavior when capacity runs out. |
| Strict backpressure | Follow a producer past capacity. Look for explicit blocking or rejection that reaches the caller, silent drops, or queues that can grow without bound. |
| Small, readable functions | Find a function whose length or mixed responsibilities hide a state transition or resource owner. Name the local change that would make the flow easier to check. |
| Deterministic simulation, state invariants | Read how clocks, network, disk, and randomness can be controlled. Find the seed and commit needed to replay a run, the state invariants the checkers enforce, and one important transition they miss. |

## UX, DX & Perceived Quality

| Seeds | What to look for |
| --- | --- |
| Perceived latency, optimistic UI | Trace one user action to its first visible response. Find pending, success, and rollback paths, including out-of-order replies. |
| Graceful degradation, error recovery | Follow a slow or unavailable dependency through what the user sees, which work survives, and what retry or undo would do. |
| Progressive disclosure, information scent | Trace a real task from its entry point to completion. Check whether labels predict the next step and whether secondary choices get in the way. |
| Diagnostics, recovery instructions | Compare how the UI, CLI, or API explains the same failure. Check whether the person can identify the bad input, find the relevant documentation, and recover. |

## Game Feel & Realtime Kinesthetics

| Seeds | What to look for |
| --- | --- |
| Coyote time, input buffering | Trace inputs just before and after a state transition. Find which clock owns the tolerance window and when queued input expires. |
| Hitstop, impact frame | Follow a hit through simulation, animation, audio, and input. Find what pauses, what continues, and which frame carries the feedback. |
| Client-side prediction and reconciliation | Find the authoritative state, how confirmed inputs are removed, and how corrections affect motion or feedback. |
| Degradation under RTT, packet loss, or FPS drops | Read the policies for interpolation, queues, and time steps. Trace what the player would see when an update arrives late, goes missing, or spans several frames. |

## Make a pack from a source

1. Keep the source link or screenshot and extract the terms, failure modes, or checks that made it worth bringing. Quote only what you can read. A tweet may supply vocabulary, a postmortem a failure chain, a paper a property and its assumptions, and a checklist a set of gates to inspect.
2. Rewrite each idea as a question with a condition and an observable outcome. For example, turn "vacuously true" into "Can this CI job exit green when the fixture filter selects zero tests?" A source motivates the question. The target supplies the evidence.
3. Give each question a likely owner, such as the selector and CI job in the example. Merge questions with the same failure mechanism and drop questions that the target has no reason to answer.
