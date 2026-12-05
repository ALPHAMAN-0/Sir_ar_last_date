# 1. Introduction and goals

The app is a submission register and gradebook for a class that uses GitHub repositories for its
work. It shows, for each student, when the last push arrived, against one deadline.

## Purpose

The page is titled "Final Destination" (`index.html`, `src/App.tsx`). The project name is
`sir-ar-last-date` (`package.json`, `wrangler.jsonc`).

A teacher uploads an Excel or CSV sheet with one row per student and a GitHub repository link.
The teacher sets a deadline. The app then:

- works out a status for each row, based on the time GitHub received the last push;
- shows each student's commit timeline against the deadline;
- compares repositories for identical files and shared code;
- applies marking rules, with a bonus per student, and writes the results to Excel files.

The sources are `README.md` and [SHEETS.md](../SHEETS.md). The sections below draw on the code.

## Requirements overview

The full list of functional and non-functional requirements, with IDs, design links, code paths
and test paths, is in the [requirements traceability matrix](../05-rtm/README.md). The key
features are:

| Feature | Where it is described |
|---------|-----------------------|
| Project sheet: one repository per student, one deadline | `README.md`, `docs/SHEETS.md`, [RTM](../05-rtm/README.md) FR-01 |
| Lab sheet: Mid and Final term folders, each with its own deadline | `docs/SHEETS.md`, [RTM](../05-rtm/README.md) FR-11 |
| Status per row (on time, late, changed after deadline, no submission, and others) | `src/logic/verdict.ts`, [RTM](../05-rtm/README.md) FR-04 |
| Person page with the commit and push timeline | `src/components/PersonView.tsx`, [RTM](../05-rtm/README.md) FR-06 |
| Marking rules and bonus | `docs/GRADING.md`, [RTM](../05-rtm/README.md) FR-09, FR-10 |
| Contribution tab: who committed to each repository | `src/components/ContributionView.tsx`, [RTM](../05-rtm/README.md) FR-12 |
| Similarity tab: identical files and who had them first | `src/components/SimilarityView.tsx`, [RTM](../05-rtm/README.md) FR-13, FR-14 |
| Shared code: copies that were edited | `src/similarity/sharedCode.ts`, [RTM](../05-rtm/README.md) FR-15 |
| Single repository check from the upload panel | `src/components/SingleCheck.tsx`, [RTM](../05-rtm/README.md) FR-16 |
| Excel reports | `src/sheet/exportXlsx.ts`, `src/similarity/report.ts`, [RTM](../05-rtm/README.md) FR-17 |

## Quality goals

Top five, in order of weight. Each is backed by code, not by a stated target.

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Privacy | Names, IDs, marks and bonuses stay in the browser. The Worker accepts only repository keys (`shared/validate.ts`, `worker/index.ts`). | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Correct lateness | A push is judged by the time GitHub received it, on the main branch. Commit dates are shown for reference only (`src/App.tsx` footer, `src/logic/verdict.ts` header). | FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Token safety | The GitHub token is read from the Worker's environment and is sent only to api.github.com (`worker/github.ts`). | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | A failed check never costs a student marks | A temporary error gives "check failed" and no mark (`src/logic/verdict.ts`, `src/logic/marking.ts`). | NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Conservative similarity | When the evidence does not prove who copied from whom, the page says "Cannot tell" (`src/similarity/firstText.ts`, `src/similarity/compare.ts`). | FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |

## Stakeholders

| Role | Interest |
|------|----------|
| Teacher (the user of the page) | Correct statuses and marks, fast checks, reports to keep. |
| Students | Their repositories are read but never sent to a server. Their names are not shown outside the teacher's browser (inferred from the privacy design). |
| Repository owner | Deploys the Worker, holds the GitHub token and the Cloudflare account. |
| GitHub | Source of repository facts. Its rate limits bound the app. |
| Cloudflare | Hosts the page and the Worker. Its free plan limits CPU time. |

**Evidence:** `README.md`, `index.html`, `src/App.tsx`, `package.json`, `wrangler.jsonc`,
`src/logic/verdict.ts`, `src/logic/marking.ts`, `shared/validate.ts`, `worker/github.ts`
