# pi-desktop

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/DLYZZT/pi-desktop, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/run/2e41f200-0059-49b8-99bf-f0fd995f3cf3

## Pinned environment

- Project commit: `b05fbd40345d2bd74f7da6b66d1cfc64d867fefa`
- Test commit: `b05fbd40345d2bd74f7da6b66d1cfc64d867fefa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11 to 11.1 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 11.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2e41f200-0059-49b8-99bf-f0fd995f3cf3) |
| 2 | pass | 100 | 10 | 11 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/75fe13b3-0824-4168-88dc-4e15c9be5050) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Node.js v18 in container, project requires >=22.19`
- 0.5 min: `Electron SUID sandbox helper not configured for unprivileged container`
- 2 min: `Smoke test failed on files.index (search-unavailable)`

Attempt 2:

- 2 min: `node version too old (v18.19.1, requires >=22.19.0)`
- 1 min: `husky not found in npm prepare script`
- 1 min: `PostCSS native binding missing (@tailwindcss/oxide-linux-x64-gnu not installed as optional dep)`
- `smoke test files.index check degraded (search index unavailable in test env)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
