# 4. Solution strategy

This section lists the main technology choices, why they were made (from the code and READMEs, with inferred reasons marked), and which decision record holds each one. Each quality goal from [§1](01-introduction-and-goals.md) is met by the choices in the rows.

| Goal or problem | Approach | Reason | Decision |
|-----------------|----------|--------|----------|
| Interactive bit-array view | React 18 single-page app built with Vite 5 | Component-based UI with a state hook in `Bloom Filter/frontend/src/App.jsx`. Vite for the dev server and build (inferred reason). | [ADR-0002](../04-adr/0002-react-vite-frontend-express-api-backend.md) |
| Filter logic and API | Express 4 JSON API in Node.js, with a router and middleware | Small HTTP API; the filter class has no HTTP code (inferred reason for the split). | [ADR-0002](../04-adr/0002-react-vite-frontend-express-api-backend.md) |
| Shared filter state | One bit array in process memory, one instance shared by all requests | A teaching demo; the state is small and need not survive a restart. | [ADR-0003](../04-adr/0003-in-memory-filter-state-with-postgresql-log.md) |
| Operation history | PostgreSQL table `operations`, written on each operation, not awaited | Logging must not slow or break a request (code comments in `Bloom Filter/backend/src/config/db.js`). | [ADR-0003](../04-adr/0003-in-memory-filter-state-with-postgresql-log.md) |
| Filter size and hashing | 64 bits, four positions from DJB2, SDBM, modified Lose Lose and FNV-1a | Fits the 8-column grid; makes false positives visible (inferred reason). | [ADR-0007](../04-adr/0007-64-bit-filter-with-four-hash-functions.md) |
| Serving the UI | nginx serves the built React app and proxies `/api` to the backend | Single origin for the browser in the container setup (inferred reason). | [ADR-0004](../04-adr/0004-nginx-and-docker-compose-deployment.md) |
| Deployment | Docker Compose with three services and a health check on PostgreSQL | One command starts the full stack, as the README states. | [ADR-0004](../04-adr/0004-nginx-and-docker-compose-deployment.md) |
| Real-time chat | Socket.IO 4 on an Express 5 server, which also serves the client | Named events and a broadcast helper in a short server file (inferred reason). | [ADR-0005](../04-adr/0005-socketio-for-chat-realtime.md) |
| Repository layout | Independent npm projects, no root manifest | Each demo runs and changes on its own. | [ADR-0006](../04-adr/0006-independent-npm-projects-per-demo.md) |
| Testing | Node.js built-in test runner (`node --test`) for backend unit tests | No test framework dependency; only the backend has tests. | [ADR-0006](../04-adr/0006-independent-npm-projects-per-demo.md) |
| Decision records | MADR in `docs/04-adr/` | Reasons kept next to the code. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

The structure of the backend is layered: HTTP routes, a domain class, hash functions and a database module. See [§5](05-building-block-view.md).
