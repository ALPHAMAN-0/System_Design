# C4 Level 2: Container view

This diagram zooms into the two systems. Each box is a part that runs or stores data on its own. The Bloom Filter runs as three containers in Docker Compose. The chat runs as one server process and a browser client.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Uses the simulator or chats in a browser"])
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Web fonts"]
    cdn["<b>cdnjs CDN</b><br/>[External System]<br/>Icon stylesheet"]

    subgraph bfsys ["Bloom Filter Simulator [Software System]"]
        bffe["<b>Bloom Filter Frontend</b><br/>[Container: React 18 and Vite 5, served by nginx]<br/>Shows the bit array and sends each operation"]
        bfapi["<b>Bloom Filter API</b><br/>[Container: Express 4 on Node.js]<br/>Holds the filter in memory and serves the JSON API"]
        bfdb[("<b>Bloom Filter Database</b><br/>[Container: PostgreSQL 15]<br/>Stores the operations table")]
    end

    subgraph chatsys ["Chat Application [Software System]"]
        cweb["<b>Chat Web Client</b><br/>[Container: HTML, CSS and JavaScript, runs in the browser]<br/>Sends messages and shows them on the page"]
        cserv["<b>Chat Server</b><br/>[Container: Express 5 and Socket.IO 4 on Node.js]<br/>Relays messages and counts connected clients"]
    end

    visitor -->|"Uses in a browser<br/>[HTTP]"| bffe
    bffe -->|"Calls the JSON API for add, check, reset and status<br/>[JSON over HTTP]"| bfapi
    bfapi -->|"Reads and writes the operations table<br/>[SQL over a pg connection pool]"| bfdb
    bffe -->|"Loads the font stylesheet<br/>[HTTPS]"| fonts

    visitor -->|"Uses in a browser<br/>[HTTP]"| cweb
    cweb -->|"Sends and receives chat events<br/>[Socket.IO over WebSocket]"| cserv
    cweb -->|"Loads the icon stylesheet<br/>[HTTPS]"| cdn

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor c4person
    class bffe,bfapi,bfdb,cweb,cserv c4container
    class fonts,cdn c4external
    style bfsys fill:none,stroke:#444444,stroke-dasharray:5 5
    style chatsys fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Bloom Filter Frontend | Container | React 18, Vite 5 build, nginx in the container image | Renders the grid, the input form and the result; calls the API (`Bloom Filter/frontend`) |
| Bloom Filter API | Container | Express 4 on Node.js (Node 20 in the image) | Applies add, check and reset to the in-memory filter and writes the log (`Bloom Filter/backend`) |
| Bloom Filter Database | Container (data store) | PostgreSQL 15 (`postgres:15-alpine`) | Stores the `operations` log table (`Bloom Filter/docker-compose.yml`) |
| Chat Web Client | Container | Plain HTML, CSS and JavaScript, Socket.IO client | Sends messages, shows them and shows the typing text (`Web Socket/Chat Application/public`) |
| Chat Server | Container | Express 5 and Socket.IO 4 on Node.js | Serves the client, relays events and tracks connected socket ids (`Web Socket/Chat Application/app.js`) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Bloom Filter Frontend | Uses the simulator | HTTP |
| Bloom Filter Frontend | Bloom Filter API | Calls the JSON API | JSON over HTTP |
| Bloom Filter API | Bloom Filter Database | Reads and writes the operations log | SQL over a pg connection pool (maximum 10 clients) |
| Bloom Filter Frontend | Google Fonts | Loads the font stylesheet | HTTPS |
| Visitor | Chat Web Client | Uses the chat page | HTTP |
| Chat Web Client | Chat Server | Sends and receives chat events | Socket.IO over WebSocket |
| Chat Web Client | cdnjs CDN | Loads the icon stylesheet | HTTPS |

In the Docker Compose setup the nginx in the frontend container serves the built app and proxies `/api` to the Bloom Filter API. The built app calls the API at the address in its `VITE_API_URL` setting, or at its built-in default (see [05-deployment.md](05-deployment.md) and the risk list in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `Bloom Filter/docker-compose.yml`, `Bloom Filter/frontend/nginx.conf`, `Bloom Filter/frontend/src/services/api.js`, `Bloom Filter/backend/src/index.js`, `Bloom Filter/backend/src/config/db.js`, `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js`
