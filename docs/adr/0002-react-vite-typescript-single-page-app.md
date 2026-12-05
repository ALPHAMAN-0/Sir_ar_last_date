# ADR-0002: Build the page as a React and Vite single-page app in TypeScript

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not in the repository.

## Context
The page is an interactive tool. It shows a register, a timeline, tabs and downloads.
It has no server-side state, and the data lives in the browser. The code is written in TypeScript,
with ES modules (`"type": "module"`). The screens use React 19 (`package.json`), and the state
is one module with `useSyncExternalStore` in `src/state/hooks.ts`. Vite builds the page, and
Vitest runs the tests. The dependency list has no router or state library.

## Decision
We build the page as a React 19 single-page app in TypeScript, bundled with Vite 8 and tested with Vitest.

## Alternatives Considered
### Alternative 1: A server-rendered framework
- **Pros**: Pages render on the server. Data can be loaded on each request.
- **Cons**: It needs a server that can read the sheet, or extra code to keep state on the client.
- **Why not**: The sheet must stay in the browser (see [ADR-0005](0005-sheet-and-marks-stay-in-browser.md)). (inferred)

### Alternative 2: TypeScript without a UI framework
- **Pros**: Fewer dependencies. Full control of the DOM.
- **Cons**: Many screens with shared state, tables and dialogs are slower to write and test without a component model.
- **Why not**: Not stated in the repository. (inferred)

## Consequences
### Positive
- The same language is used on the page, in the Worker and in the shared contract (`shared/`).
- Logic lives in plain TypeScript modules that Vitest runs in Node, without a browser.

### Negative
- The page bundle carries React and the fonts. The fonts are bundled because the policy allows no outside hosts (`src/main.tsx`).

### Risks
- React 19 and Vite 8 are recent majors. The lockfile pins them, but upgrades will need care.
