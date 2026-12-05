# C4 deployment view: where the containers run

This supplementary diagram shows the two ways the Bloom Filter runs: Docker Compose on a developer machine, and a local run without Docker. The chat has no container files, so it runs as a plain Node.js process. Production hosting is not configured in the repository.

```mermaid
flowchart TB
    subgraph build ["Image build [Deployment node: docker compose build]"]
        feimg["<b>Frontend image</b><br/>[Container image: Node 20 build, nginx runtime]"]
        beimg["<b>Backend image</b><br/>[Container image: Node 20 Alpine]"]
    end

    subgraph devbox ["Developer machine [Deployment node: Docker host]"]
        subgraph net ["bloom-network [Deployment node: Docker bridge network]"]
            fe["<b>Bloom Filter Frontend</b><br/>[Container: nginx, host port 3000]"]
            be["<b>Bloom Filter API</b><br/>[Container: Node.js, host port 5001]"]
            pg[("<b>Bloom Filter Database</b><br/>[Container: PostgreSQL 15, host port 5432]")]
        end
        vol[("<b>postgres_data</b><br/>[Volume: database files]")]
    end

    feimg -.->|"Runs as"| fe
    beimg -.->|"Runs as"| be
    fe -->|"Proxies /api to port 5000 inside the network<br/>[HTTP]"| be
    be -->|"Connects to host postgres on port 5432 inside the network<br/>[SQL]"| pg
    pg --- vol

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class fe,be,pg c4container
    class feimg,beimg c4artifact
    style build fill:none,stroke:#444444
    style devbox fill:none,stroke:#444444
    style net fill:none,stroke:#444444,stroke-dasharray:5 5
```

Legend note: the dashed boxes are build artifacts (Docker images). The dashed arrows show which image runs as which container.

## Environments

| Environment | How it runs | Ports | Source |
|-------------|-------------|-------|--------|
| Docker Compose (main path) | `docker-compose up --build`; three containers on `bloom-network` | Frontend host 3000, API host 5001, database host 5432 | `Bloom Filter/docker-compose.yml`, `Bloom Filter/README.md` |
| Local run without Docker | PostgreSQL in one container, then `npm run dev` in `Bloom Filter/backend` and in `Bloom Filter/frontend` | API 5000 (or `PORT`), Vite dev server 5173, database 5432 | `Bloom Filter/README.md`, `Bloom Filter/frontend/vite.config.js` |
| Chat, local | `npm start` or `npm run dev` in `Web Socket/Chat Application` | Port 3000 (or `PORT`) | `Web Socket/Chat Application/package.json`, `Web Socket/Chat Application/app.js` |
| Production | Not configured in the repository (no hosting file found) | Not applicable: none stated in the repo | Repository listing |

The chat server and the Bloom Filter frontend both default to port 3000 in some setups. Run one of them on another port (`PORT`) if you run both.

**Evidence:** `Bloom Filter/docker-compose.yml`, `Bloom Filter/backend/Dockerfile`, `Bloom Filter/frontend/Dockerfile`, `Bloom Filter/frontend/nginx.conf`, `Bloom Filter/frontend/vite.config.js`, `Web Socket/Chat Application/app.js`
