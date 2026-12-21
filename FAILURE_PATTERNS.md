# Failure patterns

What the clean machine printed when a project was installed and run, grouped by kind. Computed from 21013 observed error lines in 9527 valid runs of 4355 tested subjects (generated 2026-12-21).

A line is placed in the first group below whose rule it matches, in the order shown; anything else is "Other". The percentages are shares of all observed error lines.

| Pattern | Error lines | Share | Subjects affected |
|---|---|---|---|
| Port already in use | 19 | 0.1% | 17 |
| Permission denied | 171 | 0.8% | 151 |
| Missing system library or header | 1086 | 5.2% | 523 |
| Tool, runtime or component not installed | 3569 | 17.0% | 2046 |
| Version mismatch | 2247 | 10.7% | 1452 |
| Missing configuration or secret | 413 | 2.0% | 338 |
| Source or download problem | 256 | 1.2% | 202 |
| Network, timeout or service unreachable | 424 | 2.0% | 354 |
| Dependency install or resolution failed | 2428 | 11.6% | 1537 |
| Build or compile step failed | 840 | 4.0% | 654 |
| The project's own tests failed | 2489 | 11.8% | 1304 |
| Expected file or data not present | 341 | 1.6% | 290 |
| Error inside the project's code | 233 | 1.1% | 195 |
| Other | 6497 | 30.9% | 2589 |

## Port already in use

A second process wanted a port that was already taken.

Example runs:

- bramble, attempt 1: https://argusic.com/run/86fee78c-2eeb-46ef-b0ac-e79d42644964
- CaddyProxyManager, attempt 1: https://argusic.com/run/05414b07-cac1-4717-a638-70535be860c3
- deco, attempt 2: https://argusic.com/run/4ba3f551-dc8d-445b-b4ce-2ea9a6521ddf

## Permission denied

The step needed rights the clean machine user does not have.

Example runs:

- agent-browser, attempt 1: https://argusic.com/run/5084027b-e339-48b7-8129-f7b2ed9cef9a
- agent-browser-cli, attempt 1: https://argusic.com/run/7afa98a3-8241-4f21-8f69-ff5adcf2854f
- agent-desktop, attempt 1: https://argusic.com/run/377fd137-bbac-4242-80cb-7b2cf667b854

## Missing system library or header

A build or launch step needed a system package that was not installed.

Example runs:

- 0ad, attempt 2: https://argusic.com/run/19c34cdc-acd7-4d8f-ba3a-b6f02169729a
- actsasindexed, attempt 1: https://argusic.com/run/36daae6d-2ae3-42d9-b136-bf1252f43773
- addok, attempt 1: https://argusic.com/run/3ce89028-aef1-4fd5-840a-9a0c5bfebb20

## Tool, runtime or component not installed

A language, tool or component the project needs was not present on the clean machine.

Example runs:

- 0ad, attempt 1: https://argusic.com/run/7c49b658-925d-4dc5-9752-5ad0a54e9d0b
- 10x, attempt 1: https://argusic.com/run/b1dd685d-6833-46e9-a645-306bfa854f57
- 1flowbase, attempt 2: https://argusic.com/run/70d3d497-1a0f-493c-96e6-2e761ee342bb

## Version mismatch

The tool or language version on the machine did not match what the project asks for.

Example runs:

- 0ad, attempt 2: https://argusic.com/run/19c34cdc-acd7-4d8f-ba3a-b6f02169729a
- 100x-engineer-skill, attempt 2: https://argusic.com/run/fcf35f14-dbe0-4a69-b4b0-1e586e20bd45
- 1flowbase, attempt 2: https://argusic.com/run/70d3d497-1a0f-493c-96e6-2e761ee342bb

## Missing configuration or secret

The project expected a setting, key or file that a fresh checkout does not carry.

Example runs:

- act, attempt 2: https://argusic.com/run/dccb25c2-4bdf-47c0-9fd1-3739327b1e3a
- agent-browser, attempt 1: https://argusic.com/run/5084027b-e339-48b7-8129-f7b2ed9cef9a
- agent-orchestrator, attempt 3: https://argusic.com/run/8f74191d-5506-4af7-9502-a550b43d2f36

## Source or download problem

A repository, submodule or file could not be fetched as the instructions describe.

Example runs:

- 1JPM, attempt 1: https://argusic.com/run/def113cd-8d61-4ecc-aeec-a9e8b915b0fa
- Acode, attempt 1: https://argusic.com/run/f12291ec-ba07-4e6f-9bd1-af099631ebd1
- across, attempt 1: https://argusic.com/run/958a29d8-b4cd-486c-9440-3ea46fa473bb

## Network, timeout or service unreachable

A request or a service call did not complete in time or was refused.

Example runs:

- 10xProductivity, attempt 1: https://argusic.com/run/c40f7bbe-deed-4d3a-8fbc-1f980835bd12
- a-stock-data, attempt 1: https://argusic.com/run/d7dc86f0-383f-42e0-bf4e-8d8dbc1a38fd
- abacusai-bot, attempt 2: https://argusic.com/run/dc831f30-2ea0-4383-96e1-a2f3041eb570

## Dependency install or resolution failed

Installing or resolving the project's dependencies did not finish cleanly.

Example runs:

- 1flowbase, attempt 2: https://argusic.com/run/70d3d497-1a0f-493c-96e6-2e761ee342bb
- 1JPM, attempt 1: https://argusic.com/run/def113cd-8d61-4ecc-aeec-a9e8b915b0fa
- 4chan-downloader, attempt 2: https://argusic.com/run/15ce9e93-9eaf-4638-bdd3-c02cc1d9fb80

## Build or compile step failed

A build, compile or import step stopped with an error.

Example runs:

- 0ad, attempt 2: https://argusic.com/run/a3f8b8d5-9983-4188-9476-ad481c6956eb
- 9routerx, attempt 2: https://argusic.com/run/201144e7-e99d-4518-a791-130d060a448c
- acl, attempt 1: https://argusic.com/run/5d5a6c5b-4a2c-480c-9e88-8a7cb388f8e7

## The project's own tests failed

The project's test suite stopped with failures on the clean machine.

Example runs:

- 100x-engineer-skill, attempt 1: https://argusic.com/run/f7a0e9eb-f87b-4fff-b677-8934e2c3ceb6
- 33-js-concepts, attempt 1: https://argusic.com/run/e48e2ac6-2954-4ee0-8727-737d86014160
- 4gaBoards, attempt 2: https://argusic.com/run/af7261ef-5680-4df7-ab4a-e9415ed44763

## Expected file or data not present

A file, build output or data set the instructions rely on was not there.

Example runs:

- 4gaBoards, attempt 2: https://argusic.com/run/af7261ef-5680-4df7-ab4a-e9415ed44763
- 9router, attempt 3: https://argusic.com/run/aef10d04-7b98-40aa-a34c-744d58a3e1be
- abacusai-bot, attempt 1: https://argusic.com/run/601a96e2-e87a-4c90-b994-fef9b8f8ec8e

## Error inside the project's code

The project itself raised an error while running.

Example runs:

- 500-AI-Agents-Projects, attempt 1: https://argusic.com/run/230540eb-50de-4c61-ba6a-419e3094649b
- agenticsecurity, attempt 2: https://argusic.com/run/457ea4f0-16a9-4752-bb25-1312da3ccfa5
- agents-aea, attempt 2: https://argusic.com/run/90de5d47-14b5-49eb-9800-23039c972f17

## Other

Error lines that fit none of the groups above.

Example runs:

- 0ad, attempt 2: https://argusic.com/run/19c34cdc-acd7-4d8f-ba3a-b6f02169729a
- 100x-engineer-skill, attempt 1: https://argusic.com/run/f7a0e9eb-f87b-4fff-b677-8934e2c3ceb6
- 1JPM, attempt 1: https://argusic.com/run/def113cd-8d61-4ecc-aeec-a9e8b915b0fa
