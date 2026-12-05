---
status: accepted
date: 2026-10-02
decision-makers: project maintainers
---

# Build the page as a React and Vite single-page app in TypeScript

## Context and Problem Statement

The page is an interactive tool. It shows a register, a timeline, tabs and downloads. It has no
server-side state, and the data lives in the browser. The code is written in TypeScript with ES
modules (`"type": "module"` in `package.json`). Which front-end approach should the page use?

## Considered Options

* A React 19 single-page app in TypeScript, built by Vite and tested with Vitest
* A server-rendered framework
* TypeScript without a UI framework

## Decision Outcome

Chosen option: "A React 19 single-page app in TypeScript, built by Vite 8 and tested with
Vitest", because the page is interactive and keeps no server-side state, and because the logic
can live in plain TypeScript modules that Vitest runs in Node. The screens share one store
(`src/state/hooks.ts`). The dependency list has no router or state library.

### Consequences

* Good, because the same language is used on the page, in the Worker and in the shared contract
  (`shared/`).
* Good, because logic lives in plain TypeScript modules that Vitest runs in Node, without a
  browser.
* Bad, because the page bundle carries React and the fonts. The fonts are bundled because the
  security policy allows no outside hosts (`src/main.tsx`).

### Confirmation

`package.json` lists `react`, `react-dom`, `vite` and `vitest`. `src/main.tsx` is the page's
entry point, and `public/_headers` allows scripts and fonts from the page's own origin only.

## Pros and Cons of the Options

### A server-rendered framework

* Good, because pages render on the server, and data can be loaded on each request.
* Bad, because it needs a server that can read the sheet, or extra code to keep state on the
  client.
* Bad, because the sheet must stay in the browser (see [ADR-0005](0005-sheet-and-marks-stay-in-browser.md)).

### TypeScript without a UI framework

* Good, because there are fewer dependencies and full control of the DOM.
* Bad, because many screens with shared state, tables and dialogs are slower to write and test
  without a component model (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`package.json` (first added 2026-10-02), `vite.config.ts`, `src/state/hooks.ts`,
`src/main.tsx`, `public/_headers`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

Risk: React 19 and Vite 8 are recent major versions. The lockfile pins them, but upgrades will
need care.
