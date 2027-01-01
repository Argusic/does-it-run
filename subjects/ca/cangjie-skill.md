# cangjie-skill

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kangarooking/cangjie-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/cangjie-skill

## Pinned environment

- Project commit: `874eb414e6414dd6d399222a7e3925206dfdb585`
- Test commit: `874eb414e6414dd6d399222a7e3925206dfdb585`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.3 to 4.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 4.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/967a58d9-fed2-47f3-bb51-ea68a2fca210) |
| 2 | pass | 100 | 5 | 1.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e5523631-32d0-44a8-8f3b-d7ee3295260b) |
| 3 | pass | 100 | 1 | 1.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1d8750cb-94f4-43f0-8a6e-cafb8ec0b67d) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `pyyaml and jsonschema missing in Python environment`
- 1 min: `Node.js v18.19.1 too old for Astro 7 website (requires >=22.12.0)`

Attempt 3:

- 1 min: `Missing Python dependencies: pyyaml, tiktoken, jsonschema`
- `Website (Astro) requires Node.js >=22.12.0, Node v18.19.1 available. vitest requires styleText from node:util (Node >=20.12)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
