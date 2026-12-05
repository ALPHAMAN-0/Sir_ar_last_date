# 10. Quality requirements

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
    Priv --> P1["Sheet stays in the browser"]
    Cor --> C1["Lateness by push time"]
    Cor --> C2["Failure gives no mark"]
    Cor --> C3["Who had it first says Cannot tell when unsure"]
    Rel --> R1["Retries and pauses on GitHub limits"]
    Rel --> R2["Deploy only after checks pass"]
    Sec --> S1["Token never reaches the browser"]
    Sec --> S2["Only own origin may call the API"]
    Sec --> S3["Strict page security headers"]
    Perf --> F1["Rate limits per visitor"]
    Perf --> F2["Quota reserve of 500"]
    Perf --> F3["Caps on rows, files and code"]
    Maint --> M1["Pure logic with tests"]
    Maint --> M2["Lint, type check and build in CI"]
```

## Quality scenarios

Each scenario names the stimulus, the expected response and the evidence in the code.
Measures are the values in the code, not targets set by a team.

| ID | Scenario | Response | Measure | Evidence |
| --- | --- | --- | --- | --- |
| QS-01 | A visitor sends a query with a value in a non-canonical spelling. | The Worker answers `400` before it spends a rate-limit token or calls GitHub. | Zero GitHub calls for a rejected query. | `worker/index.ts`, `worker/index.test.ts` |
| QS-02 | A visitor from another website calls the API from their browser. | The Worker answers `403 forbidden_origin`. | Only `same-origin` and `none` pass. | `worker/index.ts`, `worker/index.test.ts` |
| QS-03 | One visitor sends many requests in a minute. | The Worker answers `429` once the per-visitor limit is hit. | `RL_GRAPHQL` 40, `RL_REST` 240, `RL_TREE` 120, `RL_BLOB` 120, each per 60 s. | `wrangler.jsonc`, `worker/index.test.ts` |
| QS-04 | The shared GitHub quota reaches the reserve during a class check. | The Worker stops calling GitHub and returns `503 quota_reserved`. The page pauses. | Reserve of 500 calls per hour. | `worker/github.ts`; `worker/index.test.ts` ("refuses to spend the reserve") |
| QS-05 | GitHub has a temporary error for one repo in a batch of 20. | That repo shows `check_failed` and no mark. The other 19 are unaffected. | One alias error per repo. | `worker/routes/repos.ts`, `src/logic/verdict.ts`, `src/logic/marking.ts` |
| QS-06 | A sheet has more than 1,000 rows or a file over 5 MB. | The page reads the first 1,000 rows, or warns about a large file. | `MAX_ROWS` 1,000; `MAX_FILE_BYTES` 5 MB. | `src/sheet/columns.ts`, `src/state/store.ts` |
| QS-07 | A file list from GitHub is too large to read. | The Worker says `tooLarge` and the page walks folders one by one. | Body cap 1 MB. | `worker/routes/tree.ts`, `worker/index.test.ts` |
| QS-08 | A file is held by many repos, such as a starter kit. | Starter files are left out of the percentages. | A limit that depends on the number of repos (`defaultCommonLimit`). | `src/similarity/compare.ts` |

## Notes

- QS-04 has the reserve as its only brake for each visitor. The per-visitor limit is
  documented as not working as expected on the live site. See
  [11](11-risks-and-technical-debt.md), risk R1.
- No performance target (for example a page load time) is written in the repo.
  Not applicable: no measured target exists to quote.
