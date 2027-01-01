# oak-keyring

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OpenKeyring/oak-keyring, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/oak-keyring

## Pinned environment

- Project commit: `6336b983dcf021f23270615e42af1023ef86333f`
- Test commit: `6336b983dcf021f23270615e42af1023ef86333f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 17.9 to 50.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 17.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bc4d0a48-e54d-454d-bb1b-9bae9c4ef480) |
| 2 | pass | 100 | 2.75 | 50.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1fd32ac6-909e-40c8-8309-f63d6494eed4) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `e2e test sync_uploads_pending_records_to_cloud and sync_download_restores_encrypted_private_cloud_metadata failed intermittently: race condition between async health check resetting sync_status to Pending after SyncCompleted marked records`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
