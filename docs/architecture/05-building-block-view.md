# 5. Building block view

## Level 1: the system

```mermaid
flowchart TB
    subgraph Browser["Browser: the page (src)"]
        UI["Components"]
        State["State store"]
        Logic["Logic: status, marks, time"]
        Sheet["Sheet reader and exporter"]
        Sim["Similarity and shared code"]
        Client["API client with queue"]
    end
    subgraph Edge["Cloudflare: the Worker (worker)"]
        Router["Router and checks"]
        GH["GitHub client"]
        Routes["Route handlers"]
    end
    Contract["Shared contract (shared)"]
    GitHub["GitHub API"]
    UI --> State
    UI --> Logic
    UI --> Sim
    State --> Sheet
    State --> Client
    Logic --> Sheet
    Sim --> Client
    Client -->|"GET /api/v1"| Router
    Router --> Routes
    Routes --> GH
    GH -->|"HTTPS with token"| GitHub
    Contract -.-> Client
    Contract -.-> Router
```

## Level 1 table

| Block | Responsibility | Source path |
| --- | --- | --- |
| Page shell | Masthead, tabs, footer, routing between the register, person, similarity and contribution screens | `src/App.tsx`, `src/main.tsx`, `index.html` |
| Components | All screens and small widgets | `src/components/` (about 20 TSX files, not counting tests) |
| State | One store, saved to `localStorage`, with hooks for components | `src/state/` |
| Logic | Pure rules: status, marks, lateness, time, commit shares, branches, first push | `src/logic/` |
| Sheet | Reads Excel and CSV files, detects columns, parses repo links, writes the workbook | `src/sheet/` |
| Similarity | Identical files, starter files, first-push evidence, shared code | `src/similarity/` |
| Contribution | Rows for the contribution tab | `src/contribution/` |
| Single check | A one-off inspection of one repo | `src/singleCheck/` |
| API client | Request queue, concurrency limit, retries, pauses when GitHub asks | `src/api/client.ts` |
| Worker router | Checks method, origin and query, then the rate limit, then calls a route | `worker/index.ts` |
| GitHub client | Adds the token, keeps the quota reserve, backs off on 403, 429 and 503 | `worker/github.ts` |
| HTTP helpers | Cache headers, JSON responses, safe error bodies | `worker/http.ts`, `worker/readCapped.ts` |
| GraphQL documents | Query text for repos, commits and blobs | `worker/queries.ts` |
| Route handlers | One file per route: repos, commits, activity, commit, tree, blobs, status | `worker/routes/` |
| Shared contract | Route paths, query builders, response types, input checks | `shared/api.ts`, `shared/validate.ts` |
| Security headers | CSP and other headers for the page | `public/_headers` |

## Level 2: the page

```mermaid
flowchart LR
    Store["State store: src/state/store.ts"]
    Hooks["Hooks: src/state/hooks.ts"]
    Verdict["Status: src/logic/verdict.ts"]
    Marks["Marks: src/logic/marking.ts"]
    Term["Term folders: src/logic/termFolder.ts"]
    Cols["Columns: src/sheet/columns.ts"]
    Link["Repo links: src/sheet/parseRepoLink.ts"]
    Compare["Identical files: src/similarity/compare.ts"]
    Shared["Shared code: src/similarity/sharedCode.ts"]
    Export["Workbook: src/sheet/exportXlsx.ts"]
    Hooks --> Store
    Store --> Cols
    Store --> Link
    Store --> Verdict
    Verdict --> Marks
    Store --> Term
    Store --> Compare
    Store --> Shared
    Store --> Export
```

Some key modules:

| Module | Role |
| --- | --- |
| `src/state/store.ts` | Holds the sheet, the settings per scope (project, Mid, Final), bonuses and the repo facts. Saves to `localStorage` under the key `sirar:v2`. Checks every saved value on load. |
| `src/logic/verdict.ts` | `judge()`: one row's status and notes from the link, the repo facts, the push log and the deadline. |
| `src/logic/marking.ts` | The rules table, `markFor()` for the final mark, and bonus reading. |
| `src/logic/termFolder.ts` | `judgeTerm()`: judges a lab row by its Mid or Final folder. |
| `src/similarity/codeLoader.ts` | Batches file reads into blobs route calls, and stops above 500 code files. |
| `src/similarity/code.worker.ts`, `src/similarity/compare.worker.ts` | Web Workers that run the heavy comparisons off the page thread. |
| `src/api/client.ts` | Runs at most six requests at once, retries temporary failures, and holds a pause when GitHub asks. |

## Level 2: the Worker

```mermaid
flowchart LR
    Index["Router: worker/index.ts"]
    Repos["repos.ts"]
    Commits["commits.ts"]
    Commit["commit.ts"]
    Activity["activity.ts"]
    Tree["tree.ts"]
    Blobs["blobs.ts"]
    Status["status.ts"]
    GH["GitHub client: worker/github.ts"]
    Index --> Repos
    Index --> Commits
    Index --> Commit
    Index --> Activity
    Index --> Tree
    Index --> Blobs
    Index --> Status
    Repos --> GH
    Commits --> GH
    Commit --> GH
    Activity --> GH
    Tree --> GH
    Blobs --> GH
    Status --> GH
```

| Route | Purpose | Rate limit binding |
| --- | --- | --- |
| /api/v1/repos | Repo facts for up to 20 repos, in one GraphQL call | `RL_GRAPHQL` |
| /api/v1/commits | Commits behind a repo head, 100 per page | `RL_GRAPHQL` |
| /api/v1/activity | A repo's push log | `RL_REST` |
| /api/v1/commit | Files one commit changed, and whether the text changed beyond whitespace | `RL_REST` |
| /api/v1/tree | File list at a commit, with hash and size, no content | `RL_TREE` |
| /api/v1/blobs | Text of up to 40 files of one repo, for shared code | `RL_BLOB` |
| /api/v1/status | Remaining hourly GitHub quota | `RL_REST` |

The routes match `worker/index.ts`. Bindings match `wrangler.jsonc`.
