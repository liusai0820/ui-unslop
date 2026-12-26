---
name: ui-unslop
description: Eliminate AI-generated UI tells (U1..U10) when building, styling, refactoring, or auditing frontend interfaces, React/Vue/Web components, enterprise B2B workbenches, and HTML dashboards. Enforces clean 1px surfaces, zero botsplaining copy, single-layer modals, exception-only badges, zero layout shift, full-row hit targets, domain-native action flow, and 1:1 isomorphic skeletons.
---

# UI unslop

Strip AI-generated visual and interaction tells from interfaces. Apply these rules whenever you build, restyle, refactor, or review frontend components, pages, workbenches, or HTML dashboards.

Rule numbers (`U1`..`U10`, from Gokhan Kurt `@gkurttech`'s *How to unslop your UI, part 1*) and enterprise guardrail ids (`G1`..`G4`) are stable ids that other skills and reviews cite. A removed rule leaves a gap.

## Core rules

- **U1. No colored left or top decorative borders.** Do not put `3px` to `4px` colored `border-left`, `border-top`, or rainbow pseudo-element stripes on cards, KPI tiles, callouts, graph nodes, or list rows. Separate containers with `1px` neutral hairline borders or subtle surface elevation. Reserve edge accent lines strictly for an active navigation indicator or a single critical blocking alert, never cycling colors across sibling items.
- **U2. Delete extra text.** Delete every subtitle, section caption, form `helperText`, chart footer, and modal description that restates a heading or explains how to operate an obvious control ("Select an account to export", "Click any row to view details", "Hover to inspect"). If the user still knows what to do after you delete the sentence, delete it. Subject to `G1`.
- **U3. Never nest modals.** Keep active modal backdrop depth at `<= 1` across the viewport. Never stack a second modal, dialog, or dark drawer backdrop (`createPortal` / fixed overlay) over an open modal or fullscreen view. Replace nested sub-flows with inline anchored popovers/comboboxes, in-frame pushed sub-views with a back button, or master-detail split panes. Scope `Escape` key handlers to the topmost active layer so pressing `Esc` never closes an outer container.
- **U4. Write plain copy.** Name navigation items, panel headers, tabs, empty states, and buttons with literal domain nouns and exact action verbs (`Files`, `Upload files`, `Generate rule draft`). Cut marketing slogans, suspenseful headlines, exclamation marks, leaked internal engineering jargon (`Governance-as-Code`, `Pre-LLM`, `Self-Evolving`, `UI Skill`), and all decorative emojis. Use `1px` to `1.5px` monochrome geometric stroke SVGs when an icon earns its space.
- **U5. Critique it, then delete more.** After the first pass, cut 30% of competing chrome. Delete unrequested greeting or pitch banners, duplicate summary card grids, filter pills on tiny lists, 3rd or 4th metadata lines per row, 3-to-4-layer box-in-box nested borders (flatten to single `1px` dividers), per-cell micro progress bars in dense tables, and fabricated progress bars on metrics with no real target denominator. Subject to `G2`.
- **U6. Badges are for exceptions.** Render normal, healthy, active, published, synced, eligible, read-only, and static unit states (`Unit: USD`, `Active`, `Valid`, `OK`) as plain text or omit them. Reserve colored pill badges strictly for exceptions requiring attention: errors, risk breaches, blocked gates, overdue items, or pending human intervention. Never stack a row of colored pills in a card header or repeat green status pills down every row. Subject to `G4`.
- **U7. No layout shift.** Lock container geometry (`height`, `min-height`, or `aspect-ratio`) before async media, charts, verdict bars, or footers resolve. Float transient toasts and status banners out of document flow (`fixed` or `absolute`) instead of inserting them inside sticky headers or above live content. Keep `border-width: 1px` constant across hover and selected states; show selection with `box-shadow: 0 0 0 1px <accent>` and lock button widths across loading label changes. Apply `font-variant-numeric: tabular-nums` and right alignment to all numeric columns, amounts, counters, and timestamps.
- **U8. Make the full row clickable.** When a list item, preset card, version entry, or drill-down row has one primary action, make the entire row a keyboard-accessible hit target (`<button>` or focusable row with `Enter`/`Space`, subtle full-row hover state, and a trailing `›` chevron). Delete repeated per-row `"View"`, `"Details"`, `"Open"`, or `"Switch"` links and redundant leading radio inputs. Subject to `G3`.
- **U9. Study real apps.** Order vertical decision flow to match mature domain tools: scope and parameters first, core facts and risk evidence second, summary totals or gate verdicts third, and the primary action button anchored immediately below the summary or verdict it commits (never floating above the inputs or evidence). Give KPI strips an asymmetric focal hierarchy (such as `1.4fr 1fr 1fr 1fr` for the North Star metric) instead of uniform 4-up grids. Flip categorical bar charts with long labels to horizontal bars so axis labels stay at `0deg` rotation.
- **U10. Use one 1:1 isomorphic skeleton.** Transition each async region at most once from loading to content. Match the skeleton's exact geometry and height (`1:1` row heights, column splits, and chart container height) to the final rendered view instead of chaining spinners, mismatched block-to-bar skeletons, or resetting state to `null` on tab switch. Never pre-render a fake business status badge before state loads, and guard every empty state with `hasLoaded && !isLoading && items.length === 0` so "No data" never flashes during fetch.

## Enterprise and B2B high-density guardrails

Do not misapply consumer minimalism to financial, manufacturing, or analytical workbenches:

- **G1. Keep non-obvious domain caliber and compliance boundaries (guards `U2`).** Never delete non-intuitive business formulas, accounting scope rules, FX/weighting calibers (`USD 7.20 locked FX`, `0.1x-1.5x product weights`, `40/60 split`, non-consolidated isolation), or simulation disclaimers (`Simulated preview only, no production writes`). Delete only UI operation botsplaining.
- **G2. Keep real North Star KPIs and analytical filters (guards `U5`).** On operational dashboards and tables over 10 rows, retain one real, data-backed North Star KPI strip and required dimension filters. Cut only duplicate filler card rows, promotional hero banners, hardcoded fake progress bars, and nested box-in-box wrappers.
- **G3. Protect text drag-selection and multi-action rows (guards `U8`).** Never wrap pure data verification tables (where users drag-select IDs, account numbers, or amounts to copy) or rows with `>= 2` distinct peer actions in a single `<button>` that eats text selection. When a data row also supports click-to-drill, guard `onClick` with `if (window.getSelection()?.toString()) return;`.
- **G4. Keep structural schema and real risk-gate badges (guards `U1`, `U6`).** Retain primary-key (`PK`), data-masking (`MASK` / `REDACT`), rule-id (`<code>`), and genuine risk-breach or permission-block (`BLOCKED`, warning, error) indicators in red or amber. Strip colored pills only from routine/normal states and static unit labels.

## Execution workflow

### Building or refactoring UI

1. Shape the layout and state machine with `U1`..`U10` and `G1`..`G4` from the first draft: model async regions as `{ status: 'loading' | 'ready' | 'error', hasLoaded, data }` (`U10`), keep modal depth `<= 1` (`U3`), and place primary CTAs below evidence and totals (`U9`).
2. Run a second-pass subtraction (`U5`): flatten nested card borders to `1px` hairlines, strip normal-state pills (`U6`), remove decorative emojis (`U4`), and delete every helper line that explains an obvious click (`U2`).
3. Verify zero unstyled native `<button>` or `<input>` elements, valid foreground/background token contrast in both light and dark modes (never bind `--accent-fg: #fff` onto a translucent tint background), `tabular-nums` on every number (`U7`), and clean static checks from [`./references/audit-checklist.md`](./references/audit-checklist.md) on touched files.

### Auditing existing UI

1. Read [`./references/audit-checklist.md`](./references/audit-checklist.md) in full.
2. Inventory every UI surface in scope (`.jsx`, `.tsx`, `.vue`, `.svelte`, `.html`, `.css`, and server/script HTML generators) and run the ripgrep static scan suite from `references/audit-checklist.md`.
3. Filter every candidate finding through `G1`..`G4` so legitimate B2B domain density and risk signals stay intact.
4. Report findings grouped by severity with exact file and line citations:
   - `P0`: Unreadable contrast, nested-modal `Esc` traps, unstyled native controls, fabricated progress/numbers, flash of false empty/status state, or `>200px` async layout jumps.
   - `P1`: Clear `U1`..`U10` AI slop patterns degrading hierarchy, scan speed, or interaction flow.
   - `P2`: Local polish (minor border jitter, rotated chart labels, residual redundant metadata).
   - Format each item as `[P0|P1|P2] [U#] path/to/file:line - symptom -> concrete fix`.
