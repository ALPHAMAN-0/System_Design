# 1. Introduction and goals

This section says what the two demos are for, what they do, and which qualities matter most. It states the purpose from the READMEs and the goals from the code, and marks the inferred parts.

## Purpose

The repository holds two small system-design demos for learning. The Bloom Filter README says the simulator is for "understanding probabilistic data structures". The chat README describes "a real-time chat application" in which several browser tabs talk to each other.

## Requirements overview

The full list, with IDs, sources, tests and status, is in the [RTM](../05-rtm/README.md). The key features are:

**Bloom Filter Simulator** (`Bloom Filter/`)

* Add a value to a 64-bit Bloom filter. Each value sets up to four bit positions ([RTM FR-01](../05-rtm/README.md#functional-requirements)).
* Check a value. The answer is "Definitely No" or "Maybe Yes (possible false positive)" ([FR-02](../05-rtm/README.md#functional-requirements)).
* Reset the filter ([FR-03](../05-rtm/README.md#functional-requirements)).
* Show the bit array as a grid, with the positions of the last operation highlighted ([FR-08](../05-rtm/README.md#functional-requirements)).
* Show the bits set, the item count and the fill ratio ([FR-04](../05-rtm/README.md#functional-requirements)).
* Log each add, check and reset to PostgreSQL, with a history endpoint ([FR-10](../05-rtm/README.md#functional-requirements)).

**Chat Application** (`Web Socket/Chat Application/`)

* Real-time messages between browser tabs ([FR-11](../05-rtm/README.md#functional-requirements)).
* A live count of connected clients ([FR-12](../05-rtm/README.md#functional-requirements)).
* A typing indicator, partly implemented ([FR-13](../05-rtm/README.md#functional-requirements)).
* Message bubbles with the sender name and the time ([FR-14](../05-rtm/README.md#functional-requirements)).

## Quality goals

| Priority | Quality goal | Motivation | Evidence and RTM link |
|----------|--------------|------------|-----------------------|
| 1 | Functional correctness: no false negatives in the filter | The filter is a teaching tool; a false negative would teach the wrong idea (inferred) | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`, test in `Bloom Filter/backend/tests/bloomfilter.test.js`; [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| 2 | Usability and learnability: the visitor sees the bits and the last result | The README calls the demo "easy to learn" (inferred from the README purpose) | `Bloom Filter/frontend/src/components/BitArrayGrid.jsx`, `Bloom Filter/frontend/src/components/ResultDisplay.jsx`; [FR-08](../05-rtm/README.md#functional-requirements), [FR-09](../05-rtm/README.md#functional-requirements) |
| 3 | Operability: easy to run locally and in containers | The README gives one start command (inferred from the README) | `Bloom Filter/docker-compose.yml`, `Bloom Filter/backend/.env.example`; [NFR-02](../05-rtm/README.md#non-functional-requirements), [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| 4 | Reliability of real-time delivery: chat messages reach the other tabs at once | Stated in the chat README | `Web Socket/Chat Application/app.js`; [FR-11](../05-rtm/README.md#functional-requirements) |

The goals are inferred from the READMEs and the code. The repository does not rank them.

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Learners of probabilistic data structures and real-time web apps | Use the demos to learn | README files (stated) |
| Teachers | Reuse the demos in teaching | README licence text (stated; no LICENSE file, see [§11](11-risks-and-technical-debt.md)) |
| Maintainers | Keep the demos working | Inferred from the repository layout |
| Visitors | Use the demos in a browser | Inferred from the code |
