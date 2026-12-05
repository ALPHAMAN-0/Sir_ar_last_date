# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
| --- | --- |
| Node 22.22 or newer for development. `.nvmrc` pins 22. `package.json` allows 22.22.2 or newer, 24.15.0 or newer, or 26 or newer. | `.nvmrc`, `package.json` |
| The package is an ES module (`"type": "module"`) written in TypeScript. | `package.json`, `tsconfig.json` |
| The page is built with Vite and runs on Cloudflare. The Worker runs on the Cloudflare free plan. The free plan gives about 10 ms of CPU per request. | `vite.config.ts`, `SIMILARITY.md` (trade-offs) |
| GitHub allows 5,000 requests an hour for the token. The app keeps a reserve of 500 and spends the rest. | `worker/github.ts` (`RESERVE`), `docs/SHEETS.md` |
| The GitHub token is a fine-grained token with "Public repositories" access and no permissions. The README says it can read nothing private. | `README.md`, `.dev.vars.example` |
| The page's security policy allows scripts, styles, images, fonts and API calls only from its own origin. Fonts are bundled. | `public/_headers`, `src/main.tsx` |
| Browser-side work is limited by the sheet size: 1,000 rows, a 5 MB file, 40 columns and 12 carried extra columns. | `src/sheet/columns.ts` |
| A commit whose file list is too big is answered with a "too large" flag. Code files over 150 KB are not read for the shared-code check. | `shared/api.ts`, `src/similarity/codeText.ts` |
| Worker responses carry explicit cache headers. The Worker runs Workers Cache. | `worker/http.ts`, `wrangler.jsonc` |

## Organisational constraints

- The repository has no license file yet. The README says the project "keeps to the same
  license as the existing repository". `TODO.md` lists "Choose a license" as not done.
- Deploys happen from GitHub Actions after the checks pass. A Cloudflare-side Git build
  was still connected at the time of the latest `TODO.md` notes. See
  [11. Risks and technical debt](11-risks-and-technical-debt.md).

## Conventions

- Package manager: npm, with `package-lock.json`.
- Tests sit next to the code: files ending in .test.ts for logic and .test.tsx for screens. Vitest
  runs them. Screen tests use jsdom.
- Lint with oxlint (`.oxlintrc.json`). It enables the React hook rules.
- Type checking uses project references (`tsconfig.json`): the app, the Node config and the Worker.
- Imports of local files include the file extension, .ts or .tsx (for example the import of the shared API module).
- Only `GET` (and `HEAD`) is accepted by the Worker. Every other method gets `405`.
- The UI text is English.

## Dependency constraint to note

- `package.json` loads the `xlsx` (SheetJS) package from a vendor CDN URL, not from the
  npm registry. A change to that CDN file would reach the build. See the risk in
  [11](11-risks-and-technical-debt.md).
