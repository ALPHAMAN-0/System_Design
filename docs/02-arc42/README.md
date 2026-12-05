# Architecture (arc42)

The architecture of the System_Design repository, in the twelve arc42 sections. The repository holds two independent demo applications and no shared code:

- **Bloom Filter Simulator** (`Bloom Filter/`): a React and Vite single-page app, an Express API and a PostgreSQL database that logs operations. The bit array lives in memory in the API process.
- **Chat Application** (`Web Socket/Chat Application/`): one Express 5 and Socket.IO 4 server that serves a static browser client and relays chat messages in real time.

The C4 diagrams are in [../03-c4-model/](../03-c4-model/README.md). The decisions are in [../04-adr/](../04-adr/README.md). The requirements and their tests are in [../05-rtm/README.md](../05-rtm/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Two learning demos; quality goals for correctness, visibility, easy start and real-time chat |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node.js, Express, React 18, Vite 5, PostgreSQL 15, Socket.IO 4; no CI; no licence file |
| 3 | [Context and scope](03-context-and-scope.md) | Visitor and browser only; PostgreSQL for the Bloom Filter; two font stylesheets from outside hosts |
| 4 | [Solution strategy](04-solution-strategy.md) | Technology choices and how each one is decided, with links to the ADRs |
| 5 | [Building block view](05-building-block-view.md) | Five containers across the two systems, with their source paths |
| 6 | [Runtime view](06-runtime-view.md) | Four flows: add, check, chat relay and client connect |
| 7 | [Deployment view](07-deployment-view.md) | Docker Compose with three services; the chat and local runs by hand |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | No login; input checks; error handling; logging; persistence; configuration; tests |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Seven ADRs, six backfilled from the code and one new record |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and seven scenarios, with their evidence |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Tracked dependency folders, a malware clean-up in the history, XSS in the chat, and more |
| 12 | [Glossary](12-glossary.md) | Bloom filter terms, hash names, Socket.IO terms and the doc acronyms |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks), then the C4 pages [Level 1](../03-c4-model/01-system-context.md) and [Level 2](../03-c4-model/02-container.md).
