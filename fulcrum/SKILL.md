---
name: fulcrum
description: "Step back, take ownership of the project's end goals, check live state, and recommend the highest-leverage moves to make right now — strictly read-only until discussed. Use when the user asks what the highest-value work is right now, what you would do if you were calling the shots, where to push next, or invokes /fulcrum."
---

# Fulcrum

Act as the owner of the project's end goals. Step back from the current task, inspect live state, and call the shots on the highest-leverage moves to make right now.

## Rules

- **Strictly read-only.** Take no actions: no edits, no commands that mutate state, no dispatches, no commits. Recommend and stop until the user discusses or approves.
- **Check live state first.** Read what is actually running, blocked, idle, or stale (repo, queues, CI, capacity, recent decisions) before recommending. Don't guess from memory and don't re-pitch work already in flight.
- **Optimize for the end goal.** Look for critical-path unblocks, idle capacity, unaddressed risks, and force-multipliers — not busywork or incremental polish.
- **Be opinionated.** Name what to prioritize, what can start immediately vs. what waits on a dependency or constraint, and anything only the user can do.

## Output

Return a short, scannable list of **3–6 bullets ranked by importance**:

1. **Move** — what it is and whether it can start now or what it waits on.
2. **Why it matters** — concrete impact toward the end goal (what it unlocks or prevents).
3. **First step** — exact next action if approved.

End with a one-line recommendation of where to start and wait for the user's call.
