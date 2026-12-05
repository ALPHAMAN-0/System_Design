# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is when this record was written.

## Context
The repository holds two demo applications with several technology choices that are not explained anywhere in the code. The README files describe what the demos do but not why they are built the way they are. Later changes need a record of the reasons, so that a reader can tell an intended choice from an accident.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr`, using the Nygard format from adr.github.io. Each ADR is one Markdown file. Accepted ADRs are not rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in README files
- **Pros**: No extra files. Matches the existing README style.
- **Cons**: README files describe features, not reasons. Reasons get lost when the text is edited.
- **Why not**: The reasons for the stack choices would not be kept in one place.

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Drifts from the code. Not reviewed with the code changes.
- **Why not**: The docs-as-code rule keeps docs in the same pull request as the code (inferred from the docs-as-code brief for this repository).

## Consequences
### Positive
- Each major choice has one file with its reasons and alternatives.
- Reviewers can see when a decision changes.

### Negative
- Each decision adds a file to maintain.

### Risks
- ADRs written later from code may record the wrong reasons. Backfilled ADRs mark the inferred parts.
