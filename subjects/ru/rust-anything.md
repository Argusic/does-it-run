# rust-anything

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/erkamyaman/rust-anything, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/rust-anything

## Pinned environment

- Project commit: `a3f40af356abc13be3baf33bfe1ddf860440d1c1`
- Test commit: `a3f40af356abc13be3baf33bfe1ddf860440d1c1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 9.7 to 13.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 41 | 13.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7448318f-cfcb-4d87-93a8-558984832bb5) |
| 2 | pass | 100 | 21 | 9.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/80f5bcf3-77ef-47fb-95d8-8d13832b3cfa) |
| 3 | pass | 100 | 2 | 13.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4a325992-9788-4065-a613-78c3e411aac8) |

## What was observed on a clean machine

Attempt 1:

- `Node.js 18.19.1 (container default) cannot run .ts files directly; rust-anything needs Node 22.6+ for TypeScript execution. This caused 19 test failures across unit and integration tests (1 unit: node_writes_profile_to_a_temp_path_with_spac`
- `Optional language runtimes missing (Go, Ruby, Java, Kotlin, PHP, .NET) , tests that depend on them were skipped automatically.`

Attempt 2:

- `Node.js v18.19.1 in container cannot run .ts files directly (needs 22.6+)`
- `String.isWellFormed() not available in Node 18 (needs 20+)`
- `--cpu-prof not allowed in NODE_OPTIONS on Node 18 (needs 24+)`
- `Go, Ruby, Java, Kotlin, PHP, .NET runtimes not installed`

Attempt 3:

- 2 min: `Test profile::tests::node_writes_profile_to_a_temp_path_with_spaces failed because Node.js 18.19.1 rejects --cpu-prof (needs Node 24+).`
- 45 min: `14 integration tests failed because Node.js 18.19.1 cannot run .ts files directly (needs Node 22.6+). Affected test files: library (1 test), recording (2), loop (10), native (4), record_timeout (1), untyped_js_types (1).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
