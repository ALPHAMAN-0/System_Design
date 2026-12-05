# 10. Quality requirements

This section ranks the qualities the code and READMEs point to, and gives a scenario for each. No measured numbers exist in the repository. The NFR IDs link to the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    q["Quality"]
    q --> f["Functional correctness"]
    q --> u["Usability"]
    q --> o["Operability"]
    q --> r["Reliability"]
    q --> s["Security"]
    q --> p["Performance efficiency"]
    f --> qs01["QS-01, QS-02"]
    u --> qs06["QS-06"]
    o --> qs04["QS-04, QS-05"]
    r --> qs03["QS-03"]
    s --> qs08["Not addressed: see R3, R17"]
    p --> qs07["QS-07"]
```

## Quality scenarios

Each row is source, stimulus and response. The Measure column says what the repository states. Where it states nothing, the target is not defined.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Correctness | After a value is added, a check of that value returns "Maybe Yes" until a reset. | Test exists: "check() returns true for added value" in `Bloom Filter/backend/tests/bloomfilter.test.js` | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Correctness | A value that was never added returns "Definitely No" when at least one of its four bits is 0. | Logic only in `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`; no test for false positives. Target not defined. | [FR-02](../05-rtm/README.md#functional-requirements) |
| QS-03 | Reliability | The database is down. The add request still returns a success response and the error is logged. | Code path in `Bloom Filter/backend/src/config/db.js` and `Bloom Filter/backend/src/routes/api.js`; no test. Target not defined. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Operability | An operator copies the example env file to `.env` and changes the database settings. The backend reads the new values at start. | Names in `Bloom Filter/backend/.env.example`; no test. Target not defined. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Operability | An operator runs the compose file. Three containers start, and the frontend is on port 3000. The browser's API calls work. | Compose file and frontend API address do not match (see R4). Not met as written (inferred from configuration; not run). | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-06 | Usability | A visitor checks a value. The result panel explains "Maybe Yes" as a possible false positive. | `Bloom Filter/frontend/src/components/ResultDisplay.jsx`; no test. Target not defined. | [FR-09](../05-rtm/README.md#functional-requirements) |
| QS-07 | Performance efficiency | Each add or check takes time that grows with the number of hash functions, not the bit array size. | Claimed in `Bloom Filter/README.md`; not measured. | [NFR-05](../05-rtm/README.md#non-functional-requirements) |

## Notes

The tree shows the goals as the code and READMEs suggest them. Security is weak in the current code: the chat inserts HTML from users (R3) and has no input limits (R17). See [§11](11-risks-and-technical-debt.md).
