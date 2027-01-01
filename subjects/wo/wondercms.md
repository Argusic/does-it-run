# wondercms

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/WonderCMS/wondercms, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/wondercms

## Pinned environment

- Project commit: `7dae4c93f266c05ca6563a96e9f0168f2defe399`
- Test commit: `7dae4c93f266c05ca6563a96e9f0168f2defe399`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 8.8 to 23.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 8.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/45a006f3-319a-460c-bfb0-29591bab02d2) |
| 2 | pass | 100 | 15 | 23.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d4094ede-4449-4f12-bc44-6a0a67bedc35) |

## What was observed on a clean machine

Attempt 2:

- 8 min: `Missing PHP extensions (dom, mbstring, phar, tokenizer, xmlwriter, xml, curl, zip) required by phpunit and the application; also session.save_path not writable`
- 2 min: `testLoginAction: alert('test', '<script>alert("Wrong password")</script>') used wrong class 'test' instead of 'danger' and HTML-wrapped message instead of plain 'Wrong password.'`
- 3 min: `testChangePasswordAction: alert called after logoutAction(true) which unsets $_SESSION['alert'] and calls redirect()/die(); also alert message was HTML-wrapped`
- 2 min: `testChangePasswordAction: test missing $_POST['repeat_password'] and new_password 'test' was shorter than MIN_PASSWORD_LENGTH (8)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
