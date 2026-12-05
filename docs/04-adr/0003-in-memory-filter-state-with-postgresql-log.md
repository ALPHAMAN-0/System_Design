---
status: accepted
date: 2026-01-31
decision-makers: project maintainers
---

# Keep filter state in memory and log operations to PostgreSQL

## Context and Problem Statement

The filter is a small bit array of 64 cells. A demo needs fast reads and writes, and it does not need the state to survive a restart. The repository still needs a record of what visitors did. Where should the filter state and the operation log live?

## Decision Drivers

* Fast reads and writes for a teaching demo (inferred).
* A history of operations without a separate tool (inferred).
* A failed log write must not fail a request (stated in code comments in `Bloom Filter/backend/src/config/db.js`).

## Considered Options

* Keep the bit array in process memory and log each operation to PostgreSQL
* Store the bit array in PostgreSQL
* Use Redis for the filter

## Decision Outcome

Chosen option: "Keep the bit array in process memory and log each operation to PostgreSQL", because the state is small and a restart may clear it, while the log keeps a history that the API can return (inferred).

### Consequences

* Good, because a request does not wait for the database to get its answer; the log write is started and not awaited (`Bloom Filter/backend/src/routes/api.js`).
* Good, because `GET /api/history` gives the history without another tool.
* Bad, because restarting the API clears the filter, but the log stays.
* Bad, because the filter is shared by all visitors, so one reset affects everyone (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R12).
* Bad, because the `operations` table has no retention, and values longer than 255 characters make inserts fail without an error to the caller (R9, R10).

### Confirmation

`Bloom Filter/backend/src/bloomfilter/BloomFilter.js` holds the state. `Bloom Filter/backend/src/config/db.js` creates the `operations` table and writes to it. There is no Redis client or service in the repository.

## Pros and Cons of the Options

### Keep the bit array in process memory and log each operation to PostgreSQL

* Good, because reads and writes do not touch the database.
* Bad, because the state is lost on restart and is not shared between API processes.

### Store the bit array in PostgreSQL

* Good, because the state survives a restart and several API processes could share it.
* Bad, because each operation needs more database work and a transaction to stay correct (inferred).

### Use Redis for the filter

* Good, because shared state is fast.
* Bad, because it adds one more service to Docker Compose.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`, `Bloom Filter/backend/src/config/db.js`, `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/docker-compose.yml`. The earliest commit that adds these files is 262520b (2026-01-31). The original reasoning was not recorded; points marked (inferred) are reconstructed.
