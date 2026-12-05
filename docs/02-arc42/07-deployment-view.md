# 7. Deployment view

This section describes where the app runs and how it gets there: one Cloudflare Worker with static
assets, built and deployed by GitHub Actions after the checks pass. The diagram is on
[the deployment page](../03-c4-model/05-deployment.md).

## What is deployed

One Cloudflare Worker named `sir-ar-last-date`. It serves the built page as static assets and runs
the API (`wrangler.jsonc`). The Worker entry point is `worker/index.ts`. Assets are served as a
single-page app. Requests under `/api/` run the Worker first (`run_worker_first`).
`preview_urls` is off, so the uncached copy of the API is not published at a preview address
(`wrangler.jsonc`).

```mermaid
flowchart LR
    Dev["Developer machine"]
    Repo["GitHub repository"]
    CI["GitHub Actions: check job"]
    Deploy["GitHub Actions: deploy job"]
    Build["Build: tsc and vite build"]
    CF["Cloudflare Worker and static assets"]
    Edge["Workers Cache at the edge"]
    Dev -->|"push"| Repo
    Repo --> CI
    CI -->|"lint, test, build all pass, push to main"| Deploy
    Deploy --> Build
    Build -->|"wrangler deploy"| CF
    CF --> Edge
```

## Build

| Command | What it does |
|---------|--------------|
| `npm ci` | Installs the locked dependencies. |
| `npm run build` | Type checks with `tsc -b`, then runs `vite build`. The Worker is bundled by the Cloudflare Vite plugin (`vite.config.ts`). |
| `npm run cf-typegen` | Regenerates `worker-configuration.d.ts` with `wrangler types`. |

## Run locally

| Step | Command or file |
|------|-----------------|
| Install | `npm install` |
| Create the local variables file | Copy `.dev.vars.example` to a local file named `.dev.vars` |
| Start | `npm run dev` (Vite on port 5173 by default) |
| Test | `npm test` (unit and screen tests), `npm run lint`, `npm run coverage` |

Environment variable names used by the app:

| Name | Where it is set | Used by |
|------|-----------------|---------|
| `GITHUB_TOKEN` | Worker secret with `wrangler secret put`, or a local `.dev.vars` file | `worker/github.ts`. Required (`wrangler.jsonc` lists it under `secrets`). |

Values are not written in this document. Local `.dev.vars` files and `.env` files are ignored by git
(`.gitignore`).

## Deploy

| Path | Trigger | Steps |
|------|---------|-------|
| GitHub Actions, `deploy` job | Push to `main`, after the `check` job passes | `npm ci`, then `npm run deploy` (build and `wrangler deploy`). |
| Manual | Developer runs `npm run deploy` | The same build and deploy, from a developer machine. |

The `check` job runs on every push to `main` and on every pull request. It runs lint, tests and
build (`.github/workflows/ci.yml`). Concurrent runs on one branch go one after another.

Repository secrets used by the deploy job. Only the names are listed here:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Node version: `.nvmrc` pins 22. CI reads it with `node-version-file`.

## Configuration in `wrangler.jsonc`

| Setting | Value | Effect |
|---------|-------|--------|
| `main` | `./worker/index.ts` | Worker entry point. |
| `assets.not_found_handling` | `single-page-application` | Unknown paths serve the page. |
| `assets.run_worker_first` | `/api/*` | API paths always run the Worker. |
| `cache.enabled` | `true` | Workers Cache answers repeated `GET` calls from the edge. |
| `ratelimits` | `RL_GRAPHQL` 40, `RL_REST` 240, `RL_TREE` 120, `RL_BLOB` 120 per 60 s | Per-visitor limits, approximate per location. |
| `secrets.required` | `GITHUB_TOKEN` | Deploy fails if the secret is missing. |
| `observability.enabled` | `true` | Worker logs and metrics on. |

Security headers for the page are in `public/_headers`. They are a strict CSP, `nosniff`,
`no-referrer`, `noindex`, and a Permissions-Policy that turns off camera, microphone and
geolocation.

## Known deploy issue

`TODO.md` records that a Cloudflare-side Git build was still connected at the time of its notes.
That build can deploy without waiting for the tests. See
[11. Risks and technical debt](11-risks-and-technical-debt.md), risk R2.

**Evidence:** `wrangler.jsonc`, `.github/workflows/ci.yml`, `package.json`, `.nvmrc`,
`.dev.vars.example`, `.gitignore`, `public/_headers`, `vite.config.ts`, `TODO.md`
