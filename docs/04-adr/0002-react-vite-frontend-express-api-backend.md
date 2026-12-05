---
status: accepted
date: 2026-01-31
decision-makers: project maintainers
---

# Use a React and Vite frontend with an Express API backend

## Context and Problem Statement

The Bloom Filter simulator is an interactive teaching tool that shows a bit array changing with each operation (inferred). The filter logic must run once and be shared by all visitors, and it must be easy to inspect. Which architecture should the user interface and the filter logic use?

## Decision Drivers

* The grid must update after each add, check or reset (inferred).
* The filter logic must be testable without HTTP (inferred from the code layout).
* One filter must be shared by all visitors, and each operation must be logged (see [ADR-0003](0003-in-memory-filter-state-with-postgresql-log.md)).

## Considered Options

* React and Vite single-page app with an Express JSON API
* One Node.js server that renders the page
* Filter logic in the browser only

## Decision Outcome

Chosen option: "React and Vite single-page app with an Express JSON API", because the grid updates after each action, which suits a client-side app, and the filter and its log need a server (inferred).

### Consequences

* Good, because `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` has no HTTP code and can be unit tested.
* Good, because the UI can use the Vite dev server with a proxy entry for `/api` (`Bloom Filter/frontend/vite.config.js`).
* Bad, because two projects must be installed and run.
* Bad, because the API address in `Bloom Filter/frontend/src/services/api.js` is not set for the container setup (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R4).
* Bad, because the frontend and backend have no shared schema, so their JSON fields can drift apart.

### Confirmation

Each project has its own `package.json`: `Bloom Filter/backend/package.json` (Express 4) and `Bloom Filter/frontend/package.json` (React 18, Vite 5). The frontend reaches the backend only through `Bloom Filter/frontend/src/services/api.js`.

## Pros and Cons of the Options

### React and Vite single-page app with an Express JSON API

* Good, because the grid is a client-side component that updates from the JSON response.
* Good, because the filter logic and the log stay on the server.
* Bad, because two projects must be kept in step.

### One Node.js server that renders the page

* Good, because one process and one language serve the page and the data.
* Bad, because the page would need server rendering or templates to update the grid after each action (inferred).

### Filter logic in the browser only

* Good, because there is no backend and no database.
* Bad, because the filter state would be per browser tab, and the operation log could not be written (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Bloom Filter/frontend/package.json`, `Bloom Filter/backend/package.json`, `Bloom Filter/frontend/src/App.jsx`, `Bloom Filter/frontend/vite.config.js`, `Bloom Filter/backend/src/index.js`. The earliest commit that adds these files is 262520b (2026-01-31). The original reasoning was not recorded; points marked (inferred) are reconstructed.
