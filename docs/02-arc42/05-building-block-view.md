# 5. Building block view

This section shows the main parts of the code and what each one is responsible for. The
diagrams are on the [C4 model pages](../03-c4-model/README.md): level 2 for the containers and
level 3 for the components.

## Level 1: the whole system

The system has two runnable parts: the page in the browser, and the Worker API at Cloudflare. The
shared contract in `shared/` is used by both. Level 2 of C4 is on
[the container page](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Page shell | Masthead, tabs, footer, and the screens: register, person, similarity and contribution | `src/App.tsx`, `src/main.tsx`, `index.html` |
| Components | All screens and small widgets | `src/components/` (about 20 TSX files, not counting tests) |
| State | One store, saved to `localStorage`, with hooks for components | `src/state/` |
| Logic | Pure rules: status, marks, lateness, time, commit shares, branches, first push | `src/logic/` |
| Sheet | Reads Excel and CSV files, detects columns, parses repository links, writes the workbook | `src/sheet/` |
| Similarity | Identical files, starter files, first-push evidence, shared code | `src/similarity/` |
| Contribution | Rows for the contribution tab | `src/contribution/` |
| Single check | A one-off inspection of one repository | `src/singleCheck/` |
| API client | Request queue, concurrency limit, retries, pauses when GitHub asks | `src/api/client.ts` |
| Worker router | Checks method and origin, validates the query, then the rate limit, then calls a route | `worker/index.ts` |
| GitHub client | Adds the token, keeps the quota reserve, backs off on throttling | `worker/github.ts` |
| HTTP helpers | Cache headers, JSON responses, safe error bodies | `worker/http.ts`, `worker/readCapped.ts` |
| GraphQL documents | Query text for repositories, commits and blobs | `worker/queries.ts` |
| Route handlers | One file per route: repos, commits, activity, commit, tree, blobs, status | `worker/routes/` |
| Shared contract | Route paths, query builders, response types, input checks | `shared/api.ts`, `shared/validate.ts` |
| Security headers | CSP and other headers for the page | `public/_headers` |

## Level 2: the page

The page is split into a state store, pure logic, a sheet reader and the similarity code. Level 3
of C4 is on [the component page](../03-c4-model/03-component.md).

| Module | Role |
|--------|------|
| `src/state/store.ts` | Holds the sheet, the settings per scope (project, Mid, Final), the bonuses and the repository facts. Saves to `localStorage` under the key `sirar:v2`. Checks every saved value on load. |
| `src/logic/verdict.ts` | `judge()`: one row's status and notes, from the link, the repository facts, the push log and the deadline. |
| `src/logic/marking.ts` | The rules table, the final mark, and the bonus reading. |
| `src/logic/termFolder.ts` | `judgeTerm()`: judges a lab row by its Mid or Final folder. |
| `src/similarity/codeLoader.ts` | Batches file reads into blob calls of up to 150 KB, and stops above 500 code files. |
| `src/similarity/code.worker.ts`, `src/similarity/compare.worker.ts` | Web Workers that run the heavy comparisons off the page thread. |
| `src/api/client.ts` | Runs at most six requests at once, retries temporary failures, and holds a pause when GitHub asks. |

## Level 2: the Worker

The Worker is one router, one GitHub client, and one file per route. Each route file answers one
kind of question.

| Route | Purpose | Rate limit binding |
|-------|---------|--------------------|
| `/api/v1/repos` | Repository facts for up to 20 repositories, in one GraphQL call (`worker/routes/repos.ts`) | `RL_GRAPHQL` |
| `/api/v1/commits` | Commits behind a repository head, 100 per page (`worker/routes/commits.ts`) | `RL_GRAPHQL` |
| `/api/v1/activity` | A repository's push log (`worker/routes/activity.ts`) | `RL_REST` |
| `/api/v1/commit` | Files one commit changed, and whether the text changed beyond whitespace (`worker/routes/commit.ts`) | `RL_REST` |
| `/api/v1/tree` | File list at a commit, with hash and size, no content (`worker/routes/tree.ts`) | `RL_TREE` |
| `/api/v1/blobs` | Text of up to 40 files of one repository, for the shared-code check (`worker/routes/blobs.ts`) | `RL_BLOB` |
| `/api/v1/status` | Remaining hourly GitHub quota (`worker/routes/status.ts`) | `RL_REST` |

The routes match `worker/index.ts`. The bindings match `wrangler.jsonc`.

## Important interfaces

- **Page to Worker:** `GET /api/v1/...` with query strings built by the functions in `shared/api.ts`.
  Both sides build the URL with the same functions, so the Worker's cache key matches the page's
  request.
- **Worker to GitHub:** REST paths and GraphQL queries, built in `worker/github.ts` and
  `worker/queries.ts`. Only api.github.com is reached.
- **Page to browser storage:** one `localStorage` key, `sirar:v2`.

**Evidence:** `src/`, `worker/`, `shared/`, `public/_headers`, `wrangler.jsonc`,
`src/state/store.ts`, `src/logic/verdict.ts`, `src/similarity/codeLoader.ts`, `worker/index.ts`,
`worker/routes/*.ts`, `shared/api.ts`
