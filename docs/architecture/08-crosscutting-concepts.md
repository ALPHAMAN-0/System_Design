# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: the code has no login, no sessions and no roles. Any browser can call the Bloom Filter API and join the chat. This is a deliberate gap for a teaching demo (inferred from the README, which lists authentication as future work for the chat).

## Input validation

- The Bloom Filter routes for add and check (`Bloom Filter/backend/src/routes/api.js`) trim the value and return HTTP 400 when it is empty (`Bloom Filter/backend/src/routes/api.js`).
- There is no maximum length check in the API. The database column for the value is VARCHAR(255). A longer value is accepted by the API and the insert fails. The error is logged and the API still returns success (observed from `Bloom Filter/backend/src/config/db.js` and the route code).
- The chat server does not validate the message, feedback or name payloads. It relays them as received.

## Error handling

- Each Bloom Filter route has a try and catch block. A failure returns HTTP 500 with success set to false and a fixed message (`Bloom Filter/backend/src/routes/api.js`).
- The app has a 404 handler and a general error handler that returns JSON (`Bloom Filter/backend/src/index.js`).
- Database errors are caught and logged. They do not stop a request (`Bloom Filter/backend/src/config/db.js`).
- The frontend shows errors in the result panel (`Bloom Filter/frontend/src/App.jsx`).

## Logging

- The backend prints one line per request with console logging (`Bloom Filter/backend/src/index.js`).
- Each filter operation (add, check, reset) is written to the operations table (`Bloom Filter/backend/src/config/db.js`).
- The chat server prints socket ids and message data with console logging. Message content goes to the server log (`Web Socket/Chat Application/app.js`).

## Persistence

- Filter state (bit array and item count): in memory only. It is lost on restart.
- Operation log: PostgreSQL table operations with columns id, operation_type, value, result, positions and created_at. The table is created at start with a CREATE TABLE IF NOT EXISTS statement. No migrations exist.
- Chat messages: not stored. The chat is held only in browser memory.

## Configuration

Configuration comes from environment variables read with process.env, with defaults in code. The dotenv package loads a .env file (see [07-deployment-view.md](07-deployment-view.md)).

## Cross-origin requests

The backend allows CORS from localhost port 3000, localhost port 5173 and the host frontend port 3000, for the GET and POST methods (`Bloom Filter/backend/src/index.js`). The Socket.IO server sets no CORS options (observed).

## User interface and text

The UI text is in English. No translation files exist. Internationalisation is not applicable.

## State management (frontend)

Component state with React hooks (useState and useEffect) in `Bloom Filter/frontend/src/App.jsx`. No state library is used.

## Testing

Backend unit tests use the Node.js test runner. They cover the hash functions and the filter class. The HTTP layer, the database module, the frontend and the chat are not covered by tests.
