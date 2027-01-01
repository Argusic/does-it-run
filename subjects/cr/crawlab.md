# crawlab

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/crawlab-team/crawlab, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/crawlab

## Pinned environment

- Project commit: `0485310def8b4f31ea20997846a8d5e7dfc681e5`
- Test commit: `0485310def8b4f31ea20997846a8d5e7dfc681e5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 17.3 to 67 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 17.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/37b06031-8945-4e93-8122-4746c3660ffa) |
| 2 | pass | 100 | 66 | 67 | 14 | 14 | standard | not yet reviewed | [run](https://argusic.com/run/4abbafe0-c242-4291-aa9d-88e4fa11f62c) |
| 3 | pass with mocks | 92 | 29 | 29.2 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/a7c14da8-ebc1-44e1-9bd4-26da32a8dd34) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go not installed in container`
- 1 min: `Vet error: fmt.Sprintf %%s used with int port args in 6 db utility files`
- 2 min: `No MongoDB available for tests requiring DB`
- 1 min: `Persisted config.json had is_master:false blocking master mode`

Attempt 2:

- 5 min: `Go not installed in environment`
- 3 min: `pnpm not installed`
- 3 min: `MongoDB not installed`
- 1 min: `db/redis/client.go missing backoff import`
- 1 min: `db/mongo/col_test.go wrong GetMongoColWithDb arg type`
- 1 min: `db/mongo/db_test.go undefined InitMongo`
- 1 min: `core/config/config_test.go undefined InitConfig`
- 1 min: `core/task/log/file_driver_test.go wrong newFileLogDriver arity`
- 3 min: `core/task/handler/runner_test.go undefined Runner type and fields`
- 2 min: `core/utils/*.go fmt.Sprintf uses %%s for int port arg`
- 3 min: `core/node/config/config.go DefaultConfigOptions evaluated at package init before viper loads config`
- 1 min: `core/node/service/master_service_v2.go references removed DefaultConfigOptions.MaxRunners`
- 2 min: `backend/conf/config.yml missing node.master: Y`
- 1 min: `Persisted ~/.crawlab/config.json had is_master:false from prior run`

Attempt 3:

- 2 min: `core/utils/*.go: fmt.Sprintf used %s format for int port arguments`
- 1 min: `core/config/config_test.go: referenced undefined InitConfig function`
- 2 min: `core/task/handler/runner_test.go: referenced non-existent Runner type`
- 3 min: `core/task/log/file_driver_test.go: wrong newFileLogDriver signature and hardcoded /var/log/crawlab path`
- 1 min: `db/redis/client.go: missing backoff import`
- 1 min: `db/mongo/col_test.go: GetMongoColWithDb now takes *mongo.Database instead of string`
- 1 min: `db/mongo/db_test.go: referenced undefined InitMongo function`
- 1 min: `template-parser/test/general_parser_test.go: missing parser import`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
