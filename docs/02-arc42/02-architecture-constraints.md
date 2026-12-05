# 2. Architecture constraints

The architecture is shaped by the limits of the free Cloudflare plan, the GitHub API quota, the
browser security policy and the sheet caps.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node 22.22.2 or newer, 24.15.0 or newer, or 26 or newer for development. `.nvmrc` pins 22, and CI reads it. | `package.json` (`engines`), `.nvmrc`, `.github/workflows/ci.yml` |
| The package is an ES module (`"type": "module"`) written in TypeScript. | `package.json`, `tsconfig.json` |
| The page is built with Vite and runs on Cloudflare. The Worker runs on the Cloudflare free plan, which gives about 10 ms of CPU per request. | `vite.config.ts`, `SIMILARITY.md` (trade-offs) |
| GitHub allows 5,000 requests an hour for the token. The app keeps a reserve of 500 and spends the rest. | `worker/github.ts` (`RESERVE`), `docs/SHEETS.md` |
| The GitHub token is a fine-grained token with "Public repositories" access and no permissions. The README says it can read nothing private. | `README.md`, `.dev.vars.example` |
| The page's security policy allows scripts, styles, images, fonts and API calls only from its own origin. Fonts are bundled. | `public/_headers`, `src/main.tsx` |
| Browser-side work is limited by the sheet size: 1,000 rows, a 5 MB file, 40 columns and 12 carried extra columns. | `src/sheet/columns.ts` (`MAX_ROWS`, `MAX_FILE_BYTES`, `MAX_COLUMNS`, `MAX_EXTRA_COLUMNS`) |
| A listing or a file list that is too big is answered with a "too large" flag. Code files over 150 KB are not read for the shared-code check, and at most 500 code files are compared. | `worker/routes/tree.ts`, `src/similarity/codeText.ts`, `src/similarity/codeLoader.ts` |
| Worker responses carry explicit cache headers. The Worker runs with Workers Cache enabled. | `worker/http.ts`, `wrangler.jsonc` |

## Organisational constraints

- The repository has no license file yet. The README says the project "keeps to the same license
  as the existing repository". `TODO.md` lists "Choose a license" as not done.
- Deploys happen from GitHub Actions after the checks pass. A Cloudflare-side Git build was still
  connected at the time of the latest `TODO.md` notes. See
  [11. Risks and technical debt](11-risks-and-technical-debt.md).

## Conventions

| Convention | Evidence |
|------------|----------|
| Package manager: npm, with `package-lock.json`. | `package.json`, `package-lock.json` |
| Tests sit next to the code: files ending in `.test.ts` for logic and `.test.tsx` for screens. Vitest runs them, and screen tests use jsdom. | `vitest.config.ts` |
| Lint with oxlint. It enables the React hook rules. | `.oxlintrc.json`, `package.json` (`lint`) |
| Type checking uses project references: the app, the Node config and the Worker. | `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `tsconfig.worker.json` |
| Imports of local files include the file extension, `.ts` or `.tsx`. | `shared/api.ts`, `worker/index.ts` |
| Only `GET` (and `HEAD`) is accepted by the Worker. Every other method gets `405`. | `worker/index.ts` |
| The UI text is English. | `src/components/` |

## Dependency constraint to note

- `package.json` loads the `xlsx` (SheetJS) package from a vendor CDN URL, not from the npm
  registry. A change to that CDN file would reach the build. See the risk in
  [11](11-risks-and-technical-debt.md), R6.

**Evidence:** `package.json`, `.nvmrc`, `tsconfig.json`, `.oxlintrc.json`, `vitest.config.ts`,
`public/_headers`, `src/sheet/columns.ts`, `worker/github.ts`, `worker/http.ts`, `wrangler.jsonc`,
`.dev.vars.example`, `TODO.md`
