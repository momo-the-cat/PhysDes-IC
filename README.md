# PhysDes-IC

A benchmark for AI agents that write software for the physical design of integrated circuits. It starts with floorplanning: deciding where the large blocks of a chip go.

The agent does not place blocks by hand. It writes a solver, and the solver is run on hundreds of cases the agent has never seen. Exact geometry checks and the official cost function of the ICCAD 2026 CAD Contest Problem C decide the score.

**Status: working prototype.** One task runs end to end and has been tested on several frontier models. Packaging in Harbor with Docker is under way; the other tasks and the new private test cases are planned. The evaluation code is not in this repository yet. The order of work is in the [roadmap](docs/roadmap.md).

| Path | Contents |
| --- | --- |
| [docs/design.md](docs/design.md) | Design: tasks, scoring, run modes, anti-gaming, growth to later design stages |
| [docs/roadmap.md](docs/roadmap.md) | Roadmap: priorities, release requirements, order of work |
| [tasks/floorplan-quality](tasks/floorplan-quality/README.md) | Sample task: specification and draft agent instructions |
| [results](results/README.md) | Prototype results on 300 held-out cases |

## Data

Development cases come from Intel Labs' [FloorSet](https://github.com/IntelLabs/FloorSet) (code under Apache 2.0, data under CC BY 4.0). No FloorSet files are included here.
