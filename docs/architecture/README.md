# Architecture (arc42)

This folder follows the arc42 section structure, with one file per section. The repository holds two independent demo applications:

- **Bloom Filter simulator**: a React and Vite single-page app, an Express API and a PostgreSQL database that logs operations. The bit array lives in memory in the API process.
- **Chat Application**: one Express 5 and Socket.IO 4 server that serves a static browser client and relays chat messages in real time.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Architecture decision records are in [../adr/README.md](../adr/README.md). Requirements are in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
