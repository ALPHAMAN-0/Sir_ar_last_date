# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date of this record.

## Context
The app has several decisions that shape it: where the code runs, how the token is kept,
where the data lives, and how similarity is checked. Some of them are explained in long
design logs (`SIMILARITY.md`) and in reference docs (`docs/SHEETS.md`, `docs/GRADING.md`).
Other decisions are only visible in the code. A new contributor cannot see which choices
were made on purpose and which are open.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`, in the Nygard format,
numbered in order. An accepted decision is not rewritten. A change to it is a new ADR that supersedes it.

## Alternatives Considered
### Alternative 1: Keep the decisions in the design logs only
- **Pros**: One place already exists (`SIMILARITY.md`). No new folder.
- **Cons**: The log covers one feature. Decisions for the whole app are spread across README, reference docs and code.
- **Why not**: The log is iterated on and is not a list of settled decisions. (inferred)

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: It is not versioned with the code, and it drifts from the code.
- **Why not**: The docs-as-code rule keeps docs in the same pull request as the code. (inferred)

## Consequences
### Positive
- Each major choice has one short file that says what was decided and why.
- New decisions have a fixed place to go.

### Negative
- Someone has to write the ADR when a decision changes.

### Risks
- Backfilled ADRs record the reasons the code suggests. Some reasons are marked as inferred, and a maintainer should confirm them.
