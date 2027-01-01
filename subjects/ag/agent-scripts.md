# agent-scripts

**Verdict: runs.** Argusic Score 91.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/steipete/agent-scripts, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/agent-scripts

## Pinned environment

- Project commit: `d15557c94fa1b92870d6901dbf07615eadf6dd34`
- Test commit: `d15557c94fa1b92870d6901dbf07615eadf6dd34`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.2 to 25.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 2.5 | 25.7 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/db72e9e3-9662-4f35-abc3-2326bef4dd10) |
| 2 | pass | 80 | 2 | 9.8 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/331f6b6f-0ae7-48c9-be21-c01f2f392489) |
| 3 | pass | 100 | 7 | 7.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7cf21980-c407-44b6-8400-68baeec55d33) |

## What was observed on a clean machine

Attempt 1:

- 0.3 min: `pyyaml Python package not available (system Python managed by apt, no user pip allowed)`
- `No Chrome/Chromium binary available - browser-tools start cannot launch a browser`
- `Ruby psych C extension (YAML parser) could not compile due to missing libyaml system library`

Attempt 2:

- `mac-release-provider.test.sh full suite hangs without tmux (direct-refs-only mode passes 10/10)`

Attempt 3:

- 1 min: `octopool-audit.sh uses macOS-only 'stat -f '%Lp'' syntax (line 99)`
- 1 min: `octopool-audit test uses /bin/zsh -n which is not available on Linux (line 154)`
- 2 min: `validate-skills and test-maintainer-orchestrator-policy are Ruby scripts; ruby not installed`
- `npm packages (commander, puppeteer-core) require Node >=22 but container has Node 18; engine warnings on install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
