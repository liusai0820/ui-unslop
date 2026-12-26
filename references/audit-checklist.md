# UI Unslop Reference Benchmark & Static Audit Checklist

Source benchmark: Gokhan Kurt (`@gkurttech`, Staff Frontend Engineer), *How to unslop your UI, part 1: 10 things that make an interface look AI-generated, and how to fix each one* (`https://x.com/gkurttech/status/2136014514784989589` and author follow-up `status/2136103509494059203`, 63s `1080x1920` Before/After video with `00:57-01:02` summary index).

> Author context: *"I built and reviewed a lot of UIs with AI, and these problems are everywhere. Maybe it doesn't happen in small apps. But they start to appear as the UI gets more complex."*

---

## 1. Frame-by-frame benchmark (`U1`..`U10`)

| ID | Original rule & timestamp | Video Before -> After scene | Typical AI slop tell in production UIs | Engineering fix & UX principle |
| :--- | :--- | :--- | :--- | :--- |
| **U1** | **No colored left borders**<br>(`00:02-00:06`) | `Today's orders`: 5 order cards each wear a saturated blue, orange, green, purple, or red vertical left bar -> All left bars removed; clean uniform card surface and two-line typographic hierarchy. | Adding `border-left: 3px/4px solid <color>` or `border-top: 3px solid <color>` rainbow stripes on routine cards, KPI tiles, callouts, or graph nodes, producing lopsided rounded corners. | **Color is the highest-weight alert channel.** Use `1px` neutral borders or subtle surface contrast for containers. Allow accent bars only on active nav indicators or a single critical blocking alert. |
| **U2** | **Delete extra text**<br>(`00:07-00:11`) | `Export transactions` modal packs 5 gray descriptions under Title, Account, Dates, Format, and Button ("Select an account...", "Clicking export starts...") -> All 5 gray explanations deleted (100% removal); only Title + Labels + Inputs + Button remain. | Mechanical `12px-13px` gray `subtitle` or `helperText` under every panel header, modal title, form field, or chart repeating what the control label already says (botsplaining). | **If deleting the line leaves the action obvious, delete it.** Keep only irreversible consequences and non-intuitive domain calibers (`G1`). |
| **U3** | **Never nest modals**<br>(`00:12-00:17`) | Calendar scheduling stacks 4 modals (`New event` -> `Add guests` -> `Create group` -> `Discard this group?`) -> Flattened to 1 `New event` modal with inline token chips and an anchored combobox popover. | Spawning a higher `z-index` `createPortal` modal or dark backdrop drawer from inside an already open modal/fullscreen view, causing double-dimmed backdrops, broken focus traps, and `Escape` closing both layers. | **Global modal backdrop depth must stay `<= 1`.** Use inline popovers, in-frame sub-views with a `<- Back` header, or split panes. Stop `Escape` propagation at the top layer. |
| **U4** | **Write plain copy**<br>(`00:18-00:22`) | Cloud drive uses `"Your files, finally free"`, CTA `"Let's go!"`, and cards `"Room to breathe" / "Sleep well tonight" / "Goodbye, clutter!"` -> Rewritten to `"Files"`, `"Upload files"`, `"Storage"`, `"Backups"`, `"Shared folders"`, `"Deleted files"`. | Marketing slogans, vague verbs ("Empower", "Explore", "Let's go!"), exclamation marks, leaked internal architecture terms (`Pre-LLM`, `Governance-as-Code`, `UI Skill`), and decorative emojis (`✨`, `🎯`, `📊`, `🚀`). | **Scannability demands literal domain nouns and exact verbs.** Zero slogans, zero exclamation marks, zero decorative emojis. Use `1px-1.5px` monochrome stroke SVGs. |
| **U5** | **Critique it, then delete more**<br>(`00:23-00:28`) | A 4-item `Bookings` list is buried under `"Welcome back, Sam..."`, 3 filler KPI cards, 4 filter pills, and a 3rd metadata line per row -> Two subtraction passes cut the banner, KPIs, filters, and 3rd row line, leaving only the clean list. | Dumping dark hero banners, duplicate 4-up stat grids, fake progress bars without real target denominators, per-cell micro progress bars, and 3-to-4-layer box-in-box borders onto every screen. | **Cut 30% of secondary chrome on a second pass.** Flatten nested card borders into `1px` dividers and delete every unbacked progress bar (`G2`). |
| **U6** | **Badges are for exceptions**<br>(`00:29-00:33`) | `Shipments` table puts green `[Delivered]`, blue `[On time]`, and red `[Delayed]` pills on all 6 rows -> All normal pills removed; only the single red `[Delayed]` badge remains in the entire table. | Pill inflation: wrapping normal states (`Active`, `Valid`, `Published`, `Synced`, `OK`, `Eligible`) and static units (`Unit: $M`) in colored rounded pills, drowning real warnings. | **Pre-attentive pop-out requires a quiet neutral ground.** Normal states render as plain text (or nothing); colored pills belong exclusively to exceptions and risk blocks (`G4`). |
| **U7** | **No layout shift**<br>(`00:34-00:39`) | Hotel card renders title and `Book room` button first, then async hero image loads and shoves the button down -> Fixed aspect-ratio placeholder locks height up front; `0px` button shift on image load. | Async charts, toolbars, or in-flow toasts shoving live content down; `1px -> 1.5px/2px` border-width changes on selection; button width jumps on loading text; numbers shifting column widths without `tabular-nums`. | **Spatial stability prevents misclicks and builds trust.** Lock async heights, float toasts out of flow (`fixed`), use `box-shadow: 0 0 0 1px` for selection, and enforce `tabular-nums` + right-align on numbers. |
| **U8** | **Make the full row clickable**<br>(`00:40-00:44`) | `Patients` list rows are inert with 5 repeated underlined `View` links on the right -> All `View` links deleted, replaced by subtle `›` chevrons and full-row clickable hit targets with soft hover fill. | List cards, directory rows, or version items where only a tiny trailing `[View]` / `[Switch]` / `[Open]` button is clickable, creating repetitive verb columns and tiny hit areas. | **Fitts's Law.** Expand single-intent rows into full-row keyboard-accessible hit targets with hover highlight and trailing `›`, cutting the repeated button column (`G3`). |
| **U9** | **Study real apps**<br>(`00:45-00:50`) | Checkout puts `Total $64.00` at the top above shipping/payment inputs -> After checking 3 real apps, `Total $64.00` moves below the form, directly above the bottom `Place order` CTA. | Placing primary submit/preview buttons above parameter sliders, risk evidence, or totals; uniform 4-up KPI grids with no focal metric; tilted X-axis bar labels (`rotate: 15deg-45deg`). | **Jakob's Law.** Follow natural decision flow: `Inputs/Scope -> Core Evidence -> Summary/Verdict -> Adjacent Primary CTA`. Use asymmetric North Star KPI hierarchy and horizontal bars for long labels. |
| **U10** | **Use one skeleton**<br>(`00:51-00:56`) | `Messages` goes through 4 jarring stages: `2x2 block skeleton -> flash of "No messages yet" -> 8 horizontal bar skeleton -> avatar + two-line list` -> Replaced by 1 single `1:1` avatar + two-line skeleton straight into real items. | Chaining outer spinners with inner mismatched skeletons; flashing false `"No data"` before initial fetch finishes; pre-rendering fake status badges; calling `setData(null)` on tab switch and collapsing height. | **At most 1 loading transition per async region.** Match skeleton geometry `1:1` to final layout, and guard empty states with `hasLoaded && !isLoading && data.length === 0`. |

---

## 2. Static ripgrep (`rg`) audit suite

Run these scans against the target project's frontend directories (adjust paths or globs such as `-g '*.{jsx,tsx,vue,svelte,html,css,mjs,js,py}'` to match the repo). Treat matches as candidates and verify each in context against `G1`..`G4`.

### U1. Colored left/top decorative borders

```bash
rg -n 'border-(left|top)\s*:\s*[2-9](\.[0-9]+)?px|border(Left|Top)\s*:\s*['\''"`][2-9](\.[0-9]+)?px|\bborder-[lt]-[2348]\b'
```

Check for:
- Rounded cards (`border-radius`) combined with `3px` or `4px` colored left/top borders.
- Vertical `3px-4px` decorative color pills placed before every card header.
- Rainbow arrays cycling colors across sibling cards or KPI tiles (`colors[i % colors.length]`).

### U2. Botsplaining and UI-instruction copy

```bash
rg -n -i '(click (any|on|here|the button)|hover (to|over|for)|select (a|an|the) .* to |点击(任意|上方|下方|此处|按钮)|悬停(可|查看)|选择要.*的|拨动即刻)'
```

Check for:
- Modal subtitles and form `helperText` that merely rephrase the title or field label.
- Chart or table subtitles teaching basic pointer mechanics ("Click any row to drill down", "Hover to inspect tooltip").
- Remember `G1`: keep domain formulas, accounting calibers, and simulation compliance notices.

### U3. Nested modals, stacked backdrops, and `Escape` collisions

```bash
rg -n 'createPortal|aria-modal|role=["'\'']dialog["'\'']|z-index\s*:\s*[0-9]{4,}|zIndex\s*:\s*[0-9]{4,}|backdrop|Escape'
```

Check for:
- Component A rendering inside a modal/fullscreen portal and mounting Component B with its own modal backdrop.
- Multiple active `document.addEventListener('keydown', ...)` handlers listening for `'Escape'` without topmost-stack coordination or `stopImmediatePropagation()`, causing `Esc` in a sub-panel to destroy the parent dialog.
- Iframe drawers adding a second `.backdrop` inside an already modal fullscreen container.

### U4. Decorative emojis, hype punctuation, and leaked jargon

```bash
rg -n '[\x{2728}\x{2726}\x{1F3AF}\x{1F680}\x{1F4CA}\x{1F4C4}\x{2699}\x{1F916}\x{1F50D}\x{2697}\x{1F4A1}\x{1F525}\x{1F389}]'
rg -n '(Let'\''s go!|finally free|Governance-as-Code|Self-Evolving|Pre-LLM|UI Skill|全景赋能|自进化靶点)'
```

Check for:
- Decorative emojis in headers, buttons, badges, tabs, or toast titles.
- Marketing taglines banners injected inside operational workspaces.
- Internal prompt/pipeline identifiers (`Pre-LLM`, `UI Skill`, raw rule macro codes) shown directly to business users.

### U5. Fake progress bars, hero banners, box-in-box nesting, and unstyled native controls

```bash
# Hardcoded fake progress percentages or micro-bars
rg -n '\b(progress|pct|percent)\b\s*:\s*[0-9]{2}\b'

# Dark/gradient hero guide banners inside operational views
rg -n 'linear-gradient\('

# Unstyled native <button> or <input> leaks (missing className and style on single-line tags)
rg -n '<(button|input)(\s+(type|onClick|disabled|value|checked|placeholder)=[^>]*)?>'
```

Check for:
- Progress bars rendered on metrics with no real target/budget denominator.
- `3` to `4` nested bordered boxes (`card -> inner panel -> group box -> item card`); flatten to `1px` hairline dividers.
- Duplicate summary KPI rows stacked back-to-back on the same screen.

### U6 & P0 Contrast. Normal-state pill badges and token contrast traps

```bash
rg -n '(border-radius\s*:\s*999|borderRadius\s*:\s*999|\brounded-full\b)'
rg -n '(现行有效|已发布|正常|合格|可直答|准确|Delivered|On time|Synced|Active)'
rg -n -- '--[a-z0-9-]+-fg\b'
```

Check for:
- Green, blue, or gray pill backgrounds on routine states (`Active`, `Valid`, `Synced`, `OK`) or static units (`Unit: $M`).
- Contrast bugs where a white foreground token (e.g. `--accent-fg: #ffffff` meant for solid dark buttons) is applied over a `0.08` translucent tint background in light mode.
- Remember `G4`: keep `PK`, `MASK`/`REDACT`, and genuine `BLOCKED` / risk-breach badges.

### U7. Border-width selection jitter, missing `tabular-nums`, and in-flow banners

```bash
# 1px -> 1.5px / 2px selection jitter
rg -n '1\.5px solid|\?\s*['\''"`]2px solid'

# Numeric formatting coverage
rg -n 'tabular-nums'
rg -n '<table\b|\.toLocaleString\(|toFixed\('
```

Check for:
- Ternary border widths (`selected ? '1.5px solid ...' : '1px solid ...'`); replace with constant `1px solid` plus `boxShadow: selected ? '0 0 0 1px <accent>' : 'none'`.
- Tables, KPI counters, amounts, durations, or percentages missing `font-variant-numeric: tabular-nums` and right alignment.
- Async charts returning `null` (`0px`) initially and expanding to `300px-600px` after fetch without a reserved frame, or toasts rendering inside sticky headers instead of `position: fixed`.

### U8. Repeated per-row action links vs full-row hit targets

```bash
rg -n '>(View|Details|Open|Switch|查看|详情|切换|原文(快照)?)\s*(→|›|->)?<'
rg -n 'getSelection'
```

Check for:
- Lists or cards with a column of repeated `[View]`, `[Details]`, `[Switch]`, or `[Source]` mini-buttons instead of a full-row accessible target with trailing `›`.
- Interactive `<div onClick=...>` rows missing `role="button"`, `tabIndex={0}`, and `onKeyDown` (`Enter`/`Space`), or pure data tables missing the `window.getSelection()?.toString()` guard (`G3`).

### U9. Inverted CTA order, uniform 4-up grids, and tilted chart labels

```bash
# Tilted axis labels in ECharts / Chart.js / Recharts / SVG
rg -n 'rotate\s*:\s*-?[1-9][0-9]*'

# Uniform 4-column KPI grids
rg -n 'repeat\(4,\s*minmax\(0,\s*1fr\)\)|grid-cols-4'
```

Check for:
- Primary action/preview buttons placed above parameter sliders, risk findings, or summary totals instead of directly below the conclusion.
- Tilted categorical X-axis labels (`rotate: 15` to `45`); switch long category charts to horizontal bar charts (`rotate: 0`).
- Dark-mode tooltip regressions (hardcoded white tooltip backgrounds inside dark-themed charts).

### U10. Flash of false empty state, fake initial badges, and multi-stage skeletons

```bash
rg -n '(No .* yet|No data|暂无.*(数据|记录|调用))'
rg -n 'set[A-Z][a-zA-Z0-9]*\(null\)'
```

Check for:
- Empty-state branches conditioned only on `items.length === 0` (or `!items.length`) without checking `hasLoaded && !isLoading`, causing a guaranteed flash of `"No data"` on mount.
- Tab/table switch handlers calling `setPreview(null)` or `setData(null)` and collapsing a `400px` panel down to a single line of text before the next response arrives.
- Initial HTML/JSX pre-rendering a green `"Pending"` or `"Healthy"` badge before `loadState()` resolves.
- Multi-stage loading transitions (e.g. dashed card -> `180px` gray blocks -> `310px` chart) instead of one `1:1` height-matched skeleton.

---

## 3. Enterprise guardrail check (`G1`..`G4`)

Before filing or applying any deletion, run every candidate through these four checks:

| Guardrail | Protects against | Must KEEP | Must DELETE / FIX |
| :--- | :--- | :--- | :--- |
| **G1** | Over-zealous `U2` text deletion | Non-obvious accounting/FX/weighting formulas, scope isolation rules, irreversible action warnings, `"Simulated preview only"` notices | Sentences explaining how to click, hover, toggle, or read an obvious UI label |
| **G2** | Over-zealous `U5` chrome deletion | Single real computed North Star KPI ribbon and needed dimension filters on dashboards / `>10`-row ledgers | Second duplicate stat grids, dark promotional hero banners, hardcoded fake progress bars, 3-to-4-layer box-in-box borders |
| **G3** | Over-zealous `U8` row button wrapping | Pointer text drag-selection (`ECIF`, order IDs, amounts) in data verification tables, and rows with `>= 2` distinct peer buttons | Inert single-intent navigation/preset/version rows with repeated trailing `[View]` / `[Switch]` mini-buttons |
| **G4** | Over-zealous `U1`/`U6` de-badging | `PK`, `MASK`/`REDACT`, `<code>` rule IDs, and real `BLOCKED` / risk-breach red or amber alerts | Green/blue/gray pills on normal states (`Active`, `Valid`, `OK`, `Synced`) and static unit pills (`Unit: $M`) |
