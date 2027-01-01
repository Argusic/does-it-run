# airrecord

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sirupsen/airrecord, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/airrecord

## Pinned environment

- Project commit: `06a65af5f0757192662454a6fa7a466020957eaa`
- Test commit: `06a65af5f0757192662454a6fa7a466020957eaa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 7.6 to 11.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 11.5 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/97ca1627-9a9c-4783-9a38-4843d082ae67) |
| 2 | pass with mocks | 92 | 5 | 7.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2c886385-9c27-4c23-bd9f-3542c3426675) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Ruby not installed in container`
- 1 min: `Shared library libruby-3.2.so.3.2 not found`
- 1 min: `gem/bundler scripts use #!/usr/bin/ruby3.2 shebang not found in PATH`
- 1 min: `rubygems.rb requires rbconfig from arch-specific lib dir`
- 1 min: `libyaml-0.so.2 not found for psych YAML extension`
- 2 min: `Native gem extensions fail: missing ruby.h header for mkmf`
- 1 min: `associations_test.rb uses MiniTest::Test instead of Minitest::Test`

Attempt 2:

- 3 min: `Ruby (3.2) not installed in container`
- 1 min: `gem/bundle/bundler scripts had shebang #!/usr/bin/ruby3.2 which does not exist`
- 0.5 min: `Missing libyaml-0.so.2 required by psych.so`
- 0.1 min: `MiniTest typo in test/associations_test.rb caused NameError`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
