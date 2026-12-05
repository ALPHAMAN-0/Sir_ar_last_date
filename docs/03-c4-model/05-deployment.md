# C4 Deployment view: where the containers run

This supplementary diagram shows where the containers run: the developer machine, the GitHub
Actions runner that checks and deploys, Cloudflare, and the teacher's browser. The deploy path
comes from `.github/workflows/ci.yml` and `wrangler.jsonc`.

```mermaid
flowchart TB
    subgraph devbox ["Developer machine [Deployment node: laptop, npm run dev]"]
        devsrc["<b>Source</b><br/>[Container: TypeScript and React code]"]
    end
    subgraph actions ["GitHub Actions [Deployment node: CI runner, ubuntu-latest]"]
        buildjob["<b>Build and deploy job</b><br/>[Container: npm ci, lint, test, build, wrangler deploy]"]
    end
    subgraph cloudflare ["Cloudflare [Deployment node: Workers free plan]"]
        workerI["<b>Worker API</b><br/>[Container: Cloudflare Worker]"]
        assetsI["<b>Static assets</b><br/>[Container: built page]"]
        cacheI["<b>Workers Cache</b><br/>[Container: edge cache]"]
    end
    subgraph browserNode ["Teacher's browser [Deployment node: web browser]"]
        pageI["<b>Page</b><br/>[Container: React SPA]"]
        storageI[("<b>Browser Storage</b><br/>[Container: localStorage]")]
    end
    cdn["<b>SheetJS CDN</b><br/>[External System: vendor tarball of xlsx, fetched at install]"]

    devsrc -->|"Pushes to main or opens a pull request<br/>[git]"| buildjob
    cdn -->|"Provides the xlsx package during npm ci<br/>[HTTPS]"| buildjob
    buildjob -->|"Deploys with wrangler using CLOUDFLARE_API_TOKEN<br/>[HTTPS]"| workerI
    workerI --> cacheI
    workerI -->|"Serves"| assetsI
    assetsI -->|"Downloaded once to the browser<br/>[HTTPS]"| pageI
    pageI -->|"Saves the teacher's data<br/>[localStorage]"| storageI
    pageI -->|"GET /api/v1/ (same origin)<br/>[HTTPS]"| workerI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class devsrc,buildjob,workerI,assetsI,cacheI,pageI c4container
    class storageI c4container
    class cdn c4external
    style devbox fill:none,stroke:#444444
    style actions fill:none,stroke:#444444
    style cloudflare fill:none,stroke:#444444
    style browserNode fill:none,stroke:#444444
```

## Deployment nodes

| Node | Runs | Configured by |
|------|------|---------------|
| Developer machine | `npm install`, `npm run dev` (Vite on port 5173), tests | `package.json`, `.nvmrc`, `.dev.vars.example` (copied to a local `.dev.vars`) |
| GitHub Actions runner | The `check` job on every push and pull request, and the `deploy` job after a push to `main` that passed `check` | `.github/workflows/ci.yml` |
| Cloudflare | The Worker `sir-ar-last-date` with the built page as static assets, and Workers Cache | `wrangler.jsonc` |
| Teacher's browser | The page, and the sheet and the rules in `localStorage` | Nothing to install; the page is opened from the Cloudflare address |

## Configuration names

Only the names are listed. Values are never written in the docs.

| Name | Where it is set | Used by |
|------|-----------------|---------|
| `GITHUB_TOKEN` | A Worker secret (`wrangler secret put`), or a local `.dev.vars` file | Worker API, GitHub Client. Deploy fails if it is missing (`wrangler.jsonc`). |
| `CLOUDFLARE_API_TOKEN` | GitHub Actions secret | Deploy job |
| `CLOUDFLARE_ACCOUNT_ID` | GitHub Actions secret | Deploy job |

**Evidence:** `.github/workflows/ci.yml`, `wrangler.jsonc`, `package.json`, `.nvmrc`,
`.dev.vars.example`, `.gitignore`
