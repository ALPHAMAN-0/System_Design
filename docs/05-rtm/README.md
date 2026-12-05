# Requirements Traceability Matrix

The requirements of the two demos, traced to their design (arc42 and ADR), implementation and tests. Traced against commit `c4c2a1e` on 2026-12-06. The requirements come from the README files and the source code. The repository has no separate requirements document, so each row names its source. Rows with source `Inferred from code` are behaviour the code shows and no document states.

**Status legend:** `Implemented` (the code does what the requirement says) · `Partial` (some of it exists, or only in some setups) · `Not implemented` (stated but missing in code) · `Unverified` (reading the code cannot tell whether it works) · `Removed` (dropped, kept for history).

**Verification** names an automated test file only when that test really exercises the requirement. No test was run for this document.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Add a value to the Bloom filter and return its hash positions | `Bloom Filter/README.md`, Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md#scenario-1-add-a-value-to-the-bloom-filter), [ADR-0007](../04-adr/0007-64-bit-filter-with-four-hash-functions.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (class level, not the HTTP route) | Implemented |
| FR-02 | Check a value and answer "Definitely No" or "Maybe Yes" | `Bloom Filter/README.md`, Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-check-a-value), [ADR-0002](../04-adr/0002-react-vite-frontend-express-api-backend.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (class level) | Implemented |
| FR-03 | Reset the filter so all bits are 0 | `Bloom Filter/README.md`, Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-in-memory-filter-state-with-postgresql-log.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (class level) | Implemented |
| FR-04 | Report the filter status: bit array, bits set, item count and fill ratio | `Bloom Filter/README.md`, Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (fill ratio and reset tests) | Implemented |
| FR-05 | Map each value to four bit positions with DJB2, SDBM, modified Lose Lose and FNV-1a | `Bloom Filter/README.md`, Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0007](../04-adr/0007-64-bit-filter-with-four-hash-functions.md) | `Bloom Filter/backend/src/bloomfilter/hashFunctions.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (consistency and range only, not known hash values) | Implemented |
| FR-06 | Reject an empty add or check value with HTTP 400 | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `Bloom Filter/backend/src/routes/api.js` | None (no automated test) | Implemented |
| FR-07 | Let a visitor add, check and reset values in the browser | `Bloom Filter/README.md` | [§5](../02-arc42/05-building-block-view.md), [§7](../02-arc42/07-deployment-view.md) | `Bloom Filter/frontend/src/App.jsx`, `Bloom Filter/frontend/src/services/api.js`, `Bloom Filter/frontend/src/components/InputForm.jsx` | None (no automated test) | Partial |
| FR-08 | Show the bit array as a grid and highlight the positions of the last operation | `Bloom Filter/README.md`, Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx`, `Bloom Filter/frontend/src/App.jsx` | None (no automated test) | Implemented |
| FR-09 | Show the result of the last operation, with a false-positive note for "Maybe Yes" | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-check-a-value) | `Bloom Filter/frontend/src/components/ResultDisplay.jsx` | None (no automated test) | Implemented |
| FR-10 | Write each operation to PostgreSQL and provide a history endpoint | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0003](../04-adr/0003-in-memory-filter-state-with-postgresql-log.md) | `Bloom Filter/backend/src/config/db.js`, `Bloom Filter/backend/src/routes/api.js` | None (no automated test) | Implemented |
| FR-11 | Relay a chat message to all other connected clients in real time | `Web Socket/Chat Application/readme` | [§6](../02-arc42/06-runtime-view.md#scenario-3-a-chat-message-reaches-the-other-clients), [ADR-0005](../04-adr/0005-socketio-for-chat-realtime.md) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` | None (no automated test) | Implemented |
| FR-12 | Show the number of clients online | `Web Socket/Chat Application/readme` | [§6](../02-arc42/06-runtime-view.md#scenario-4-a-client-connects) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` | None (no automated test) | Implemented |
| FR-13 | Show a typing indicator to other clients, cleared on send or blur | `Web Socket/Chat Application/readme` | [§6](../02-arc42/06-runtime-view.md#scenario-3-a-chat-message-reaches-the-other-clients) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` (no idle timer) | None (no automated test) | Partial |
| FR-14 | Show the sender name and time on each message bubble | `Web Socket/Chat Application/readme` | [§5](../02-arc42/05-building-block-view.md) | `Web Socket/Chat Application/public/script.js` | None (no automated test) | Implemented |
| FR-15 | Use "anonymous" as the sender name when the name is empty | `Web Socket/Chat Application/readme` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R16) | `Web Socket/Chat Application/public/index.html` (default value "anonymous"), `Web Socket/Chat Application/public/script.js` (no replacement for an empty value) | None (no automated test) | Partial |
| FR-16 | Serve the chat page and the Socket.IO client from the chat server | Inferred from code | [§3](../02-arc42/03-context-and-scope.md#technical-context), [§5](../02-arc42/05-building-block-view.md) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/index.html` | None (no automated test) | Implemented |
| FR-17 | Scroll the chat to the newest message | `Web Socket/Chat Application/readme` | [§5](../02-arc42/05-building-block-view.md) | `Web Socket/Chat Application/public/script.js` (`scrollToBottom`) | None (no automated test) | Implemented |
| FR-18 | Show the values added in the current page session, and clear the list on reset | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Bloom Filter/frontend/src/App.jsx` | None (no automated test) | Implemented |
| FR-19 | Offer sample values that fill the input box | `Bloom Filter/README.md` (Sample Test Data) | [§5](../02-arc42/05-building-block-view.md) | `Bloom Filter/frontend/src/components/InputForm.jsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | No false negatives: an added value always checks as present | `Bloom Filter/README.md`, Inferred from code | [§10](../02-arc42/10-quality-requirements.md) (QS-01) | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` | Implemented |
| NFR-02 | Configure the backend port and database connection with environment variables | `Bloom Filter/backend/.env.example` | [§7](../02-arc42/07-deployment-view.md) | `Bloom Filter/backend/src/index.js`, `Bloom Filter/backend/src/config/db.js` | None (no automated test) | Implemented |
| NFR-03 | A database failure in logging does not fail the API response | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `Bloom Filter/backend/src/config/db.js` | None (no automated test) | Implemented |
| NFR-04 | Start the full Bloom Filter stack with one Docker Compose command, reachable at port 3000 with working API calls | `Bloom Filter/README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-nginx-and-docker-compose-deployment.md) | `Bloom Filter/docker-compose.yml`, `Bloom Filter/frontend/src/services/api.js` (the API address does not match the published port, see R4) | None (no automated test) | Partial |
| NFR-05 | Each operation costs time that grows with the number of hash functions (O of k) | `Bloom Filter/README.md` | [§10](../02-arc42/10-quality-requirements.md) (QS-07) | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | None (no automated test, not measured) | Unverified |
| NFR-06 | Run in Chrome, Firefox, Safari and Edge | `Web Socket/Chat Application/readme` | [§2](../02-arc42/02-architecture-constraints.md) | `Web Socket/Chat Application/public/index.html` | None (no automated test) | Unverified |
| NFR-07 | Configure the chat server port with the `PORT` variable, default 3000 | `Web Socket/Chat Application/readme`, Inferred from code | [§7](../02-arc42/07-deployment-view.md#chat-application) | `Web Socket/Chat Application/app.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 26 (19 FR, 7 NFR) |
| With an automated test | 6 (FR-01 to FR-05, NFR-01) |
| Implemented / Partial / Not implemented / Unverified / Removed | 20 / 4 / 0 / 2 / 0 |

New rows added in this trace: FR-16, FR-17, FR-18, FR-19 and NFR-07. No ID was renumbered. FR-15 changed from `Not implemented` to `Partial` after the code was read again.

## Gaps

**No automated test:** FR-06 to FR-19, NFR-02, NFR-03, NFR-04, NFR-05, NFR-06 and NFR-07 (20 requirements). The HTTP routes, the database module, the React app and the chat have no tests (R19).

**Partial:**

* FR-07: the browser calls the API at a fixed address, which does not match the compose setup (R4).
* FR-13: the typing text does not clear when the user is idle; there is no idle timer.
* FR-15: the name field starts with "anonymous", but an empty name is sent as empty (R16).
* NFR-04: the README says the stack runs with one command and works in the browser. The API address does not match the published backend port (R4).

**Documented but not in the code (not requirements rows):**

* The Bloom Filter README says the bit array size is configurable. It is fixed at 64 (R16).
* The chat README lists user authentication, private messages, persistence, avatars, emoji, reactions, a user list and rooms as future enhancements. None is in the code, so none is counted here.

**Code without a README description:** `GET /api/history` is listed in the backend code and in the root route, but no README describes it. It is counted in FR-10.

**Unverified:** NFR-05 (the cost claim is not measured) and NFR-06 (the browser list is not tested).
