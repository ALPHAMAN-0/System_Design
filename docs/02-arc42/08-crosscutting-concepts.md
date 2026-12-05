# 8. Crosscutting concepts

This section describes the concepts that cut across the code: security, validation, errors, logging, persistence, configuration and tests. Each entry says what the code does today.

## Authentication and authorisation

Not applicable: the code has no login, no sessions and no roles. Any browser can call the Bloom Filter API and join the chat. The chat README lists user authentication as future work (inferred gap, stated as future work).

## Input validation

* The Bloom Filter add and check routes trim the value and return HTTP 400 when it is empty (`Bloom Filter/backend/src/routes/api.js`). A non-text value, such as a number, is not checked and returns HTTP 500 through the route's catch block (observed in the code, not run).
* There is no maximum length check in the API. The database column for `value` is `VARCHAR(255)`. A longer value is accepted by the API, the insert fails, the error is logged, and the API still returns success (`Bloom Filter/backend/src/config/db.js`, `Bloom Filter/backend/src/routes/api.js`).
* The chat server does not validate the message, feedback or name payloads. It relays them as received (`Web Socket/Chat Application/app.js`).

## Error handling

* Each Bloom Filter route has a try and catch block. A failure returns HTTP 500 with `success` set to false and a fixed message (`Bloom Filter/backend/src/routes/api.js`).
* The app has a 404 handler and a general error handler, both returning JSON (`Bloom Filter/backend/src/index.js`).
* Database errors are caught and logged. They do not stop a request (`Bloom Filter/backend/src/config/db.js`).
* A failed start-up table creation is logged and ignored, so the server starts without the table (R11).
* The frontend shows errors in the result panel (`Bloom Filter/frontend/src/App.jsx`).

## Logging

* The backend prints one line per request with `console.log` (`Bloom Filter/backend/src/index.js`).
* Each filter operation (add, check, reset) is written to the `operations` table (`Bloom Filter/backend/src/config/db.js`).
* The chat server prints socket ids and the full message data to the console (`Web Socket/Chat Application/app.js`). See R15.

## Persistence

* Filter state (bit array and item count): in memory only. It is lost on restart.
* Operation log: PostgreSQL table `operations`, with columns `id`, `operation_type`, `value`, `result`, `positions` and `created_at`. The table is created at start with `CREATE TABLE IF NOT EXISTS`. There are no migrations and no index on `created_at`.
* Chat messages: not stored. The chat is held only in browser memory.

## Configuration

Configuration comes from environment variables read with `process.env`, with defaults in code. `dotenv` loads a `.env` file when one exists (`Bloom Filter/backend/src/index.js`). The chat reads `PORT` (`Web Socket/Chat Application/app.js`). The filter size is not configurable; it is fixed in code.

## Cross-origin requests

The backend allows CORS from `http://localhost:3000`, `http://localhost:5173` and `http://frontend:3000`, for the GET and POST methods (`Bloom Filter/backend/src/index.js`). The Socket.IO server sets no CORS options (observed).

## Security of the front end

* The Bloom Filter page inserts values as text (React escapes them).
* The chat page builds each message with `innerHTML` and no escaping. A message with HTML runs in the other visitors' browsers (R3, the highest-priority risk in [§11](11-risks-and-technical-debt.md)).
* The chat page loads its icon stylesheet from a third-party CDN without a subresource integrity attribute (`Web Socket/Chat Application/public/index.html`).

## User interface and text

The UI text is in English. No translation files exist. Internationalisation is not applicable.

## State management (frontend)

Component state with React hooks (`useState` and `useEffect`) in `Bloom Filter/frontend/src/App.jsx`. No state library is used.

## Testing

Backend unit tests use the Node.js test runner. There are eleven test cases. They cover the hash functions and the filter class (`Bloom Filter/backend/tests/bloomfilter.test.js`). The HTTP layer, the database module, the frontend and the chat are not covered by tests. The tests are not run for this document.
