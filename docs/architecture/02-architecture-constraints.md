# 2. Architecture constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Node.js version | Node.js 18 or newer (engines field). The backend Docker image uses Node 20. | `Bloom Filter/backend/package.json`, `Bloom Filter/backend/Dockerfile`, `Bloom Filter/README.md` |
| Database | PostgreSQL. The compose file uses the postgres:15-alpine image. | `Bloom Filter/docker-compose.yml` |
| Database client | pg connection pool, maximum 10 clients | `Bloom Filter/backend/src/config/db.js` |
| Browser | React 18 app built with Vite 5 | `Bloom Filter/frontend/package.json` |
| Browser support (chat) | Chrome, Firefox, Safari and Edge are listed. This is a claim in the README and is not tested. | `Web Socket/Chat Application/readme` |
| Filter size | 64 bits, fixed in code. Four hash functions per value. | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/hashFunctions.js` |
| Storage of filter state | In memory in one process. The bit array is not stored in the database. | `Bloom Filter/backend/src/routes/api.js` |
| Chat state | In memory in one process. No database. | `Web Socket/Chat Application/app.js` |
| Module system | CommonJS (require) in the backend and chat server. ES modules (import) in the Vite frontend. | `Bloom Filter/backend/src/index.js`, `Bloom Filter/frontend/src/main.jsx`, `Web Socket/Chat Application/app.js` |

## Organisational constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Monorepo without tooling | No root package manifest. Each project has its own lock file. No workspace tool. | Repository root listing |
| No CI | No CI workflow files were found in the repository. | Repository listing |
| No licence file | The READMEs state MIT. No LICENSE file was found at the repository root. | `Bloom Filter/README.md`, `Web Socket/Chat Application/readme` |

## Conventions

- Backend and frontend source use four-space indentation (observed).
- Source files carry block comments that describe the module or function (observed in `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`).
- Backend folders are split by layer: config, bloomfilter (domain) and routes (HTTP).
- Configuration comes from environment variables read from process.env (see [08-crosscutting-concepts.md](08-crosscutting-concepts.md)).
