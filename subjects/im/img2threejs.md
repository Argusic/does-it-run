# img2threejs

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/img2threejs/img2threejs, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/img2threejs

## Pinned environment

- Project commit: `6e60b5e22419464b4853e01ddb6c0e6f6659a733`
- Test commit: `6e60b5e22419464b4853e01ddb6c0e6f6659a733`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.5 to 28.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 28.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/10f2e903-8c77-41d2-be67-728c6a2f9744) |
| 2 | pass | 100 | 0 | 7.5 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bfd20c3e-8f58-4ea5-98bc-2b703cf48202) |
| 3 | pass | 100 | 0 | 11 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/023d2e1a-99ac-4d2b-a5c1-5cf16eca9f14) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `test_vertex_paint.TypeScriptParity.test_python_and_typescript_agree_on_every_sample_point failed because Node 18 does not support --experimental-strip-types (requires Node >=22)`

Attempt 2:

- 7 min: `Test test_python_and_typescript_agree_on_every_sample_point failed because node --experimental-strip-types requires Node 22+ but container has Node 18`

Attempt 3:

- 8 min: `Node.js 18.19.1 does not support --experimental-strip-types (required by test_vertex_paint.TypeScriptParity.test_python_and_typescript_agree_on_every_sample_point)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
