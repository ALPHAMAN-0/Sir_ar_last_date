# ADR-0005: Keep the sheet, the marks and the bonuses in the browser

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not in the repository.

## Context
The sheet holds student names, IDs and marks. The app is for teachers, and the README says the
sheet "is read in this browser" and that names and IDs "are never sent to a server". The page sends
only repo keys and gets only public facts back. Marks and bonuses are decided by the teacher, and
they are worked out from rules the teacher types in.

## Decision
We keep the sheet, the rules, the deadlines, the bonuses and the sort order in the browser only.
They are saved in `localStorage` under one key (`src/state/store.ts`). The file itself is not kept.
The Worker never receives them.

## Alternatives Considered
### Alternative 1: Store the sheet on a server, with a database
- **Pros**: Teachers can share a register. Data survives a cleared browser.
- **Cons**: Personal data is held on a server. The app would need accounts and access rules.
- **Why not**: The README says "No login" and that names and IDs are never sent to a server. (inferred: the design goal is clear, the rejection of a database is not written down)

### Alternative 2: Log in and keep the data per teacher
- **Pros**: Data is tied to an account, and it can be backed up.
- **Cons**: It needs an account system, and the repo has none.
- **Why not**: The README says "No login". (inferred for the reason)

## Consequences
### Positive
- Student data stays on the teacher's machine, and the server holds no personal data.
- No database to run, back up or secure.
- The downloaded file is the record, and its Info sheet says which rules made the marks.

### Negative
- Data is lost if the browser data is cleared. The teacher must pick the file again.
- Work does not carry over to another computer.

### Risks
- On a shared computer, the next user can read the saved names and IDs. See [11](../architecture/11-risks-and-technical-debt.md), R7.
- Sheet data is bounded by the caps in `src/sheet/columns.ts`.
