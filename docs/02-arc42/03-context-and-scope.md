# 3. Context and scope

The system sits between the teacher and GitHub. It reads public repository facts from GitHub,
keeps the teacher's data in the browser, and returns results to the teacher.

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Teacher | An Excel or CSV sheet of students and repository links, a deadline, marking rules and bonuses | The register on screen, and Excel reports |
| Student | Pushes to their GitHub repository (read only, through GitHub) | Shows as a row and a timeline. Students do not use the app (inferred from the README wording). |
| GitHub | Repository facts, push logs, commits, file trees, file text | Nothing. The app only reads. |

## Technical context

Level 1 of the C4 model is on [the system context page](../03-c4-model/01-system-context.md),
and level 2 is on [the container page](../03-c4-model/02-container.md).

| Channel | Protocol | Notes |
|---------|----------|-------|
| Page to Worker | HTTPS GET to the `/api/v1/` routes | Same origin. The Worker rejects requests whose `sec-fetch-site` header names another site. (`worker/index.ts`) |
| Worker to GitHub | HTTPS REST and GraphQL to api.github.com | Adds the token. Follows a redirect only inside api.github.com. (`worker/github.ts`) |
| Page to storage | Browser `localStorage`, one key | The sheet rows, the settings, the bonuses and the sort order. The file itself is not kept. (`src/state/store.ts`) |
| Page to teacher | Browser file download | The Excel workbook has the Results, Summary, Needs attention, Same repo and Info sheets. The similarity tab adds its own sheets. (`src/sheet/exportXlsx.ts`, `src/similarity/report.ts`) |

Data that never leaves the browser: names, IDs, the sheet file, marks and bonuses. The Worker
never receives them. Its inputs are repository keys, commit ids, paths and file hashes
(`shared/api.ts`, `shared/validate.ts`).

## Scope

In scope: the page, the Worker API, the build and deploy pipeline, and the tests.

Out of scope, by design: a login, a database, a server copy of the sheet, email, and any write to
GitHub. The README says "No login" and the page only sends `GET` requests.

**Evidence:** `README.md`, `worker/index.ts`, `worker/github.ts`, `src/state/store.ts`,
`src/sheet/exportXlsx.ts`, `src/similarity/report.ts`, `shared/api.ts`, `shared/validate.ts`
