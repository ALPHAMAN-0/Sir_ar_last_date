# 6. Runtime view

This section shows four scenarios that matter most. Each is a summary of the code path, not a full
trace. The participant names are the same as in [C4 level 2](../03-c4-model/02-container.md).

## Scenario 1: upload a project sheet and check every repository

The teacher drops a file on the project card. The sheet is read in the browser. Each link is
checked, and the valid ones are sent to the Worker in batches of 20 repositories.

```mermaid
sequenceDiagram
    participant T as "Teacher"
    participant P as "Page"
    participant W as "Worker API"
    participant G as "GitHub API"
    T->>P: "drop sheet file"
    P->>P: "read sheet, detect columns, parse repo links"
    P->>W: "GET repos for up to 20 keys"
    W->>W: "validate keys, check origin, apply rate limit"
    W->>G: "one GraphQL call with the token"
    G-->>W: "repository facts"
    W-->>P: "JSON with state per repository"
    P->>P: "judge each row against the deadline"
    P-->>T: "register with statuses and colours"
```

Source: `src/components/UploadPanel.tsx`, `src/sheet/columns.ts`, `src/sheet/parseRepoLink.ts`,
`src/state/store.ts`, `src/api/client.ts`, `worker/index.ts`, `worker/routes/repos.ts`,
`worker/github.ts`, `src/logic/verdict.ts`.

Failure path: a GraphQL "not found" for a repository becomes `not_found`. Any other error becomes
`check_failed`, which gives no mark (`worker/routes/repos.ts`, `src/logic/verdict.ts`).

## Scenario 2: open a person page

The timeline needs the push log, the commits and the file changes. The page asks for them through
the API client, which runs six requests at once at most.

```mermaid
sequenceDiagram
    participant T as "Teacher"
    participant P as "Page"
    participant C as "API Client"
    participant W as "Worker API"
    participant G as "GitHub API"
    T->>P: "open a row"
    P->>C: "activity, commits and commit requests"
    C->>W: "GET /api/v1/activity"
    W->>G: "REST push log"
    G-->>W: "events"
    W-->>C: "slimmed events, cached for a day when settled"
    C->>W: "GET /api/v1/commits and /commit"
    W-->>C: "commits and file changes"
    C-->>P: "answers"
    P-->>T: "timeline with the deadline line"
```

Source: `src/components/PersonView.tsx`, `src/components/Timeline.tsx`, `src/logic/timeline.ts`,
`worker/routes/activity.ts`, `worker/routes/commits.ts`, `worker/routes/commit.ts`.

Caching: an activity answer for a settled push is cached for a day. A recent push is cached for one
minute only, because GitHub's log may still be catching up (`worker/routes/activity.ts`).

## Scenario 3: judge a lab row by its term folder

For a lab sheet the page reads the Mid or Final folder, one level at a time, by commit hash. It
needs the commit at the deadline and the head commit, and when the folder changed, some pushes
found by halving.

```mermaid
sequenceDiagram
    participant P as "Page"
    participant W as "Worker API"
    participant G as "GitHub API"
    P->>W: "GET tree at head commit, flat"
    W->>G: "one folder level by commit hash"
    G-->>W: "folder entries"
    W-->>P: "entries with hashes, cached for a week"
    P->>W: "GET tree at the deadline commit, flat"
    W-->>P: "entries"
    P->>P: "judgeTerm compares folder hashes"
    P-->>P: "on time, late, changed or no submission"
```

Source: `src/logic/termFolder.ts`, `worker/routes/tree.ts`, `shared/api.ts`.

Note: the Worker answers a listing with `tooLarge` above 1 MB. The page then walks the folders one
by one (`worker/routes/tree.ts`).

## Scenario 4: GitHub quota runs low

When the shared hourly quota reaches the reserve of 500, the Worker stops calling GitHub and
returns `503` with `quota_reserved`. The page pauses its queue and tries again later.

```mermaid
sequenceDiagram
    participant P as "Page queue"
    participant W as "Worker API"
    participant G as "GitHub API"
    P->>W: "GET a route"
    W->>W: "guard sees remaining at or below 500"
    W-->>P: "503 quota_reserved with a reset time"
    P->>P: "pause the queue until the reset"
    P->>W: "retry after the pause"
    W->>G: "call allowed again"
```

Source: `worker/github.ts` (`guard`, `RESERVE`), `src/api/client.ts` (pause and retry),
`src/state/store.ts` (`client` setup). The Worker's own per-visitor limit answers `429
rate_limited` with `retry-after: 30`.

**Evidence:** `src/components/UploadPanel.tsx`, `src/components/PersonView.tsx`,
`src/logic/termFolder.ts`, `worker/routes/repos.ts`, `worker/routes/activity.ts`,
`worker/routes/tree.ts`, `worker/github.ts`, `worker/index.ts`, `src/api/client.ts`,
`src/state/store.ts`
