# Requirements Traceability Matrix

Traced on 2026-12-06 against commit `23ee787`. The requirements come from the README and the
reference docs (`docs/SHEETS.md`, `docs/GRADING.md`), from the design log (`SIMILARITY.md`) and the
notes (`TODO.md`), and from behaviour the code clearly implements (marked `Inferred from code`).
Design links go to the [arc42 sections](../02-arc42/README.md) and the [ADRs](../04-adr/README.md).
Tests are listed only when the test file exists and exercises the requirement. The tests were not
run for this matrix.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Read a project or lab sheet (Excel or CSV), find the ID, name and repo link columns, and let the teacher change the mapping. | README.md, docs/SHEETS.md | [§5](../02-arc42/05-building-block-view.md) | `src/sheet/columns.ts`, `src/sheet/parseSheet.ts`, `src/components/ColumnPicker.tsx` | `src/sheet/parseSheet.test.ts`, `src/components/ColumnPicker.test.tsx` | Implemented |
| FR-02 | Read a GitHub repo link or owner/name, and report a link that is not a repo (gist, Pages, malformed, not GitHub). | docs/SHEETS.md (`repolink` column) | [§5](../02-arc42/05-building-block-view.md) | `src/sheet/parseRepoLink.ts` | `src/sheet/parseRepoLink.test.ts` | Implemented |
| FR-03 | Get the facts of up to 20 repos in one call, and show "not found" only for a real not-found answer. | docs/SHEETS.md (repos route) | [§6](../02-arc42/06-runtime-view.md), [§5](../02-arc42/05-building-block-view.md) | `worker/routes/repos.ts`, `worker/queries.ts`, `src/state/store.ts` | `worker/index.test.ts` | Implemented |
| FR-04 | Give each row a status against the deadline: on time, late, changed after deadline, no submission, not found, invalid link, check failed. | docs/SHEETS.md (Statuses) | [§4](../02-arc42/04-solution-strategy.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/logic/verdict.ts`, `src/logic/people.ts` | `src/logic/verdict.test.ts` | Partial |
| FR-05 | Judge lateness by the time GitHub received the push, on the main branch, and not by commit date. | `src/App.tsx` footer text, `src/logic/verdict.ts` header | [§1](../02-arc42/01-introduction-and-goals.md), [§4](../02-arc42/04-solution-strategy.md) | `src/logic/verdict.ts`, `worker/routes/activity.ts` | `src/logic/verdict.test.ts` | Implemented |
| FR-06 | On the person page, show the push and commit timeline with the deadline line, the first and last push, the default branch and all branches. | docs/SHEETS.md (The Person page) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `src/components/PersonView.tsx`, `src/components/Timeline.tsx`, `src/logic/timeline.ts`, `src/logic/branches.ts`, `src/logic/firstPush.ts`, `worker/routes/activity.ts`, `worker/routes/commits.ts` | `src/components/PersonView.test.tsx`, `src/components/Timeline.test.tsx`, `worker/index.test.ts` | Implemented |
| FR-07 | Show the files each commit changed, and whether the text changed beyond whitespace. | docs/SHEETS.md (commit route) | [§5](../02-arc42/05-building-block-view.md) | `worker/routes/commit.ts`, `src/components/CommitEntry.tsx` | `src/components/CommitEntry.test.tsx`, `worker/index.test.ts` | Implemented |
| FR-08 | Take one deadline, typed in local time, and use it in the register, the timeline and the report. | README.md ("Deadline in one place") | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/logic/time.ts`, `src/components/DeadlineBox.tsx` | `src/logic/time.test.ts`, `src/components/DeadlineBox.test.tsx` | Implemented |
| FR-09 | Apply marking rules (total, late, changed after deadline, no submission) and show a final mark kept between 0 and the total. A blank total shows no final mark. | docs/GRADING.md | [§4](../02-arc42/04-solution-strategy.md) | `src/logic/marking.ts`, `src/components/MarkingBox.tsx` | `src/logic/marking.test.ts`, `src/components/Marking.test.tsx` | Implemented |
| FR-10 | Keep a bonus per student, by ID or by row, so a re-sorted sheet keeps each bonus with its student. | docs/GRADING.md (The bonus) | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/state/store.ts`, `src/logic/marking.ts` | `src/state/marking.test.ts` | Implemented |
| FR-11 | On a lab sheet, judge the Mid and Final rows by their own term folder, with a separate deadline and rules for each term. | docs/GRADING.md (A lab sheet), docs/SHEETS.md | [§6](../02-arc42/06-runtime-view.md) (scenario 3), [§5](../02-arc42/05-building-block-view.md) | `src/logic/termFolder.ts`, `worker/routes/tree.ts`, `src/state/store.ts` | `src/logic/termFolder.test.ts`, `worker/index.test.ts` | Implemented |
| FR-12 | Contribution tab: show each person's share of the commits to each repo, with a repo handed in by several people shown once. | README.md (Contribution tab) | [§5](../02-arc42/05-building-block-view.md) | `src/logic/commitShares.ts`, `src/contribution/rows.ts`, `src/components/ContributionView.tsx` | `src/logic/commitShares.test.ts`, `src/components/ContributionView.test.tsx` | Implemented |
| FR-13 | Similarity tab: find repos that hold identical files (same content hash, whatever the name), and leave the starter files out of the percentages. | SIMILARITY.md (iteration 8), README.md | [ADR-0006](../04-adr/0006-similarity-in-browser-web-workers.md), [§5](../02-arc42/05-building-block-view.md) | `src/similarity/compare.ts`, `src/similarity/trees.ts`, `src/components/SimilarityView.tsx` | `src/similarity/compare.test.ts`, `src/components/SimilarityView.test.tsx` | Implemented |
| FR-14 | Say which repo had shared files first, from the push logs, and say "Cannot tell" when the evidence does not prove a direction. | docs/SHEETS.md (Limits), SIMILARITY.md (iteration 9) | [ADR-0006](../04-adr/0006-similarity-in-browser-web-workers.md) | `src/similarity/first.ts`, `src/similarity/firstRun.ts`, `src/components/WhoFirst.tsx` | `src/similarity/first.test.ts`, `src/similarity/firstRun.test.ts`, `src/components/WhoFirst.test.tsx` | Partial |
| FR-15 | Shared code: find code two repos share where a copy was edited (spaces, case, line endings, comments), and link each shared part to its lines on GitHub. | README.md, docs/SHEETS.md (Limits) | [ADR-0006](../04-adr/0006-similarity-in-browser-web-workers.md), [§5](../02-arc42/05-building-block-view.md) | `src/similarity/sharedCode.ts`, `src/similarity/codeLoader.ts`, `src/similarity/codeText.ts`, `src/similarity/format.ts`, `worker/routes/blobs.ts`, `src/components/SharedCode.tsx` | `src/similarity/sharedCode.test.ts`, `src/similarity/codeLoader.test.ts`, `src/components/SharedCode.test.tsx` | Implemented |
| FR-16 | Check one GitHub repo on its own, from a panel on the upload page. | `Inferred from code` (`src/components/SingleCheck.tsx`, `src/singleCheck/types.ts`) | [§5](../02-arc42/05-building-block-view.md) | `src/singleCheck/run.ts`, `src/singleCheck/types.ts`, `src/components/SingleCheck.tsx`, `src/components/UploadPanel.tsx` | `src/singleCheck/run.test.ts`, `src/components/SingleCheck.test.tsx` | Implemented |
| FR-17 | Download Excel reports: Results, Summary, Needs attention, Same repo and Info, with the similarity sheets on the similarity tab. | docs/SHEETS.md (Downloading the report), SIMILARITY.md | [§5](../02-arc42/05-building-block-view.md) | `src/sheet/exportXlsx.ts`, `src/similarity/report.ts` | `src/sheet/exportXlsx.test.ts`, `src/similarity/report.test.ts` | Implemented |
| FR-18 | Keep the sheet rows, the deadline and rules, the bonuses and the sort order in the browser between visits, and check them when they are read back. | docs/SHEETS.md (Persistence and privacy) | [ADR-0005](../04-adr/0005-sheet-and-marks-stay-in-browser.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/state/store.ts` | `src/state/store.test.ts` | Implemented |
| FR-19 | Add a note to a row when its repo was moved, is archived, is a fork, or is a duplicate link. | `Inferred from code` (`src/logic/verdict.ts`) | [§4](../02-arc42/04-solution-strategy.md), [§5](../02-arc42/05-building-block-view.md) | `src/logic/verdict.ts` | `src/logic/verdict.test.ts` (test "adds notes for moved, archived and duplicate repos") | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The GitHub token is read from the Worker environment and is never sent to the browser or into an error message. | docs/SHEETS.md (The Worker), README.md | [ADR-0004](../04-adr/0004-worker-proxy-holds-github-token.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `worker/github.ts`, `worker/http.ts` | `worker/index.test.ts` | Implemented |
| NFR-02 | The Worker calls only api.github.com, and follows a redirect only within that host. | docs/SHEETS.md (The Worker) | [ADR-0004](../04-adr/0004-worker-proxy-holds-github-token.md) | `worker/github.ts` | `worker/index.test.ts` | Implemented |
| NFR-03 | The API accepts only `GET` and `HEAD`, and only from its own page (`sec-fetch-site` is `same-origin` or `none`). | docs/SHEETS.md (Limits: same-origin only) | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `worker/index.ts` | `worker/index.test.ts` | Implemented |
| NFR-04 | Requests are limited per visitor, and the Worker keeps a reserve of 500 calls of the hourly GitHub quota. | docs/SHEETS.md (The Worker, Limits), `TODO.md` | [ADR-0003](../04-adr/0003-host-on-cloudflare-workers-with-edge-cache.md), [§10](../02-arc42/10-quality-requirements.md) | `wrangler.jsonc`, `worker/index.ts`, `worker/github.ts` | `worker/index.test.ts` | Partial |
| NFR-05 | Every query is checked, and must be in its canonical form, before the rate limit is spent or GitHub is called. | `shared/api.ts` comment, [§8](../02-arc42/08-crosscutting-concepts.md) | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `shared/validate.ts`, `shared/api.ts`, `worker/index.ts` | `worker/index.test.ts`, `shared/api.test.ts` | Implemented |
| NFR-06 | The page sends a strict Content-Security-Policy and other security headers. | `public/_headers` comment | [ADR-0002](../04-adr/0002-react-vite-typescript-single-page-app.md), [§7](../02-arc42/07-deployment-view.md) | `public/_headers` | None (no automated test) | Implemented |
| NFR-07 | Names, IDs, marks and bonuses are not sent to the Worker. The page sends repo keys only. | README.md ("No login"), docs/SHEETS.md (Persistence and privacy) | [ADR-0005](../04-adr/0005-sheet-and-marks-stay-in-browser.md) | `src/state/store.ts`, `shared/api.ts` | `worker/index.test.ts` (accepts repo keys only). No test checks the page's outgoing data. | Partial |
| NFR-08 | Answers keyed by a commit id or a content hash are cached for a long time, and answers that can change are cached briefly. | `worker/http.ts` comments | [ADR-0003](../04-adr/0003-host-on-cloudflare-workers-with-edge-cache.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `worker/http.ts`, `worker/routes/tree.ts`, `worker/routes/blobs.ts`, `worker/routes/activity.ts` | `worker/index.test.ts` | Implemented |
| NFR-09 | Sizes are capped: 1,000 rows, 5 MB sheet, 1 MB GitHub body for a listing, 40 files per blob call, and 500 code files. | `src/sheet/columns.ts`, `worker/routes/tree.ts` comments | [§10](../02-arc42/10-quality-requirements.md) | `src/sheet/columns.ts`, `worker/readCapped.ts`, `worker/routes/tree.ts`, `src/similarity/codeLoader.ts` | `worker/index.test.ts` ("does not parse an oversized listing"), `src/sheet/parseSheet.test.ts` | Implemented |
| NFR-10 | A failed check never costs a student marks: a row that failed or is still checking has no final mark. | docs/GRADING.md (The final mark) | [§4](../02-arc42/04-solution-strategy.md), [§10](../02-arc42/10-quality-requirements.md) | `src/logic/verdict.ts`, `src/logic/marking.ts` | `src/logic/verdict.test.ts`, `src/logic/marking.test.ts` | Implemented |
| NFR-11 | Lint, tests and build run on every push and pull request, and deploy only runs after they pass on `main`. | `.github/workflows/ci.yml`, README.md | [§7](../02-arc42/07-deployment-view.md) | `.github/workflows/ci.yml` | None (no automated test of the pipeline) | Partial |
| NFR-12 | A cell that starts with `=` is written to the downloaded workbook as text, never as a formula. | `src/sheet/exportXlsx.ts` comment, [§8](../02-arc42/08-crosscutting-concepts.md) | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/sheet/exportXlsx.ts` | `src/sheet/exportXlsx.test.ts` | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 19 |
| Non-functional requirements (NFR) | 12 |
| Total requirements | 31 |
| Requirements with at least one automated test file listed | 29 of 31 |
| Implemented | 26 |
| Partial | 5 |
| Not implemented | 0 |
| Unverified | 0 |

Partial: FR-04, FR-14, NFR-04, NFR-07, NFR-11.
Without an automated test: NFR-06 and NFR-11. NFR-07 lists a test, but that test checks only the
Worker's input, not the page's outgoing data.

New rows in this version: FR-19 and NFR-12. Their IDs were not used before.

## Gaps

### Requirements without an automated test

- NFR-06: security headers in `public/_headers`. No test reads the headers.
- NFR-11: the CI and deploy pipeline. No test runs it.
- NFR-07: the page's outgoing requests are not checked by a test. The Worker tests only check repository key input.

### Partial and missing requirements

- FR-04: the documented `has_work` status is not in the code under that name. The code uses `submitted` for a row with no deadline set. `docs/SHEETS.md` and `docs/GRADING.md` use "Has work". (Documented feature, different behaviour.)
- FR-14: `TODO.md`, "Edge cases found 2026-10-14, not fixed", lists cases where "Who had it first" names a repository it should not.
- NFR-04: `TODO.md` says the per-visitor limit did not trigger on the live site.
- NFR-07: partial, see above.
- NFR-11: `TODO.md` says a Cloudflare-side Git build may deploy without the tests.

### Documented but missing in code

- The `docs/SHEETS.md` statement that the Worker "refuses any token that has scopes attached". No scope check is found in `worker/`.
- The `docs/SHEETS.md` statement of an 80 % line and statement coverage threshold. `vitest.config.ts` sets no threshold.
