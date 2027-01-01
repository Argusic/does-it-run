# northcinder

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cinderline/northcinder, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/northcinder

## Pinned environment

- Project commit: `d1343096a7afff58e0aee4fbf608daf2fa28dc03`
- Test commit: `d1343096a7afff58e0aee4fbf608daf2fa28dc03`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 5.2 to 18.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 18.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/720a2d66-b537-4195-b879-68e3329ad9d1) |
| 2 | pass with mocks | 92 | 5 | 5.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/87245180-4849-4588-9b4a-8b359c681155) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Container Node is v18.19.1 but the workspace requires Node >=20 (site needs >=22.12) and no root/sudo is available to install a system package`
- 3 min: `packages/orders reminder test 'uses the Phoenix buyer-local date' failed under the container's UTC default (expected outcome not_due but code used process-local date)`
- 4 min: `service trust-tranco mtime hot-reload test failed: back-to-back writes get identical mtime on this filesystem, so the lookup saw no change`
- 2 min: `client readme-links test failed: ENOENT /work/repo/AGENTS.md (file absent from the checkout but required by the test)`

Attempt 2:

- 1 min: `Node.js 18 installed but project requires >=20`
- 1 min: `site package (private) requires Node >=22.12 for Astro`
- 1 min: `packages/orders reminders test fails in UTC timezone (expects America/Phoenix)`
- 1 min: `client readme-links test expects AGENTS.md file at repo root`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
