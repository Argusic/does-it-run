# fable51-worlds

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/PhiloLabs/fable51-worlds, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/fable51-worlds

## Pinned environment

- Project commit: `d24028466530a15d58d3d94537e6317b84101589`
- Test commit: `d24028466530a15d58d3d94537e6317b84101589`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.7 to 64.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 64.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/de8b6108-8a20-4329-8d55-49ff6ea34614) |
| 2 | pass | 100 | 5 | 5.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/056b12cf-f379-4c33-8fac-b550dc2413ea) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `death-star-trench-run package.json missing all runtime dependencies`
- 3 min: `union-square-sf vite 8 requires Node >=20 but container has Node 18`
- 2 min: `Playwright 1.62 requires Node >=20, incompatible with Node 18`

Attempt 2:

- 2 min: `Node.js v18 incompatible with Vite 8 and TypeScript 7 in union-square-sf and union-square-sf-gpt-astra`
- 1 min: `Playwright >=1.62 requires Node 20, breaking Playwright usage`
- 0.5 min: `death-star-trench-run has no Three.js dependency in package.json`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
