# System_Design docs

This folder holds the project documentation. It covers two demo applications in this repository: the Bloom Filter simulator and the Socket.IO chat application.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements, design, code, tests and status |

The repository root also has `ARCHITECTURE.md` and `CLAUDE.md`. Those files are notes for AI coding assistants. They are not part of this docs set.

## Docs as code

- Docs live in the repository next to the code. There is no separate wiki.
- All docs are Markdown. Diagrams are Mermaid blocks that render on GitHub.
- A change to the code that changes its design, behaviour or requirements updates the matching docs in the same pull request.
- A new architectural decision gets a new ADR. Accepted ADRs are never rewritten. To change a decision, write a new ADR that supersedes the old one and update the old ADR's status.
- Every new requirement gets a row in the RTM. Its status changes when the code or the tests change.
- Docs must describe what the code does. Anything that is inferred is marked `(inferred)`.
