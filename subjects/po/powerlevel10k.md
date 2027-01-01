# powerlevel10k

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/romkatv/powerlevel10k, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/powerlevel10k

## Pinned environment

- Project commit: `7ddd1b2715c3844275214347a3572ac1fdd6dc39`
- Test commit: `7ddd1b2715c3844275214347a3572ac1fdd6dc39`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.5 to 6.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 4.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/71b683b5-5c12-4b06-b7c8-555b2f881c54) |
| 2 | pass | 100 | 5 | 6.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4042124b-5536-4ef5-834a-46d6e17cc141) |
| 3 | pass | 100 | 3 | 2.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/dba9d1ba-a52a-4de9-a9f1-16cdc9dafc21) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Zsh not installed in container`
- 2 min: `gitstatusd binary not pre-built and system libgit2 API incompatible`

Attempt 2:

- 1 min: `zsh not installed in container`
- 1 min: `gitstatusd binary not present in usrbin/`
- 1 min: `add-zsh-hook warnings on theme load in non-interactive shells`

Attempt 3:

- 2 min: `Zsh not installed in container; no root access for apt-get install`
- 1 min: `zsh modules not found at default path /usr/lib/x86_64-linux-gnu/zsh/5.9/ (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
