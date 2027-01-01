# brooks-lint

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hyhmrright/brooks-lint, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/brooks-lint

## Pinned environment

- Project commit: `c6b786d7669d7c358288ab425cac5172342b7527`
- Test commit: `c6b786d7669d7c358288ab425cac5172342b7527`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.4 to 12.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 12.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/994f6535-af30-4e26-95da-f0e3fcffb5b7) |
| 2 | pass | 100 | 0.5 | 5.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2a82ed58-9769-4a5d-a116-8155302a26ca) |

## What was observed on a clean machine

Attempt 1:

- `Node.js v18.19.1 does not satisfy the >=20 engine requirement in package.json. Doctor test fails as a result.`
- `Lean 4 is not available on PATH. Optional verify skill cannot run.`

Attempt 2:

- 2 min: `Node.js v18.19.1 is installed but the project requires >=20 (CI reference 22). doctor reports FAIL, doctor.test.mjs fails 1 subtask.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
