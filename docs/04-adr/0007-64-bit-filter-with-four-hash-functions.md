---
status: accepted
date: 2026-01-31
decision-makers: project maintainers
---

# Use a 64-bit filter with four non-cryptographic hash functions

## Context and Problem Statement

The simulator must show a bit array that a visitor can read on screen, and it must show how false positives happen. Which bit array size and how many hash functions should the filter use, and which hash functions should give the positions?

## Decision Drivers

* The bit array must fit in an 8-column grid on screen (`Bloom Filter/frontend/src/components/BitArrayGrid.jsx`).
* False positives must happen often enough to show in a demo (inferred).
* The hash positions must be shown to the visitor (`Bloom Filter/frontend/src/components/ResultDisplay.jsx`).

## Considered Options

* A 64-bit array with four hash functions: DJB2, SDBM, modified Lose Lose and FNV-1a
* A larger array with the same four hash functions
* A cryptographic hash (for example SHA-256) with a 64-bit array

## Decision Outcome

Chosen option: "A 64-bit array with four hash functions: DJB2, SDBM, modified Lose Lose and FNV-1a", because 64 cells fit the grid and make false positives easy to see (inferred), and the four hashes are short and easy to read in `hashFunctions.js`.

### Consequences

* Good, because each value sets up to four bits, and the UI can highlight them.
* Good, because the hash functions are readable and have unit tests for range and consistency.
* Bad, because two of the four positions can collide, so a value may set fewer than four distinct bits (inferred).
* Bad, because the size is fixed in `Bloom Filter/backend/src/routes/api.js` (`new BloomFilter(64)`) and in `App.jsx`. The Bloom Filter README calls the size configurable, and it is not (R16).
* Bad, because the hash functions are not standard for FNV-1a (see R13 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`Bloom Filter/backend/src/bloomfilter/BloomFilter.js` uses `getAllHashes`, which returns four positions. `Bloom Filter/backend/tests/bloomfilter.test.js` checks that the positions are in range and consistent (not the known hash values).

## Pros and Cons of the Options

### A 64-bit array with four hash functions

* Good, because the grid is small and the effect is visible.
* Bad, because the false-positive rate is high for many values.

### A larger array with the same four hash functions

* Good, because false positives are rarer.
* Bad, because the grid becomes hard to read, and the false-positive effect the demo shows is hidden (inferred).

### A cryptographic hash with a 64-bit array

* Good, because the distribution is strong.
* Bad, because one hash call would give the four positions only with extra work, and the visitor would see less of the simple hash idea (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. This is a new record: the code shows the decision, and no earlier record covered it. Evidence: `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`, `Bloom Filter/backend/src/bloomfilter/hashFunctions.js`, `Bloom Filter/backend/src/routes/api.js`. The earliest commit that adds these files is 262520b (2026-01-31). The original reasoning was not recorded; points marked (inferred) are reconstructed.
