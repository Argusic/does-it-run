# Jantt

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AhmadHassan-BTed/Jantt, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/jantt

## Pinned environment

- Project commit: `2fd3830d89090f1cd95683a18f4d715a1c704f44`
- Test commit: `2fd3830d89090f1cd95683a18f4d715a1c704f44`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.3 to 15 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 13.6 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/e6e87853-81fc-4c31-bacf-8819e7d06e4b) |
| 2 | pass | 100 | 12 | 15 | 1 | 1 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/4accb922-d354-41e5-9a00-c81c0fbd4bea) |
| 3 | pass | 100 | 0.5 | 7.3 | 4 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/93938314-a03e-4c91-81ab-bc73ad9fbc51) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `reconciler test: 'cleanly prunes dangling dependencies when predecessor tasks are deleted' failed , tombstone not found due to automated 30-day purge cutting tombstone with date 2026-09-05 on current date 2026-10-18`
- 1 min: `reconciler test: 'performs autonomous JSON maintenance: prunes expired tombstones, caps bloat, strips empty timestamps' failed , fresh tombstone not retained because date 2026-09-05 was >30 days before current date`
- 1 min: `reconciler test: 'handles tombstone lifecycle: resurrection on post-deletion edit and clean tombstone purging' failed , tombstone with date 2026-10-01 at 12:00 vs edit at 2026-10-01 12:15 both pruned by 30-day cutoff`

Attempt 2:

- 4 min: `2 failing reconciler tests: tombstone dates older than 30-day auto-prune window vs 2026-11-06 clock`

Attempt 3:

- 8 min: `Layout chart range did not include today when showToday=true and explicit meta.start/end were set (caused 'Dynamic Today\'s Line' test to fail when current date falls outside chart range)`
- 5 min: `Reconciler tests used static 2026-09-05 tombstone timestamps that became >30 days old relative to current date (2026-12-23), causing auto-prune to remove 'fresh' tombstones`
- 3 min: `After tombstone date fix, resurrection test had User B edit timestamp (2026-09-05) before User A delete timestamp (2026-12-18), preventing resurrection assertion`
- 2 min: `Layout single-year test failed after today-range fix because chart extended into 2027, making spansMultipleYears true`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
