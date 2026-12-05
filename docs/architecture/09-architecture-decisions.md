# 9. Architecture decisions

Each decision has its own file in [../adr/](../adr/README.md). The table below links every ADR.
The ADR index is the source of truth for status and date.

| ADR | Title | Status | Date |
| --- | --- | --- | --- |
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-react-vite-typescript-single-page-app.md) | Build the page as a React and Vite single-page app in TypeScript | accepted | unknown |
| [0003](../adr/0003-host-on-cloudflare-workers-with-edge-cache.md) | Host the page and the API on Cloudflare Workers with an edge cache | accepted | 2026-10-05 |
| [0004](../adr/0004-worker-proxy-holds-github-token.md) | Keep the GitHub token in a Worker that proxies read-only routes | accepted | unknown |
| [0005](../adr/0005-sheet-and-marks-stay-in-browser.md) | Keep the sheet, the marks and the bonuses in the browser | accepted | unknown |
| [0006](../adr/0006-similarity-in-browser-web-workers.md) | Compare repos in the browser, with content hashes and Web Workers | accepted | 2026-10-06 |

Dates come from repository files. `unknown` means no file in the repository shows the
date. ADR-0001 is dated with the date of this docs set.
