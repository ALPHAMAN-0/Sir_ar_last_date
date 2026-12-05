# 12. Glossary

| Term | Meaning | Where it appears |
| --- | --- | --- |
| Project base | A sheet with one repo per student and one deadline. | `src/sheet/columns.ts`, [SHEETS.md](../SHEETS.md) |
| Lab / Performance base | A sheet whose repos hold a Mid and a Final folder. Each term has its own deadline and rules. | [SHEETS.md](../SHEETS.md#lab--performance-base--mid-and-final) |
| Term folder | The top-level folder of a term, such as `Mid` or `Final`. | `src/logic/termFolder.ts` |
| Deadline | The date and time a repo's push must meet, typed in local time. | `src/logic/time.ts` |
| Push time | The time GitHub received a push. Used for lateness. | `src/logic/verdict.ts` |
| Commit date | The date the author wrote in the commit. Shown for reference only. | `src/App.tsx` footer |
| Status | The result for one row, such as on time, late, changed after deadline or no submission. | `src/logic/verdict.ts` |
| Note | A short remark on a row, such as moved, archived, fork or duplicate link. | `src/logic/verdict.ts` |
| Mark, total mark | The full marks for the sheet. A final mark is the total, less the rule for the status, plus the bonus. | `src/logic/marking.ts`, [GRADING.md](../GRADING.md) |
| Bonus | Marks given by the teacher during questions. Kept per student ID. | [GRADING.md](../GRADING.md) |
| Final mark | The mark after the rules and the bonus, kept between 0 and the total. | `src/logic/marking.ts` |
| Worker | A Cloudflare function that runs the API at the edge. | `worker/index.ts` |
| Workers Cache | Cloudflare's edge cache for Worker responses. Controlled by `Cache-Control`. | `wrangler.jsonc`, `worker/http.ts` |
| Fine-grained token | A GitHub access token with limited, named permissions. This app uses one with public repo access and no permissions. | `README.md` |
| Quota reserve | The part of the hourly GitHub limit the app never spends. It is 500 calls. | `worker/github.ts` (`RESERVE`) |
| Visitor limit | A rate limit per client IP, set in the Cloudflare bindings. | `wrangler.jsonc`, `worker/index.ts` |
| Blob | Git's name for the content of one file. Its hash is the file's fingerprint. | `shared/api.ts`, `src/similarity/compare.ts` |
| Tree | Git's name for a folder listing at a commit. | `worker/routes/tree.ts` |
| Identical files | Two repos hold a file with the same content hash, whatever the file is called. | `src/similarity/compare.ts` |
| Starter files | Files that many repos hold, such as a template. Left out of similarity percentages. | `src/similarity/compare.ts` |
| Shared code | Code two repos share where a copy was edited. Found with text fingerprints. | `src/similarity/sharedCode.ts` |
| Fingerprint | A short set of hashes taken from a text, used to find shared passages. | `src/similarity/sharedCode.ts` |
| Who had it first | An evidence-based claim about which repo had shared files first. Says "Cannot tell" when unsure. | `src/similarity/first.ts`, [SHEETS.md](../SHEETS.md) |
| Same repo | Two or more rows that link to the same GitHub repo. | `src/logic/verdict.ts` (`duplicate_link`) |
| SPA | Single-page application. The page loads once and then changes view in the browser. | `index.html`, `src/App.tsx` |
| CSP | Content Security Policy, a browser header that limits where content may come from. | `public/_headers` |
| ADR | Architecture Decision Record. | [adr/](../adr/README.md) |
| arc42 | The template used for the architecture docs in this folder. | [architecture/README.md](README.md) |
| RTM | Requirements traceability matrix. | [requirements/traceability-matrix.md](../requirements/traceability-matrix.md) |
