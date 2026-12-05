# 12. Glossary

Terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. One numbered file per decision in [../04-adr/](../04-adr/README.md). |
| arc42 | The 12-section architecture template used in this folder. |
| Bit array | The filter's storage: 64 cells, each 0 or 1 (`Bloom Filter/backend/src/bloomfilter/BloomFilter.js`). |
| Bloom filter | A space-efficient set test. It answers "definitely not in the set" or "might be in the set". |
| Broadcast | A Socket.IO emit to all sockets except the sender (`socket.broadcast.emit`). |
| C4 model | A way to draw architecture at four zoom levels. See [../03-c4-model/](../03-c4-model/README.md). |
| Compose service | A container defined in `Bloom Filter/docker-compose.yml`: frontend, backend or postgres. |
| DJB2, SDBM, Lose Lose, FNV-1a | The four hash functions in `Bloom Filter/backend/src/bloomfilter/hashFunctions.js`. |
| False negative | A "Definitely No" answer for a value that was added. A Bloom filter never gives this. |
| False positive | A "Maybe Yes" answer for a value that was never added. Bits set by other values can cause it. |
| Fill ratio | The share of bits set to 1, shown as a percentage. |
| Hash collision | Two values that map to the same bit position. |
| Hash position | The bit index that one hash function gives for a value. Each value has four. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4.0). |
| Operation log | The `operations` table in PostgreSQL. It stores each add, check and reset. |
| RTM | Requirements traceability matrix. See [../05-rtm/README.md](../05-rtm/README.md). |
| Socket.IO | A library for real-time events over WebSocket, with fallbacks. Used by the chat. |
| SPA | Single-page application. The React app; nginx sends the index page for unknown paths (`Bloom Filter/frontend/nginx.conf`). |
| Typing indicator | The "name is typing..." text in the chat. |
