# daffodil

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/graycoreio/daffodil, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/daffodil

## Pinned environment

- Project commit: `538c062d742958634cca3f166cc44fbd009a6b87`
- Test commit: `538c062d742958634cca3f166cc44fbd009a6b87`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 42.5 to 50.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 49 | 50.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a52cc84c-044b-4f58-8727-fa69980f3afc) |
| 2 | pass | 100 | 7 | 42.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/17839829-347f-4183-a564-fd0c58ff1880) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node is v18.19.1 but .nvmrc requires 24.19 and Angular 21 needs Node >=20`
- 12 min: `nx build process died mid-stream (log ended with no summary)`
- 25 min: `Karma tests need Chrome but no browser is installed in the container; ChromeHeadless launcher lacks --no-sandbox and crashes in this container`

Attempt 2:

- 3 min: `npm install failed because dist/eslint/daff-packages/package.json did not exist, blocking the file: dependency for eslint-plugin-daff-packages`
- 2 min: `Node.js 18.19.1 installed but project requires v24.19 (from .nvmrc and CI)`
- 2 min: `ChromeHeadless (Karma) crashed due to seccomp profile blocking syscalls; no --no-sandbox flag passed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
