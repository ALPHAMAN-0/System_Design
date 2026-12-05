# ADR-0006: Keep each demo as an independent npm project

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository holds two unrelated demos and several folders of notes. Each demo has its own dependencies and its own run commands. The repository has no root package manifest and no workspace configuration. Each project has its own lock file.

## Decision
Each runnable project is an independent npm project with its own package.json and package-lock.json file. The backend, frontend and chat projects are installed and run separately. Backend unit tests use the built-in Node.js test runner (`node --test`), so they need no test framework dependency.

## Alternatives Considered
### Alternative 1: npm workspaces at the root
- **Pros**: One install and shared tooling.
- **Cons**: One root manifest for two unrelated demos.
- **Why not**: (inferred) The demos do not share code.

### Alternative 2: Jest or another test framework
- **Pros**: Richer assertions and reporting.
- **Cons**: One more dependency to install and keep current.
- **Why not**: The backend tests are small. The repository uses the built-in runner (observed in `Bloom Filter/backend/tests/bloomfilter.test.js`).

## Consequences
### Positive
- Each demo can be installed and run alone.
- Lock files pin each project's dependencies.

### Negative
- Shared dependencies are installed more than once.
- No single command runs all tests or builds all projects.

### Risks
- Lock files can drift from the Dockerfiles, which run `npm install` (see [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).
