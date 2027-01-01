# chart-releaser-action

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/helm/chart-releaser-action, licensed Apache-2.0, written in Shell.

Evidence and recordings: https://argusic.com/subject/chart-releaser-action

## Pinned environment

- Project commit: `3e001cb8c68933439c7e721650f20a07a1a5c61e`
- Test commit: `3e001cb8c68933439c7e721650f20a07a1a5c61e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.2 to 16.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 13 | 16.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b9af7853-ef3e-4061-b269-3dc91db05c27) |
| 2 | fail | 50 | 2 | 2.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/0475eac1-5526-4320-bf26-25eaf50dc03d) |

## What was observed on a clean machine

Attempt 1:

- `chart-releaser v1.7.0 GetPushURL panics on non-HTTPS git remote URLs`
- `RUNNER_TOOL_CACHE env var not set when running cr.sh outside GitHub Actions`

Attempt 2:

- 1 min: `cr upload failed: needs GitHub API access (origin/gh-pages remote) and real GitHub token`
- 1 min: `cr index failed: needs GitHub API access to fetch existing index from origin/gh-pages`
- 1 min: `helm not installed in container`
- 0.5 min: `RUNNER_TOOL_CACHE environment variable not set`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
