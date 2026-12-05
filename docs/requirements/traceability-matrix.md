# Requirements traceability matrix

**Scope**: the Bloom Filter simulator (`Bloom Filter/`) and the Chat Application (`Web Socket/Chat Application/`).
**Reconstructed**: 2026-12-05, from the READMEs and the source code. No requirements document exists in the repository.

## Sources and legend

- **Source** is where the requirement comes from. `README` means a README file in the repository. `Inferred from code` means the requirement was read from the code and is not written in any document. Each source names its file.
- **Status** legend:
  - `Implemented`: the code does what the requirement says.
  - `Partial`: the code does some of it, or only in some setups.
  - `Not implemented`: a document describes it, but the code does not do it.
  - `Unverified`: a static reading cannot tell whether it holds.
- **Verification** lists the automated test file, or `None (no automated test)`.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Add a value to the Bloom filter and return its hash positions | `Bloom Filter/README.md`, Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (class level, not the HTTP route) | Implemented |
| FR-02 | Check a value and answer "Definitely No" or "Maybe Yes" | `Bloom Filter/README.md`, Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-react-vite-frontend-express-api-backend.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (class level) | Implemented |
| FR-03 | Reset the filter so all bits are 0 | `Bloom Filter/README.md`, Inferred from code | [§6](../architecture/06-runtime-view.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (class level) | Implemented |
| FR-04 | Report the filter status: bit array, bits set, item count and fill ratio | `Bloom Filter/README.md`, Inferred from code | [§5](../architecture/05-building-block-view.md) | `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (fill ratio and reset tests) | Implemented |
| FR-05 | Map each value to four bit positions with DJB2, SDBM, modified Lose Lose and FNV-1a | `Bloom Filter/README.md`, Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-react-vite-frontend-express-api-backend.md) | `Bloom Filter/backend/src/bloomfilter/hashFunctions.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` (consistency and range only, not known hash values) | Implemented |
| FR-06 | Reject an empty add or check value with HTTP 400 | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Bloom Filter/backend/src/routes/api.js` | None (no automated test) | Implemented |
| FR-07 | Let a visitor add, check and reset values in the browser | `Bloom Filter/README.md` | [§5](../architecture/05-building-block-view.md), [§7](../architecture/07-deployment-view.md) | `Bloom Filter/frontend/src/App.jsx`, `Bloom Filter/frontend/src/services/api.js`, `Bloom Filter/frontend/src/components/InputForm.jsx` | None (no automated test) | Partial |
| FR-08 | Show the bit array as a grid and highlight the positions of the last operation | `Bloom Filter/README.md`, Inferred from code | [§5](../architecture/05-building-block-view.md) | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx`, `Bloom Filter/frontend/src/App.jsx` | None (no automated test) | Implemented |
| FR-09 | Show the result of the last operation, with a false-positive note for "Maybe Yes" | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Bloom Filter/frontend/src/components/ResultDisplay.jsx` | None (no automated test) | Implemented |
| FR-10 | Write each operation to PostgreSQL and provide a history endpoint | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-in-memory-filter-state-with-postgresql-log.md) | `Bloom Filter/backend/src/config/db.js`, `Bloom Filter/backend/src/routes/api.js` | None (no automated test) | Implemented |
| FR-11 | Relay a chat message to all other connected clients in real time | `Web Socket/Chat Application/readme` | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-socketio-for-chat-realtime.md) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` | None (no automated test) | Implemented |
| FR-12 | Show the number of clients online | `Web Socket/Chat Application/readme` | [§6](../architecture/06-runtime-view.md) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` | None (no automated test) | Implemented |
| FR-13 | Show a typing indicator to other clients, cleared on send, blur or idle | `Web Socket/Chat Application/readme` | [§6](../architecture/06-runtime-view.md) | `Web Socket/Chat Application/app.js`, `Web Socket/Chat Application/public/script.js` (no idle timer) | None (no automated test) | Partial |
| FR-14 | Show the sender name and time on each message bubble | `Web Socket/Chat Application/readme` | [§5](../architecture/05-building-block-view.md) | `Web Socket/Chat Application/public/script.js` | None (no automated test) | Implemented |
| FR-15 | Use "anonymous" as the sender name when the name is empty | `Web Socket/Chat Application/readme` | [§11](../architecture/11-risks-and-technical-debt.md) (risk R14) | `Web Socket/Chat Application/public/script.js` (behaviour missing) | None (no automated test) | Not implemented |

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | No false negatives: an added value always checks as present | `Bloom Filter/README.md`, Inferred from code | [§10](../architecture/10-quality-requirements.md) (QS-01) | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | `Bloom Filter/backend/tests/bloomfilter.test.js` | Implemented |
| NFR-02 | Configure the backend port and database connection with environment variables | `Bloom Filter/backend/.env.example` | [§7](../architecture/07-deployment-view.md) | `Bloom Filter/backend/src/index.js`, `Bloom Filter/backend/src/config/db.js` | None (no automated test) | Implemented |
| NFR-03 | A database failure in logging does not fail the API response | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Bloom Filter/backend/src/config/db.js` | None (no automated test) | Implemented |
| NFR-04 | Start the full Bloom Filter stack with one Docker Compose command, reachable at port 3000 with working API calls | `Bloom Filter/README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-nginx-and-docker-compose-deployment.md) | `Bloom Filter/docker-compose.yml`, `Bloom Filter/frontend/src/services/api.js` (API address does not match the published port) | None (no automated test) | Partial |
| NFR-05 | Each operation costs time that grows with the number of hash functions (O of k) | `Bloom Filter/README.md` | [§10](../architecture/10-quality-requirements.md) (QS-07) | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | None (no automated test, not measured) | Unverified |
| NFR-06 | Run in Chrome, Firefox, Safari and Edge | `Web Socket/Chat Application/readme` | [§2](../architecture/02-architecture-constraints.md) | `Web Socket/Chat Application/public/index.html` | None (no automated test) | Unverified |

## Coverage summary

- Requirements: 21 in total. 15 functional (FR) and 6 non-functional (NFR).
- Functional: 12 implemented, 2 partial (FR-07, FR-13), 1 not implemented (FR-15).
- Non-functional: 3 implemented, 1 partial (NFR-04), 2 unverified (NFR-05, NFR-06).
- Automated tests: 6 of 21 requirements (FR-01 to FR-05 and NFR-01). All six are unit tests of the hash functions and the `BloomFilter` class in `Bloom Filter/backend/tests/bloomfilter.test.js`. None tests the HTTP routes, the database, the React app or the chat.
- Partial or missing: 4 of 21 (FR-07, FR-13, FR-15, NFR-04).

## Gaps

**Requirements without automated tests**: FR-06 to FR-15, NFR-02 to NFR-06 (15 requirements).

**Documented features missing from the code**
- FR-15: the chat README says an empty name becomes "anonymous". `Web Socket/Chat Application/public/script.js` sends the empty value.
- FR-13: the chat README says the typing indicator clears when the user is idle. No idle timer exists.
- NFR-04: the README says the stack runs with one command and works in the browser. The API address in the built frontend does not match the backend's published port (see risk R2 in [§11](../architecture/11-risks-and-technical-debt.md)).

**Future work (not requirements)**: the chat README lists user authentication, private messages, message persistence, avatars, emoji, reactions, a user list and rooms as future enhancements. The code has none of them, and they are not counted above.

**Code without a documented requirement**: the GET /api/history endpoint is listed in the backend code and in the root route, but no README describes it. It is counted as FR-10.
