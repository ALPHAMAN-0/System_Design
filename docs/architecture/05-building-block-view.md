# 5. Building block view

## Level 1: the two applications

```mermaid
flowchart TD
    browser["Browser"]
    subgraph bf["Bloom Filter simulator"]
        bfui["Frontend React app"]
        bfapi["Backend Express API"]
        bfdb[("PostgreSQL")]
    end
    subgraph chat["Chat application"]
        chatclient["Chat browser client"]
        chatserver["Chat server app.js"]
    end
    browser --> bfui
    bfui -->|"HTTP JSON"| bfapi
    bfapi -->|"SQL"| bfdb
    browser --> chatclient
    chatclient -->|"Socket.IO"| chatserver
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bloom Filter frontend | Renders the filter, sends add, check and reset calls | `Bloom Filter/frontend` |
| Bloom Filter backend | HTTP API, filter logic, operation logging | `Bloom Filter/backend` |
| PostgreSQL | Stores the `operations` log table | `Bloom Filter/docker-compose.yml` (service `postgres`) |
| Chat server | Socket.IO event handling and static file serving | `Web Socket/Chat Application/app.js` |
| Chat browser client | Sends and shows messages, typing feedback and client count | `Web Socket/Chat Application/public` |

## Level 2: Bloom Filter backend

```mermaid
flowchart TD
    index["index.js server setup"]
    routes["routes/api.js HTTP layer"]
    bloom["bloomfilter/BloomFilter.js filter logic"]
    hashes["bloomfilter/hashFunctions.js hash functions"]
    db["config/db.js pool and logging"]
    index --> routes
    routes --> bloom
    bloom --> hashes
    routes --> db
    index --> db
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Server setup | Loads the .env file, sets CORS and JSON parsing, mounts the /api routes, 404 and error handlers, starts the server after DB init | `Bloom Filter/backend/src/index.js` |
| HTTP routes | Validates input, calls the filter, logs to the database, returns JSON | `Bloom Filter/backend/src/routes/api.js` |
| Filter logic | Bit array, add, check, reset, status | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` |
| Hash functions | DJB2, SDBM, modified Lose Lose and FNV-1a; `getAllHashes` returns four positions | `Bloom Filter/backend/src/bloomfilter/hashFunctions.js` |
| Database module | Connection pool, table creation, insert and read of the log | `Bloom Filter/backend/src/config/db.js` |

## Level 2: Bloom Filter frontend

```mermaid
flowchart TD
    main["main.jsx entry"]
    app["App.jsx state and handlers"]
    form["InputForm.jsx"]
    grid["BitArrayGrid.jsx"]
    result["ResultDisplay.jsx"]
    api["services/api.js HTTP calls"]
    main --> app
    app --> form
    app --> grid
    app --> result
    app --> api
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Mounts the React app | `Bloom Filter/frontend/src/main.jsx` |
| App | Holds the bit array, last result and added values; calls the API | `Bloom Filter/frontend/src/App.jsx` |
| Input form | Text box and Add, Check, Reset buttons, sample values | `Bloom Filter/frontend/src/components/InputForm.jsx` |
| Bit grid | Shows 0 and 1 cells, highlights recent positions | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx` |
| Result display | Shows the message of the last operation and hash positions | `Bloom Filter/frontend/src/components/ResultDisplay.jsx` |
| API service | `fetch` wrappers for add, check, reset and status | `Bloom Filter/frontend/src/services/api.js` |

## Chat application

The chat server is one file, with no router and no separate modules. The browser client is one script (see the level 1 table above).
