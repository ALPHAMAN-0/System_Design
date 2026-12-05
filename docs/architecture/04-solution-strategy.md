# 4. Solution strategy

The key choices below are the ones the code shows. Each choice links to its decision record in [../adr/README.md](../adr/README.md).

| Area | Choice | Why (from the code and README, reasons marked inferred where the repo is silent) | Decision |
|------|--------|-----------------------------------------------------------------------------------|----------|
| Bloom filter frontend | React 18 with Vite 5 single-page app | Component-based UI with a state hook in `Bloom Filter/frontend/src/App.jsx`. Vite for the dev server and build (inferred reason). | [ADR-0002](../adr/0002-react-vite-frontend-express-api-backend.md) |
| Bloom filter backend | Express 4 JSON API in Node.js | Small HTTP API with a router and middleware. Reason for the choice is not stated (inferred: simplicity). | [ADR-0002](../adr/0002-react-vite-frontend-express-api-backend.md) |
| Filter state | Bit array in process memory, one instance shared by all requests | The filter is a teaching demo. The API keeps the state in a module-level instance. | [ADR-0003](../adr/0003-in-memory-filter-state-with-postgresql-log.md) |
| Persistence | PostgreSQL table `operations` as an operation log | The README and code store only the log in the database. Reason stated in code comments: logging must not break the app. | [ADR-0003](../adr/0003-in-memory-filter-state-with-postgresql-log.md) |
| Serving the UI | nginx serves the built React app and proxies /api to the backend | Single origin for the browser in the container setup. | [ADR-0004](../adr/0004-nginx-and-docker-compose-deployment.md) |
| Deployment | Docker Compose with three services | Single command to start the full stack, as the README states. | [ADR-0004](../adr/0004-nginx-and-docker-compose-deployment.md) |
| Chat transport | Socket.IO 4 on top of an Express 5 server | Real-time events with a simple event API. | [ADR-0005](../adr/0005-socketio-for-chat-realtime.md) |
| Repository layout | Independent npm projects, no root manifest | Each demo can be run and changed on its own. | [ADR-0006](../adr/0006-independent-npm-projects-per-demo.md) |
| Testing | Node.js built-in test runner (`node:test`) for backend unit tests | No test framework dependency. Only the backend has tests. | [ADR-0006](../adr/0006-independent-npm-projects-per-demo.md) |

The structure of the backend follows a layered split: HTTP routes, a domain class and a configuration module. See [05-building-block-view.md](05-building-block-view.md).
