# agent-spec

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ZhangHanDong/agent-spec, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/agent-spec

## Pinned environment

- Project commit: `2483398da89bd392186849bb865aae969667ac0a`
- Test commit: `2483398da89bd392186849bb865aae969667ac0a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3 to 5.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 5.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f1fc0248-fd5e-4f04-82b3-0b2fa33d6551) |
| 2 | pass | 100 | 0.67 | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b3c20761-fa29-4dc1-973f-9b3d12526cc3) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
