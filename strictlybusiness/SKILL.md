---
name: strictlybusiness
description: Profile where wall-clock time actually goes across live or recent parallel agent lanes, builds, tests, hosts, locks, git, and orchestration—then output verbatim timelines of every minute not strictly spent on the task and rank concrete fixes to drive overhead asymptotically to zero. Strictly read-only until the user picks fixes. Use when commit throughput tops out, parallel agents feel slower than their headcount, lanes take too long to land, builds/tests/locks/rebases drag, or the user asks where agent time is going, why we aren't landing faster, or how to maximize dev speed.
---

# Strictlybusiness

Parallel agents stop scaling linearly because of systems drag—oversubscribed CPUs, duplicate builds, cold caches, lock queues, broad test suites, hot-file rebase loops, stale git state, and waiting on other lanes.

**Only time spent directly understanding, editing, and proving the specific task is business.** Everything else is overhead. Don't guess from rules or vibes: trace a real window, build verbatim timelines, quantify every non-task bucket as a share of lane-minutes, and show how to drive each bucket asymptotically toward zero.

Strictly read-only: diagnose, show the timelines, and rank fixes. Change nothing until the user says which fixes to apply.

## Business vs Overhead

Classify every minute of every traced lane into one of these buckets:

| Bucket | Includes | Target asymptote |
|---|---|---|
| **Business** | Reading task-relevant code, designing/editing the change, running the smallest targeted check that proves the change | → 100% of lane-minutes |
| **Build & toolchain churn** | Rebuilding compilers/kits/deps per worktree, cold cache misses, digest/version mismatches breaking cache sharing | → 0 (shared immutable kits, warm remote/local cache, zero redundant rebuilds) |
| **Oversubscription & contention** | Unthrottled parallel processes saturating CPU/RAM/I/O, starving throttled jobs, remote fleet cores sitting idle | → 0 (hard admission/cgroup caps, fleet offloading, zero `N×M` thread explosion) |
| **Test & gate bloat** | Running broad/unrelated suites, unsharded serial runs, chasing pre-existing red main or flakes, duplicate checks | → 0 (targeted affected tests per lane, sharded/remote execution, fast-fail flakes) |
| **Git & landing serialization** | Global land locks, hot-file rebase conflicts, push retries, loose refs / bloated worktrees slowing git ops | → 0 (disjoint file ownership, packed refs/pruned worktrees, lock-minimal or batched landing) |
| **Host, lock & infra waits** | Exclusive machine locks, queued timing/bench leases, slow remote sync/staging/refresh blocking lanes | → 0 (scoped/non-blocking leases, isolated timing hosts, async background refresh) |
| **Orchestration, LLM & handoff idle** | Waiting on parent/sibling replies, API/proxy stalls or rate limits, compaction pauses, narration/ceremony | → 0 (direct ownership without bounce hops, healthy provider routing, cut ceremony) |

## Workflow

1. **Fix the window and measure real output.** Pick the recent window (default: last 15–30 minutes, or the active batch). Measure actual landed output (`git log` commits/min, merged PRs, closed tasks), active lane count, and committer-minus-author lag (rebase/retest delay).
2. **Trace lanes and infrastructure in parallel.** Fan out read-only tracers so agent timelines and machine telemetry come from the exact same window:
   - **Lane tracers:** Read live and recently finished lane activities (thread activity logs, session transcripts, CI job logs) across all active areas. Attribute every wall-clock span with exact timestamps, commands, durations, errors, retries, and waits into Business vs the six Overhead buckets.
   - **Host & system tracer:** Measure live CPU load, run queue, idle %, RAM, disk I/O (`uptime`, `vmstat`, `iostat`), running process fan-out (`ps`), active lock queues (`lslocks`, lockfiles), remote fleet utilization, build cache hit rates and duplicate build/kit directories, git health (worktree count, loose refs/objects, `git status` / `for-each-ref` timings, hot-file overlap across recent commits), and LLM/proxy latency or cooldowns.
3. **Separate single-lane latency from fleet contention.** Explicitly identify contention inflation—e.g. a 30 s step turning into 6 min because 15 processes share 32 cores, or compliant jobs starving behind unadmitted ones.
4. **Rank fixes by lane-minutes recovered.** Order concrete engineering changes by `(lane-minutes burned × fixability)`, naming exact files, services, hosts, flags, or rules. Split **immediate fixes** (minutes to apply, big immediate unlock) from **structural fixes** (driving the asymptote to zero).

## Report Structure

ALWAYS return these four sections, numbers first:

1. **Verdict (3–5 lines):** Window traced, active lanes vs actual landed commits/min, `% Business` vs `% Overhead`, and the #1–#2 root bottlenecks.
2. **Overhead Breakdown Table:** `Bucket | Traced lane-min | % of total | Measured root cause | Asymptote-to-zero fix`.
3. **Verbatim Timelines (3–5 concrete lanes):** Minute-by-minute (or second-by-second) timelines with real timestamps, commands/events, and explicit `[BUSINESS]` vs `[OVERHEAD: <bucket>]` tags so the user can see the waste directly.
4. **Ranked Plan to Drive Overhead → 0:** Numbered fixes grouped into *Immediate* and *Structural*, each with exact target path/host/service, expected throughput gain, and risk/reversibility.

## Relationship To Other Skills

- `ritualsmash` audits *static written rules* for bureaucracy and edits them directly; `strictlybusiness` profiles *live wall-clock execution* across code, builds, tests, hosts, locks, git, and lanes (hand pure ceremony findings to `ritualsmash`).
- `groundhog` mines *historical human–agent prompting friction* across past sessions; `strictlybusiness` profiles *current dev-loop throughput and systems contention*.
- `performancesmash` optimizes *the product's* runtime speed; `strictlybusiness` optimizes *the development and agent delivery loop* itself.
