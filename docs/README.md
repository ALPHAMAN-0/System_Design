# System_Design: documentation

The repository holds two independent system-design demos: a Bloom Filter simulator (React and Vite front end, Express API, PostgreSQL) and a real-time chat application (Express 5 and Socket.IO 4). The two share no code; each is a separate npm project.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the repository | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) and [arc42 §11 risks](02-arc42/11-risks-and-technical-debt.md) |
| Running or deploying a demo | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/` and are not part of this docs set. They are project notes, and the repository's own READMEs:

* `README.md` (repository root): a title only.
* `Bloom Filter/README.md`: the Bloom Filter simulator's README (run instructions, API reference, licence text).
* `Web Socket/Chat Application/readme`: the chat README (features, run instructions, future work).
* `ARCHITECTURE.md`, `CLAUDE.md` and `Instruction.md` (repository root): notes for AI coding assistants. Read them as notes, not as specifications. `ARCHITECTURE.md` assumes the backend `.gitignore` excludes a real `.env` file; that file is empty (see [arc42 §11](02-arc42/11-risks-and-technical-debt.md), R8).
* `Bloom_Filter_Backend.md`, `Bloom_Filter_Database.md`, `Bloom_Filter_Frontend.md`, `Chat_Application_Client.md`, `Chat_Application_Server.md`, `CircuitBreaker_Placeholder.md` (repository root): small component notes linked from `ARCHITECTURE.md`. `CircuitBreaker/` is an empty folder.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `c4c2a1e` | Whole repository. Moved to the five-pillar layout; facts re-checked against the code; ADR-0007 added. |
