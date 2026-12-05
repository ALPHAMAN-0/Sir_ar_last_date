# Sir ar Last Date: documentation

Sir ar Last Date (the page is titled "Final Destination") is a submission register and gradebook
that runs in the teacher's browser. It reads a sheet of students and GitHub repository links, judges
each repository against one deadline, compares repositories for identical files and shared code, and
writes Excel reports. A small Cloudflare Worker holds the GitHub token and serves the read-only
API. The main technology is React 19 with TypeScript, built by Vite, on Cloudflare Workers.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The project's own reference docs and the root notes. These were written before the five pillars,
and they are not changed by the pillars.

- [SHEETS.md](SHEETS.md): the full feature reference: every column, status, route, limit and the
  build command.
- [GRADING.md](GRADING.md): the marking rules: the rules table, the bonus, the final mark and the
  Mid and Final term rules, with worked examples.
- [README.md](../README.md): the project overview and how to run the app.
- [SIMILARITY.md](../SIMILARITY.md): the design log of the similarity checker. It is iterated on and
  is not a one-shot spec.
- [TODO.md](../TODO.md): the work status, open items and the edge cases found on 2026-10-14 and later.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `23ee787` | Whole repository. Migrated from the 2026-12-05 layout: arc42 and ADRs moved into the numbered folders, and the C4 model, ADR conversion to MADR, and the Docs as Code guide added. |
