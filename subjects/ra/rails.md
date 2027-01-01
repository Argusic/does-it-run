# rails

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rails/rails, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/rails

## Pinned environment

- Project commit: `4658033fa3b391ab8a928994e12a30257a0afa22`
- Test commit: `4658033fa3b391ab8a928994e12a30257a0afa22`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 38.3 to 88.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 35 | 53.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/a0766516-675b-43fe-8c8e-cb04b9d5b764) |
| 2 | timeout | none | 22 | 88.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/d6aae8d1-a814-42a3-b742-6bff505a620e) |
| 3 | pass | 100 | 25 | 38.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/7ce1c44d-e01c-4f30-a7e7-99f5ab51a5b4) |

## What was observed on a clean machine

Attempt 1:

- 25 min: `Ruby 3.2.3 was installed but Rails 8.2 requires Ruby >= 3.3.5`
- 10 min: `Ruby 3.3.9 was initially built with --with-out-ext, missing zlib, psych C extensions`
- 5 min: `Zlib development headers missing for Ruby 3.3.9 build`
- 10 min: `Libxml-ruby gem failed to build native extension due to GCC -Wimplicit-function-declaration warning treated as error`
- 5 min: `Bundled psych 5.2.6 failed extconf despite system yaml being available`
- 2 min: `mysql2, pg, trilogy gems require database server connections`

Attempt 2:

- 18 min: `Ruby not installed in container`
- 5 min: `bundle install failed on libxml-ruby native extension build (missing libxml2 headers)`
- 2 min: `bundle install failed on mysql2 native extension build (missing MySQL client libs)`
- `US/Eastern timezone not found in system tzdata`
- `ActiveStorage missing service config file`

Attempt 3:

- 18 min: `Ruby not found in container`
- 8 min: `Missing libffi-dev, zlib1g-dev, libyaml-dev headers for native gem compilation`
- 5 min: `libxml-ruby gem failed to build (missing libxml2 headers, static libs without -fPIC)`
- 1 min: `mysql2 and pg gems need MySQL/PostgreSQL client libraries`
- 1 min: `Active Support cache tests need redis gem`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
