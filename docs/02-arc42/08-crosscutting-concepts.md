# 8. Crosscutting concepts

This section covers the concepts that run through the whole app: access, secrets, validation,
errors, caching, persistence, limits and security headers. Each one is backed by code.

## Authentication and authorisation

- There is no login. Each visitor uses the page without an account.
- The Worker authenticates to GitHub with one fine-grained token from its environment
  (`GITHUB_TOKEN`). The token is added to outbound headers only, in `worker/github.ts`.
- The token is never returned to the browser. The error text for a bad token does not contain it
  (`worker/index.test.ts`, test "reports a bad token without leaking it").
- The Worker checks the `sec-fetch-site` header. `same-origin` and `none` pass, and any other
  value gets `403 forbidden_origin`. A request without the header is not refused by this check.
  Other websites therefore cannot use the API from a visitor's browser (`worker/index.ts`).
- The app is read-only towards GitHub. Only `GET` and `HEAD` are accepted from visitors. GitHub is
  called with `GET`, and with the GraphQL `POST` that only reads data.

## Secrets and configuration

- Secrets come from the environment only. Local `.dev.vars` and `.env` files and the `.wrangler`
  folder are ignored by git (`.gitignore`). `.dev.vars.example` holds an empty placeholder.
- The test file `worker/index.test.ts` uses a fixed fake token literal for its tests. It is named
  as a test value. The secret scan result is in [11](11-risks-and-technical-debt.md).

## Input validation

- Every query is parsed before the rate limit is spent and before any GitHub call. The parser
  rejects any value that is not in its canonical form (`shared/api.ts`, `shared/validate.ts`).
  Canonical means one spelling per value, so the cache key stays stable.
- Repository names, owners, commit ids, branch names, cursors and times each have a check
  (`shared/validate.ts`).
- Sheet input is checked too: row count, file size, column count and carried columns
  (`src/sheet/columns.ts`). Values read back from `localStorage` are checked and dropped when they
  are wrong (`src/state/store.ts`).
- A cell that starts with `=` is written as text, never as a formula (`src/sheet/exportXlsx.ts`,
  and `docs/SHEETS.md`).

## Error handling

- The Worker throws `ApiErr` for errors that are safe to show. Each one has a status, a short code
  and a message (`worker/http.ts`).
- Any other exception becomes `500 internal`. The Worker logs only the error name, never the
  message (`worker/index.ts`).
- GitHub failures are mapped: a missing repository becomes `not_found`. Any other failure becomes a
  retryable error, so a temporary fault is never blamed on a student (`worker/routes/repos.ts`).
- In the page, `ApiError` carries the status, code and retry time. The queue retries up to three
  attempts, and waits 1 s and then 3 s between network or server errors (`src/api/client.ts`).
- A React error boundary wraps the main area (`src/components/ErrorBoundary.tsx`).

Error codes returned by the Worker (from `worker/` code):

| Status | Code | When |
|--------|------|------|
| 400 | `bad_request` | A query is not in canonical form (`worker/http.ts`). |
| 403 | `forbidden_origin` | `sec-fetch-site` names another site. |
| 404 | `not_found` | Unknown path. |
| 405 | `method_not_allowed` | Any method other than GET or HEAD. |
| 429 | `rate_limited` | The visitor's limit is hit. |
| 500 | `misconfigured`, `internal` | No token, or an unexpected error. |
| 502 | `github_error`, `github_auth` | GitHub failed, or the token is refused. |
| 503 | `github_throttled`, `quota_reserved` | GitHub asked to slow down, or the reserve is used. |

## Logging and observability

- Worker logs are kept to the error kind (`worker/index.ts`). Observability is enabled in
  `wrangler.jsonc`.
- The page has no analytics code in the repository (inferred from a search of `src/`).

## Caching

Every Worker response sets `Cache-Control` on purpose (`worker/http.ts`):

| Setting | Used for | Meaning |
|---------|----------|---------|
| `no-store` | Errors and the default | Never cached. |
| `public, max-age=0, s-maxage=N` | Answers that can change, such as the quota status (`CACHE.edge`) and repository lookups | The edge keeps the answer for N seconds. Browsers ask again. |
| `public, max-age=604800, immutable` | Answers addressed by a commit id or a content hash: file lists (`worker/routes/tree.ts`), commits (`worker/routes/commits.ts`), commit files (`worker/routes/commit.ts`) and file text (`worker/routes/blobs.ts`) | Addressed by commit or content hash, so the answer cannot change. Kept for a week. |
| `public, max-age=86400` | Push logs once they are settled (`worker/routes/activity.ts`) | One day. |

## Persistence

- One `localStorage` key, `sirar:v2`, holds the sheet rows, the settings per scope, the bonuses and
  the sort order. The file itself is not kept (`src/state/store.ts`).
- Bonuses are keyed by student ID, or by row when there is no ID. A re-sorted sheet keeps each
  bonus with its student (`docs/GRADING.md`).
- Clear removes the whole key (`src/state/store.ts`).

## Rate limiting and quota

- Per visitor: four Cloudflare rate limit bindings (`wrangler.jsonc`). The key is the client IP.
  IPv6 is grouped by its first four groups, the size of one home network (`worker/index.ts`).
  A visitor over the limit gets `429 rate_limited` with `retry-after: 30`.
- Per token: the Worker reads GitHub's quota headers and keeps a reserve of 500 calls an hour. It
  backs off on `Retry-After`, and waits up to 900 s (`worker/github.ts`).
- The page queues requests, runs at most six at once, and pauses on a limit (`src/api/client.ts`).

## Security headers

`public/_headers` sets the CSP for the page: no default sources, and scripts, styles, fonts, images
and connections from the same origin only. It also frames nothing and blocks forms. The API sets
its own headers, including `cross-origin-resource-policy: same-origin` and `x-robots-tag: noindex`
(`worker/http.ts`).

## Time and locale

- Times use the browser's time zone. The footer shows the zone name (`src/App.tsx`,
  `src/logic/time.ts`).
- Deadlines are typed in local time and parsed by `parseDeadlineInput` (`src/logic/time.ts`). The
  Excel cells hold UTC, and the Info sheet records both (`docs/SHEETS.md`).
- Internationalisation: Not applicable: the UI text is in English only, and no translation layer is
  in the code.

## Testing

- Vitest runs unit tests in Node, and screen tests in jsdom (`vitest.config.ts`).
- `src/test/fakeApi.ts` and `src/test/stories.ts` give tests a fake API.
- The `qa/` folder holds a registry of buttons, and a test that clicks each one (`qa/README.md`).

**Evidence:** `worker/index.ts`, `worker/http.ts`, `worker/github.ts`, `shared/api.ts`,
`shared/validate.ts`, `src/state/store.ts`, `src/sheet/columns.ts`, `src/sheet/exportXlsx.ts`,
`src/api/client.ts`, `public/_headers`, `wrangler.jsonc`, `.gitignore`, `vitest.config.ts`,
`worker/routes/*.ts`
