# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    q["Quality"]
    q --> f["Functional correctness"]
    q --> u["Usability and learnability"]
    q --> o["Operability"]
    q --> r["Reliability"]
    q --> s["Security"]
    q --> p["Performance"]
    f --> f1["No false negatives in the filter"]
    u --> u1["Visible bit state and last result"]
    o --> o1["Configuration by environment variables"]
    o --> o2["One command to start the Bloom Filter stack"]
    r --> r1["Logging failure does not fail a request"]
    s --> s1["Not addressed in code (see risks)"]
    p --> p1["O of k cost per operation (claimed in README)"]
```

## Quality scenarios

Scenarios come from the code and README. No measured numbers exist in the repository.

| ID | Quality | Scenario | Source | Measured? |
|----|---------|----------|--------|-----------|
| QS-01 | Correctness | After a value is added, a check of that value returns "Maybe Yes" until a reset. | `Bloom Filter/backend/tests/bloomfilter.test.js` (test "check() returns true for added value") | Test exists |
| QS-02 | Correctness | A value that was never added returns "Definitely No" when at least one of its four bits is 0. | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | Logic only, no test for false positives |
| QS-03 | Reliability | The database is down. The add request still returns a success response and the error is logged. | `Bloom Filter/backend/src/config/db.js`, `Bloom Filter/backend/src/routes/api.js` | No test |
| QS-04 | Operability | An operator copies the example env file to a .env file and changes the database settings. The backend reads the new values at start. | `Bloom Filter/backend/.env.example`, `Bloom Filter/backend/src/config/db.js` | No test |
| QS-05 | Operability | An operator runs the compose file. Three containers start, and the frontend is on port 3000. The API call from the browser works. | `Bloom Filter/docker-compose.yml`, `Bloom Filter/frontend/src/services/api.js` | Not met in the compose setup as written (see risks R2) |
| QS-06 | Usability | A user checks a value. The result panel explains "Maybe Yes" as a possible false positive. | `Bloom Filter/frontend/src/components/ResultDisplay.jsx` | No test |
| QS-07 | Performance | Each add or check takes time that grows with the number of hash functions, not the bit array size. | `Bloom Filter/README.md` (O of k claim) | Not measured |

## Quality tree notes

The tree shows the goals as the code and README suggest them. Security and performance are weak in the current code. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).
