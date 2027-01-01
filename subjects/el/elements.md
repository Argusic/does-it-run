# elements

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/muxinc/elements, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/elements

## Pinned environment

- Project commit: `276bc445450d69885e64b291312d78204a8f87b5`
- Test commit: `276bc445450d69885e64b291312d78204a8f87b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 14.8 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 17.7 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b3ce05a0-5b88-4e4a-b887-92df5fa18918) |
| 2 | pass | 100 | 4.5 | 14.8 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/cd9841f4-5f8d-4183-960f-3d2336f525d0) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `npm9 cannot parse lockfile: dependency downlevel-dts declares typescript@"next" (invalid semver)`
- 1 min: `All web-test-runner configs used playwrightLauncher with channel:'chrome' but no system Chrome installed`
- 1 min: `mux-active-viewer-count uses puppeteer-core chromeLauncher which needs --no-sandbox in this container`

Attempt 2:

- 0.5 min: `npm 9.2.0 semver parse error with lockfile 'typescript: next' in downlevel-dts dependency`
- 0.1 min: `npm engine-strict=true blocked install due to @astrojs/react@5.0.3 requiring node >=22`
- 2 min: `Chromium browser not found at /opt/google/chrome/chrome`
- 0.5 min: `mux-active-viewer-count used chromeLauncher which requires CHROME_PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
