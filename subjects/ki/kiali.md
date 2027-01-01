# kiali

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kiali/kiali, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/kiali

## Pinned environment

- Project commit: `da2138100483733b4a7f6b1a9c050ade1a7c50b5`
- Test commit: `da2138100483733b4a7f6b1a9c050ade1a7c50b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 13.7 to 36.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 29 | 32.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6781ce49-8f72-40f2-9ddc-2afea92884af) |
| 2 | pass | 100 | 27 | 36.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/79e91b50-6870-4e34-ba83-90dc8783b2e1) |
| 3 | pass | 100 | 7 | 13.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/bc5d46ca-e24f-431f-ad30-af69c167981f) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go 1.26.3 required but not installed in environment`
- 11 min: `Node.js 18 lacks corepack support and yarn 4 at packageManager version`
- `npm install --legacy-peer-deps with Node 18 failed on peer dependency conflict (monaco-editor)`
- 3 min: `yarn 4.12.0 (packageManager field) is not published to npm; only yarn 1.22.22 and 2.4.3 available`

Attempt 2:

- 2 min: `Missing Go compiler (Go 1.26.3+ required)`
- 1 min: `Node.js v18 installed but project requires >=24`
- 1 min: `yarn not available via corepack (corepack not in PATH)`

Attempt 3:

- 1 min: `Go 1.26.3 not found in system; needs go 1.26.x`
- 1 min: `Node.js v18 is installed but project requires >=24.0.0`
- 0.5 min: `Yarn 1 is installed but project requires yarn 4 (yarn@4.12.0)`
- 0.5 min: `setup-envtest binary missing for Go test runner`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
