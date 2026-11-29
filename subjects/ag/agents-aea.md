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
- Valid runs: 1; wall time 13.9 to 13.9 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 35 | 13.9 | 8 | 8 | [run](https://argusic.com/run/1e9dd210-60ee-4e79-8408-d92bdcd2c44e) |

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

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
