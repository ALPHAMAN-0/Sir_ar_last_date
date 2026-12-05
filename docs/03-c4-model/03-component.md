# C4 Level 3: Components, inside the Page and the Worker API

This level zooms into the two containers that have real internal structure: the Page and the
Worker API. The Browser Storage is one store and needs no component diagram.

## Page

The Page is the browser app. Its components are grouped by folder under `src/`.

```mermaid
flowchart TB
    teacher(["<b>Teacher</b><br/>[Person]"])
    storage[("<b>Browser Storage</b><br/>[Container: localStorage]")]
    worker["<b>Worker API</b><br/>[Container: Cloudflare Worker]"]
    subgraph pageBoundary ["Page [Container: React 19 SPA]"]
        screens["<b>Screens</b><br/>[Component: React 19]<br/>Register, person page, tabs, upload panel, marking box"]
        store["<b>State Store</b><br/>[Component: TypeScript]<br/>Holds the sheet, rules, bonuses and repo facts"]
        sheet["<b>Sheet Reader</b><br/>[Component: SheetJS xlsx]<br/>Reads Excel and CSV, finds columns, writes reports"]
        logic["<b>Judgement Logic</b><br/>[Component: TypeScript]<br/>Status per row, marks, lateness, time, term folders"]
        similarity["<b>Similarity Checks</b><br/>[Component: TypeScript, Web Workers]<br/>Identical files, shared code, who had them first"]
        client["<b>API Client</b><br/>[Component: TypeScript]<br/>Queues requests, runs six at once, retries, pauses on limits"]
    end

    teacher -->|"Uses<br/>[HTTPS]"| screens
    screens -->|"Reads and changes state through"| store
    screens -->|"Shows results from"| logic
    screens -->|"Starts checks in"| similarity
    store -->|"Reads the uploaded file with"| sheet
    store -->|"Saves and loads the data using<br/>[localStorage]"| storage
    store -->|"Judges each row with"| logic
    similarity -->|"Requests file lists and file text through"| client
    store -->|"Requests repository facts through"| client
    client -->|"Calls<br/>[HTTPS GET /api/v1/]"| worker

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class storage,worker c4container
    class screens,store,sheet,logic,similarity,client c4component
    class teacher c4person
    style pageBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Screens | Component | React 19 | All screens and small widgets. | `src/components/`, `src/App.tsx` |
| State Store | Component | TypeScript, `useSyncExternalStore` | One store with hooks. Saves to `localStorage` under `sirar:v2`. Checks saved values on load. | `src/state/store.ts`, `src/state/hooks.ts` |
| Sheet Reader | Component | SheetJS `xlsx` | Reads the upload, detects columns, parses repo links, writes the workbook. | `src/sheet/` |
| Judgement Logic | Component | TypeScript | Pure rules: status per row, marks, lateness, time, branches, first push, term folders. | `src/logic/` |
| Similarity Checks | Component | TypeScript, Web Workers | Identical files, starter files, first-push evidence and shared code. | `src/similarity/` |
| API Client | Component | TypeScript | Runs at most six requests at once, retries temporary failures and holds a pause when GitHub asks. | `src/api/client.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Screens | State Store | Reads and changes the state | Hooks |
| State Store | Sheet Reader | Reads the uploaded file in the browser | Function call |
| State Store | Judgement Logic | Judges each row against the deadline | Function call |
| Similarity Checks | API Client | Requests file lists and file text | Function call |
| API Client | Worker API | Sends `GET` requests | HTTPS, same origin |

## Worker API

The Worker is one router, one GitHub client, and one file per route.

```mermaid
flowchart TB
    page["<b>Page</b><br/>[Container: React SPA]"]
    github["<b>GitHub API</b><br/>[External System]"]
    cache["<b>Cloudflare Edge Cache</b><br/>[External System]"]
    subgraph apiBoundary ["Worker API [Container: Cloudflare Worker]"]
        router["<b>Router</b><br/>[Component: TypeScript]<br/>Checks method and origin, validates the query, applies the rate limit"]
        routes["<b>Route Handlers</b><br/>[Component: TypeScript]<br/>One file per route: repos, commits, activity, commit, tree, blobs, status"]
        ghclient["<b>GitHub Client</b><br/>[Component: TypeScript]<br/>Adds the token, keeps the quota reserve, backs off when GitHub asks"]
        contract["<b>Shared Contract</b><br/>[Component: TypeScript]<br/>Route paths, query builders, response types and input checks"]
    end

    page -->|"GET /api/v1/ with a query<br/>[HTTPS]"| router
    router -->|"Calls the matching route"| routes
    routes -->|"Calls GitHub through"| ghclient
    ghclient -->|"REST and GraphQL with the token<br/>[HTTPS]"| github
    router -->|"Serves answers with Cache-Control"| cache
    contract -.->|"Used by"| router
    contract -.->|"Used by"| page

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class page c4container
    class router,routes,ghclient,contract c4component
    class github,cache c4external
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Router | Component | TypeScript | Refuses other methods and other sites, parses the query in canonical form, then applies the rate limit and calls a route. | `worker/index.ts` |
| Route Handlers | Component | TypeScript | Seven `GET` routes: repos, commits, activity, commit, tree, blobs and status. | `worker/routes/` |
| GitHub Client | Component | TypeScript | Adds the token, reads GitHub's quota headers, keeps a reserve of 500 calls an hour, and backs off on throttling. | `worker/github.ts`, `worker/queries.ts`, `worker/readCapped.ts` |
| Shared Contract | Component | TypeScript | Route paths, query builders, response types and input checks. Used by both the Page and the Worker, so cache keys stay the same. | `shared/api.ts`, `shared/validate.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Page | Router | Requests repository facts | HTTPS GET |
| Router | Route Handlers | Calls the route for the path | Function call |
| Route Handlers | GitHub Client | Reads GitHub data | Function call |
| GitHub Client | GitHub API | Reads REST or GraphQL data, with the token | HTTPS |
| Router | Cloudflare Edge Cache | Sets the cache headers the edge follows | `Cache-Control` |

**Evidence:** `worker/index.ts`, `worker/github.ts`, `worker/routes/*.ts`, `shared/api.ts`,
`shared/validate.ts`, `src/state/store.ts`, `src/api/client.ts`, `src/similarity/`, `src/logic/`,
`src/sheet/`
