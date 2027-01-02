# Weave-Office

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Jamailar/Weave-Office, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/weave-office

## Pinned environment

- Project commit: `f6fc3fbf090c726e6f255c654db6725d16f689d4`
- Test commit: `f6fc3fbf090c726e6f255c654db6725d16f689d4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 11.8 to 11.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 11.8 | 2 | 2 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/b407f0e9-dcb7-4c56-bb8f-34cecc053c89) |

## What was observed on a clean machine

Attempt 1:

- 7 min: `Rust toolchain (1.95.0) not installed`
- 3 min: `External font/translation data (CRAFT_FONTS_DIR, WEAVE_DOCUMENT_FONTS_DIR, CRAFT_I18N_DIR) not present`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
