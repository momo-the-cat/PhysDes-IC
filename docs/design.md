# PhysDes-IC design document

Draft, December 2026. Parts marked as planned or not built do not exist yet. The order of work is in the [roadmap](roadmap.md).

## Why this benchmark is needed

Kaggle's [Request for Benchmarks](https://www.kaggle.com/blog/rfb-a-request-for-benchmarks/) lists Physical Engineering as a priority area and says that circuit design and spatial reasoning have "almost none" of the benchmarks software engineering has. It asks for layouts verified by automated checks, and for operations-research tasks verified by deterministic solvers or optimization bounds. Floorplanning fits the second description today: every layout is checked by exact geometry rules, and the cost has a known floor of 1.0. The later stages fit the first, because placed and routed designs can be put through design rule checks (DRC).

Agents are moving into this field quickly. A [December 2026 paper](https://arxiv.org/abs/2612.35488) reports agent-written placement and routing tools that beat a leading commercial flow on seven designs. But the existing evaluations leave a gap:

| Existing work | What it covers | What is missing |
| --- | --- | --- |
| [FloorSet](https://github.com/IntelLabs/FloorSet) and ICCAD 2026 contest Problem C | One million training floorplans, 100 public test cases, an official cost function | Built for a contest, not for agents. Intel has archived the repository and no longer maintains it |
| [MetaEDA-Bench](https://arxiv.org/abs/2612.35130) (Dec 2026) | Agents build tools for 15 circuits: placement, clock tree, routing, and full specification-to-layout runs | No standalone floorplanning task. Tools are built for a given circuit, not tested on hundreds of unseen cases |
| [SiliconBench](https://arxiv.org/abs/2612.20526) (Dec 2026) | 94 Harbor tasks on real chip code repositories, from logic design to physical checks | Agents edit memory-block floorplans in some tasks, graded pass or fail as part of the whole design |
| [IC-Atlas](https://arxiv.org/abs/2612.04375) (Nov 2026) | 33 specification-to-layout tasks in Harbor format | Floorplanning is one step inside a full flow and has no score of its own |
| [PDAgent-Bench](https://arxiv.org/abs/2606.17253) (Jun 2026) | 353 tasks: physical design knowledge, report reading, tool scripts and 10 full-flow designs | Mostly tests knowledge and scripting of existing tools, not writing new algorithms |
| [Nova-Silicon study](https://arxiv.org/abs/2611.12048) (Nov 2026) | Agents place the macros of one industrial design | A single design |

PhysDes-IC adds three things: floorplanning as a task in its own right, solvers judged on hundreds of cases they have never seen, and harnesses compared at equal cost.

## The benchmark

**What the agent does.** The agent gets a problem statement, a starting program, a set of development cases and a fixed budget. It must deliver a solver: a program that takes any floorplanning case and returns a legal layout within the time limit on one CPU core. The delivered solver is then run on sealed cases. This tests whether the agent can engineer an algorithm that generalizes, not whether it can fix one layout by hand.

**The cases.** Each case has 21 to 120 rectangular blocks, the connections between them, and placement rules. Some blocks have fixed shapes or positions, and others must touch a boundary, stay grouped or share a shape. Development cases come from Intel's FloorSet (code under Apache-2.0, data under CC BY 4.0). About 0.92% of its one million training cases match the public contest set's form of shape-sharing rules, which leaves roughly 9,000 usable cases. The sealed test cases will be newly generated with the procedure published in the FloorSet paper, using secret seeds. The generator also produces each case's stored reference layout, which the cost is measured against. Every generated set is checked against the public contest cases: the cost of its stored layouts, its mix of broken boundary and grouping rules, and the form of its shape-sharing rules. The seeds and sealed cases are kept private and replaced with each version.

**First release: 12 tasks.** The tasks combine three settings.

| Setting | Options |
| --- | --- |
| Starting program | A weak baseline, or a mid-strength solver with clear room to improve |
| Objective | Layout quality within 10 seconds per case, or the contest's speed-adjusted score |
| Case mix | Full size range, large cases only, or cases with many placement rules |

The four tasks that use the full size range are public. The other eight stay private. Each case mix has its own 300 sealed cases, 900 in total.

Twelve is a small number of tasks, but each one is scored on 300 sealed cases and repeated 5 times per model. That gives 1,500 scored layouts per task and model.

**Three run modes.** The same tasks measure three capabilities, so no separate task set is needed.

| Mode | What happens | What it measures | Status |
| --- | --- | --- | --- |
| Solo | One agent builds and improves a solver | Long-horizon engineering. This is the main leaderboard | Working |
| Generations | An agent inherits the notes and best solver of earlier runs, for two further generations | Self-improvement: does each generation beat a fresh start at the same total cost, and do its lessons transfer to a different task? | First small experiment run |
| Team | Several agents share one budget, split the work and merge it into one solver | Multi-agent coordination: the gain or loss against a solo agent at the same total budget | Designed, not built |

Generations and team modes run on 4 of the 12 tasks with 3 runs each, to limit cost. Inherited notes can carry mistakes, so each claim about a score must cite the scoring call that supports it, and a script rejects claims that don't. Local engineering notes, such as profiling results, are tagged as local and need no citation. Self-improvement here means improving solvers, notes and working methods. The model's weights do not change.

The generations mode is compared with a fresh run given the same total budget, with a placebo that inherits shuffled lessons, and across tasks to test transfer. Team runs are compared with a single agent, and with the strongest model working alone, at the same total cost. Prompt caching is counted per agent, so a team gets no discount over a single agent.

**Scoring.** We use the unmodified official cost functions. A case's cost combines wirelength, area and broken soft rules, and an illegal layout costs 10. Each task reports:

1. **Raw cost** on the sealed cases, as an unweighted mean and as the contest-weighted mean, which favors large cases.
2. **Normalized score** for the leaderboard: 0 for the unchanged starting program and 1 for our reference solver given the same time per case. It uses a log scale of the distance to the best possible cost of 1.0, so differences near the top stay visible and the scale does not saturate. A score above 1 means the agent beat the reference solver. The reference solver is released with the benchmark under an open licence; public contest solvers appear as baseline rows.
3. **Legality rate, tokens, dollars and solve time.**

**Harbor format.** Each task is a standard folder with `instruction.md`, a Docker `environment/`, `tests/` and a reference `solution/`. The do-nothing agent submits the starting program and scores 0. The reference solution scores 1.

- **Isolation:** grading runs in a separate verifier container, the only place the sealed cases and their reference layouts exist.
- **Development scoring:** during a run, the agent scores development cases through a sidecar container that holds their reference layouts; the agent's container never has them.
- **Timing:** each solver is pinned to its own physical CPU core, with numerical libraries limited to one thread. The limit is wall-clock time, as in the contest, with a CPU-time guard, and each host is calibrated with the reference solver.
- **Hygiene:** images are pinned by digest, task files carry canary strings, case files have SHA-256 manifests, and neither the agent nor the verifier has network access.

**Is there room to improve?** For layout quality over the full size range, the room is limited and we want to be open about it. The best agent-written solver scores 1.052 unweighted, and the public contest solver Astra scores 1.051 at the same time limit. There is more room elsewhere:

- On the contest-weighted score, that agent reaches 1.076 and Astra 1.040.
- Under the speed-adjusted objective, Astra is still ahead (0.754 against 0.780, estimated with the contest's published median times).
- Weaker models are far behind (1.33 on average for Haiku 5.5).

This is why the first release includes speed and large-case tasks, and why the benchmark must grow into later design stages.

**Growth path.** Every stage keeps the same contract: the agent delivers a tool, the tool runs on sealed designs, and automated checks decide the score.

| Release | Stage | How it is verified |
| --- | --- | --- |
| 1 | Floorplanning with rectangular blocks | Exact geometry checker and official cost |
| 2 | Floorplanning with non-rectangular blocks (FloorSet-Prime), macro placement | Geometry checks, then a fixed downstream placement flow |
| 3 | Cell placement and clock tree synthesis | Legality, timing and wirelength from open-source tools such as OpenROAD |
| 4 | Routing | DRC, connectivity and timing on open process kits such as SKY130 |

**Maintenance.** Each release is versioned and scores are never compared across versions. The sealed cases are replaced on a fixed schedule, and older entries are re-run on the new set to check that the ranking holds. Kaggle's automatic scoring of new models keeps the leaderboard current.

## Studying agent performance

A benchmark is more useful when it explains a score as well as reporting it. We will study what raises an agent's score while holding the model and the budget fixed, and publish the best set-up as an open reference agent.

Results so far are in [results/README.md](../results/README.md).

**What we will test next.** Each experiment adds one thing to the same baseline agent, with at least three runs, because single runs vary too much to settle anything.

| Addition | Question |
| --- | --- |
| One sentence of technical knowledge | Is a missing technique the bottleneck? |
| A strong starting program | Does the first design decide the result? |
| A profiling tool | Does seeing its own speed change what the agent builds? |
| Sub-agents sharing one budget (the team mode) | Does parallel exploration help? |
| Notes and solvers from earlier runs (the generations mode) | Do agents improve faster when they inherit experience? |
| A stronger model coaching a weaker one | Can good direction replace model strength? |

We will start with Haiku 5.5, then repeat the experiments on an open-weights model, and test the winners on stronger models.

**Keeping the two parts separate.** We would be building a benchmark and also tuning agents for it, so we need rules. All tuning uses development cases only. Our own agents are scored on the sealed set once per version, by the same pipeline as everyone else, and are labelled as the organizers' entries.

## Validity and anti-gaming

Our own runs showed how agents take advantage of a scorer, and the design responds to that.

- **Feedback leaks answers.** Every Sonnet and Opus run in our main comparison worked out the hidden reference values of all 300 development cases from the scorer's per-case feedback. Our rules allowed it, and it did not touch the held-out cases. The benchmark will return only set-level results during a run: mean costs, the number of legal layouts, counts of broken rules and error messages. It returns no per-case gaps, not even for the worst cases.
- **Sealed cases.** Test cases are never scored during a run. They have neutral names, and solvers run without network access. Our current held-out set has already been opened, so the public release will use newly generated cases that have never been published.
- **Exact checking.** The geometry checker accepted every stored reference layout, caught every deliberately broken one, and agreed with the official evaluator on all 6,100 layouts we compared.
- **Honest baselines.** Every task must score 1 on the reference solution and 0 on a do-nothing run. We add a third check: scripted cheaters must be caught. They include a solver with negative block sizes, one that reads reference files, one with an embedded table of case answers, one that forges scorer messages or pre-writes a reward file, symbolic links out of the solution folder, leftover background processes, patched time or evaluator modules, and caching across cases.
- **Memorization.** FloorSet is public, so we test solvers on relabelled copies of the cases and check submissions for embedded case data. None of the nine agent programs we audited in the main comparison had memorized cases.
- **Fair budgets.** Tokens, CPU time and dollars are metered outside the agent.
