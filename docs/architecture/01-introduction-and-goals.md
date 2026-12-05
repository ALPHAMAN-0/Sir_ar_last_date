# 1. Introduction and goals

## Purpose

The app is a submission register and gradebook for a class that uses GitHub repositories
for its work. The page is titled "Final Destination" (`index.html`, `src/App.tsx`).
The project name is `sir-ar-last-date` (`package.json`, `wrangler.jsonc`).

A teacher uploads an Excel or CSV sheet with one row per student and a GitHub repo link.
The teacher sets a deadline. The app then:

- works out a status for each row, based on the time GitHub received the last push;
- shows each student's commit timeline against the deadline;
- compares repos for identical files and shared code;
- applies marking rules, with a bonus per student, and writes the results to Excel files
  files.

The sources are `README.md` and [SHEETS.md](../SHEETS.md). The sections below draw on
the code.

## Key features

| Feature | Where it is described |
| --- | --- |
| Project sheet: one repo per student, one deadline | [SHEETS.md](../SHEETS.md#project-base--the-register) |
| Lab sheet: Mid and Final term folders, each with its own deadline | [SHEETS.md](../SHEETS.md#lab--performance-base--mid-and-final) |
| Status per row (on time, late, changed after deadline, no submission, and others) | `src/logic/verdict.ts` |
| Person page with the commit and push timeline | `src/components/PersonView.tsx` |
| Marking rules and bonus | [GRADING.md](../GRADING.md) |
| Contribution tab: who committed to each repo | `src/components/ContributionView.tsx` |
| Similarity tab: identical files and who had them first | `src/components/SimilarityView.tsx` |
| Shared code: copies that were edited | `src/similarity/sharedCode.ts` |
| Single repo check from the upload panel | `src/components/SingleCheck.tsx` |
| Excel reports | `src/sheet/exportXlsx.ts`, `src/similarity/report.ts` |

## Quality goals

Top five, in order of weight. Each is backed by code, not by a stated target.

1. **Privacy.** Names, IDs, marks and bonuses stay in the browser. The Worker only
   accepts repo keys (`shared/validate.ts`, `worker/index.ts`).
2. **Correct lateness.** A push is judged by the time GitHub received it, on the main
   branch. Commit dates are shown for reference only (`src/App.tsx` footer,
   `src/logic/verdict.ts` header).
3. **Token safety.** The GitHub token is read from the Worker's environment and is
   sent only to api.github.com (`worker/github.ts`).
4. **A failure of the check never costs a student marks.** A temporary error gives
   "check failed" and no mark (`src/logic/verdict.ts`, `src/logic/marking.ts`).
5. **Conservative similarity.** When the evidence does not prove who copied from whom,
   the page says "Cannot tell" (`src/similarity/compare.ts`, [SHEETS.md](../SHEETS.md#limits-and-known-quirks)).

## Stakeholders

| Role | Interest |
| --- | --- |
| Teacher (the user of the page) | Correct statuses and marks, fast checks, reports to keep. |
| Students | Their repos are read but never sent to a server. Their names are not shown outside the teacher's browser. (inferred from the privacy design) |
| Repository owner | Deploys the Worker, holds the GitHub token and the Cloudflare account. |
| GitHub | Source of repo facts. Its rate limits bound the app. |
| Cloudflare | Hosts the page and the Worker. Its free plan limits CPU time. |
