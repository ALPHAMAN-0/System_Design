# 7. Deployment view

This section describes how each demo runs. The C4 deployment diagram is in [C4 deployment](../03-c4-model/05-deployment.md). The repository has no hosting configuration, so production is not described.

## Bloom Filter with Docker Compose

`Bloom Filter/docker-compose.yml` defines three services on the bridge network `bloom-network`.

| Service | Image or build | Host port | Notes |
|---------|----------------|-----------|-------|
| frontend | Built from `Bloom Filter/frontend/Dockerfile` (Node 20 build stage, nginx alpine runtime) | 3000 to 80 | Serves the built React app and proxies `/api` to `backend:5000` (`Bloom Filter/frontend/nginx.conf`) |
| backend | Built from `Bloom Filter/backend/Dockerfile` (Node 20 Alpine) | 5001 to 5000 | Runs `npm start` |
| postgres | `postgres:15-alpine` | 5432 to 5432 | Health check with `pg_isready`; data in volume `postgres_data` |

Start order: the backend waits for the PostgreSQL health check (`depends_on` with `service_healthy`). The frontend lists the backend in `depends_on`, but only as a start-order hint.

Commands from the README: `docker-compose up --build` to start, `docker-compose down` to stop, and `docker-compose down -v` to remove the data volume too.

### Environment variables (backend)

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `PORT` | Port the API listens on (default 5000 in code) | No |
| `DB_HOST` | Database host (default `localhost`) | No |
| `DB_PORT` | Database port (default 5432) | No |
| `DB_USER` | Database user | No |
| `DB_PASSWORD` | Database password. The code has a development default; set your own value outside a local run | No, but see R6 |
| `DB_NAME` | Database name (default `bloomfilter`) | No |

Names come from `Bloom Filter/backend/.env.example` and `Bloom Filter/backend/src/config/db.js`. Values are not recorded here. The `dotenv` package loads a `.env` file when one exists. Copy `.env.example` to `.env` for a local run; the repository has no real `.env` file.

### Environment variables (frontend)

| Environment variable | Purpose | Note |
|----------------------|---------|------|
| `VITE_API_URL` | Base URL of the API, read at build time (`Bloom Filter/frontend/src/services/api.js`) | Not set in compose, so the built-in default address is used in the image. See R4. |

## Bloom Filter without Docker

From the README: start PostgreSQL in a container, then run `npm install` and `npm run dev` in `Bloom Filter/backend`, and `npm install` and `npm run dev` in `Bloom Filter/frontend`. The Vite dev server runs on port 5173 (`Bloom Filter/frontend/vite.config.js`), and it proxies `/api` to port 5000 in development.

## Chat application

There is no Dockerfile and no compose file for the chat. Run it with `npm start` (`node app.js`) or `npm run dev` (`nodemon app.js`) in `Web Socket/Chat Application`. The server listens on the port in `PORT`, or on port 3000.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `PORT` | Port the chat server listens on (default 3000) | No |

## Hosting

Not applicable: the repository has no hosting configuration (no Vercel, Netlify, cloud or Kubernetes files were found). Deployment is by hand with Docker Compose or Node.js on a developer machine.

**Evidence:** `Bloom Filter/docker-compose.yml`, `Bloom Filter/backend/Dockerfile`, `Bloom Filter/frontend/Dockerfile`, `Bloom Filter/frontend/nginx.conf`, `Bloom Filter/frontend/vite.config.js`, `Bloom Filter/backend/.env.example`, `Bloom Filter/backend/src/index.js`, `Web Socket/Chat Application/app.js`
