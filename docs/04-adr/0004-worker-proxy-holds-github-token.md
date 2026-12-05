---
status: accepted
date: 2026-10-02
decision-makers: project maintainers
---

# Keep the GitHub token in a Worker that proxies read-only routes

## Context and Problem Statement

The app reads facts about public GitHub repositories: head commits, push logs, commits, file
lists and file text. A token gives a higher rate limit than anonymous calls, but the token must
not reach the browser, because anyone who opens the page could read it. The browser's security
policy allows API calls to the page's own origin only (`public/_headers`). Anonymous calls are
limited to about 60 an hour per address (`SIMILARITY.md`). How should the page get GitHub data
without exposing the token?

## Considered Options

* A Worker under `/api/v1/` that holds the token and exposes read-only routes
* The browser calls GitHub without a token
* The browser holds a token

## Decision Outcome

Chosen option: "A Worker under `/api/v1/` that holds the token and exposes seven read-only `GET`
routes", because the token stays on the server side, and only the Worker knows the GitHub URLs
and the quota reserve. The Worker adds the token only to requests to api.github.com and follows
redirects only inside that host (`worker/github.ts`), and it exposes its routes from
`worker/index.ts`.

### Consequences

* Good, because the token stays on the server side.
* Good, because the Worker is the only place that knows the GitHub URLs and the quota reserve.
* Good, because the Worker validates each query before it calls GitHub (`shared/validate.ts`).
* Bad, because every new GitHub read needs a new route, and the shared contract must change with
  it.
* Bad, because each request costs one Worker invocation.

### Confirmation

`worker/github.ts` is where the token header is built. The test "reports a bad token without
leaking it" in `worker/index.test.ts` checks that a refused token is not echoed back.

## Pros and Cons of the Options

### The browser calls GitHub without a token

* Good, because there is no server code and no token to keep.
* Bad, because the limit is about 60 calls an hour per address. A class of many students runs
  out at once.
* Neutral, because the design log rejects this option for the rate limit (`SIMILARITY.md`,
  trade-off 2). The file lists moved to the Worker in iteration 8.

### The browser holds a token

* Good, because the browser calls GitHub directly, with the higher limit.
* Bad, because anyone who opens the page can read the token.
* Neutral, because the security goal is clear from the code, but the explicit rejection is not
  written down (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`worker/index.ts` and `worker/github.ts` (first added 2026-10-02), `shared/api.ts`,
`shared/validate.ts`, `public/_headers`, `src/main.tsx`, `worker/index.test.ts`. The original
reasoning was not recorded; points marked (inferred) are reconstructed.

Risks: the docs in `docs/SHEETS.md` say the Worker refuses tokens that have scopes. The code
does not check that (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R3). The
per-visitor limit is documented as not working as expected (R1).
