# Architecture Decision Records

This folder records the significant technical decisions of the System_Design repository in the [MADR 4.0](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Use [template.md](template.md) for new records.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-react-vite-frontend-express-api-backend.md) | Use a React and Vite frontend with an Express API backend | accepted | 2026-01-31 |
| [0003](0003-in-memory-filter-state-with-postgresql-log.md) | Keep filter state in memory and log operations to PostgreSQL | accepted | 2026-01-31 |
| [0004](0004-nginx-and-docker-compose-deployment.md) | Serve the frontend with nginx and run the stack with Docker Compose | accepted | 2026-01-31 |
| [0005](0005-socketio-for-chat-realtime.md) | Use Socket.IO on an Express server for chat | accepted | 2026-02-21 |
| [0006](0006-independent-npm-projects-per-demo.md) | Keep each demo as an independent npm project | accepted | 2026-01-31 |
| [0007](0007-64-bit-filter-with-four-hash-functions.md) | Use a 64-bit filter with four non-cryptographic hash functions | accepted | 2026-01-31 |

The dates are the first git commit that adds the code the decision shapes. Decisions made before these records were written were backfilled from the code; the reasons they give that the repository does not state are marked `(inferred)`.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or in the pull request that carries the change).
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the rest of the old ADR.
