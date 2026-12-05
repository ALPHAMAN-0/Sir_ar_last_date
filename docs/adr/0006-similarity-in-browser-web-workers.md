# ADR-0006: Compare repos in the browser, with content hashes and Web Workers

**Date**: 2026-10-06
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is when the checker was rebuilt to compare contents (`SIMILARITY.md`, iteration 8).

## Context
The similarity tab compares every pair of repos in a class. The Worker has a CPU budget per request
on the free plan (`SIMILARITY.md`). The file lists are cheap to fetch through the Worker, but the
comparison work grows with the square of the class size. Comparing by file name is weak: two students
who both write `index.html` match, and a renamed copy does not (`SIMILARITY.md`, trade-off 4).

## Decision
We compare file contents by git's content hash, in the browser. Identical files are found by equal hashes, whatever the file names are.
We find shared code, including edited copies, by text fingerprints. Both checks run in Web Workers
(`src/similarity/compare.worker.ts`, `src/similarity/code.worker.ts`) so the page stays responsive.

## Alternatives Considered
### Alternative 1: Compare inside the Worker
- **Pros**: The comparison code runs once, on the server.
- **Cons**: The free plan gives about 10 ms of CPU per request.
- **Why not**: The design log says the comparison "would not fit" in the Worker (`SIMILARITY.md`, trade-off 1).

### Alternative 2: Compare file names with Jaccard overlap
- **Pros**: Fast, free, and needs only the path list.
- **Cons**: It counts files with the same name as copies. It is "file-name overlap, not did they copy" (`SIMILARITY.md`, trade-off 4).
- **Why not**: It was the first design and was replaced in iteration 8 (`SIMILARITY.md`).

## Consequences
### Positive
- A byte-for-byte copy is found, even if it was renamed.
- Starter files that many repos hold are left out of the percentages (`src/similarity/compare.ts`).
- The sheet never leaves the browser, and only public file lists and file text are read.

### Negative
- The browser does the work, so a large class takes longer on a slow machine.
- Shared code can find copies from a common class example. The page says it is "a pointer, not proof" (`docs/SHEETS.md`, limits).

### Risks
- "Who had it first" can name a repo it should not. See [11](../architecture/11-risks-and-technical-debt.md), R5.
- The shared-code check reads only files up to 150 KB, so some copies are missed.
