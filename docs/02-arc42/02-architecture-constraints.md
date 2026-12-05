# 2. Architecture constraints

This section lists what limits the design: the technical platforms and versions, the organisational facts that are visible, and the conventions the code follows.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node.js 18 or newer for the Bloom Filter backend | `engines` in `Bloom Filter/backend/package.json`; the backend image uses Node 20 (`Bloom Filter/backend/Dockerfile`). The chat declares no engine. |
| PostgreSQL 15 | `postgres:15-alpine` in `Bloom Filter/docker-compose.yml`; the local-run README uses the same image |
| Database client: pg pool, maximum 10 clients | `Bloom Filter/backend/src/config/db.js` |
| Express 4 for the Bloom Filter API | `Bloom Filter/backend/package.json` |
| React 18 and Vite 5 for the Bloom Filter frontend | `Bloom Filter/frontend/package.json` |
| Express 5 and Socket.IO 4 for the chat | `Web Socket/Chat Application/package.json` |
| Filter size: 64 bits, four hash positions per value, fixed in code | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/frontend/src/App.jsx`; see [ADR-0007](../04-adr/0007-64-bit-filter-with-four-hash-functions.md) |
| Filter state in memory, in one process | `Bloom Filter/backend/src/routes/api.js`; see [ADR-0003](../04-adr/0003-in-memory-filter-state-with-postgresql-log.md) |
| Chat state in memory, in one process, no database | `Web Socket/Chat Application/app.js` |
| Module system: CommonJS in the backend and chat server; ES modules in the Vite frontend | `Bloom Filter/backend/src/index.js`, `Web Socket/Chat Application/app.js`, `Bloom Filter/frontend/package.json` (`"type": "module"`) |
| Browsers | The chat README lists Chrome, Firefox, Safari and Edge. This is not tested (see [NFR-06](../05-rtm/README.md#non-functional-requirements)). |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| No continuous integration | No CI workflow files exist in the repository (no GitHub Actions folder) |
| No lint or formatter script | No `lint` script in any `package.json`; no lint config file |
| No root manifest | The repository root has no `package.json`; each project has its own `package-lock.json` (see [ADR-0006](../04-adr/0006-independent-npm-projects-per-demo.md)) |
| Licence unclear | The READMEs say MIT. The chat `package.json` says ISC. No LICENSE file exists (see [§11](11-risks-and-technical-debt.md), R18). |
| Dependency folders are tracked in git | About 4,300 files under `node_modules` are in the index (see [§11](11-risks-and-technical-debt.md), R1) |

## Conventions

* Backend and frontend source use four-space indentation (observed in `Bloom Filter/backend/src/index.js` and `Bloom Filter/frontend/src/App.jsx`). The chat server uses four spaces too.
* Source files carry block comments that describe the module or function (observed in `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`).
* Backend folders are split by layer: `config/` (database), `bloomfilter/` (domain logic) and `routes/` (HTTP layer).
* Configuration comes from environment variables read from `process.env`, with defaults in code (see [§8](08-crosscutting-concepts.md)).
* Each project keeps its own lock file.
