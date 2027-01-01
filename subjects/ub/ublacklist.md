# ublacklist

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iorate/ublacklist, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/ublacklist

## Pinned environment

- Project commit: `c395a019443bd2a1a842ac84fc697298cfd356f0`
- Test commit: `c395a019443bd2a1a842ac84fc697298cfd356f0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.2 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2f218883-155f-4688-81a7-da350ebd185c) |
| 2 | pass | 100 | 2 | 1.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/eb509716-a6cf-4d6a-a460-505b0f50cb55) |
| 3 | pass | 100 | 0.5 | 1.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c54043e1-0b80-417d-8f52-f3341b619525) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `pnpm not found in PATH , needed npm install -g to user prefix`
- 3 min: `Build failed: builtin/ submodule empty , 10 esbuild resolution errors for #builtin/serpinfo/*.yml imports`

Attempt 2:

- 0.5 min: `Git submodule 'builtin' not initialized (empty builtin/ directory)`

Attempt 3:

- 0.8 min: `Git submodule 'builtin' not initialized , empty directory at builtin/`
- 1.8 min: `pnpm not installed on system PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
