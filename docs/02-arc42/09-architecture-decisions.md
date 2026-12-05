# 9. Architecture decisions

The decisions are one MADR record per file in [../04-adr/](../04-adr/README.md). Every record is listed here.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-react-vite-frontend-express-api-backend.md) | Use a React and Vite frontend with an Express API backend | accepted | 2026-01-31 |
| [0003](../04-adr/0003-in-memory-filter-state-with-postgresql-log.md) | Keep filter state in memory and log operations to PostgreSQL | accepted | 2026-01-31 |
| [0004](../04-adr/0004-nginx-and-docker-compose-deployment.md) | Serve the frontend with nginx and run the stack with Docker Compose | accepted | 2026-01-31 |
| [0005](../04-adr/0005-socketio-for-chat-realtime.md) | Use Socket.IO on an Express server for chat | accepted | 2026-02-21 |
| [0006](../04-adr/0006-independent-npm-projects-per-demo.md) | Keep each demo as an independent npm project | accepted | 2026-01-31 |
| [0007](../04-adr/0007-64-bit-filter-with-four-hash-functions.md) | Use a 64-bit filter with four non-cryptographic hash functions | accepted | 2026-01-31 |

The dates are the earliest git commit that adds the code each decision shapes. The first six records were reconstructed from the code on 2026-12-05 and converted to MADR on 2026-12-06. ADR-0007 is new in that conversion.
