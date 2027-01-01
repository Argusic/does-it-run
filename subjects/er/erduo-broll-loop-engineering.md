# erduo-broll-loop-engineering

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/erduo1998-cell/erduo-broll-loop-engineering, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/erduo-broll-loop-engineering

## Pinned environment

- Project commit: `0dc672f938a551b7de19a0aa903744e4081e2b3a`
- Test commit: `0dc672f938a551b7de19a0aa903744e4081e2b3a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.6 to 11.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 48 | 11.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/069ec205-8885-4f41-840e-fd43dfbac7e0) |
| 2 | pass | 100 | 8 | 6.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/e59e8b4f-afce-42ef-bd12-449ff0670f9d) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Test 'context measurement is deterministic' requires git tag v0.7.0 which is absent from this shallow clone`
- 15 min: `tar --uid/--gid/--uname/--gname are BSD tar (macOS) only; GNU tar on Linux uses --owner=0 --group=0`
- 3 min: `Test mock tarRunner called execFileAsync('/usr/bin/tar', ...) with isolated PATH lacking /usr/bin, causing gzip not found`

Attempt 2:

- 2 min: `Node.js v18.19.1 too old (needs >=22.20.0). Project require: 'engines': {'node': '>=22'}.`
- `Tests using Array.prototype.toSorted() fail on Node 18 (toSorted added in Node 20+).`
- `remotion-dom-trace.e2e.test.mjs fails: Chrome/Chromium not found ('browserExecutable' was specified as 'google-chrome' but the path doesn't exist).`
- `Main test.mjs: release-tree tests (5 tests) fail because .n symlinks from local Node install are picked up by release scanner.`
- `Main test.mjs: context measurement test (test #46) fails because git tag v0.7.0 is missing in this shallow clone.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
