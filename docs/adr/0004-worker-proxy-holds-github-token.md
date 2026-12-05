# ADR-0004: Keep the GitHub token in a Worker that proxies read-only routes

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not in the repository.

## Context
The app reads facts about public GitHub repos: head commits, push logs, commits, file lists and file text.
A token gives a higher rate limit than anonymous calls. The token must not reach the browser, because
anyone who opens the page could read it. The browser's security policy allows API calls to its own
origin only (`public/_headers`, `src/main.tsx`). The design log notes that anonymous calls are limited
to about 60 an hour per address (`SIMILARITY.md`).

## Decision
We run a Worker under the /api/v1/ path that holds the token. It exposes seven read-only `GET` routes
(`worker/index.ts`). It adds the token only to requests to api.github.com, and follows redirects only inside that host (`worker/github.ts`).

## Alternatives Considered
### Alternative 1: The browser calls GitHub without a token
- **Pros**: No server code. No token to keep.
- **Cons**: The limit is about 60 calls an hour per address. A class of many students runs out at once.
- **Why not**: The design log rejects it for the rate limit (`SIMILARITY.md`, trade-off 2). The file lists moved to the Worker in iteration 8.

### Alternative 2: The browser holds a token
- **Pros**: The browser calls GitHub directly, with the higher limit.
- **Cons**: Anyone who opens the page can read the token.
- **Why not**: The token must not reach the browser (`worker/index.test.ts`, test "reports a bad token without leaking it"). (inferred: the security goal is clear from the code, the explicit rejection is not written down)

## Consequences
### Positive
- The token stays on the server side.
- The Worker is the only place that knows the GitHub URLs and the quota reserve.
- The Worker validates each query before it calls GitHub (`shared/validate.ts`).

### Negative
- Every new GitHub read needs a new route, and the shared contract must change with it.
- Each request costs one Worker invocation.

### Risks
- The docs say the Worker refuses tokens with scopes. The code does not check that. See [11](../architecture/11-risks-and-technical-debt.md), R3.
- The per-visitor limit is documented as not working as expected. See R1.
