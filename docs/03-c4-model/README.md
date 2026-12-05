# C4 model

The C4 model shows the architecture as maps at four zoom levels, like a map service: first the whole system, then its containers, then the components inside one container, then the code. A supplementary deployment diagram shows where the containers run. This folder holds the diagrams. The arc42 pages link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The two systems, their visitor and the external services they load | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts of each system (front end, API, database, chat server, chat client) and how they talk | Technical readers |
| 3 | [03-component.md](03-component.md) | The main modules inside the Bloom Filter API and the Bloom Filter Frontend | Developers |
| 4 | [04-code.md](04-code.md) | The fields of the core `BloomFilter` class and the `operations` table | Developers |
| + | [05-deployment.md](05-deployment.md) | Docker Compose and the local run commands | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]"]
    c["<b>Container</b><br/>[Container]"]
    k["<b>Component</b><br/>[Component]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Notation: every element shows its name, its type in brackets and a one-line responsibility. Every arrow has a label that says what happens and the protocol. Names are the same on every page.
