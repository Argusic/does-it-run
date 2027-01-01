# dsh-our-free-model

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Ebony-Vinyl/dsh-our-free-model, licensed NOASSERTION, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/dsh-our-free-model

## Pinned environment

- Project commit: `de28949bf73627aa8f746f3ebf98ac77adecd7a1`
- Test commit: `de28949bf73627aa8f746f3ebf98ac77adecd7a1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 5.5 to 16.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 16.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/569d4478-3113-4411-888e-7a8184e921b3) |
| 2 | pass with mocks | 92 | 6 | 5.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/cafd47ec-d57a-4d15-82f4-26c6d22b6ca9) |
| 3 | fail | 80 | 42 | 6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/adb5d9ee-459d-4291-a137-8202a1faa2bf) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 too old (requires ^22.19.0 or >=24.0.0)`
- 2 min: `catalog/dsh-plugin.json and catalog/provenance.json sourceRevision pointed at commit 4d31dc8 which does not exist in the squashed clone`

Attempt 2:

- 1 min: `catalog/dsh-plugin.json and catalog/provenance.json referenced rev 4d31dc8 but only rev de28949 exists in this shallow clone`

Attempt 3:

- 15 min: `Node v18 system default lacks Promise.withResolvers() (requires Node >=22), causing picker-test.mjs and vault-test.mjs failures`
- 8 min: `catalog/provenance.json and catalog/dsh-plugin.json had stale sourceRevision (4d31dc8 instead of de28949) from shallow-clone catalog re-sign`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
