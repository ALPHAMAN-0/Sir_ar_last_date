# 4. Solution strategy

The strategy has one main idea: the sheet and the marks stay in the teacher's browser,
and only public GitHub facts pass through a small Worker that holds the token.

| Concern | Choice | Why (source) | Decision record |
| --- | --- | --- | --- |
| Front end | React 19 with TypeScript, built by Vite 8 | The stack in `package.json`. The page uses `useSyncExternalStore` for one shared store. | [ADR-0002](../adr/0002-react-vite-typescript-single-page-app.md) |
| Hosting and edge | Cloudflare Workers, with static assets and the Worker in one deploy | `wrangler.jsonc` sets `assets` and `main`. `TODO.md` gives the deploy date. | [ADR-0003](../adr/0003-host-on-cloudflare-workers-with-edge-cache.md) |
| GitHub access | A Worker that proxies a fixed set of read-only routes and adds the token | The token must not reach the browser (`worker/github.ts`). The page cannot call GitHub itself, because its policy allows its own origin only (`src/main.tsx`, `worker/routes/tree.ts`). | [ADR-0004](../adr/0004-worker-proxy-holds-github-token.md) |
| Data handling | Browser only: the sheet, marks and bonuses stay local | `README.md` says "No login" and "Browser only, no server". The page sends only repo keys. | [ADR-0005](../adr/0005-sheet-and-marks-stay-in-browser.md) |
| Similarity | File contents compared by git hash, and shared code by text fingerprints, both in Web Workers in the browser | `SIMILARITY.md` explains the free-plan CPU limit as the reason to run in the browser. | [ADR-0006](../adr/0006-similarity-in-browser-web-workers.md) |
| Shared contract | One `shared/` folder for routes, types and validation, used by both sides | `shared/api.ts` says both sides build URLs with the same functions, so the cache key stays the same. | Not applicable: no separate decision record. The layout follows from ADR-0004. |
| State | One store module with subscribe and get, plus hooks | `src/state/store.ts`, `src/state/hooks.ts`. No state library is listed in `package.json`. | Not applicable: no separate decision record. (inferred: a small app with one store) |
| Reports | Excel files written in the browser, with SheetJS | `src/sheet/exportXlsx.ts` imports `xlsx`. | Not applicable: no separate decision record. |

## Structure in one paragraph

The `src/` folder holds the page: components, state, logic for judging statuses and
marks, the sheet reader, and the similarity code. The `worker/` folder holds the API:
a router, the GitHub client, and one file per route. The `shared/` folder holds the
contract both sides agree on. `public/` holds the security headers. Tests sit next to
the code. A `qa/` folder holds a click-test harness for the page.

## Quality focus

- Lateness and marks come from pure functions, so they can be tested without a browser
  or a network (`src/logic/verdict.ts`, `src/logic/marking.ts`).
- The Worker validates every query before it spends a rate-limit token or a GitHub call
  (`worker/index.ts`).
