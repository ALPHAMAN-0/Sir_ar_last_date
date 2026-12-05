---
status: accepted
date: 2026-10-02
decision-makers: project maintainers
---

# Host the page and the API on Cloudflare Workers with an edge cache

## Context and Problem Statement

The app needs a small API that holds a GitHub token and calls GitHub. It also serves the page.
The design log says the project must stay on the Cloudflare free plan, which gives about 10 ms of
CPU per request (`SIMILARITY.md`, trade-offs). GitHub allows 5,000 calls an hour for the token.
Many repeated reads are for the same commit, so they can be cached for a long time. Where and
how should the page and the API run?

## Considered Options

* One Cloudflare Worker that serves the page and the API, with the edge cache
* A paid Cloudflare plan with a bigger CPU budget
* A server or host outside Cloudflare

## Decision Outcome

Chosen option: "One Cloudflare Worker that serves the page as static assets and runs the API,
with Workers Cache for repeated `GET` calls and per-visitor rate limits", because it keeps the
project on the free plan, gives one deploy unit, and needs no other service. The configuration
is in `wrangler.jsonc`.

### Consequences

* Good, because the page and the API are one deploy unit.
* Good, because the edge cache answers repeated reads without running the Worker.
* Good, because per-visitor rate limits are set in `wrangler.jsonc`, with no extra service.
* Bad, because the app depends on Cloudflare's limits and on its binding names (for example
  `RL_GRAPHQL`).
* Bad, because the cache and rate-limit settings are approximate per location (`wrangler.jsonc`
  comments).

### Confirmation

`wrangler.jsonc` sets `main`, `assets`, `cache` and `ratelimits`. The deploy job in
`.github/workflows/ci.yml` runs `npm run deploy`, which runs `wrangler deploy`.

## Pros and Cons of the Options

### A paid Cloudflare plan or a bigger CPU budget

* Good, because there is more CPU per request, and the Worker could do the comparison work.
* Bad, because it costs money.
* Neutral, because the design log says the project stays on the free plan. The comparison
  moved to the browser instead (see [ADR-0006](0006-similarity-in-browser-web-workers.md)).

### A server or host outside Cloudflare

* Good, because there is full control of the runtime, with no CPU limit per request.
* Bad, because a server must be run, patched and paid for. The repository has no such
  configuration.
* Neutral, because the reason is not written in the repository (inferred: the repository's
  configuration covers Cloudflare only).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`wrangler.jsonc` (first added 2026-10-02), `.github/workflows/ci.yml`, `SIMILARITY.md`,
`TODO.md`. The first deployment is recorded in `TODO.md` on 2026-10-06. The original reasoning
was not recorded; points marked (inferred) are reconstructed.

Risks: `TODO.md` records that the per-visitor limit did not trigger on the live site (see
[arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R1). A Cloudflare-side Git build may
still be connected, and it can deploy without waiting for the tests (R2).
