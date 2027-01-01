# notectl

**Verdict: runs.** Argusic Score 97.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Samyssmile/notectl, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/notectl

## Pinned environment

- Project commit: `26a11a2e25691fa5c39bccd3a915fce4927d9c5a`
- Test commit: `26a11a2e25691fa5c39bccd3a915fce4927d9c5a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.1 to 15.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 1 | 4.1 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5e783ca9-0815-4ba5-b6b1-318e2a073d8f) |
| 2 | pass | 100 | 5 | 15.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/da006c69-71c3-4d06-a752-54daeeda705e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm not installed in container`
- 2 min: `Node.js 18 missing styleText from node:util (rolldown dep)`
- 1 min: `Node 22.11.0 too old for Vite/Astro (need 22.12+)`
- `examples-angular build fails: needs Node 22.22.3+`

Attempt 2:

- 1 min: `Node.js version mismatch: system has v18, project requires v22 for build tooling`
- 1 min: `pnpm not found in PATH`
- 1 min: `rolldown@1.2.3 optional native binding @rolldown/binding-linux-x64-gnu not installed by pnpm`
- `ng-packagr fails with ERR_REQUIRE_ESM for commander package under Node 22.0.0`
- `Astro docs-site requires Node >=22.12.0, only 22.0.0 available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
