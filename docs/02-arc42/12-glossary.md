# 12. Glossary

This section defines the terms used in the code, the reports and these docs. Terms are sorted
alphabetically.

| Term | Meaning | Where it appears |
|------|---------|------------------|
| ADR | Architecture Decision Record. A short file for one decision. | [04-adr](../04-adr/README.md) |
| arc42 | The template used for the architecture docs in this folder. | [README](README.md) |
| Blob | Git's name for the content of one file. Its hash is the file's fingerprint. | `shared/api.ts`, `src/similarity/compare.ts` |
| Bonus | Marks given by the teacher during questions. Kept per student ID. | [GRADING.md](../GRADING.md) |
| C4 | The architecture diagram model used in [03-c4-model](../03-c4-model/README.md). | `docs/03-c4-model/` |
| Commit date | The date the author wrote in the commit. Shown for reference only. | `src/App.tsx` footer |
| CSP | Content Security Policy, a browser header that limits where content may come from. | `public/_headers` |
| Deadline | The date and time a repository's push must meet, typed in local time. | `src/logic/time.ts` |
| Final mark | The mark after the rules and the bonus, kept between 0 and the total. | `src/logic/marking.ts` |
| Fine-grained token | A GitHub access token with limited, named permissions. This app uses one with public repository access and no permissions. | `README.md` |
| Fingerprint | A short set of hashes taken from a text, used to find shared passages. | `src/similarity/sharedCode.ts` |
| Identical files | Two repositories hold a file with the same content hash, whatever the file is called. | `src/similarity/compare.ts` |
| Lab / Performance base | A sheet whose repositories hold a Mid and a Final folder. Each term has its own deadline and rules. | `docs/SHEETS.md`, `src/sheet/columns.ts` |
| Mark, total mark | The full marks for the sheet. A final mark is the total, less the deduction for the status, plus the bonus. | `src/logic/marking.ts`, [GRADING.md](../GRADING.md) |
| Note | A short remark on a row, such as moved, archived, fork or duplicate link. | `src/logic/verdict.ts` |
| Project base | A sheet with one repository per student and one deadline. | `src/sheet/columns.ts`, `docs/SHEETS.md` |
| Push time | The time GitHub received a push. Used for lateness. | `src/logic/verdict.ts` |
| Quota reserve | The part of the hourly GitHub limit the app never spends. It is 500 calls. | `worker/github.ts` (`RESERVE`) |
| RTM | Requirements traceability matrix. | [05-rtm](../05-rtm/README.md) |
| Same repo | Two or more rows that link to the same GitHub repository. | `src/logic/verdict.ts` (`duplicate_link`) |
| Shared code | Code two repositories share where a copy was edited. Found with text fingerprints. | `src/similarity/sharedCode.ts` |
| SPA | Single-page application. The page loads once and then changes view in the browser. | `index.html`, `src/App.tsx` |
| Starter files | Files that many repositories hold, such as a template. Left out of similarity percentages. | `src/similarity/compare.ts` |
| Status | The result for one row, such as on time, late, changed after deadline or no submission. | `src/logic/verdict.ts` |
| Term folder | The top-level folder of a term, such as `Mid` or `Final`. | `src/logic/termFolder.ts` |
| Tree | Git's name for a folder listing at a commit. | `worker/routes/tree.ts` |
| Visitor limit | A rate limit per client IP, set in the Cloudflare bindings. | `wrangler.jsonc`, `worker/index.ts` |
| Who had it first | An evidence-based claim about which repository had the shared files first. Says "Cannot tell" when unsure. | `src/similarity/firstText.ts`, `docs/SHEETS.md` |
| Worker | A Cloudflare function that runs the API at the edge. | `worker/index.ts` |
| Workers Cache | Cloudflare's edge cache for Worker responses. Controlled by `Cache-Control`. | `wrangler.jsonc`, `worker/http.ts` |

**Evidence:** `src/logic/verdict.ts`, `src/logic/marking.ts`, `src/similarity/`, `worker/`,
`shared/api.ts`, `wrangler.jsonc`, `public/_headers`, `docs/SHEETS.md`, `docs/GRADING.md`
