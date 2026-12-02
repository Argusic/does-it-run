# Clouds-Against-Humanity

**Verdict: runs with mocks.** Argusic Score 85.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ChiefGyk3D/Clouds-Against-Humanity, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/clouds-against-humanity

## Pinned environment

- Project commit: `801e0db2ef29caaeb53164c0e37fcc2712d13940`
- Test commit: `801e0db2ef29caaeb53164c0e37fcc2712d13940`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 17.4 to 17.4 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 85.33 | 0.17 | 17.4 | 3 | 2 | [run](https://argusic.com/run/8a4af20a-e627-4dba-b496-040bafc34e16) |

## What was observed on a clean machine

Attempt 1:

- `gpg and gpgconf not installed; 3 tests fail: test_every_tool_the_drill_needs_is_installed, test_the_drill_runs_and_its_output_matches_the_page, test_the_stand_in_verification_on_the_page_behaves_as_the_page_says`
- 2 min: `test_gen_wiki.py CLEAN_ENV had PATH=/usr/bin:/bin missing venv python with PyYAML`
- 5 min: `test_ipv6_lesson.py expected ::ffff:192.0.2.9 but Python 3.12 outputs hex ::ffff:c000:209`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
