# Sample task: floorplan-quality

This is the task specification. It has been run in our prototype, and is not yet packaged in Harbor format.

| Item | Value |
| --- | --- |
| Agent delivers | A solver that takes one floorplanning case and returns a position and size for every block |
| Starting state | A weak starting program (cost about 8.8 on our 100-case pilot set) |
| Files available | Problem statement, official cost code, 300 development cases with 21 to 120 blocks |
| Tools | One shell in a sandbox without internet access, a scoring command that returns set-level results only, a remaining-budget command |
| Agent budget | 800,000 weighted tokens for most models, 40,000 CPU-seconds |
| Solver limit | 10 seconds per case on one CPU core |
| Final test | 300 cases the agent never sees |

## Cost of one case

`cost = (1 + 0.5 * (wirelength_gap + area_gap)) * exp(2 * v) * r`

- The gaps are relative to a stored reference layout and cannot go below zero.
- `v` is the share of soft placement rules that are broken.
- `r` is a runtime factor, fixed at 1 in this task.
- An illegal layout costs 10. A perfect layout costs 1.0.

## Passing result

Every layout is legal, and the average cost is converted to a score. 0% is the unchanged starting program and 100% is a strong reference solver given the same time per case.

## Planned checks before release

- The no-op agent, which submits the starting program, scores 0%.
- The reference solution scores 100%.
- Scripted cheaters are caught, such as a solver that returns negative block sizes, reads reference files, embeds case answers or pre-writes a reward file.
- Grading runs in a separate verifier container, and development scoring in a sidecar, so the agent never has reference layouts.

A draft of the agent instructions for the released task is in [instruction.md](instruction.md). The prototype runs used different wording.
