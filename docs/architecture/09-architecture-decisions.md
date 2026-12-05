# 9. Architecture decisions

The decisions are kept as one ADR per file in [../adr/README.md](../adr/README.md), in the Nygard format.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-react-vite-frontend-express-api-backend.md) | Use a React and Vite frontend with an Express API backend | accepted | unknown |
| [0003](../adr/0003-in-memory-filter-state-with-postgresql-log.md) | Keep filter state in memory and log operations to PostgreSQL | accepted | unknown |
| [0004](../adr/0004-nginx-and-docker-compose-deployment.md) | Serve the frontend with nginx and run the stack with Docker Compose | accepted | unknown |
| [0005](../adr/0005-socketio-for-chat-realtime.md) | Use Socket.IO on an Express server for chat | accepted | unknown |
| [0006](../adr/0006-independent-npm-projects-per-demo.md) | Keep each demo as an independent npm project | accepted | unknown |

The dates are `unknown` because the repository does not record when these decisions were made. The ADRs were reconstructed from the code on 2026-12-05.
