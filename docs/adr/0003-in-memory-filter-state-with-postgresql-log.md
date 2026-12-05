# ADR-0003: Keep filter state in memory and log operations to PostgreSQL

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The filter is a small bit array of 64 cells. A demo needs fast reads and writes, and it does not need the state to survive a restart. The repository still wants a record of what visitors did. The compose file already includes a PostgreSQL service with a volume.

## Decision
We keep the bit array and item count in a module-level `BloomFilter` instance in the API process. We write one row per add, check and reset to a PostgreSQL table named `operations`, created at start-up, through a `pg` connection pool. The log write does not block the response, and its errors are only logged.

## Alternatives Considered
### Alternative 1: Store the bit array in PostgreSQL
- **Pros**: State survives a restart. Several API processes could share it.
- **Cons**: Every operation needs more database work and a transaction to stay correct.
- **Why not**: (inferred) The code is a teaching demo, and the state is small.

### Alternative 2: Use Redis for the filter
- **Pros**: Fast shared state.
- **Cons**: One more service in compose.
- **Why not**: The repository has no Redis service or client (observed).

## Consequences
### Positive
- The API is simple: a request never waits for the database for its answer.
- The log gives a history without a separate tool (GET /api/history).

### Negative
- Restarting the API clears the filter, but the log stays.
- The filter is shared by all visitors. A reset affects everyone.

### Risks
- The `operations` table has no retention, and value lengths above 255 characters make inserts fail silently. See [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
