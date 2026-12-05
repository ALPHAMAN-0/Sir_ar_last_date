---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Several decisions shape this app: where the code runs, how the GitHub token is kept, where the
sheet data lives, and how repositories are compared. Some are explained in the design log
(`SIMILARITY.md`) and in the reference docs (`docs/SHEETS.md`, `docs/GRADING.md`). Others are
visible only in the code. A new contributor cannot see which choices were deliberate and which
are still open. How should decisions be recorded so they stay next to the code and are easy to
review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a known structure that records the options and
trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the
code change. The [ADR index](README.md) lists every record.

## Pros and Cons of the Options

### Keep the decisions in the design logs only

* Good, because one place already exists (`SIMILARITY.md`), and no new folder is needed.
* Bad, because the log covers one feature. Decisions for the whole app are spread across the
  README, the reference docs and the code.
* Neutral, because the log is iterated on and is not a list of settled decisions (inferred).

### Use a wiki outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code, and it drifts from the code.
* Neutral, because the docs-as-code rule keeps docs in the same commit or pull request as the
  code (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`SIMILARITY.md`, `docs/SHEETS.md`, `docs/GRADING.md`, and the first record
`0001-record-architecture-decisions.md`, which was added in commit `23ee787` (2026-12-05). This
record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`; its
text is kept in git history. The original reasoning was not recorded; points marked (inferred)
are reconstructed. Risk: backfilled ADRs record the reasons the code suggests, and a maintainer
should confirm the points marked (inferred).

Decisions made before this record are documented in [ADR-0002](0002-react-vite-typescript-single-page-app.md) to [ADR-0006](0006-similarity-in-browser-web-workers.md).
The [ADR index](README.md) has the full list. MADR: https://adr.github.io/madr/
