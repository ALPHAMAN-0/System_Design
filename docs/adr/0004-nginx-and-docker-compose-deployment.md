# ADR-0004: Serve the frontend with nginx and run the stack with Docker Compose

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The Bloom Filter needs three parts: the React app, the API and PostgreSQL. A reader should start all three with one command, as the README says. The browser should reach the app and the API through the same nginx host in the container setup.

## Decision
We run three services with `Bloom Filter/docker-compose.yml`: frontend, backend and postgres. The frontend image builds the React app in a Node 20 stage and serves it with nginx. nginx sends /api requests to the backend service on port 5000.

## Alternatives Considered
### Alternative 1: Run each part by hand
- **Pros**: No Docker needed.
- **Cons**: Three terminals and a local PostgreSQL install.
- **Why not**: The README gives this as a second option, and the compose file is the main path (stated in `Bloom Filter/README.md`).

### Alternative 2: Serve the built app from the Express backend
- **Pros**: One container for the app and the API.
- **Cons**: The API would mix static file serving with JSON routes.
- **Why not**: (inferred) The repository separates the two images.

## Consequences
### Positive
- One command starts the stack. A health check makes the backend wait for PostgreSQL.
- The filter's data survives container restarts, through the `postgres_data` volume.

### Negative
- Two images are built with npm install and no .dockerignore file.
- The frontend's default API address does not match the published backend port (see [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).

### Risks
- Development passwords are in the compose file.
