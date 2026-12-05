# 3. Context and scope

## Business context

Both projects are standalone learning demos. There are no user accounts, no customers and no external business partners in the code. The README files describe the purpose (see [01-introduction-and-goals.md](01-introduction-and-goals.md)).

## Technical context

The system has no external services. Each project talks only to its own browser clients and, for the Bloom Filter, to its own PostgreSQL database.

```mermaid
flowchart LR
    visitor["Visitor in a browser"]
    bf["Bloom Filter simulator"]
    chat["Chat application"]
    pg[("PostgreSQL database")]
    visitor -->|"HTTP for the React app and the JSON API"| bf
    visitor -->|"HTTP and Socket.IO WebSocket"| chat
    bf -->|"SQL over the pg connection pool"| pg
```

## Interfaces

| Interface | Protocol | Partner | Where in the code |
|-----------|----------|---------|-------------------|
| Bloom Filter JSON API | HTTP, JSON | Browser React app | `Bloom Filter/backend/src/routes/api.js` |
| Bloom Filter operation log | PostgreSQL SQL | `operations` table | `Bloom Filter/backend/src/config/db.js` |
| Chat events | Socket.IO over WebSocket, with HTTP long-polling fallback (the fallback is Socket.IO default behaviour, inferred) | Browser client | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` |
| Static files | HTTP | Browser | `Web Socket/Chat Application/app.js` (`express.static`), `Bloom Filter/frontend/nginx.conf` |

The browser client's Socket.IO library is served by the Socket.IO server at /socket.io/socket.io.js. The chat page `Web Socket/Chat Application/public/index.html` loads it from that path (observed).

## External services

None. The code calls no third-party APIs. The README image link points to a placeholder image service, but the page does not depend on it at run time for any behaviour.
