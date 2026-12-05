# Docs for Sir ar Last Date

Last updated: 2026-12-05. These docs describe the code in this repository as it is
now. Start with the [project README](../README.md) for a short overview and how to
run the app.

## What is in this folder

| Folder or file | What it holds |
| --- | --- |
| [architecture/](architecture/README.md) | The architecture, in arc42 sections 1 to 12: goals, constraints, context, building blocks, runtime, deployment, concepts, decisions, quality, risks and a glossary. |
| [adr/](adr/README.md) | Architecture Decision Records: one file per decision that shapes the system. The index lists them all. [template.md](adr/template.md) is the blank form. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | The requirements traceability matrix. It links each requirement to its design, its code and its tests. |
| [SHEETS.md](SHEETS.md) | The full feature reference, written before these docs: every column, status, route, limit and build command. |
| [GRADING.md](GRADING.md) | The marking rules: the rules table, the bonus, the final mark and the Mid and Final term rules, with worked examples. |

The two files above are the existing reference docs. The architecture and requirement
files link to them. They are not copied here.

Other files at the repository root that describe the project:

- [SIMILARITY.md](../SIMILARITY.md): the design log of the similarity checker. It is
  iterated on and is not a one-shot spec.
- [TODO.md](../TODO.md): the work status, open items and edge cases found on
  2026-10-14 and later.

## Docs as code

- The docs live in this repository, next to the code they describe.
- They are Markdown files. Diagrams are Mermaid, so they render on GitHub.
- A change to the code that changes its behaviour changes the matching doc in the
  same pull request.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten.
  To change a decision, write a new ADR that supersedes it and mark the old one as
  superseded.
- Every new requirement gets a row in the traceability matrix.
- Paths in backticks must be real repository paths. A check script verifies them.
