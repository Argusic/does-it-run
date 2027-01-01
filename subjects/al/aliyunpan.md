# aliyunpan

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tickstep/aliyunpan, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/aliyunpan

## Pinned environment

- Project commit: `d05d19acd827ce8cc7e80a55211eb29a11ee9177`
- Test commit: `d05d19acd827ce8cc7e80a55211eb29a11ee9177`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 7.5 to 10.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 10.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2fe6e3ff-8a36-4cc9-8221-4f09940015de) |
| 2 | pass with mocks | 92 | 2 | 8.8 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/fe336253-e72b-4452-9484-d53b737756ae) |
| 3 | pass with mocks | 92 | 8 | 7.5 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/4a68128c-5d11-49e4-82d0-73e8e47aae4c) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go binary not found in container`
- 3 min: `panlogin tests crashed with nil pointer dereference connecting to localhost:8977`
- 2 min: `bolt_db_test.go TestBoltUltraFiles: nil pointer dereference walking non-existent hardcoded path`
- 2 min: `sync_db_test.go: multiple tests (TestLocalSyncDb, TestLocalGet, TestSyncDbAdd) crashed on hardcoded paths`

Attempt 2:

- 2 min: `Go compiler not found in container`
- `interactive mode panics with nil pointer dereference in cmdliner.Pause() when no real TTY available`
- 2 min: `TestGetQRCodeLoginResult loops infinitely and panics because GetQRCodeLoginResult returns (nil, error) when localhost:8977 is unreachable, then dereferences nil r.QrCodeStatus`
- 2 min: `TestBoltUltraFiles uses /Volumes/Downloads which doesn't exist; WalkAllFileFunc passes nil FileInfo on Lstat failure leading to nil pointer panic`
- 2 min: `TestLocalSyncDb uses D:\smb\feny\... path and WalkAllFile passes nil fi to walkFunc when Lstat fails causing nil dereference`
- 1 min: `sync_db_test.go TestLocalGet/TestGet/TestGetFileList/TestLocalGetFileList/TestSyncDbAdd/TestSyncDbClear open local-only DB paths and panic on nil db pointer`

Attempt 3:

- 0.5 min: `Unreachable code after if-else return in internal/plugins/plugin_util.go:66`
- 2 min: `TestBoltUltraFiles used hardcoded /Volumes/DataDisk3T and /Volumes/Downloads paths from developer machine`
- 2 min: `TestLocalSyncDb used hardcoded D:\ path and walked nonexistent directory`
- 1 min: `TestLocalSyncDbAddFileList used hardcoded Windows drive paths`
- 1 min: `TestLocalGet, TestLocalGetFileList, TestSyncDbClear, TestGet, TestGetFileList used nonexistent developer paths`
- `TestGetQRCodeLoginResult and related panlogin tests require Aliyunpan auth server at localhost:8977`
- `panlogin tests panic on nil pointer when auth server is unreachable`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
