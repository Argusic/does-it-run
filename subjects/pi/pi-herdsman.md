# pi-herdsman

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/boadij/pi-herdsman, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/pi-herdsman

## Pinned environment

- Project commit: `b2a64ca869a743da1f6bf4ab4b2f7b0c07f449a4`
- Test commit: `b2a64ca869a743da1f6bf4ab4b2f7b0c07f449a4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 25.8 to 34.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 28 | 34.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/60ed24c2-f6dc-48ff-ae0e-3e588e72a002) |
| 2 | pass | 100 | 2 | 25.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/f44d1526-f46e-425e-ac66-bac81a86e1a3) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18.19.1 below minimum requirement >=22.19.0`
- 10 min: `Tests failing with permission errors: Manager authority directory writable by other users (umask 0002 creates dirs as 0775)`
- 3 min: `11 test files timing out at 10000ms default timeout`
- 2 min: `SSH test fails: ssh command not found (container-smoke.test.mjs)`

Attempt 2:

- 3 min: `Node 18.19.1 was below package.json engines.node >=22.19.0, so the repository tooling could not run.`
- 15 min: `npm test cancelled 12 test files at the 10s --test-timeout; controller-api.test.ts alone takes 122s and Node applies the timeout to the whole file.`
- 12 min: `Tests failed under the container umask 0002 because fixtures created manager authority dirs as 0775, which supervision correctly rejects as group-writable.`
- 4 min: `Adding process.umask unconditionally broke Code Mode worker sandboxes with 'Setting process.umask() is not supported in workers'.`
- 4 min: `scripts/container-smoke.test.mjs failed with 'ssh: command not found' (exit 127).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
