# Clouds-Against-Humanity

**Verdict: runs.** Argusic Score 92.4 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ChiefGyk3D/Clouds-Against-Humanity, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/clouds-against-humanity

## Pinned environment

- Project commit: `801e0db2ef29caaeb53164c0e37fcc2712d13940`
- Test commit: `801e0db2ef29caaeb53164c0e37fcc2712d13940`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 17.4 to 50.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 85.33 | 0.17 | 17.4 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8a4af20a-e627-4dba-b496-040bafc34e16) |
| 2 | pass | 100 | 25 | 50.8 | 4 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/393cee3d-3479-4390-8335-8dc1dd51211f) |
| 3 | pass with mocks | 92 | 5 | 23.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/edc5b44b-8007-4242-b256-88f9764d16b1) |

## What was observed on a clean machine

Attempt 1:

- `gpg and gpgconf not installed; 3 tests fail: test_every_tool_the_drill_needs_is_installed, test_the_drill_runs_and_its_output_matches_the_page, test_the_stand_in_verification_on_the_page_behaves_as_the_page_says`
- 2 min: `test_gen_wiki.py CLEAN_ENV had PATH=/usr/bin:/bin missing venv python with PyYAML`
- 5 min: `test_ipv6_lesson.py expected ::ffff:192.0.2.9 but Python 3.12 outputs hex ::ffff:c000:209`

Attempt 2:

- 8 min: `gpg and gpgconf binaries not found in /usr/bin/`
- 2 min: `gen-wiki.sh tests (test_gen_wiki.py) errored because CLEAN_ENV PATH excluded /tmp/venv/bin so the script's python3 -I could not find PyYAML`
- 2 min: `test_ipv6_lesson.py hardcoded dotted-decimal IPv4-mapped keys (::ffff:192.0.2.9) but Python 3.12+ prints them as hex (::ffff:c000:209)`
- 3 min: `hands-on-whonix-qubes test and log-shipping-hardening test gpg key generation failed because gpg hardcodes /usr/bin/gpg-agent`

Attempt 3:

- 15 min: `gpg and gpg-agent not found in /usr/bin (no root to install gnupg packages); 3 tests fail (cryptography drill, Whonix verification)`
- 5 min: `test_gen_wiki.py errors: gen-wiki.sh runs python3 -I which ignores user site-packages, and PyYAML is not in system site-packages (no root)`
- 3 min: `test_ipv6_lesson.py: Python 3.12 formats ::ffff:192.0.2.9 as ::ffff:c000:209, test expects the former`
- 3 min: `2 OpenTofu module tests fail because range() function calls are now allowed in variable expressions with tofu 1.9.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
