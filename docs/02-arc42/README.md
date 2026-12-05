# arc42: the architecture of Final Destination

This folder follows the [arc42](https://arc42.org) template, one file per section. Final
Destination is a single-page web app that runs in the teacher's browser, plus a small Cloudflare
Worker that calls the GitHub API with a token the browser never sees. A teacher uploads a sheet of
student repository links and sets a deadline. The page then shows who pushed on time, what
changed, which repositories hold the same files, and the marks. The sheet is never sent to a
server. Only public repository facts are fetched through the Worker. The diagrams are in
[C4 model](../03-c4-model/README.md), and the decisions are in the [ADR index](../04-adr/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A submission register and gradebook for a class that works in GitHub repositories. Five quality goals, led by privacy and correct lateness. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node and TypeScript versions, the Cloudflare free plan, the GitHub quota, the browser security policy and the sheet caps. |
| 3 | [Context and scope](03-context-and-scope.md) | The teacher, GitHub and the browser storage. The API is read-only; the sheet never leaves the browser. |
| 4 | [Solution strategy](04-solution-strategy.md) | The browser holds the sheet and the marks; a Worker holds the token and proxies read-only routes; both run on Cloudflare. |
| 5 | [Building block view](05-building-block-view.md) | The page's folders under `src/` and the Worker's router and route files under `worker/`, with the shared contract in `shared/`. |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: check a project sheet, open a person page, judge a lab row by its term folder, and wait when the GitHub quota is low. |
| 7 | [Deployment view](07-deployment-view.md) | One Cloudflare Worker with static assets, built and deployed by GitHub Actions after the checks pass. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | No login, token handling, input checks, error codes, caching, persistence, rate limits and security headers. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The six ADRs, from the record format to the browser-side similarity checks. |
| 10 | [Quality requirements](10-quality-requirements.md) | A quality tree and eight quality scenarios, each with the code that answers it. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | The rate limit that did not trigger on the live site, a Git build that can deploy without tests, and documented claims the code does not meet. |
| 12 | [Glossary](12-glossary.md) | Project terms (sheet kinds, statuses, the Worker) and the acronyms used in these docs. |

## Quick tour

For a 10-minute overview, read these four sections in order:

1. [§1 Introduction and goals](01-introduction-and-goals.md): what the app does and what matters most.
2. [§3 Context and scope](03-context-and-scope.md): who uses it and what it talks to.
3. [§4 Solution strategy](04-solution-strategy.md): the main technical choices.
4. [§5 Building block view](05-building-block-view.md): where the code lives.

The requirements behind these sections are in the [traceability matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `package.json`, `wrangler.jsonc`, `src/`, `worker/`, `shared/`
