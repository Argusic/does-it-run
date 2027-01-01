# abogen

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/denizsafak/abogen, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/abogen

## Pinned environment

- Project commit: `08e2ee8b85bbb7a6bdbe4d21adbed3150a0f80c5`
- Test commit: `08e2ee8b85bbb7a6bdbe4d21adbed3150a0f80c5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 13 to 22.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11.2 | 22.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3b4118e7-21ae-4ff5-8f6a-62b1d9747a56) |
| 2 | pass | 100 | 18 | 13 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5c0ad248-a983-4b59-80d2-57bc53ac45ac) |
| 3 | pass | 100 | 8 | 17.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/54f9f201-4e76-4a99-b190-a3c19bd6fd0d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Debian's externally-managed Python blocked direct pip install`
- 0.5 min: `sh shell lacks source; . venv/bin/activate used instead`
- 1.5 min: `PyQt test crashed with Aborted (no display)`

Attempt 3:

- 0.2 min: `uv not initially in PATH`
- 0.5 min: `hatchling and editables not in build env`
- 2 min: `spacy-curated-transformers imported @torch.jit.script which does not exist in CPU-only torch`
- 0.5 min: `spaCy en_core_web_sm model not installed`
- 0.5 min: `PyQt tests crashed without QT_QPA_PLATFORM`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
