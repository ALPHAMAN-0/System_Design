---
status: accepted
date: 2026-01-31
decision-makers: project maintainers
---

# Keep each demo as an independent npm project

## Context and Problem Statement

The repository holds two unrelated demos and several folders of notes. Each demo has its own dependencies and its own run commands. How should the projects be laid out, and which test runner should the backend use?

## Decision Drivers

* The demos share no code (inferred from the layout).
* Each demo must run on its own (inferred).
* Backend tests should need no extra test framework (inferred).

## Considered Options

* Independent npm projects, each with its own lock file, and the built-in Node.js test runner
* npm workspaces at the repository root
* Jest for the backend tests

## Decision Outcome

Chosen option: "Independent npm projects, each with its own lock file, and the built-in Node.js test runner", because the demos do not share code, so one root manifest would add tooling without benefit (inferred), and `node --test` needs no test dependency.

### Consequences

* Good, because each demo can be installed and run alone.
* Good, because each project's lock file pins its dependencies.
* Bad, because shared dependencies are installed more than once.
* Bad, because no single command runs all tests or builds all projects.

### Confirmation

The repository has no root `package.json` and no workspace configuration. `Bloom Filter/backend/package.json` runs `node --test tests/`. Each project has its own `package-lock.json`.

## Pros and Cons of the Options

### Independent npm projects with the built-in test runner

* Good, because there is nothing to set up beyond `npm install` in each project.
* Bad, because the tests cover only the backend.

### npm workspaces at the repository root

* Good, because one install and shared tooling.
* Bad, because one root manifest for two unrelated demos (inferred).

### Jest for the backend tests

* Good, because richer assertions and reporting.
* Bad, because one more dependency to install and keep current. The backend tests are small.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Bloom Filter/backend/package.json`, `Bloom Filter/frontend/package.json`, `Web Socket/Chat Application/package.json`, `Bloom Filter/backend/tests/bloomfilter.test.js`. The earliest commit that adds the first two manifests is 262520b (2026-01-31); the chat manifest came in 5134101 (2026-02-21). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Lock files and the Dockerfiles do not agree yet: the Dockerfiles run `npm install`, not `npm ci`, and the dependency folders are tracked in git (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R1 and R5).
