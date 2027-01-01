# dockside

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/newsnowlabs/dockside, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/dockside

## Pinned environment

- Project commit: `c5834215605e4230f9c1f6b576fd8f49b5a71629`
- Test commit: `c5834215605e4230f9c1f6b576fd8f49b5a71629`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 13.5 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 13.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/35752eac-e165-45b8-9259-655118270753) |
| 2 | pass with mocks | 92 | 48 | 17.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/45a75a1b-ab9f-4b66-9199-27df6829c01a) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Missing Perl modules (JSON, Try::Tiny, URI, Expect, Mojolicious, IO::Async, Crypt::Rijndael, Term::ReadKey, YAML::LibYAML, IO::Pty, Future) , none installed in base container`
- 1 min: `Missing shellcheck binary`
- 1 min: `test.sh install step for Perl deps tried apt-get install without root (E: Could not open lock file)`
- 1 min: `pip install ./cli creates entry point 'dockside_cli' but source file is named 'dockside', causing ModuleNotFoundError`

Attempt 2:

- 25 min: `Perl module dependencies not installed as Debian packages (cannot apt-get without root)`
- 5 min: `shellcheck not found`
- 1 min: `python3-yaml not available for YAML validation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
