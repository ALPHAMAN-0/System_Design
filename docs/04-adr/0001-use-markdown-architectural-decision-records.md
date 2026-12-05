---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture include a new ADR, and the [ADR index](README.md) lists every record. Review checks this against the table in [01-docs-as-code](../01-docs-as-code/README.md).

## More Information

This record replaces the 2026-12-05 record `0001-record-architecture-decisions.md`, which used the Nygard format. The file was renamed to match the MADR layout, and its content was rewritten; its decision (record decisions as numbered, reviewable files) is unchanged.

Decisions made before this record were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
