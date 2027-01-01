# codemirror-editor-vue3

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rennzhang/codemirror-editor-vue3, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/codemirror-editor-vue3

## Pinned environment

- Project commit: `5636c6f783778ab51deb7b3b9c671d8f93b65eeb`
- Test commit: `5636c6f783778ab51deb7b3b9c671d8f93b65eeb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 3.1 to 10.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 10.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/eba6232a-f1a2-4fe1-bf65-588843e82b20) |
| 2 | fail | 80 | 4 | 3.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c6e1b61d-5b5e-4dac-81a7-cf5ec1193b6f) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `pnpm not installed and global npm install lacked write permission to /usr/local`
- 1 min: `Nohup-started vite dev server died when its shell exited`

Attempt 2:

- 1 min: `pnpm not installed in container`
- 1 min: `pnpm install blocked by unapproved build scripts (esbuild, ejs, vue-demi, yorkie)`
- `pnpm audit engines warning: @achrinza/node-ipc@9.2.2 wants Node 8|10|12|14|16|17, not Node 18`
- 1 min: `pnpm lint:eslint failed: no-var error in packages/src/components/presetMode/log/utils.js line 2`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
