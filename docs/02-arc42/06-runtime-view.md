# 6. Runtime view

Four flows show the main runtime behaviour. Each is read from the code. The participant names are the C4 names from [§5](05-building-block-view.md).

## Scenario 1: add a value to the Bloom filter

The React app calls `addValue` in `Bloom Filter/frontend/src/services/api.js`. The route validates the value and updates the in-memory filter. The log write is started but not awaited.

```mermaid
sequenceDiagram
    participant U as Visitor
    participant A as App
    participant S as API Client
    participant R as API Routes
    participant F as Filter Logic
    participant D as Database Module
    U->>A: Clicks Add to Filter
    A->>S: addValue(value)
    S->>R: POST /api/add with JSON value
    R->>R: Rejects an empty value with HTTP 400
    R->>F: add(trimmed value)
    F-->>R: positions and a copy of the bit array
    R->>D: logOperation add (not awaited)
    R-->>S: JSON success, positions, bitArray, message
    S-->>A: response
    A->>A: Sets the bit array, highlights the positions, adds the value to the list
```

## Scenario 2: check a value

The same path as scenario 1, with `check` in the filter. The filter answers `exists` true only when all four positions are 1. The result panel shows "Definitely No" when `exists` is false, and "Maybe Yes" with a false-positive note when it is true (`Bloom Filter/frontend/src/components/ResultDisplay.jsx`). The check is logged in the same way.

## Scenario 3: a chat message reaches the other clients

```mermaid
sequenceDiagram
    participant C1 as Chat Web Client, tab 1
    participant S as Chat Server
    participant C2 as Chat Web Client, tab 2
    C1->>C1: sendMessage builds name, message and dateTime
    C1->>S: emit message
    S->>S: console log the data
    S->>C2: broadcast chat-message
    C2->>C2: addMessageToUI with sender name and time
    C1->>C1: addMessageToUI for its own message (local)
    C1->>S: emit feedback with empty name
    S->>C2: broadcast feedback with empty name
```

The sender adds its own message to the page directly. It does not get the message back from the server (`Web Socket/Chat Application/public/script.js`). The sender's typing text is cleared by an empty `feedback` event.

## Scenario 4: a client connects

```mermaid
sequenceDiagram
    participant C as New browser tab
    participant S as Chat Server
    participant O as Other clients
    C->>S: WebSocket connect
    S->>S: add socket id to Set
    S->>C: emit clients-total
    S->>O: emit clients-total
    C->>S: disconnect later
    S->>S: remove socket id
    S->>O: emit clients-total
```

The count is the size of an in-memory `Set` of socket ids (`Web Socket/Chat Application/app.js`).
