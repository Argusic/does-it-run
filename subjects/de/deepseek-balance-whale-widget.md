# DeepSeek-Balance-Whale-Widget

**Verdict: runs.** Argusic Score 83.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/deepseek-balance-whale-widget

## Pinned environment

- Project commit: `770d3f55ff40284eb244fff33fc9ed4654be8a45`
- Test commit: `770d3f55ff40284eb244fff33fc9ed4654be8a45`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 9.7 to 30.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 29 | 30.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d44d111c-82de-497a-9d83-08f3c4b9695e) |
| 2 | pass | 100 | 22 | 23.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/47ec1383-7ed9-469a-a49f-ebd76cdb9d47) |
| 3 | pass | 100 | 9 | 9.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/bd69f0e9-fea4-4f4c-802c-e6de4843dfbd) |

## What was observed on a clean machine

Attempt 1:

- 20 min: `dsh web server requires a PTY/TTY to stay alive and fails silently without one`

Attempt 2:

- 3 min: `Node.js v18 too old , DSH requires >=22; many packages required >=20`
- 2 min: `npm global install failed (EACCES , /usr/local locked down)`
- 5 min: `DSH profile not initialized; web profile had no package.json or bundle deps`
- 4 min: `Native binary node-addon-require-builtin-linux-x64-gnu not installed (optionalDependency npm skipped)`
- 3 min: `DSH web process exited silently after URL printed , nohup from wrong CWD lost module resolution`

Attempt 3:

- 2 min: `Node.js v18.19.1 不支持 DSH 编译包中的 /v 正则标记（需要 v22+）`
- 1 min: `DSH 缺少原生 addon node-addon-require-builtin-linux-x64-gnu（可选依赖未安装）`
- `DSH web 初次启动失败：connection.requestRejection 缺失（预期行为，插件自带安全层正常工作）`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
