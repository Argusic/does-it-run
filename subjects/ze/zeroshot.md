# zeroshot

**Verdict: runs.** Argusic Score 97.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/the-open-engine/zeroshot, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/zeroshot

## Pinned environment

- Project commit: `63d4832da7f2a9ec7d61c3b0cb123b1e88bfb18a`
- Test commit: `63d4832da7f2a9ec7d61c3b0cb123b1e88bfb18a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7 to 25.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 28 | 25.4 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d9e085fc-ddbc-4d7b-929b-183f5a014237) |
| 2 | pass | 100 | 2.1 | 7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3f0ee456-3b94-465a-b6f0-f7122c630417) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `npm global install failed EACCES on /usr/local prefix`
- 5 min: `rustc/cargo missing from container`
- 8 min: `cargo link died with Bus error / No space left on device (36G debug target on 40G root)`
- 10 min: `test fetch_waits_for_automatic_maintenance fails: git 2.43 runs maintenance without --no-detach; repo requires git >= 2.47 and fixture hardcodes /usr/bin/git`

Attempt 2:

- 0.5 min: `Rust toolchain not present in container`
- 0.3 min: `npm install -g @the-open-engine-company/zeroshot fails: EACCES on /usr/local/lib/node_modules/ and install.js refuses dev version 0.0.0-development`
- `Test 'native_v2_hosting::repository::tests::fetch_waits_for_automatic_maintenance' fails: Git 2.43.0 in this container does not automatically invoke 'git maintenance run --auto' during fetch, so the test cannot find the expected trace event`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
