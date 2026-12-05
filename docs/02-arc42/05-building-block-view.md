# 5. Building block view

This section shows the building blocks of both systems and of the Bloom Filter backend and frontend, with their responsibilities and source paths. The diagrams live in the C4 pages; this section links to them.

## Level 1: the two systems

The system is the repository. It holds two systems that share no code. [C4 Level 2](../03-c4-model/02-container.md) draws their containers.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Bloom Filter Frontend | Renders the filter, sends add, check and reset calls | `Bloom Filter/frontend` |
| Bloom Filter API | HTTP API, filter logic, operation logging | `Bloom Filter/backend` |
| Bloom Filter Database | Stores the `operations` log table | `Bloom Filter/docker-compose.yml` (service `postgres`) |
| Chat Server | Socket.IO event handling and static file serving | `Web Socket/Chat Application/app.js` |
| Chat Web Client | Sends and shows messages, typing text and the client count | `Web Socket/Chat Application/public` |

## Level 2: Bloom Filter API

[C4 Level 3](../03-c4-model/03-component.md#bloom-filter-api) shows the components.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Server Setup | Loads `.env`, sets CORS and JSON parsing, mounts `/api`, adds the 404 and error handlers, starts the server after the table is created | `Bloom Filter/backend/src/index.js` |
| API Routes | Validates input, calls the filter, logs the operation, returns JSON | `Bloom Filter/backend/src/routes/api.js` |
| Filter Logic | Bit array, add, check, reset and status | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` |
| Hash Functions | DJB2, SDBM, modified Lose Lose and FNV-1a; `getAllHashes` returns four positions | `Bloom Filter/backend/src/bloomfilter/hashFunctions.js` |
| Database Module | Connection pool, table creation, log insert and history read | `Bloom Filter/backend/src/config/db.js` |

## Level 2: Bloom Filter Frontend

[C4 Level 3](../03-c4-model/03-component.md#bloom-filter-frontend) shows the components.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry Point | Mounts the React app in strict mode | `Bloom Filter/frontend/src/main.jsx` |
| App | Holds the bit array, the last result and the added values; calls the API | `Bloom Filter/frontend/src/App.jsx` |
| Input Form | Text box, Add, Check and Reset buttons, sample values | `Bloom Filter/frontend/src/components/InputForm.jsx` |
| Bit Array Grid | Shows 0 and 1 cells, the totals and the fill ratio; highlights recent positions | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx` |
| Result Display | Shows the message of the last operation, hash positions and the false-positive note | `Bloom Filter/frontend/src/components/ResultDisplay.jsx` |
| API Client | `fetch` wrappers for add, check, reset and status | `Bloom Filter/frontend/src/services/api.js` |

## Level 2: Chat Application

The chat server is one file with no router and no separate modules. The browser client is one script, `Web Socket/Chat Application/public/script.js`, with a page at `Web Socket/Chat Application/public/index.html` and styles at `Web Socket/Chat Application/public/style.css`. The component diagram is not applicable (see [C4 Level 3](../03-c4-model/03-component.md#chat-server)).

## Important interfaces between the blocks

* HTTP JSON between the Bloom Filter Frontend and the Bloom Filter API: the four endpoints, with `value` in the request body (`Bloom Filter/backend/src/routes/api.js`).
* SQL between the Database Module and the Bloom Filter Database: one table, `operations`.
* Socket.IO events between the Chat Web Client and the Chat Server: `message`, `feedback`, `chat-message`, `clients-total`.
