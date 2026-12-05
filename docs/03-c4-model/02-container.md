# C4 Level 2: Container, inside Final Destination

This diagram zooms into the system box. It shows the two runnable parts, the page and the Worker
API, and the data they hold. It is for technical people who need to know where each part runs.

```mermaid
flowchart TB
    teacher(["<b>Teacher</b><br/>[Person]<br/>Uses the register and reports"])
    github["<b>GitHub API</b><br/>[External System]<br/>Repository facts, push logs, file text"]
    cache["<b>Cloudflare Edge Cache</b><br/>[External System]<br/>Answers repeated GET calls"]
    subgraph boundary ["Final Destination [Software System]"]
        page["<b>Page</b><br/>[Container: React 19, Vite 8, TypeScript]<br/>Runs the sheet, the rules, the register and the timelines in the browser"]
        storage[("<b>Browser Storage</b><br/>[Container: localStorage]<br/>Sheet rows, rules, bonuses, sort order")]
        api["<b>Worker API</b><br/>[Container: Cloudflare Worker, TypeScript]<br/>Checks queries, applies rate limits and calls GitHub with the token"]
    end

    teacher -->|"Uploads a sheet and reads results using<br/>[HTTPS, browser]"| page
    page -->|"Saves and reads the teacher's data using<br/>[localStorage API]"| storage
    page -->|"Requests repository facts using<br/>[HTTPS GET /api/v1/, same origin]"| api
    api -->|"Serves repeated answers from<br/>[Workers Cache]"| cache
    api -->|"Reads repository data using<br/>[HTTPS REST and GraphQL, token added]"| github

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class teacher c4person
    class page,api c4container
    class storage c4container
    class github,cache c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Teacher | Person | Web browser | Uploads sheets, sets deadlines and rules, and reads the register and reports. |
| Page | Container | React 19, Vite 8, TypeScript | The whole screen: register, person page, contribution tab, similarity tab, marks and downloads. |
| Browser Storage | Data store container | `localStorage`, one key (`sirar:v2`) | Keeps the sheet rows, the rules per scope, the bonuses and the sort order between visits. |
| Worker API | Container | Cloudflare Worker, TypeScript | Serves `/api/v1/` JSON routes, checks each query, applies per-visitor limits and keeps the GitHub quota reserve. |
| GitHub API | External system | GitHub REST and GraphQL | Source of public repository facts. Only the Worker calls it. |
| Cloudflare Edge Cache | External system | Workers Cache | Answers repeated `GET` calls without running the Worker. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Teacher | Page | Uploads sheets and reads the register and reports | HTTPS, browser |
| Page | Browser Storage | Saves and reads the teacher's data, checked when read back | `localStorage` |
| Page | Worker API | Requests repository facts, in batches | HTTPS GET, same origin, `/api/v1/` |
| Worker API | Cloudflare Edge Cache | Serves repeated answers from the edge | Workers Cache, `Cache-Control` |
| Worker API | GitHub API | Reads repository data, with the token added | HTTPS REST and GraphQL |

## Notes

- The Worker refuses any method other than `GET` and `HEAD`, and any request whose
  `sec-fetch-site` header names another site.
- The sheet file is read in the browser and is never sent to the Worker.
- Components inside each container are on [the level 3 page](03-component.md).

**Evidence:** `worker/index.ts`, `wrangler.jsonc`, `src/state/store.ts`, `shared/api.ts`,
`worker/github.ts`, `public/_headers`
