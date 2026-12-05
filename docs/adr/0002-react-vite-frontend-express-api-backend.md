# ADR-0002: Use a React and Vite frontend with an Express API backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The Bloom Filter simulator is an interactive teaching tool. It shows a bit array that changes with each operation. (inferred) The filter logic must run once and be shared by all visitors, and it must be easy to inspect. The code is in two parts: a browser app in `Bloom Filter/frontend` and an HTTP service in `Bloom Filter/backend`.

## Decision
We build the user interface as a React 18 single-page app bundled with Vite 5. We build the filter logic as a JSON API on Express 4 in Node.js.

## Alternatives Considered
### Alternative 1: One Node.js server that renders the page
- **Pros**: One process and one language on the server.
- **Cons**: The page would need server-side rendering or templates to update the grid on each action.
- **Why not**: (inferred) The grid updates after each action, which suits a client-side app.

### Alternative 2: Filter logic in the browser only
- **Pros**: No backend and no database.
- **Cons**: The filter state would be per browser tab, and the operation log could not be written.
- **Why not**: (inferred) The repository stores operations in PostgreSQL, which needs a server.

## Consequences
### Positive
- Clear split: `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` has no HTTP code and can be unit tested.
- The UI can be developed with the Vite dev server and a proxy entry for /api (`Bloom Filter/frontend/vite.config.js`).

### Negative
- Two projects to install and run.
- The API address is set in `Bloom Filter/frontend/src/services/api.js`, and it is not configured for the container setup (see the risks in [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).

### Risks
- The frontend and the backend can drift apart in their JSON fields, because no shared schema exists.
