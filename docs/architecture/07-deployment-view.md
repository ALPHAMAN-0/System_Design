# 7. Deployment view

## Bloom Filter with Docker Compose

`Bloom Filter/docker-compose.yml` defines three services on the bridge network bloom-network.

```mermaid
flowchart TD
    host["Developer machine host ports"]
    fe["frontend container nginx on port 80"]
    be["backend container Node 20 on port 5000"]
    pg[("postgres container postgres 15 alpine")]
    vol[("volume postgres_data")]
    host -->|"3000 to 80"| fe
    host -->|"5001 to 5000"| be
    host -->|"5432 to 5432"| pg
    fe -->|"proxy /api to backend port 5000"| be
    be -->|"SQL on port 5432"| pg
    pg --- vol
```

| Service | Image or build | Ports | Notes |
|---------|----------------|-------|-------|
| frontend | Build from `Bloom Filter/frontend/Dockerfile` (Node 20 build stage, nginx alpine runtime) | 3000 to 80 | Serves the built React app and proxies /api (`Bloom Filter/frontend/nginx.conf`) |
| backend | Build from `Bloom Filter/backend/Dockerfile` (Node 20 alpine) | 5001 to 5000 | Runs npm start |
| postgres | postgres:15-alpine image | 5432 to 5432 | Health check with pg_isready. Data in volume postgres_data. |

Start order: the backend waits for the postgres health check (depends_on with service_healthy). The frontend depends on the backend only as a start-order hint.

Commands from the README: `docker-compose up --build` to start, and `docker-compose down` to stop. `docker-compose down -v` also removes the data volume.

### Environment variables (backend)

| Name | Where set in the repo | Used by |
|------|------------------------|---------|
| PORT | `Bloom Filter/backend/.env.example`, compose | `Bloom Filter/backend/src/index.js` |
| DB_HOST | `Bloom Filter/backend/.env.example`, compose | `Bloom Filter/backend/src/config/db.js` |
| DB_PORT | `Bloom Filter/backend/.env.example`, compose | `Bloom Filter/backend/src/config/db.js` |
| DB_USER | `Bloom Filter/backend/.env.example`, compose | `Bloom Filter/backend/src/config/db.js` |
| DB_PASSWORD | `Bloom Filter/backend/.env.example`, compose (development value) | `Bloom Filter/backend/src/config/db.js` |
| DB_NAME | `Bloom Filter/backend/.env.example`, compose | `Bloom Filter/backend/src/config/db.js` |

The dotenv package reads a .env file. The repository has only the example file, `Bloom Filter/backend/.env.example`. Copy it to a file named .env for local runs.

### Environment variables (frontend)

| Name | Used by | Note |
|------|---------|------|
| VITE_API_URL | `Bloom Filter/frontend/src/services/api.js` | Read at build time. Not set in compose, so the default address http://localhost:5000/api is used in the built image. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md). |

## Bloom Filter without Docker

From the README: start PostgreSQL in a container, then run npm install and npm run dev in `Bloom Filter/backend`, and npm install and npm run dev in `Bloom Filter/frontend`. The Vite dev server runs on port 5173 (`Bloom Filter/frontend/vite.config.js`).

## Chat application

No Dockerfile and no compose file exist for the chat application. Run it with npm start (node app.js) or npm run dev (nodemon app.js) in `Web Socket/Chat Application`. The server listens on the PORT variable, or on port 3000.

## Hosting

Not applicable: the repository has no hosting configuration (no Vercel, Netlify or cloud files were found). Deployment is by hand with Docker Compose or Node.js on a developer machine.
