# grav

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/getgrav/grav, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/grav

## Pinned environment

- Project commit: `64c39ae93fcca07bd28f360801871d8316a8543d`
- Test commit: `64c39ae93fcca07bd28f360801871d8316a8543d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.3 to 6.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7.5 | 6.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/25adb46b-6d31-4a60-a18d-12862ed47514) |
| 2 | pass | 100 | 6 | 4.3 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/e897eabf-3a87-487a-a019-4fe5bf841a26) |
| 3 | pass | 100 | 44 | 5.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/b56b8172-0e94-4de7-ba11-3e5a27e194ae) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `GLOB_BRACE undefined in AssetsTest.php on static PHP 8.3.0`
- 1.5 min: `ComposerTest::testGetComposerLocation failed: command -v composer returned empty`
- 1 min: `Static PHP 8.3.0 lacked GD JPEG and WebP support`

Attempt 2:

- 1 min: `The container had no PHP or Composer installation.`
- 1 min: `PHP gd and zip extensions could not load because libgd.so.3 and libzip.so.4 were absent.`
- 0.5 min: `bin/grav install reported PHP's phar extension missing inside child PHP processes.`
- 0.5 min: `bin/grav install removed all 48 development packages, including Codeception and PHPUnit.`
- 1 min: `ComposerTest failed because Composer was not on PATH and expected an absolute executable location.`
- 2 min: `Every page displayed 'Session corruption detected, restarting session...' because PHP's default session path /var/lib/php/sessions did not exist.`
- 0.5 min: `The first test run had 1 failure: expected Composer path starting with '/', received 'b'.`

Attempt 3:

- 2 min: `PHP 8.3 not pre-installed in container`
- 1 min: `.dependencies file specified 'master' branch for plugins that use 'main'`
- 1 min: `GLOB_BRACE constant removed in PHP 8`
- 1 min: `First static PHP build had no JPEG support in GD`
- 2 min: `composer not findable via 'command -v composer' from PHP shell_exec`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
