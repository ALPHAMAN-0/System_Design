# C4 Level 3: Component view

This page zooms into the two containers that have enough structure to show. The Chat Server is one file with four socket event handlers, so it has no component diagram of its own.

## Bloom Filter API

```mermaid
flowchart TB
    fe["<b>Bloom Filter Frontend</b><br/>[Container: React]"]
    subgraph apiBoundary ["Bloom Filter API [Container: Express 4 on Node.js]"]
        server["<b>Server Setup</b><br/>[Component: Express app]<br/>CORS, JSON parsing, request log, 404 and error handlers"]
        routes["<b>API Routes</b><br/>[Component: Express Router]<br/>Validates input for /api add, check, reset, status and history"]
        filter["<b>Filter Logic</b><br/>[Component: JavaScript class]<br/>Bit array, add, check, reset and status"]
        hashes["<b>Hash Functions</b><br/>[Component: JavaScript module]<br/>DJB2, SDBM, Lose Lose and FNV-1a"]
        dbmod["<b>Database Module</b><br/>[Component: pg Pool]<br/>Creates the table, writes the log, reads the history"]
    end
    db[("<b>Bloom Filter Database</b><br/>[Container: PostgreSQL 15]")]

    fe -->|"Calls the JSON API<br/>[JSON over HTTP]"| routes
    server -->|"Mounts the router under /api"| routes
    server -->|"Creates the operations table at start-up"| dbmod
    routes -->|"Adds, checks and resets values in"| filter
    filter -->|"Gets four positions for a value from"| hashes
    routes -->|"Logs each operation through"| dbmod
    dbmod -->|"Reads and writes<br/>[SQL]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class fe,db c4container
    class server,routes,filter,hashes,dbmod c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Server Setup | Component | Express app | Loads `.env`, sets CORS and JSON parsing, mounts `/api`, starts the server after the table is created | `Bloom Filter/backend/src/index.js` |
| API Routes | Component | Express Router | Validates input, calls the filter, logs the operation, returns JSON | `Bloom Filter/backend/src/routes/api.js` |
| Filter Logic | Component | JavaScript class | Holds the 64-cell bit array and the item count | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` |
| Hash Functions | Component | JavaScript module | Gives four positions for a value | `Bloom Filter/backend/src/bloomfilter/hashFunctions.js` |
| Database Module | Component | pg Pool | Connection pool, table creation, log insert and history read | `Bloom Filter/backend/src/config/db.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Bloom Filter Frontend | API Routes | Calls the JSON API | JSON over HTTP |
| Server Setup | API Routes | Mounts the router under `/api` | Express middleware |
| Server Setup | Database Module | Creates the operations table at start-up | Function call |
| API Routes | Filter Logic | Adds, checks and resets values | Function call |
| Filter Logic | Hash Functions | Gets four positions for a value | Function call |
| API Routes | Database Module | Logs each operation (not awaited) | Function call |
| Database Module | Bloom Filter Database | Reads and writes the operations table | SQL over a pg connection pool |

## Bloom Filter Frontend

```mermaid
flowchart TB
    api["<b>Bloom Filter API</b><br/>[Container: Express 4]"]
    subgraph feBoundary ["Bloom Filter Frontend [Container: React 18 SPA]"]
        entry["<b>Entry Point</b><br/>[Component: React root]<br/>Mounts the app in strict mode"]
        app["<b>App</b><br/>[Component: React component]<br/>Holds the bit array, last result and added values"]
        form["<b>Input Form</b><br/>[Component: React component]<br/>Text box, Add, Check, Reset and sample buttons"]
        grid["<b>Bit Array Grid</b><br/>[Component: React component]<br/>Shows 64 cells and highlights recent positions"]
        result["<b>Result Display</b><br/>[Component: React component]<br/>Shows the last message, hash positions and notes"]
        client["<b>API Client</b><br/>[Component: fetch wrapper]<br/>Calls add, check, reset and status"]
    end

    entry -->|"Renders"| app
    app -->|"Passes handlers to"| form
    app -->|"Passes bit array to"| grid
    app -->|"Passes last result to"| result
    app -->|"Calls"| client
    client -->|"Sends JSON requests using<br/>[HTTP]"| api

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class api c4container
    class entry,app,form,grid,result,client c4component
    style feBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry Point | Component | React root | Mounts `App` with `App.css` | `Bloom Filter/frontend/src/main.jsx` |
| App | Component | React hooks | Holds state; loads status on mount; runs the add, check and reset handlers | `Bloom Filter/frontend/src/App.jsx` |
| Input Form | Component | React | Text box, the three action buttons and the sample values | `Bloom Filter/frontend/src/components/InputForm.jsx` |
| Bit Array Grid | Component | React | Shows the bits, the totals and the fill ratio | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx` |
| Result Display | Component | React | Shows the result message, the positions and the false-positive note | `Bloom Filter/frontend/src/components/ResultDisplay.jsx` |
| API Client | Component | `fetch` | Calls the four API endpoints | `Bloom Filter/frontend/src/services/api.js` |

## Chat Server

Not applicable as a component diagram: `Web Socket/Chat Application/app.js` is one file. It handles four events: `connection`, `disconnect`, `message` and `feedback`, and serves the `public` folder.

**Evidence:** `Bloom Filter/backend/src/index.js`, `Bloom Filter/backend/src/routes/api.js`, `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`, `Bloom Filter/backend/src/bloomfilter/hashFunctions.js`, `Bloom Filter/backend/src/config/db.js`, `Bloom Filter/frontend/src/App.jsx`, `Bloom Filter/frontend/src/components/`, `Bloom Filter/frontend/src/services/api.js`, `Bloom Filter/frontend/src/main.jsx`
