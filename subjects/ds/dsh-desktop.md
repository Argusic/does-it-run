# dsh-desktop

**Verdict: runs.** Argusic Score 58 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dataelement/dsh-desktop, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/dsh-desktop

## Pinned environment

- Project commit: `87df2859444d4f62ff3ac2de89a633719c788cc3`
- Test commit: `87df2859444d4f62ff3ac2de89a633719c788cc3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 12.7 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ac5327ff-ba53-45c2-ba32-2e673f38f3ef) |
| 2 | pass | 100 | 27 | 30.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/49cbb36e-2929-49a4-bebe-c3bd91e0623a) |
| 3 | fail | 16 | 1 | 12.7 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/76857bbf-1057-43a7-9918-c5a05c3aa011) |

## What was observed on a clean machine

Attempt 2:

- 10 min: `Office runtime preparation fails on Linux (unsupported platform linux/x64) - scripts/office-runtime/prepare.mjs throws`
- 1 min: `Electron sandbox fails in container without CAP_SYS_ADMIN`
- 2 min: `Node.js v18 (system) is too old; project requires Node 22+`
- `26 tests fail on Linux - all related to unsupported Linux platform (Office/Python runtime, Harness native subprocess, font rendering)`

Attempt 3:

- 1 min: `Default Node.js was 18.19.1 but docs/CI require Node 22.`
- 2 min: `npm test pretest and npm run build both fail with 'Office runtime: unsupported native target linux/x64' (exit 2).`
- 2 min: `Normal-profile launch failed Harness startup because required dsh-desktop-office could not find .build/office-runtime/primary-runtime/runtime.json.`
- 1 min: `Launching as 'electron out/main/index.js' made app.getAppPath() resolve to out/main, so splash and patch resources failed with ERR_FILE_NOT_FOUND.`
- 3 min: `Full Vitest run had 26 failures, 2000 passes and 5 skips; 25 failures require the unsupported Linux Office runtime and 1 asserts Windows font/PDFium layout.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
