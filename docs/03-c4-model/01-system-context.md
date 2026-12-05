# C4 Level 1: System context, Final Destination

This diagram shows the app as one box, the teacher who uses it and the external systems it
calls. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    teacher(["<b>Teacher</b><br/>[Person]<br/>Uploads a sheet, sets the deadline and reads the results"])
    app["<b>Final Destination</b><br/>[Software System]<br/>Checks student repositories against a deadline and marks them"]
    github["<b>GitHub API</b><br/>[External System]<br/>Serves public repository facts"]
    cache["<b>Cloudflare Edge Cache</b><br/>[External System]<br/>Answers repeated reads at the edge"]

    teacher -->|"Uploads sheet, reads register and downloads reports using<br/>[HTTPS in the browser]"| app
    app -->|"Reads repository facts using<br/>[HTTPS REST and GraphQL, with a token]"| github
    app -->|"Caches GET answers using<br/>[Workers Cache]"| cache

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class teacher c4person
    class app c4system
    class github,cache c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Teacher | Person | Web browser | Uploads the sheet, sets the deadline and marking rules, reads the register and downloads the Excel reports. |
| Final Destination | Software system | React, Vite, Cloudflare Worker | Judges each row against the deadline, compares repositories and calculates marks. |
| GitHub API | External system | GitHub REST and GraphQL | Source of push logs, commits, file lists and file text for public repositories. |
| Cloudflare Edge Cache | External system | Workers Cache | Keeps repeated `GET` answers at the edge, so the Worker does not run for them. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Teacher | Final Destination | Uploads the sheet, sets the deadline, reads the register | HTTPS in the browser |
| Final Destination | GitHub API | Reads repository facts, with the token added by the Worker | HTTPS REST and GraphQL |
| Final Destination | Cloudflare Edge Cache | Caches `GET` answers | Workers Cache, `Cache-Control` headers |

The sheet, the names, the IDs, the marks and the bonuses never leave the teacher's browser. Only
repository keys go to the Worker (see [ADR-0005](../04-adr/0005-sheet-and-marks-stay-in-browser.md)).

**Evidence:** `README.md`, `wrangler.jsonc`, `worker/github.ts`, `worker/http.ts`,
`src/state/store.ts`, `shared/api.ts`
