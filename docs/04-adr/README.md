# Architecture Decision Records

This folder records the significant technical decisions of Sir ar Last Date in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-react-vite-typescript-single-page-app.md) | Build the page as a React and Vite single-page app in TypeScript | accepted | 2026-10-02 |
| [0003](0003-host-on-cloudflare-workers-with-edge-cache.md) | Host the page and the API on Cloudflare Workers with an edge cache | accepted | 2026-10-02 |
| [0004](0004-worker-proxy-holds-github-token.md) | Keep the GitHub token in a Worker that proxies read-only routes | accepted | 2026-10-02 |
| [0005](0005-sheet-and-marks-stay-in-browser.md) | Keep the sheet, the marks and the bonuses in the browser | accepted | 2026-10-02 |
| [0006](0006-similarity-in-browser-web-workers.md) | Compare repos in the browser, with content hashes and Web Workers | accepted | 2026-10-04 |

The date is the date of the earliest evidence in git for the decision (the first commit that
added the file the decision is visible in). The ADRs 0002 to 0006 were backfilled from the code
on 2026-12-05 and converted to MADR on 2026-12-06. ADR-0001 replaces the 2026-12-05 record
`0001-record-architecture-decisions.md`.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
