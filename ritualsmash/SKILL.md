---
name: ritualsmash
description: Cut ritual overhead and counterproductive machinery from agent instructions, briefs, wrapper scripts, queues, locks, workflows, and gates from first principles. Targets both prose ceremony (provenance seals, manifests, receipts, duplicate verification, repeat runs, approval on reversible actions, hold-until-complete landings, readiness checks, narration, rule contagion) AND over-engineered host/process guards (userspace admission/load queues, voluntary throttles that starve compliant lanes, coarse locks, fossil caps outliving old incidents, wrappers slower than the kernel). Default verdict is axe; inspects live runtime reality first, edits shared rules and wrapper scripts directly, and reports what it cut. Use when the user says agents are slow, bureaucratic, starved, doing paperwork, over-verifying, not landing, or asks to cut process, rituals, admission machinery, or ceremony.
---

# Ritualsmash

Agents invent process — and they also invent "protective" machinery. A prose
step ("seal the inputs", "re-run to confirm") or a wrapper script ("gate on
`load1 < 28`", "take a slot lock", "hold `box.lock`") sounds responsible when
proposed, so nobody questions it. Each ritual looks cheap or prudent in
isolation. Together they starve healthy machines, freeze polite lanes for 20
minutes while idle cores sit empty, and leave finished commits parked off
`main`.

**Every rule, wrapper, queue, and lock must justify itself from first
principles against live reality; if it can't, it goes.** Less is more. Cutting
process is reversible: if a cut actually breaks something, the failure shows
up and a minimal fix returns with real evidence. Keeping unnecessary machinery
costs wall clock on every run, forever. When in doubt, cut it.

## The first-principles test

Inspect every rule, gate, wrapper script, queue, lock, and artifact against
**all five tests**. Failing *any* one means **axe** (or shrink to the tiny
part that passes):

1. **Concrete failure:** What exact failure would ship or crash without it
   that nothing else catches? Name it concretely (a red `main`, OOM kill,
   corrupted write, contaminated benchmark). "Safety", "integrity",
   "contention", "traceability", and "for the record" are not failures.
2. **OS / kernel / tool already does it better:** Never build in userspace
   what the kernel, filesystem, compiler, or git already does cleanly. Linux
   EEVDF + `nice` + cgroups (`CPUQuota`/`MemoryMax`) beat userspace `load1`
   queues; atomic symlinks beat exclusive lock waits; per-tool `-j` beats
   slot files.
3. **Cure vs. disease math:** Compare the guard's cost on every run against
   the rare failure's actual cost. If running at load 40 adds `+6s` to a
   compile while an admission queue adds `+20m` of starvation wait, **the
   guard is 200× worse than the failure — delete the guard**, even though the
   failure is real.
4. **Universal vs. voluntary enforcement:** Any voluntary throttle, admission
   queue, or lock in a multi-tenant environment **inverts priority**:
   compliant lanes starve at 0% while bypassers take 100%. Axe voluntary
   queues; put real physical limits in the kernel (`nice`, cgroups) or drop
   them.
5. **Fossil check:** What historical incident created this guard, and is it
   still physically possible on today's hardware/architecture? Guards outlive
   retired build tools, old RAM limits, and relocated workloads. If the
   incident is gone, axe the fossil.

## Common rituals & counterproductive machinery

| Ritual / Machinery | Looks like | Cut to |
|---|---|---|
| **Userspace admission & slot queues** | `admit` wrappers, `load1` gates, per-area slot files, `.turn` locks, `--wait 3600/7000` polls | **axe** (or zero-wait OOM-only `execvp` pass-through for legacy callers); let OS EEVDF + `nice`/cgroups `CPUQuota` + tool `-j` schedule CPU |
| **Coarse & stale locks** | global locks held while compiling, timing locks on shared dev boxes, in-place dir swaps killing live readers | lock only the atomic millisecond (symlink swap); keep timing locks strictly on dedicated benchmark boxes after binaries are pre-built |
| **Fossil guards & caps** | caps left over from retired tools, old RAM sizes, or workloads moved to other hosts | re-derive from live `MemAvailable`/CPU/IO today; delete obsolete caps |
| **Provenance ceremony** | input seals, frozen trees, union manifests, hash inventories, receipts, patch-id or ancestry proofs | nothing; evidence is the tests run, land exit code, and SHA |
| **Duplicate verification** | same suite run by worker, reviewer, and land step; private-kit + shared-kit double checks | one focused pass per check, wherever cheapest |
| **Repeat runs** | "ran it 3× green", re-running after clean rebase, re-gating because `main` moved | one run; clean rebase reuses results; fix flakes instead of repeating |
| **Hold until complete** | atomic pairs, multi-commit `t3/*` stacks parked for siblings, "land when all ready" | land each finished slice directly to `main`; only final cutover is atomic |
| **Context hoarding** | reusing long-lived/compacted workers across unrelated tasks, unfiltered multi-MB stdout | fresh worker per independent slice; cap stdout |
| **Asking first** | approval for revertable changes, retries, scratch worktrees, or calls within authority | do it, then state in one line what changed and how to undo it |
| **Readiness ritual** | validators, inventories, preflight reports, plans before touching code | start; a missing prerequisite fails fast on its own |
| **Narration & paper blocks** | acks, `"Standing by"`, progress copies, waiting on tickets/ledgers before acting | ≤5 lines, action-only; write bookkeeping after or skip it |
| **Rule contagion** | a ritual or wrapper one agent invented, copied into briefs/templates/reviewers | strike it everywhere it spread |

## The short list that stays

Keep only hard physical/external boundaries, scoped to the minimum:

- tests that execute and catch a real bug (focused locally, heavy suites offloaded);
- the land step's build/safety check;
- soundness, security, and trust-boundary checks;
- hard physical OOM protection (only when memory is genuinely low) and kernel-enforced `Nice=19` / `CPUQuota` on background daemons;
- frozen inputs and timing locks strictly during actual benchmarks on dedicated benchmark hosts;
- asking before irreversible, spend-bearing, or externally visible actions.

Everything else is on the table — including "host policy" and infrastructure
scripts. If a user-written rule looks like the bottleneck, show the first-principles
math and ask to cut it rather than quietly working around it.

## Workflow

1. **Check live reality first, then read rules & wrappers.** Don't audit prose
   in a vacuum. Run a 10-second live snapshot: `ps` (what's actually waiting vs
   running?), active locks/queues, `/proc/loadavg` vs free RAM/IO, idle
   sibling hosts, and unlanded branches/worktrees ahead of `main`. Then read
   shared instructions, brief templates, wrapper scripts (`admit`, `land-*`,
   systemd units), and recent traces.
2. **Cut directly.** Edit shared rule files AND wrapper scripts/units right
   away. When retiring a wrapper that running scripts still call, replace it
   with a minimal zero-wait pass-through while forbidding new calls in rules.
   Remove downstream enforcement (reviewer/shepherd lines that demand the cut
   ritual).
3. **Unblock running agents & flush parked work.** Send one-line notices to
   running orchestrators/agents: stop using X, land finished work now.

Don't build an inventory, scoring table, or plan first. That is the ritual this
skill exists to remove.

## Output

A short report after the cuts:

- the live cost found, in one or two lines (blocked processes, wall clock,
  starved slots, or parked commits);
- what was cut and where (rules + wrappers/machinery), one line each, with the
  first-principles math;
- anything left alone that still looks like a cost, with the one-line reason
  (e.g. awaiting explicit user call).

## Relationship To Other Skills

- `strictlybusiness` measures where live wall-clock minutes go across lanes,
  hosts, locks, and builds; `ritualsmash` ruthlessly deletes the rules,
  wrappers, queues, and locks that cause that waste from first principles.
- `testsmash` judges individual tests; `ritualsmash` judges the process and
  machinery around them.
- `groundhog` mines sessions for recurring friction and recommends;
  `ritualsmash` cuts self-imposed process and machinery directly.
