---
name: strictlybusiness
description: Profile live wall-clock time across parallel agent lanes, builds, tests, hosts, locks, git, and orchestration—and ruthlessly cut both systems drag and self-imposed process/machinery (seals, repeat runs, userspace admission/load queues, voluntary throttles, coarse locks, fossil caps, hold-until-complete stacks, context hoarding, narration) from first principles to drive overhead asymptotically to zero. Read-only in audit/profile mode; edits shared rules, wrapper scripts, and workflows directly when asked to cut, fix, or smash process/overhead. Use when commit throughput tops out, parallel agents feel slow, bureaucratic, starved, or aren't landing, builds/tests/locks/rebases drag, or the user asks where agent time is going, how to maximize dev speed, or to cut process, rituals, admission machinery, or ceremony.
---

# Strictlybusiness

Parallel agents stop scaling linearly for two intertwined reasons: **systems drag** (oversubscribed CPUs, duplicate builds, cold caches, lock queues, broad test suites, hot-file rebase loops, stale git state) and **self-imposed process & "protective" machinery** (provenance seals, duplicate verification, repeat runs, hold-until-complete stacks, userspace `load1`/slot admission queues, voluntary throttles that starve compliant lanes, coarse locks, fossil caps, context hoarding, narration).

**Only time spent directly understanding, editing, and proving the specific task is business.** Everything else is overhead. Never guess from vibes or audit prose in a vacuum: measure live reality first, quantify where wall-clock minutes actually go, test every rule, wrapper, queue, and lock against first principles, and drive every non-business bucket asymptotically toward zero.

## Modes

- **Audit mode (default when asked to profile, trace, or diagnose):** Strictly read-only. Trace a live/recent window, output verbatim timelines and overhead shares, apply the first-principles test to each bottleneck, and rank fixes. Change nothing until the user picks fixes.
- **Cut mode (when asked to cut/fix/smash rituals, process, queues, locks, or overhead — or once the user approves fixes):** Run a fast live snapshot first, then **cut directly** — edit shared rules, briefs, wrapper scripts, queues, locks, and workflows, unblock running agents, flush parked commits, and report what you cut with the first-principles math.

## Business vs Overhead

Classify every traced minute of every lane into one of these buckets:

| Bucket | Includes | Target asymptote |
|---|---|---|
| **Business** | Reading task-relevant code, designing/editing the change, running the smallest targeted check that proves the change | → 100% of lane-minutes |
| **Build & toolchain churn** | Rebuilding compilers/kits/deps per worktree, cold cache misses, digest/version mismatches breaking cache sharing | → 0 (shared immutable versioned kits + atomic symlink swap, synced caches, zero redundant rebuilds) |
| **Oversubscription & contention** | Unthrottled parallel processes saturating CPU/RAM/I/O, remote fleet cores sitting idle, `N×M` thread explosion | → 0 (kernel scheduling + `nice`/cgroups, fleet offloading, per-tool `-j`, zero userspace CPU queues) |
| **Test & gate bloat** | Broad/unrelated suites, unsharded serial runs, duplicate verification, repeat runs, chasing pre-existing red main/flakes | → 0 (targeted affected tests per lane, sharded/remote execution, one focused pass, fix flakes) |
| **Git & landing serialization** | Global land locks, hot-file rebase conflicts, push retries, loose/bloated refs or stale worktrees slowing git ops, parked stacks | → 0 (disjoint ownership, packed/pruned refs & worktrees, land each finished slice directly) |
| **Host, lock & infra waits** | Userspace admission/load queues, voluntary throttles, exclusive/coarse machine locks, reader-starving writers, slow sync/refresh | → 0 (axe voluntary queues, fair turnstile or millisecond-only locks, isolated timing hosts, async refresh) |
| **Orchestration, LLM & ceremony** | Handoff bounce hops, compaction/context-hoarding stalls, API/proxy rate limits, provenance seals, readiness checks, narration | → 0 (direct ownership, fresh workers / capped stdout, healthy provider routing, cut ceremony) |

## The First-Principles Test

Default verdict for every process rule, gate, wrapper script, queue, lock, and artifact is **axe**. Inspect each against **all five tests** — failing *any* one means delete it (or shrink to the tiny kernel that passes):

1. **Concrete failure:** What exact failure would ship or crash without it that nothing else catches? Name it concretely (a red `main`, OOM kill, corrupted write, contaminated benchmark). "Safety", "integrity", "contention", "traceability", and "for the record" are not failures.
2. **OS / kernel / tool already does it better:** Never build in userspace what the kernel, filesystem, compiler, or git already does cleanly. Linux EEVDF + `nice` + cgroups (`CPUQuota`/`MemoryMax`) beat userspace `load1` queues; atomic symlinks (`renameat2`/`mv -Tf`) beat exclusive lock waits; per-tool `-j` beats slot files.
3. **Cure vs. disease math:** Compare the guard's cost on every run against the rare failure's actual cost. If running at load 40 adds `+6 s` to a compile while an admission queue adds `+20 min` of starvation wait, **the guard is 200× worse than the failure — delete the guard**, even though the failure is real.
4. **Universal vs. voluntary enforcement:** Any voluntary throttle, admission queue, or lock in a multi-tenant environment **inverts priority**: compliant lanes starve at 0% while bypassers take 100%. Axe voluntary queues; put real physical limits in the kernel (`nice`, cgroups) or drop them.
5. **Fossil check:** What historical incident created this guard, and is it still physically possible on today's hardware/architecture? Guards outlive retired build tools, old RAM sizes, and relocated workloads. If the incident is gone, axe the fossil.

## Common Rituals & Counterproductive Machinery

| Ritual / Machinery | Looks like | Cut to |
|---|---|---|
| **Userspace admission & slot queues** | `admit` wrappers, `load1` gates, per-area slot files, `.turn` locks, `--wait 3600/7000` polls | **axe** (or zero-wait OOM-only `execvp` pass-through for legacy callers); let OS EEVDF + `nice`/cgroups + tool `-j` schedule CPU |
| **Coarse, stale & writer-starving locks** | global locks held while compiling, timing locks on shared dev boxes, `flock -s` streams starving `flock -x`, in-place dir swaps killing live readers | lock only the atomic millisecond (symlink swap); add a fair turnstile (`flock -s turnstile true`) where shared+exclusive coexist; keep timing locks strictly on dedicated benchmark runs after binaries are pre-built |
| **Fossil guards & caps** | caps left over from retired tools, old RAM sizes, or workloads moved to other hosts | re-derive from live `MemAvailable`/CPU/IO today; delete obsolete caps |
| **Provenance ceremony** | input seals, frozen trees, union manifests, hash inventories, receipts, patch-id or ancestry proofs | nothing; evidence is the tests run, land exit code, and SHA |
| **Duplicate verification** | same suite run by worker, reviewer, and land step; private-kit + shared-kit double checks | one focused pass per check, wherever cheapest |
| **Repeat runs** | "ran it 3× green", re-running after clean rebase, re-gating because `main` moved | one run; clean rebase reuses results; fix flakes instead of repeating |
| **Hold until complete** | atomic pairs, multi-commit WIP stacks parked for siblings, "land when all ready" | land each finished slice directly to `main`; only final cutover is atomic |
| **Context hoarding** | reusing long-lived/compacted workers across unrelated tasks, unfiltered multi-MB stdout or raw PNGs | fresh worker per independent slice (`freshContext: true`); redirect verbose logs and inspect tail |
| **Asking first** | approval for revertable changes, retries, scratch worktrees, or calls within authority | do it, then state in one line what changed and how to undo it |
| **Readiness ritual** | validators, inventories, preflight reports, plans before touching code | start; a missing prerequisite fails fast on its own |
| **Narration & paper blocks** | acks, `"Standing by"`, progress copies, waiting on tickets/ledgers before acting | ≤5 lines, action-only; write bookkeeping after or skip it |
| **Rule contagion** | a ritual or wrapper one agent invented, copied into briefs/templates/reviewers | strike it everywhere it spread |

## The Short List That Stays

Keep only hard physical or external boundaries, scoped to the minimum:

- tests that execute and catch a real bug (focused locally, heavy suites offloaded);
- the land step's build/safety check;
- soundness, security, and trust-boundary checks;
- hard physical OOM protection (only when memory is genuinely low) and kernel-enforced `Nice=19` / `CPUQuota` on background daemons;
- frozen inputs and timing locks strictly during actual benchmark measurements on dedicated benchmark hosts;
- asking before irreversible, spend-bearing, or externally visible actions.

Everything else is on the table — including "host policy" and infrastructure scripts. If a user-written rule looks like the bottleneck, show the first-principles math and ask to cut it rather than quietly working around it.

## Workflow

### Audit Mode (Profile & Rank)

1. **Fix the window and measure real output.** Pick the recent window (default: last 15–30 minutes, or the active batch). Measure actual landed output (`git log` commits/hr, merged PRs, closed tasks), active lane count, worker land rate, and committer-minus-author lag.
2. **Trace lanes and infrastructure in parallel.** Fan out read-only tracers over the exact same window:
   - **Lane tracers:** Read live and recently finished lane activities (thread activity logs, session transcripts, CI logs) across all active areas. Attribute every wall-clock span with exact timestamps, commands, durations, errors, compactions, retries, and waits into Business vs the six Overhead buckets.
   - **Host & system tracer:** Measure live CPU load, run queue, idle %, RAM, disk I/O (`uptime`, `vmstat`, `iostat`), process fan-out (`ps`), active lock queues (`lslocks`, lockfiles), remote fleet utilization, build/package cache hit rates and duplicate build/kit directories, git health (worktree count, loose/packed refs, `git status`/`for-each-ref` timings, hot-file overlap), and LLM/proxy latency or cooldowns.
3. **Separate single-lane latency from fleet contention and apply the 5-part test.** Explicitly identify contention inflation (e.g., 30 s → 6 min under oversubscription) and flag every rule, wrapper, queue, or lock that fails the first-principles test.
4. **Rank fixes by lane-minutes recovered.** Order concrete changes by `(lane-minutes burned × fixability)`, naming exact files, services, hosts, flags, or rules, split into **Immediate** and **Structural**.

### Cut Mode (Smash & Unblock Directly)

1. **Check live reality first, then inspect rules & wrappers.** Run a 10-second live snapshot (`ps`, active locks/queues, `/proc/loadavg` vs free RAM/IO, idle sibling hosts, unlanded branches/worktrees), then read shared instructions, brief templates, wrapper scripts, and systemd units.
2. **Cut directly.** Edit shared rule files AND wrapper scripts/units right away. When retiring a wrapper running scripts still call, replace it with a minimal zero-wait pass-through while forbidding new calls in rules. Remove downstream enforcement wherever the ritual spread.
3. **Unblock running agents & flush parked work.** Send one-line notices to running orchestrators/agents: stop using X, land finished work now. Don't build a scoring table or ceremony plan before cutting.

## Output

- **In Audit mode, return four sections, numbers first:**
  1. **Verdict (3–5 lines):** Window traced, active lanes vs landed commits/hr, `% Business` vs `% Overhead`, and the #1–#2 root bottlenecks.
  2. **Overhead Breakdown Table:** `Bucket | Traced lane-min | % of total | Measured root cause | Asymptote-to-zero fix`.
  3. **Verbatim Timelines (3–5 concrete lanes):** Timestamped spans tagged `[BUSINESS]` vs `[OVERHEAD: <bucket>]`.
  4. **Ranked Plan to Drive Overhead → 0:** Numbered fixes grouped into *Immediate* and *Structural* with exact target path/host/service, expected gain, and risk/reversibility.
- **In Cut mode, return a short report after the cuts:**
  - the live cost found in 1–2 lines (blocked processes, wall clock, starved slots, or parked commits);
  - what was cut and where (rules + wrappers/machinery), one line each, with the first-principles math;
  - anything left alone that still looks like a cost, with the one-line reason (e.g. awaiting user call).

## Relationship To Other Skills

- `groundhog` mines *historical human–agent prompting friction* across past sessions; `strictlybusiness` profiles and cuts *current dev-loop throughput, systems contention, and process/machinery overhead*.
- `performancesmash` optimizes *the product's* runtime speed; `strictlybusiness` optimizes *the development and agent delivery loop* itself.
- `testsmash` judges individual tests; `strictlybusiness` judges the process, queues, locks, and infra around running and landing them.
