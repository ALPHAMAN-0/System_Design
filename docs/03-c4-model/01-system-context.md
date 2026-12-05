# C4 Level 1: System context, the whole repository

This diagram shows the two systems in the repository, the visitor who uses them and the outside services that the pages load. The repository has no other users, no accounts and no back-end integrations.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Uses the simulator or chats in a browser"])
    bf["<b>Bloom Filter Simulator</b><br/>[Software System]<br/>Lets a visitor add, check and reset values in a Bloom filter"]
    chat["<b>Chat Application</b><br/>[Software System]<br/>Relays chat messages between browser tabs in real time"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the Inter and JetBrains Mono web fonts"]
    cdn["<b>cdnjs CDN</b><br/>[External System]<br/>Serves the Font Awesome icon stylesheet"]

    visitor -->|"Adds, checks and resets values using<br/>[HTTP]"| bf
    visitor -->|"Sends and reads chat messages using<br/>[HTTP and WebSocket]"| chat
    bf -->|"Loads the font stylesheet from<br/>[HTTPS, browser request]"| fonts
    chat -->|"Loads the icon stylesheet from<br/>[HTTPS, browser request]"| cdn

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor c4person
    class bf,chat c4system
    class fonts,cdn c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Web browser | Uses either demo; has no account |
| Bloom Filter Simulator | Software system | React, Express, PostgreSQL | Simulates a 64-bit Bloom filter and logs each operation |
| Chat Application | Software system | Express 5, Socket.IO 4 | Relays chat messages and counts connected clients |
| Google Fonts | External system | Web fonts | Supplies the fonts named in the Bloom Filter page (`Bloom Filter/frontend/index.html`) |
| cdnjs CDN | External system | Web stylesheet host | Supplies the Font Awesome stylesheet named in the chat page (`Web Socket/Chat Application/public/index.html`) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Bloom Filter Simulator | Adds, checks and resets values | HTTP (browser) |
| Visitor | Chat Application | Sends and reads chat messages | HTTP and Socket.IO over WebSocket |
| Bloom Filter Simulator | Google Fonts | Page loads the font stylesheet (browser request) | HTTPS |
| Chat Application | cdnjs CDN | Page loads the icon stylesheet (browser request) | HTTPS |

The two systems do not call each other. Both run from the same repository, as separate npm projects (see [ADR-0006](../04-adr/0006-independent-npm-projects-per-demo.md)).

**Evidence:** `Bloom Filter/frontend/index.html`, `Web Socket/Chat Application/public/index.html`, `Web Socket/Chat Application/app.js`, `Bloom Filter/backend/src/index.js`
