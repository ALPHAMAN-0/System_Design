---
status: accepted
date: 2026-01-31
decision-makers: project maintainers
---

# Serve the frontend with nginx and run the stack with Docker Compose

## Context and Problem Statement

The Bloom Filter needs three parts: the React app, the API and PostgreSQL. A reader should start all three with one command, and the browser should reach the app and the API through one host in the container setup. How should the parts be packaged and started?

## Decision Drivers

* One command starts the full stack (stated in `Bloom Filter/README.md`).
* The database must be ready before the API starts (inferred from the health check).
* The browser sees one origin for the app and the API in the container setup (inferred).

## Considered Options

* Three Docker Compose services: frontend served by nginx, backend and PostgreSQL
* Run each part by hand
* Serve the built app from the Express backend

## Decision Outcome

Chosen option: "Three Docker Compose services: frontend served by nginx, backend and PostgreSQL", because one command starts all three, and the README makes this the main path (`Bloom Filter/README.md`).

### Consequences

* Good, because `docker-compose up --build` starts the stack, and a health check makes the API wait for PostgreSQL (`Bloom Filter/docker-compose.yml`).
* Good, because the data survives container restarts in the `postgres_data` volume.
* Bad, because the frontend's default API address does not match the published backend port (host 5001, not 5000). See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R4.
* Bad, because development database passwords are written in the compose file and in code (R6).
* Bad, because both Dockerfiles run `npm install`, not `npm ci`, and have no `.dockerignore` (R5, R7).

### Confirmation

`Bloom Filter/docker-compose.yml` defines the three services. `Bloom Filter/frontend/nginx.conf` proxies `/api` to the backend service on port 5000.

## Pros and Cons of the Options

### Three Docker Compose services

* Good, because one command and one network start everything.
* Bad, because two images must be built, and their dependency install is not pinned to the lock files.

### Run each part by hand

* Good, because no Docker is needed.
* Bad, because it needs three terminals and a local PostgreSQL install. The README gives this as the second option.

### Serve the built app from the Express backend

* Good, because there is one container for the app and the API.
* Bad, because the API would mix static file serving with JSON routes (inferred). The repository keeps the two images separate.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Bloom Filter/docker-compose.yml`, `Bloom Filter/frontend/Dockerfile`, `Bloom Filter/backend/Dockerfile`, `Bloom Filter/frontend/nginx.conf`, `Bloom Filter/README.md`. The earliest commit that adds these files is 262520b (2026-01-31). The original reasoning was not recorded; points marked (inferred) are reconstructed.
