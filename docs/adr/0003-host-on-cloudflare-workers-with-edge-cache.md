# ADR-0003: Host the page and the API on Cloudflare Workers with an edge cache

**Date**: 2026-10-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the first deployment recorded in `TODO.md`.

## Context
The app needs a small API that holds a GitHub token and calls GitHub. It also serves the page.
The design log says the project must stay on the Cloudflare free plan, which gives about 10 ms
of CPU per request (`SIMILARITY.md`, trade-offs). GitHub allows 5,000 calls an hour for the
token. Many repeated reads are for the same commit, so they can be cached for a long time.

## Decision
We host the page and the API as one Cloudflare Worker, with static assets (`wrangler.jsonc`).
We let Workers Cache answer repeated `GET` calls at the edge, and set `Cache-Control` on each response.

## Alternatives Considered
### Alternative 1: A paid Cloudflare plan or a bigger CPU budget
- **Pros**: More CPU per request. The Worker could do the comparison work itself.
- **Cons**: It costs money.
- **Why not**: The design log says the project stays on the free plan. The comparison moved to the browser instead (see [ADR-0006](0006-similarity-in-browser-web-workers.md)).

### Alternative 2: A server or host outside Cloudflare
- **Pros**: Full control of the runtime. No CPU limit per request.
- **Cons**: A server to run, patch and pay for. The repository has no such configuration.
- **Why not**: Not stated in the repository. (inferred: the repo's configuration covers Cloudflare only)

## Consequences
### Positive
- One deploy unit for the page and the API.
- The edge cache answers repeated reads without running the Worker.
- Per-visitor rate limits are set in `wrangler.jsonc`, with no extra service.

### Negative
- The app depends on Cloudflare's limits and its binding names (for example `RL_GRAPHQL`).
- The `cache` and `ratelimits` settings are approximate per location (`wrangler.jsonc` comments).

### Risks
- `TODO.md` records that the per-visitor limit did not trigger on the live site. See [11](../architecture/11-risks-and-technical-debt.md), R1.
- A Cloudflare-side Git build may still be connected, and it can deploy without waiting for the tests. See R2.
