# ADR-0005: Use Socket.IO on an Express server for chat

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The chat must push a message to every open browser tab as soon as it is sent. It also needs a live client count and a typing indicator. The server serves the page from the `public` folder. The project is a small Express application (`Web Socket/Chat Application/app.js`).

## Decision
We use Socket.IO 4 attached to the Express 5 HTTP server. The server handles `connection`, `disconnect`, `message` and `feedback` events, and serves the static client from `public`.

## Alternatives Considered
### Alternative 1: Plain WebSocket library (`ws`)
- **Pros**: Smaller client and no custom protocol layer.
- **Cons**: The client needs its own reconnection and event naming.
- **Why not**: (inferred) Socket.IO gives named events and a client script served at /socket.io/socket.io.js, which the page uses.

### Alternative 2: Polling with HTTP requests
- **Pros**: No WebSocket support needed.
- **Cons**: Messages arrive late, and the server does more work.
- **Why not**: (inferred) The chat is meant to be real-time.

## Consequences
### Positive
- The code is short: one file for the server and one script for the client.
- Socket.IO's broadcast helpers make the message relay one line.

### Negative
- The client count and the message flow exist only in one process.
- No authentication or validation is built in.

### Risks
- Message content is inserted into the page as HTML (see [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).
