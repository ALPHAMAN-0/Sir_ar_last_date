# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
| --- | --- | --- |
| Teacher | An Excel or CSV sheet of students and repo links, a deadline, marking rules, bonuses | The register on screen, and Excel reports |
| Student | Pushes to their GitHub repo (read only, through GitHub) | Shows as a row and a timeline. Students do not use the app. (inferred from the README wording) |
| GitHub | Repo facts, push logs, commits, file trees, file text | Nothing. The app only reads. |

## Technical context

```mermaid
flowchart LR
    Teacher["Teacher with a browser"]
    Page["Page in the browser: React app"]
    Storage["Browser localStorage"]
    Worker["Cloudflare Worker under /api/v1"]
    GitHub["GitHub API at api.github.com"]
    Cache["Workers Cache at the edge"]
    Teacher -->|"uploads sheet and sets deadline"| Page
    Page --> Storage
    Page -->|"GET JSON, same origin"| Worker
    Worker --> Cache
    Worker -->|"HTTPS with the token"| GitHub
    Page -->|"download xlsx"| Teacher
```

| Channel | Protocol | Notes |
| --- | --- | --- |
| Page to Worker | HTTPS GET to the /api/v1/ routes | Same origin. The Worker rejects requests whose `sec-fetch-site` header says another site. (`worker/index.ts`) |
| Worker to GitHub | HTTPS REST and GraphQL to api.github.com | Adds the token. Follows a redirect only inside api.github.com. (`worker/github.ts`) |
| Page to storage | Browser `localStorage`, one key | The sheet rows, settings and bonuses. The file itself is not kept. (`src/state/store.ts`) |
| Page to teacher | Browser file download | Up to eight sheets, depending on the tabs used. (`src/sheet/exportXlsx.ts`, `src/similarity/report.ts`) |

Data that never leaves the browser: names, IDs, the sheet file, marks and bonuses.
The Worker never receives them. Its inputs are repo keys, commit ids, paths and file
hashes (`shared/api.ts`, `shared/validate.ts`).

## Scope

In scope: the page, the Worker API, the build and deploy pipeline, and the tests.

Out of scope, by design: a login, a database, a server copy of the sheet, email, and
any write to GitHub. The README says "No login" and the page only sends `GET` requests.
