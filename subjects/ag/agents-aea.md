# agents-aea

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fetchai/agents-aea, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/agents-aea

## Pinned environment

- Project commit: `696e417f9838d9716d03cfafa3a2c2ecf05065d7`
- Test commit: `696e417f9838d9716d03cfafa3a2c2ecf05065d7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 13.9 to 31.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 35 | 13.9 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/1e9dd210-60ee-4e79-8408-d92bdcd2c44e) |
| 2 | pass with mocks | 92 | 18 | 31.8 | 10 | 10 | standard | not yet reviewed | [run](https://argusic.com/run/90de5d47-14b5-49eb-9800-23039c972f17) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Python 3.12 not supported by project (requires 3.8-3.10)`
- 3 min: `pyyaml 5.4.1 fails to build on Python 3.12 (setuptools cython_sources API change)`
- 2 min: `jsonschema 4.x removed internal _validators and _types modules`
- 3 min: `pkg_resources module missing or broken with setuptools 84+`
- 5 min: `parsimonious 0.8.1 uses removed inspect.getargspec`
- 3 min: `pytest marks on fixtures deprecated in newer pytest`
- 5 min: `Click 8.5 CliRunner missing mix_stderr attr, Result requires output_bytes`
- 5 min: `cosmpy requires grpcio==1.47 which cannot build on Python 3.12`

Attempt 2:

- 5 min: `Python 3.12 not in project's required range (3.8-3.10)`
- 1 min: `PyYAML 5.4.1 does not build on Python 3.12`
- 1 min: `packaging ^21.0 (i.e. <22.0) conflicts with newer setuptools`
- 1 min: `jsonschema 4.18+ removed _validators submodule needed by AEA's validation.py`
- 1 min: `pkg_resources not available in setuptools 84.x`
- 1 min: `parsimonious 0.8.1 uses inspect.getargspec (removed in Python 3.12)`
- 1 min: `gym 0.26+ removed GoalEnv used by conftest`
- 3 min: `click 8.x removed mix_stderr attribute from CliRunner`
- 2 min: `CWD-not-restored fixture errors from test infrastructure`
- 4 min: `cosmpy dependency resolution (grpcio==1.47.0, blspy, coincurve, bip-utils, google-api compat with protobuf<4)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
