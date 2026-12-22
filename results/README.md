# Prototype results

Average cost on the same 300 held-out cases. 1.0 is perfect and lower is better. Preliminary, December 2026.

| Model | Set-up | Runs | Held-out cost |
| --- | --- | --- | --- |
| Sonnet 5.5 | Freehand (minimal agent with a shell) | 2 | 1.052, 1.065 |
| Sonnet 5.5 | Independent sampling | 1 | 1.125 |
| Sonnet 5.5 | Sequential sampling | 1 | 1.137 |
| Sonnet 5.5 | OpenEvolve (evolutionary search) | 2 | 1.514, 1.741 |
| Fable 5.2 | Freehand, 300k tokens instead of 800k | 1 | 1.054 |
| Opus 5.5 | Freehand | 1 | 1.074 |
| Haiku 5.5 | Freehand | 5 | 1.250 to 1.441 |
| Haiku 5.5 | Three search methods | 12 | 1.948 to 2.734 |
| *Reference* | *[Astra](https://github.com/kai-rayward/astra-floorset), a public contest solver, equal time* | | *1.051* |

Haiku runs had a budget of 2 million weighted tokens. Sonnet and Opus runs had 800,000.

## How to read this

- Rows with one or two runs compare programs, not methods. Runs vary a lot.
- No agent-written solver beat the contest solver.
- Agents fall behind most on large designs. With 96 to 120 blocks, the Sonnet and Opus Freehand solvers cost 1.069 to 1.121, against 1.048 for Astra.
- These held-out cases have been opened. The public benchmark will use newly generated private cases.
