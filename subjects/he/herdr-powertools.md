# herdr-powertools

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/stefanoginella/herdr-powertools, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/herdr-powertools

## Pinned environment

- Project commit: `304c7c7d6f9b4fb9772396ab18140cfa9ca62032`
- Test commit: `304c7c7d6f9b4fb9772396ab18140cfa9ca62032`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 9.4 to 12.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 12.2 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/08afd556-1f24-4d0f-8ff0-747fe843004c) |
| 2 | pass | 100 | 9 | 9.4 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b204b805-0470-4758-9b01-ad8cf6a7f980) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `herdr-app and ~/.config/herdr-app were absent, so no Herdr runtime existed to load the mods.`
- 1 min: `The first herdr-app launch exited when the launching shell session ended.`
- 3 min: `node --test on the container's Node v18.19.1 failed 42/256 tests because the mods' ESM .js files were loaded as CommonJS.`
- 0.5 min: `space.new --folder /tmp/pt-demo failed with 'cannot start /bin/bash: No such file or directory' because the cwd did not exist yet.`
- 0.5 min: `Pillow was missing for docs/gallery.py --check.`
- 3 min: `herdr-pkg install returned GitHub HTTP 403 anonymous rate limit exceeded.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
