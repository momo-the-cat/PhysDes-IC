# Roadmap

December 2026. This plan changes as work lands; the [design document](design.md) describes the benchmark itself.

## Priorities

1. **PhysDes-IC v1: floorplanning.** The 12 floorplanning tasks, packaged in Harbor with Docker and scored on sealed cases. This comes first.
2. **The generations mode.** A study of self-improvement: agents inherit the notes and solvers of earlier runs.
3. **The team mode.** Several agents share one budget. Built after the first two, on the Harbor version, so the infrastructure is written once.

## 1. Benchmark v1

### Requirements

| Area | Requirement |
| --- | --- |
| Isolation | Each task is graded in a separate verifier container. Case truth exists only in the verifier image, never in the agent's container. Tasks have a single step. |
| Scoring during a run | The development scorer runs in a sidecar container that holds the development truth. The agent calls it over the local network and never mounts its files. |
| Feedback | Set-level results only: the mean costs, the number of legal layouts, counts of broken rules and error messages, on fixed folds or the whole development set. No per-case gaps, which would let an agent rebuild the hidden reference values. |
| Sealed cases | A case generator with secret seeds that also produces the stored reference layout of each case. Every generated set is checked against the public contest cases: the cost of the stored layouts, the mix of broken boundary and grouping rules, and the form of the shape-sharing rules. The generator code can be public; seeds and sealed cases are kept private and replaced with each version. |
| Case mixes | Full size range, large cases only, and cases with many placement rules, each with 300 sealed cases. |
| Timing | Each solver runs pinned to its own physical CPU core, with Numba and OpenMP limited to one thread. The time limit is wall-clock, as in the contest, with a CPU-time guard. Each host is calibrated by timing the reference solver on a fixed set of cases. |
| Score | Raw cost is always reported, unweighted and contest-weighted. The normalized score is a log scale of the distance to the best possible cost of 1.0: 0 for the unchanged starting program, 1 for the reference solver, and above 1 allowed. The reference solver is a baseline row, not part of the formula. |
| Starting and reference programs | Weak start: a minimal feasible solver. Mid-strength start and reference solution: solvers we write and release under an open licence, with no constants fitted on any case set. |
| Speed objective | Median solve times measured on the benchmark hardware, not taken from the contest. |
| Scorer hardening | The solver's own output cannot affect the timing or the result protocol. A solver that hangs at start-up cannot hold the scorer. Hidden files in a submission are handled the same way during the run and at final scoring. |
| Cheater checks | Every task must score 0 for a do-nothing agent and 1 for the reference solution, and must catch scripted cheaters: negative block sizes, reading reference files, an embedded table of case answers, forged scorer messages, a pre-written reward file, symbolic links out of the solution folder, leftover background processes, patched time or evaluator modules, caching across cases, and network use. |
| Hygiene | Canary strings in every task file, pinned image digests, SHA-256 manifests for every case file, no network for the agent or the verifier. |
| Checks in `tests/` | The official cost functions, the exact geometry checker, and the memorization check on relabelled copies of the cases. |
| Licences | Attribution under CC BY 4.0 for every case derived from FloorSet. |

### Order of work

1. A Docker image for the solver environment, and the scorer with core pinning and the hardening fixes.
2. One task end to end: weak start, layout quality, full size range, separate verifier, sidecar scorer, set-level feedback.
3. The case generator and its validation against the public cases.
4. The reference solver and the normalized score, with the do-nothing, reference and cheater checks.
5. The other 11 tasks, our own speed medians, canary strings and manifests.

## 2. The generations mode

A first small experiment ran with Haiku 5.5: three fresh runs, then three runs each of a second generation that inherited the first generation's lessons, the lessons plus its best solver, or nothing. Inheriting lessons looked better than a fresh start. That is not settled, because the runs stopped early and spent different amounts. Lessons alone also did better than lessons plus the inherited solver.

The full study changes the design:

- **Stopping.** A run that stops early is restarted until its budget is spent, as in the solo runs.
- **Controls.** A fresh run with the same total budget as both generations together. A placebo run that inherits shuffled lessons or a blank template. A transfer test that inherits lessons from a different task.
- **Lessons.** Claims about scores must cite the scoring call that supports them, and a script rejects those that don't. Local engineering notes, such as profiling results, are tagged as local and need no citation.
- **Anchoring.** We test whether an inherited solver keeps the next generation from finding a better design.
- **Scale.** At least three runs per arm, every final program scored on sealed cases, run inside the Harbor tasks.

## 3. The team mode

- Every model request and scoring call is tagged with the agent that made it.
- Prompt caching is counted per agent, so a team gets no discount over a single agent. Uncached token totals are reported beside it.
- Each run gets its own CPU cores, so team members never share cores during scoring.
- The wall-clock limit is a safety stop only, because it favors parallel agents.
- A setting in which a stronger model writes the instructions and loop for weaker agents is compared with three baselines at matched cost: independent sampling, sequential refinement, and the stronger model working alone.
- In the first version, the coordinating model may change only the prompts and the outer loop, not the sandbox, the tools or the scorer.
