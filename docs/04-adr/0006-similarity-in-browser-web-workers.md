---
status: accepted
date: 2026-10-04
decision-makers: project maintainers
---

# Compare repos in the browser, with content hashes and Web Workers

## Context and Problem Statement

The similarity tab compares every pair of repositories in a class. The Worker has a CPU budget
per request on the free plan (`SIMILARITY.md`), and the work grows with the square of the class
size. Comparing by file name is weak: two students who both write `index.html` match, and a
renamed copy does not (`SIMILARITY.md`, trade-off 4). Where should the comparison run, and how
should files be matched?

## Considered Options

* Compare file contents by git's content hash, and shared code by text fingerprints, in the
  browser, in Web Workers
* Compare inside the Worker
* Compare file names with Jaccard overlap

## Decision Outcome

Chosen option: "Compare file contents by git's content hash in the browser, and find shared code
by text fingerprints, with both checks in Web Workers", because identical files are found by equal
hashes whatever their names are, and the Web Workers keep the page responsive. The code is in
`src/similarity/compare.worker.ts` and `src/similarity/code.worker.ts`.

### Consequences

* Good, because a byte-for-byte copy is found, even if it was renamed.
* Good, because starter files that many repos hold are left out of the percentages
  (`src/similarity/compare.ts`).
* Good, because the sheet never leaves the browser, and only public file lists and file text are
  read.
* Bad, because the browser does the work, so a large class takes longer on a slow machine.
* Bad, because shared code can find copies from a common class example. The page calls it "a
  pointer, not proof" (`docs/SHEETS.md`).

### Confirmation

Unit tests in `src/similarity/compare.test.ts` and `src/similarity/sharedCode.test.ts` cover the
comparison. `compare.worker.ts` and `code.worker.ts` are the only Web Workers in `src/similarity/`.

## Pros and Cons of the Options

### Compare inside the Worker

* Good, because the comparison code runs once, on the server.
* Bad, because the free plan gives about 10 ms of CPU per request.
* Neutral, because the design log says the comparison "would not fit" in the Worker
  (`SIMILARITY.md`, trade-off 1).

### Compare file names with Jaccard overlap

* Good, because it is fast and free, and it needs only the path list.
* Bad, because it counts files with the same name as copies. It is "file-name overlap, not did
  they copy" (`SIMILARITY.md`, trade-off 4).
* Neutral, because it was the first design and was replaced in iteration 8 (`SIMILARITY.md`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/similarity/compare.ts` and `src/similarity/compare.worker.ts` (first added 2026-10-04),
`src/similarity/code.worker.ts` (added 2026-10-17), `SIMILARITY.md` (iteration 8). The original
reasoning was not recorded; points marked (inferred) are reconstructed.

Risks: "Who had it first" can name a repository it should not (see
[arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R5). The shared-code check reads only
files up to 150 KB, so some copies are missed.
