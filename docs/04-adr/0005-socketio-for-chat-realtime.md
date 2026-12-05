---
status: accepted
date: 2026-02-21
decision-makers: project maintainers
---

# Use Socket.IO on an Express server for chat

## Context and Problem Statement

The chat must push a message to every open browser tab as soon as it is sent. It also needs a live client count and a typing indicator. The server also serves the page. Which real-time transport and server should the chat use?

## Decision Drivers

* Messages must reach other tabs at once (stated in `Web Socket/Chat Application/readme`).
* The page must be served by the same small server (inferred).
* The code should stay short (inferred).

## Considered Options

* Socket.IO 4 attached to an Express 5 HTTP server
* A plain WebSocket library (`ws`)
* Polling with HTTP requests

## Decision Outcome

Chosen option: "Socket.IO 4 attached to an Express 5 HTTP server", because it gives named events, a broadcast helper and a client script served at `/socket.io/socket.io.js`, which the page loads (inferred reasons).

### Consequences

* Good, because the server is one file (`Web Socket/Chat Application/app.js`) and the client is one script (`Web Socket/Chat Application/public/script.js`).
* Good, because `socket.broadcast.emit` relays a message to all other clients in one line.
* Bad, because the client count and the message flow exist only in one process (R14 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because no authentication or payload validation is built in (R17), and the chat page inserts messages as HTML (R3).

### Confirmation

`Web Socket/Chat Application/package.json` lists `socket.io` 4 and `express` 5. `app.js` handles the `connection`, `disconnect`, `message` and `feedback` events.

## Pros and Cons of the Options

### Socket.IO 4 attached to an Express 5 HTTP server

* Good, because named events and reconnection are provided by the library (inferred).
* Bad, because the client depends on the library's script path.

### A plain WebSocket library (`ws`)

* Good, because it is smaller and has no custom protocol layer.
* Bad, because the client would need its own reconnection and event naming (inferred).

### Polling with HTTP requests

* Good, because no WebSocket support is needed.
* Bad, because messages arrive late and the server does more work (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/package.json`, `Web Socket/Chat Application/public/script.js`, `Web Socket/Chat Application/public/index.html`. The earliest commit that adds these files is 5134101 (2026-02-21). The original reasoning was not recorded; points marked (inferred) are reconstructed.
