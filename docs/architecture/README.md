# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section.
The app is a single-page web app in the browser, plus a small Cloudflare Worker
that calls the GitHub API with a token the browser never sees. A teacher uploads a
sheet of student repository links and sets a deadline. The page then shows who
pushed on time, what changed, who had the same files first, and the marks. The
sheet is never sent to a server. Only public repository facts are fetched through
the Worker.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Related: [Requirements traceability matrix](../requirements/traceability-matrix.md),
[ADR index](../adr/README.md), and the reference docs [SHEETS.md](../SHEETS.md) and
[GRADING.md](../GRADING.md).
