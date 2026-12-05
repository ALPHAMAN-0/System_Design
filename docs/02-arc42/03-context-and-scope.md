# 3. Context and scope

This section says who uses the system, what goes across its edge, and what lies outside it.

## Business context

Both demos are standalone learning projects. The code has no user accounts, no customers and no business partners.

| Actor | What it sends to the system | What it gets back |
|-------|-----------------------------|-------------------|
| Visitor (Bloom Filter) | Values to add, check or reset, through the browser | The bit array, the last result, the hash positions and the operation log via the API |
| Visitor (chat) | Chat messages, the sender name and typing events | Other visitors' messages, the connected-client count and typing text |

## Technical context

The system has no third-party API calls. Each demo talks only to its own browser clients and, for the Bloom Filter, to its own PostgreSQL database. Two web pages also load a stylesheet from an outside host. The browser makes that request, not the server.

| Interface | Protocol / format | Channel | Where in the code |
|-----------|-------------------|---------|-------------------|
| Bloom Filter JSON API | HTTP with JSON | Browser to API | `Bloom Filter/backend/src/routes/api.js` |
| Bloom Filter operation log | SQL over a pg connection pool; connection settings come from the `DB_*` environment variables | API to PostgreSQL | `Bloom Filter/backend/src/config/db.js` |
| Chat events | Socket.IO over WebSocket, with the library's HTTP long-polling fallback (fallback is library default, inferred) | Browser to chat server | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` |
| Static files | HTTP | Browser from the Bloom Filter frontend container (nginx) and from the chat server (`express.static`) | `Bloom Filter/frontend/nginx.conf`, `Web Socket/Chat Application/app.js` |
| Font stylesheet | HTTPS, browser request | Bloom Filter page to Google Fonts | `Bloom Filter/frontend/index.html` |
| Icon stylesheet | HTTPS, browser request | Chat page to cdnjs CDN | `Web Socket/Chat Application/public/index.html` |

The chat page loads the Socket.IO client script from `/socket.io/socket.io.js`, which the chat server itself serves (observed in `Web Socket/Chat Application/public/index.html`).

## Diagram

[C4 Level 1: System context](../03-c4-model/01-system-context.md) shows the two systems, the visitor and the two external hosts.

## Scope

* **Inside:** the Bloom Filter frontend, API, database and log; the chat server and chat client; the Docker files and compose file for the Bloom Filter.
* **Outside:** Google Fonts and cdnjs (loaded by the browser); the Docker host and any production hosting (not configured); the placeholder image host used in the Bloom Filter README (the page does not depend on it at run time).

**Evidence:** `Bloom Filter/frontend/index.html`, `Bloom Filter/backend/src/config/db.js`, `Web Socket/Chat Application/public/index.html`, `Web Socket/Chat Application/app.js`
