---
status: accepted
date: 2026-10-02
decision-makers: project maintainers
---

# Keep the sheet, the marks and the bonuses in the browser

## Context and Problem Statement

The sheet holds student names, IDs and marks. The app is for teachers. The README says the sheet
is read in the browser and that names and IDs are never sent to a server. The page sends only
repository keys and gets only public facts back. Marks and bonuses are decided by the teacher
and worked out from rules the teacher types in. Where should this personal data be kept?

## Considered Options

* Keep the sheet, the rules, the deadlines, the bonuses and the sort order in the browser only
* Store the sheet on a server, with a database
* Log in, and keep the data per teacher

## Decision Outcome

Chosen option: "Keep the sheet, the rules, the deadlines, the bonuses and the sort order in the
browser only", because the README promises "No login" and that names and IDs are never sent to
a server. The data is saved in `localStorage` under one key (`src/state/store.ts`). The sheet
file itself is not kept, and the Worker never receives the data.

### Consequences

* Good, because student data stays on the teacher's machine, and the server holds no personal
  data.
* Good, because there is no database to run, back up or secure.
* Good, because the downloaded file is the record, and its Info sheet says which rules made the
  marks.
* Bad, because data is lost if the browser data is cleared. The teacher must pick the file
  again.
* Bad, because work does not carry over to another computer.

### Confirmation

`loadFile` in `src/state/store.ts` reads the uploaded file in the browser. The Worker's query
parsers accept only repository keys, commit ids, paths and file hashes (`shared/api.ts`,
`shared/validate.ts`).

## Pros and Cons of the Options

### Store the sheet on a server, with a database

* Good, because teachers can share a register, and the data survives a cleared browser.
* Bad, because personal data is held on a server. The app would need accounts and access rules.
* Neutral, because the README says "No login" and that names and IDs are never sent to a
  server. The rejection of a database is not written down (inferred).

### Log in, and keep the data per teacher

* Good, because data is tied to an account, and it can be backed up.
* Bad, because it needs an account system, and the repository has none.
* Neutral, because the README says "No login" (inferred for the reason).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/state/store.ts` (first added 2026-10-02), `src/sheet/columns.ts`, `README.md`,
`docs/SHEETS.md`, `shared/validate.ts`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

Risks: on a shared computer, the next user can read the saved names and IDs (see
[arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R7). Sheet data is bounded by the caps in
`src/sheet/columns.ts`.
