# ai-agent-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MoizIbnYousaf/ai-agent-skills, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/ai-agent-skills

## Pinned environment

- Project commit: `6d95c788aa22ce39a4807b9a4c31c758a2036dc6`
- Test commit: `6d95c788aa22ce39a4807b9a4c31c758a2036dc6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.8 to 19.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 13.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a710de88-fae9-4927-a72f-dd9f84fc04cd) |
| 2 | pass | 100 | 20 | 19.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/23a8a920-3118-4edf-978d-31e367af1b59) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `mktg collection count outdated (expected 53, actual 76)`
- 3 min: `No release notes for package version 4.3.2`
- 3 min: `README 'What's New' section and CHANGELOG missing 4.3.2 entry`

Attempt 2:

- 3 min: `Test expected 53 mktg skills but catalog had 76 , collection definition in skills.json was stale`
- 3 min: `No release notes file for 4.3.2, no CHANGELOG entry, no 'What's New' section in README`
- 1 min: `README generated sections (stats/shelves/collections/sources) out of sync with skills.json`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
