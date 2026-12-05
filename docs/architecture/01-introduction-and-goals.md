# 1. Introduction and goals

## Purpose

This repository holds two small system-design demo projects for learning. The README says the Bloom Filter simulator is for "understanding probabilistic data structures" and the chat application is "a real-time chat application" that lets several browser tabs talk to each other.

## Key features

**Bloom Filter simulator** (`Bloom Filter/`)
- Add a value to a 64-bit Bloom filter. Each value sets 4 bit positions.
- Check a value. The answer is "Definitely No" or "Maybe Yes (possible false positive)".
- Reset the filter.
- Show the bit array as a grid, with the positions touched by the last operation highlighted.
- Show the status: bits set, item count and fill ratio.
- Log each operation to PostgreSQL. The API has a history endpoint for the log.

**Chat application** (`Web Socket/Chat Application/`)
- Real-time messages between browser tabs.
- Live count of connected clients.
- Typing indicator.
- Message bubbles with sender name and time.

## Quality goals

| Priority | Goal | Evidence in the code |
|----------|------|----------------------|
| 1 | Correct Bloom filter behaviour: no false negatives | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`, test in `Bloom Filter/backend/tests/bloomfilter.test.js` |
| 2 | Easy to learn and to see what happens (visual feedback) | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx`, `Bloom Filter/frontend/src/components/ResultDisplay.jsx` |
| 3 | Easy to run locally and in containers | `Bloom Filter/docker-compose.yml`, `Bloom Filter/backend/.env.example` |
| 4 | Real-time delivery of chat messages | `Web Socket/Chat Application/app.js` |

These goals are inferred from the README files and the code. The repository does not state them.

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Learners of probabilistic data structures and real-time web apps | Use the demos to learn | README files (stated) |
| Teachers | Reuse the demos in teaching | `Bloom Filter/README.md` licence text (stated) |
| Maintainers | Keep the demos working | Inferred from the repository owner's layout |
