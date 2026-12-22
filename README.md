# Skills

Minimal collection of reusable coding skills.

## Internal

- [`challenge-limit`](./challenge-limit/SKILL.md) — Trace a claimed limitation to what enforces it and define the smallest test that decides whether to work around it or change the layer that imposes it.
- [`clankermerge`](./clankermerge/SKILL.md) — Controlled interactive rebase/merge: auto-resolve obvious conflicts, ask one compact question per real decision.
- [`complexitysmash`](./complexitysmash/SKILL.md) — Audit a codebase for systemic complexity and high-leverage simplifications.
- [`cupel`](https://cupel.money/) — Internal skill for investing research, theses, watchlists, and decision journaling.
- [`firehose`](./firehose/SKILL.md) — Run one project at maximum wall-clock throughput with many parallel agents: frontier planner + cheap workers, a durable ledger, merge on fast gates, fix forward on a slightly-red main, quality enforced at milestone boundaries.
- [`fulcrum`](./fulcrum/SKILL.md) — Take ownership of the project's end goals, inspect live state, and return a ranked shortlist of the highest-leverage moves to make right now (strictly read-only until discussed).
- [`ghmonitor`](./ghmonitor/SKILL.md) — Monitor GitHub Actions runs and fix failures.
- [`gavel`](./gavel/SKILL.md) — Triage open decisions: do the clear and trivial ones directly, close stale ones, and grill the user one at a time, in plain prose with examples and a recommendation, only on calls that need their judgment.
- [`groundhog`](./groundhog/SKILL.md) — Mine local Claude/Codex session traces for recurring patterns and friction, then report numbered improvement recommendations (read-only until prompted).
- [`localref`](./localref/SKILL.md) — Clone or download external references locally for research.
- [`moonshot`](./moonshot/SKILL.md) — Strip a feature to first principles, hunt the frontier wherever it lives (research, legendary implementations, other industries), and return ranked, implementable approaches the project has left untapped.
- [`performancesmash`](./performancesmash/SKILL.md) — Audit systems for real performance bottlenecks and high-leverage optimizations.
- [`pilcrow`](https://pilcrow.ink/) — Internal skill for prose editing, linting, and writing workflows.
- [`profilesmash`](./profilesmash/SKILL.md) — Orchestrated audit of performance measurement infrastructure (profilers, benchmarks, load tests, tracing, budgets, regression gates): catalog every asset as delete (misleading or dead), unclear, or keep; map which flows are attributable, trustworthy, and regression-guarded across CPU, waiting, latency, memory, stack, round trips, and more; and propose the instruments that are missing.
- [`prospect`](./prospect/SKILL.md) — Benchmark your project against reputable peer projects: clone them locally, extract enforceable practices, audit your own code through their written doctrine, and output independently verified improvements.
- [`ritualsmash`](./ritualsmash/SKILL.md) — Cut ritual overhead and counterproductive machinery (seals, repeat runs, userspace admission/load queues, voluntary throttles, coarse locks, fossil caps, hold-until-complete stacks, narration) from first principles after checking live reality; edits shared rules and wrapper scripts directly.
- [`schemasmash`](./schemasmash/SKILL.md) — Orchestrated read-only audit of types, data structures, schema, and serialized shapes for invalid-but-representable states, duplicate sources of truth, and invariants the representation fails to enforce.
- [`shotgunswarm`](./shotgunswarm/SKILL.md) — Run a parallel read-only codebase audit with a built-in seed library and any seeds you add. Cheap scouts propose concrete improvements, independent frontier agents verify them, and `$gavel` can take the verified decisions.
- [`sounding`](./sounding/SKILL.md) — Read where a project stands (conversation, milestones, tickets, recent change and trouble, past runs) and return a plan of which skills to run now, which later, and why the rest wait. Flags missing kinds of pass. Advisory, explicit invocation only.
- [`spring-cleaning`](./spring-cleaning/SKILL.md) — Do a full codebase cleanup and restructuring pass.
- [`status`](./status/SKILL.md) — Report where a thread or project stands: verdict against the goal, delta since last look, in flight, stuck, next, and what needs the user — live-checked, plain words, one screen.
- [`strictlybusiness`](./strictlybusiness/SKILL.md) — Profile live wall-clock time across parallel agent lanes, builds, tests, hosts, locks, git, and orchestration; show verbatim timelines of every minute not strictly spent on the task and rank fixes to drive overhead asymptotically to zero (read-only until prompted).
- [`testsmash`](./testsmash/SKILL.md) — Orchestrated audit of the whole test and eval approach: catalog every test as delete (frivolous or tautological), unclear, or keep; review expect, property, simulation, e2e, and eval harnesses; and propose new approaches (property, simulation, chaos, soak, formal methods, evals) where real gaps exist.
- [`wholehog`](./wholehog/SKILL.md) — Implement the best end-state directly with a clean cutover and no legacy leftovers.
- [`wholehog-loop`](./wholehog-loop/SKILL.md) — Orchestrate implement-then-score across separate subagents, looping until a target wholehog score is reached or a blocker stops it.
- [`wholehog-score`](./wholehog-score/SKILL.md) — Score how close a current implementation is to the ideal wholehog end-state (higher = closer).

## External

- [`audit-your-codebase`](https://gist.github.com/aarondfrancis/8735edbe48532f97ee5ea818db4dbd47) — External read-only, agent-orchestrated codebase audit for data structures, state modeling, algorithms, and ownership, by Aaron Francis.
- [`impeccable`](https://github.com/pbakaus/impeccable) — External skill collection by Paul Bakaus.
- [`stageshow`](https://github.com/benjitaylor/skills/tree/main/stageshow) — External skill and React kit for faux product UI: stills and cursor-driven demo animations for marketing heroes, feature cards and docs, by Benji Taylor. Install: `npx skills add benjitaylor/skills --skill stageshow -g`.
- [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/blob/3347cbab5b54136f6fba0994c3a01a56f7fb7fca/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md) — External Cursor skill for strict maintainability and code quality reviews.
