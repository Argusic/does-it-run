# YouPlot

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/red-data-tools/YouPlot, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/youplot

## Pinned environment

- Project commit: `e67219ca88ccdc5da9f14c4a346c24b8da8ce25c`
- Test commit: `e67219ca88ccdc5da9f14c4a346c24b8da8ce25c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.5 to 10.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10.1 | 10.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/17ea2942-9cfa-44f7-8b80-661d9483eefe) |
| 2 | pass | 100 | 19 | 5.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f75f5e32-1464-448c-ae4a-449a125641fe) |
| 3 | pass | 100 | 10 | 10.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/bf6895b4-a2d3-425b-afbe-4e62ba2c840a) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Ruby not available (no system install)`
- 1 min: `gem3.2 failed: missing libyaml shared library`
- 2 min: `gem install unicode_plot failed: no ruby.h (missing ruby-dev)`

Attempt 2:

- 6 min: `Ruby not installed in container`
- 2 min: `Missing libyaml-0.so.2 for psych.so native extension`
- 3 min: `Missing ruby.h headers for native extension gems (enumerable-statistics, racc, strscan)`

Attempt 3:

- 5 min: `Ruby 3.3.6 not present in container; had to build Ruby from source`
- 2 min: `zlib extension failed to build during Ruby compilation because zlib1g-dev was not installed`
- 1 min: `fiddle extension (libffi) failed during Ruby build due to missing -fPIC static lib`
- 1 min: `psych extension (libyaml) failed, no libyaml-dev available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
