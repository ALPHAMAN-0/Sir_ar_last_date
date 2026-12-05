# 9. Architecture decisions

This section lists the architecture decisions that shape the system. Each decision has its own
MADR file in [../04-adr/](../04-adr/README.md). The table links every ADR. The ADR index is the
source of truth for status and date.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-react-vite-typescript-single-page-app.md) | Build the page as a React and Vite single-page app in TypeScript | accepted | 2026-10-02 |
| [0003](../04-adr/0003-host-on-cloudflare-workers-with-edge-cache.md) | Host the page and the API on Cloudflare Workers with an edge cache | accepted | 2026-10-02 |
| [0004](../04-adr/0004-worker-proxy-holds-github-token.md) | Keep the GitHub token in a Worker that proxies read-only routes | accepted | 2026-10-02 |
| [0005](../04-adr/0005-sheet-and-marks-stay-in-browser.md) | Keep the sheet, the marks and the bonuses in the browser | accepted | 2026-10-02 |
| [0006](../04-adr/0006-similarity-in-browser-web-workers.md) | Compare repos in the browser, with content hashes and Web Workers | accepted | 2026-10-04 |

Dates are the earliest git evidence for each decision (the first commit that added the file the
decision shows in). ADR-0001 is dated with the date of this docs set, because the record itself is
the earliest evidence for that decision.

**Evidence:** `docs/04-adr/`, `package.json`, `wrangler.jsonc`, `worker/index.ts`,
`src/state/store.ts`, `src/similarity/compare.worker.ts`
