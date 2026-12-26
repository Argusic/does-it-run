# sdk

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zapier/sdk, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/run/b4d80373-c9e6-4159-a807-73e363c90231

## Pinned environment

- Project commit: `632c4e4fe103260215431bfc3e1081c943736910`
- Test commit: `632c4e4fe103260215431bfc3e1081c943736910`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2 to 4.2 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.15 | 2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b4d80373-c9e6-4159-a807-73e363c90231) |
| 2 | pass | 100 | 35 | 4.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/52267c1e-370b-4a77-8ef1-9154fd7c2cd5) |

## What was observed on a clean machine

Attempt 1:

- 0.15 min: `CLI (npx zapier-sdk) crashes on Node 18.19.1: wrap-ansi/string-width uses /v regex flag, unsupported before Node 20. SDK library works fine.`

Attempt 2:

- 12 min: `CLI v0.98.1 (latest) incompatible with Node 18 , transitive dep string-width@8.3.0 uses /v regex flag (Node 20+ only)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
