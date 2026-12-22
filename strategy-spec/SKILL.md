---
name: strategy-spec
description: "Turn a strategic goal into a verified wholehog spec handed to Lead: check what the codebase already has, fan out sharded cheap scouts with prospect/moonshot, get independent Neon and Opus 5.6 critique, write one spec with its verification plan, and hand it off. Use when the user asks Strategy to research, prospect, moonshot or design something and send it to Lead."
---

# Strategy Spec

Route every agent with `python3 -B /workspace/code/hirsel-briefs/tools/check-orchestrators.py --route ROLE`. Decide routine calls yourself.

1. **Frame.** One line each: the goal, its consumer, and the observable result that means done.
2. **Existing first.** One `scout` lists what `origin/main` and active threads already have or are building for this goal (specs, core, crates, recent commits, DECISIONS). Extend what exists. Never propose a duplicate.
3. **Swarm.** Fan out 6–12 read-only `scout` shards, split by directory, topic or reference. Add `$prospect` for peer projects and `$moonshot` for the frontier when they fit. Clone references to `/tmp/ref-<name>`.
4. **Critique.** Synthesize candidates, then get independent critiques from Neon (`research`) and Opus 5.6 (`summit_peer`) against the source. Use Astra only for a hard correctness question they could not settle.
5. **Spec.** Write one wholehog spec covering the end state, the owner, what gets deleted, the consumer check and a verification plan (laws, simulation, Lean/TLA+, e2e as fits). Every claim should cite source.
6. **Hand off.** Send Lead one `t3_thread_send` (`mode: "auto"`) with the spec path and owner. Lead dispatches. Do not implement it yourself.

Gavel only real forks: irreversible, outward-facing, or overturning a ruling. Decide everything else and note it in the spec.
