# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| Bloom filter | A space-efficient set test. It answers "definitely not in the set" or "might be in the set". See `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`. |
| Bit array | The filter's storage: 64 cells, each 0 or 1. |
| False positive | A "Maybe Yes" answer for a value that was never added. Bits set by other values can cause it. |
| False negative | A "Definitely No" answer for a value that was added. A Bloom filter never gives this. |
| Hash position | The bit index that one hash function gives for a value. Each value has four. |
| Hash collision | Two values that map to the same bit position. |
| Fill ratio | The share of bits set to 1, shown as a percentage. |
| DJB2, SDBM, Lose Lose, FNV-1a | The four hash functions in `Bloom Filter/backend/src/bloomfilter/hashFunctions.js`. |
| Operation log | The `operations` table in PostgreSQL. It stores each add, check and reset. |
| Socket.IO | A library for real-time events over WebSocket, with fallbacks. Used by the chat. |
| Broadcast | A Socket.IO emit to all sockets except the sender (`socket.broadcast.emit`). |
| Typing indicator | The "name is typing..." text in the chat. |
| Compose service | A container defined in `Bloom Filter/docker-compose.yml`: frontend, backend or postgres. |
| SPA | Single-page application. The React app. nginx sends the index page for unknown paths (`Bloom Filter/frontend/nginx.conf`). |
| ADR | Architecture Decision Record. See [../adr/README.md](../adr/README.md). |
| RTM | Requirements traceability matrix. See [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| arc42 | The architecture documentation template used in this folder. |
| Mermaid | The text format for the diagrams in these docs. |
