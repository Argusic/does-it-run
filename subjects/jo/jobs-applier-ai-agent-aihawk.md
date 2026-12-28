# Jobs_Applier_AI_Agent_AIHawk

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/feder-cr/Jobs_Applier_AI_Agent_AIHawk, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/jobs-applier-ai-agent-aihawk

## Pinned environment

- Project commit: `eb54b9b4f75704ef0106dec17ff0560d97732f9c`
- Test commit: `eb54b9b4f75704ef0106dec17ff0560d97732f9c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 4.4 to 51.1 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.45 | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/212d759e-a896-4c74-96d4-90bce989fe16) |
| 2 | pass with mocks | 92 | 4 | 51.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/407996a8-ad6a-4b6c-ae46-43b30ab39e12) |
| 3 | pass | 100 | 0.5 | 14.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9c8cd42b-ea5b-4bb0-8138-2e3cb99c6aaf) |

## What was observed on a clean machine

Attempt 2:

- 38 min: `Invisible-playwright-mcp / Firefox and all 16 bundled plugins install cleanly; the apply flow failed with a generic ExceptionGroup leaving no diagnostics in the TUI`

Attempt 3:

- 10 min: `test_a_select_whose_form_leaves_for_another_host_is_unconfirmed_and_the_post_is_counted failed: _after() missed async cross-host navigation triggered by form.submit() via JavaScript`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
