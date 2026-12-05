# C4 Level 4: Code, the core data model

Only the Bloom Filter has a data model worth drawing. The chat keeps its state in one `Set` of socket ids and has no entities. This page shows the fields the code and the `operations` table define. It shows no methods that are not needed to read the diagram.

```mermaid
classDiagram
    class BloomFilter {
        +int size
        +int[] bitArray
        +int itemCount
        +add(value)
        +check(value)
        +reset()
        +getStatus()
    }
    class Operation {
        +int id
        +string operation_type
        +string value
        +string result
        +int[] positions
        +timestamp created_at
    }
```

## Elements

| Element | Kind | Where it is defined | Notes |
|---------|------|---------------------|-------|
| `BloomFilter` | Class, in memory | `Bloom Filter/backend/src/bloomfilter/BloomFilter.js` | One module-level instance, created with size 64 in `Bloom Filter/backend/src/routes/api.js` |
| `Operation` | Table row | `Bloom Filter/backend/src/config/db.js` (`operations` table) | One row per add, check and reset; `value` is `VARCHAR(255)` |

The `operations` table is created with `CREATE TABLE IF NOT EXISTS` at start-up. There are no migrations and no index on `created_at`.

**Evidence:** `Bloom Filter/backend/src/bloomfilter/BloomFilter.js`, `Bloom Filter/backend/src/config/db.js`, `Bloom Filter/backend/src/routes/api.js`
