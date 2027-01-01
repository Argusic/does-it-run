# boost

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/laravel/boost, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/boost

## Pinned environment

- Project commit: `c0b668cd2d5e565507b5bd05ee71f8e322c660e7`
- Test commit: `c0b668cd2d5e565507b5bd05ee71f8e322c660e7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.1 to 15.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 7.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/50a41fcc-6713-47ed-8487-5ba0622fafa1) |
| 2 | pass | 100 | 15 | 15.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/08041b55-bf1c-4d2d-bf3f-bc6badac3f38) |
| 3 | pass | 100 | 17 | 6.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2b769465-612e-4f02-88e2-5d087d26ac7e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `PHP and Composer not pre-installed in container`
- 1 min: `Static PHP binary memory limit (128M) too low for ArchTest when run in full suite`

Attempt 2:

- 2 min: `PHP and Composer not installed in the container`
- 1 min: `SearchDocsTest failed: toArray()['annotations'] now includes 'title' field from updated laravel/mcp library`
- 1 min: `UpdateCommandTest afterEach cleanup: rmdir fails when .ai/skills directory is non-empty`

Attempt 3:

- 5 min: `No PHP or Composer installed in container, no root access to apt-get`
- 1 min: `SearchDocsTest expects exact ['readOnlyHint' => true] but annotations now include 'title' key`
- 1 min: `Arch test (no_debugging) crashes with 'Premature end of PHP process' at default 128M memory limit`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
