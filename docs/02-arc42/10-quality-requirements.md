# 10. Quality requirements

This section ties the quality goals to concrete scenarios and to the non-functional requirements
in the [RTM](../05-rtm/README.md#non-functional-requirements). Measures are the values in the code,
not targets set by a team.

## Quality tree

```mermaid
flowchart TB
    Q["Quality of Final Destination"]
    Q --> Priv["Privacy"]
    Q --> Cor["Correctness"]
    Q --> Rel["Reliability"]
    Q --> Sec["Security"]
    Q --> Perf["Performance and limits"]
    Q --> Maint["Maintainability"]
    Priv --> P1["Sheet stays in the browser: QS-01"]
    Cor --> C1["Lateness by push time: FR-05"]
    Cor --> C2["Failure gives no mark: QS-05"]
    Cor --> C3["Who had it first says Cannot tell when unsure: FR-14"]
    Rel --> R1["Retries and pauses on GitHub limits: QS-04"]
    Rel --> R2["Deploy only after checks pass: NFR-11"]
    Sec --> S1["Token never reaches the browser: NFR-01"]
    Sec --> S2["Only own origin may call the API: QS-02"]
    Sec --> S3["Strict page security headers: NFR-06"]
    Perf --> F1["Rate limits per visitor: QS-03"]
    Perf --> F2["Quota reserve of 500: QS-04"]
    Perf --> F3["Caps on rows, files and code: QS-06, QS-07"]
    Maint --> M1["Pure logic with tests"]
    Maint --> M2["Lint, type check and build in CI"]
```

## Quality scenarios

Each scenario names the stimulus, the expected response and the evidence in the code.

| ID | Scenario | Response | Measure | Evidence | Related requirement |
|----|----------|----------|---------|----------|---------------------|
| QS-01 | A visitor sends a query with a value in a non-canonical spelling. | The Worker answers `400` before it spends a rate-limit token or calls GitHub. | Zero GitHub calls for a rejected query. | `worker/index.ts`, `worker/index.test.ts` | NFR-05 |
| QS-02 | A visitor from another website calls the API from their browser. | The Worker answers `403 forbidden_origin`. | Only `same-origin` and `none` pass. | `worker/index.ts`, `worker/index.test.ts` | NFR-03 |
| QS-03 | One visitor sends many requests in a minute. | The Worker answers `429` once the per-visitor limit is hit. | `RL_GRAPHQL` 40, `RL_REST` 240, `RL_TREE` 120, `RL_BLOB` 120, each per 60 s. | `wrangler.jsonc`, `worker/index.ts` | NFR-04 |
| QS-04 | The shared GitHub quota reaches the reserve during a class check. | The Worker stops calling GitHub and returns `503 quota_reserved`. The page pauses. | Reserve of 500 calls per hour. | `worker/github.ts`, `worker/index.test.ts` ("refuses to spend the reserve") | NFR-04 |
| QS-05 | GitHub has a temporary error for one repository in a batch of 20. | That repository shows `check_failed` and no mark. The other 19 are unaffected. | One alias error per repository. | `worker/routes/repos.ts`, `src/logic/verdict.ts`, `src/logic/marking.ts` | NFR-10 |
| QS-06 | A sheet has more than 1,000 rows or a file over 5 MB. | The page reads the first 1,000 rows, or refuses a file over 5 MB. | `MAX_ROWS` 1,000; `MAX_FILE_BYTES` 5 MB. | `src/sheet/columns.ts`, `src/state/store.ts` | NFR-09 |
| QS-07 | A file list from GitHub is too large to read. | The Worker says `tooLarge` and the page walks folders one by one. | Body cap 1 MB. | `worker/routes/tree.ts`, `worker/index.test.ts` | NFR-09 |
| QS-08 | A file is held by many repositories, such as a starter kit. | Starter files are left out of the percentages. | A limit that depends on the number of repositories (`defaultCommonLimit`). | `src/similarity/compare.ts` | FR-13 |

## Notes

- QS-04 has the reserve as its only brake for all visitors together. The per-visitor limit is
  documented as not working as expected on the live site. See
  [11](11-risks-and-technical-debt.md), risk R1.
- No performance target (for example a page load time) is written in the repository. Not
  applicable: no measured target exists to quote.

**Evidence:** `worker/index.ts`, `worker/github.ts`, `worker/routes/repos.ts`, `worker/routes/tree.ts`,
`src/logic/verdict.ts`, `src/logic/marking.ts`, `src/sheet/columns.ts`, `src/state/store.ts`,
`src/similarity/compare.ts`, `wrangler.jsonc`, `TODO.md`
