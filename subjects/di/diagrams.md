# diagrams

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mingrammer/diagrams, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/diagrams

## Pinned environment

- Project commit: `0cd0d84016087eead0f7a5b747571b3f92b56726`
- Test commit: `0cd0d84016087eead0f7a5b747571b3f92b56726`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.3 to 7.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 3.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/cb62943f-1cde-48ff-a567-4ef6a16f948a) |
| 2 | pass | 100 | 12 | 7.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b054c335-d60a-4a73-a5a2-42f0c58c835d) |
| 3 | pass | 100 | 5 | 5.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e0ba5578-88a1-4366-9249-3484cd8ed8d6) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `PEP 668 prevents global pip installs (Ubuntu 24.04)`
- 1 min: `Graphviz system binary not installed`
- 0.5 min: `pytest not installed in the environment`

Attempt 2:

- 10 min: `Graphviz binary (dot) not found on system - required for rendering diagrams`
- 2 min: `Graphviz PNG plugin (libgvplugin_gd) missing libgd dependency`

Attempt 3:

- 3 min: `Graphviz system package (dot binary) not installed - no root access for apt install`
- 2 min: `dot binary crashed with SIGSEGV on any input due to missing plugin config file (config6a)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
