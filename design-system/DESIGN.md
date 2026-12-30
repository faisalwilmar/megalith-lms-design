# DESIGN.md — Megalith LMS Design System

| Item | Value |
|---|---|
| Version | 0.2 (Draft) |
| Date | 30 December 2026 |
| Source PRD | 1.1 (folder `PRD/`) |
| Scope of this file | Master specification: identity, architecture, color, layout, elevation, type, icons, motion, states, accessibility, content, `pen.dev` rules |
| Token values | `01-tokens.md` (the only file with hex values) |
| Component specs | `02-components-core.md`, `03-components-layout.md` (to write) |
| Visual library | `design-system.lib.pen` (to build) |
| Writing style | Based on ASD-STE100 |

"Must" shows a rule. "Can" shows a permission. "Do not" shows a prohibition.

## 1. Purpose and scope

This system gives one visual language for the Megalith LMS. It serves all PRD modules. Phase 1A (essay examination) comes first.

The system must:

1. Give the functions of the PRD a consistent look and behavior.
2. Obey the official Muhammadiyah brand guide.
3. Follow Fluent 2 for layout, elevation, type, and motion.
4. Use `fluentui-svelte` components as they are. Do not fight the library.
5. Meet WCAG 2.1 level AA (NFR-10).
6. Stay light and stable during an examination (NFR-01, NFR-02).

## 2. Visual identity and philosophy

### 2.1 Design language: Fluent 2

- 4 px spacing grid.
- 1 px crisp strokes. Bottom-weighted border gradients on controls.
- Soft, layered elevation. A shadow shows distance; a stroke shows the edge.
- Mica for the window, Acrylic for flyouts and menus.
- Few rounded corners: 4 px for controls, 7 px for overlays.
- Motion is fast and purposeful. Reduced motion is a first-class state.

### 2.2 Brand identity: Muhammadiyah

Source: PP Muhammadiyah No. 33/KEP/I.0/B/2024.

- **Primary: Biru Tua `#2C368B`.** The brand guide gives blue to Amal Usaha (schools, universities, hospitals). An LMS is an Amal Usaha product.
- **Secondary: Hijau `#01A54D`.** This is the color of the organization (flag, logo). The LMS uses it for success, certificates, and highlights. The LMS does not use it for primary actions.
- **Accents: Kuning Emas `#FAED21`** (warning, highlights) and **Merah `#E8242A`** (danger, fail).
- Character: clean, institutional, calm, modern. A student during an examination must feel safe, not pressured.

Rules:

| ID | Rule |
|---|---|
| BR-1 | Use only the official colors and the values derived from them in `01-tokens.md`. Do not introduce a new hue. |
| BR-2 | Do not recolor, stretch, rotate, or redraw the Muhammadiyah logo. Use the official asset. |
| BR-3 | Obey the clear space and minimum size of the logo in the brand guide. This file does not repeat them. |
| BR-4 | The brand typography (El Messiri, LT Internet) does not apply (product owner decision). Use the library font stack. |
| BR-5 | Use a gradient only from the official cool or warm range, and only for illustrations and the certificate. Not for controls, backgrounds, or text. |
| BR-6 | The brand guide asks: "Do not use colors other than the colors that we give." Tints and shades of the anchors comply. A new hue does not comply. |

### 2.3 Product character

| Situation | Character |
|---|---|
| Examination in progress | Silent, stable, no motion, no decoration. The countdown and the question are the only emphasis. |
| Scoring work (assessor) | Dense, keyboard-first, one screen for question, answer, and guide (SGD-08). |
| Authoring (maker) | Structured, with clear validation before finalize (QST-02). |
| Administration (Moderator) | Efficient tables, bulk actions, history (TRC-03). |
| Student result | Clear pass or fail, score, and feedback. No surprise. |

## 3. Architecture

### 3.1 Target stack

| Area | Selection |
|---|---|
| Framework | Svelte 5 (runes, snippets), TypeScript, Vite |
| Components | `fluentui-svelte` 0.9.x (import from the package root) |
| Icons | `fluentui-icons-svelte` (import each icon from its own file) |
| Provider | `<FluentUISvelte>` in the root layout. It starts the keyboard engine (Tabspot). |
| Color mode | `class-darkmode.css` + `mode-watcher` (`setMode('dark' \| 'light' \| 'system')`) for USR-14 |
| Theme | `src/lib/theme/megalith.css` after the library stylesheets (`01-tokens.md`, Section 6) |
| Design tool | pen.dev (`.pen`), with Light and Dark modes |

### 3.2 Three token layers

Global (brand anchors) → Semantic (Fluent 2 names, in `01-tokens.md`) → Implementation (`--fs-*` of the library, `--lms-*` of the app). See `01-tokens.md`, Section 0.

### 3.3 File map

| File | Content | Status |
|---|---|---|
| `DESIGN.md` | This file | Draft 0.2 |
| `01-tokens.md` | Brand anchors, accent ramp, semantic tokens, `--fs-*` bridge, theme file, contrast certification | Draft 0.2 |
| `02-components-core.md` | Actions, inputs, feedback, overlays. Each spec maps to the library API with states and `--fs-*` bindings | Draft 0.1 |
| `03-components-layout.md` | Window shell, navigation, containers, data collections, Phase 1A patterns | Draft 0.1 |
| `design-system.lib.pen` | Visual library: 169 variables (Light and Dark), then components with states, then patterns | Variables done; components and patterns to build |

## 4. Color rules

### 4.1 General

| ID | Rule |
|---|---|
| C-1 | A component spec must reference a semantic token. It must not contain a hex value. |
| C-2 | One primary action (`colorBrandBackground`) per view. Secondary actions use `appearance="standard"`. Toolbar and row actions use `appearance="subtle"`. |
| C-3 | Do not use the accent on large surfaces. The maximum accent area is a control, a selected item, or a thin bar. |
| C-4 | Status colors are for status only. Do not use success green or danger red for decoration. |
| C-5 | Do not use color alone to give meaning. Add an icon or a text label (WCAG 1.4.1). |
| C-6 | In dark mode, do not use `--fs-accent-base` or `--fs-accent-dark-*` as a fill or text. They have 1.35:1 or less against the dark page. |

### 4.2 Dark mode

| ID | Rule |
|---|---|
| D-1 | The user selects light, dark, or system (USR-14). System follows `prefers-color-scheme`. Store the selection in the profile. |
| D-2 | Dark mode is the library dark theme with the overrides in `01-tokens.md`, Section 6. Do not invent dark values. |
| D-3 | The accent control in dark mode is the light tint `#ACBCFB` with black text. This is necessary for WCAG AA (`01-tokens.md`, Section 8). |
| D-4 | Images and illustrations keep their colors. Do not invert them. |
| D-5 | Set `<meta name="theme-color">` for both modes (`01-tokens.md`, Section 6) for the installed app (SET-23). |

### 4.3 Status semantics for the LMS

Use these mappings in `02` and `03`. "InfoBar status" and "Badge color" are the prop values of the library.

| Domain state | Token | Component | Label |
|---|---|---|---|
| Quiz: Draft | Neutral (grey) | `Badge` color `information`, appearance `tint` | Draft |
| Quiz: Finalized | Attention (accent) | `Badge` color `attention` | Finalized — locked |
| Quiz: Published | Success | `Badge` color `success` | Published |
| Quiz: Hidden | Neutral (grey) | `Badge` color `information`, appearance `tint` | Hidden |
| Attempt: In Progress | Attention | `Badge` color `attention` + `ProgressBar` | In progress |
| Attempt: Submitted | Neutral (grey) | `Badge` color `information` | Submitted |
| Attempt: Pending manual scores | Warning | `Badge` color `warning` | Pending — {n} answers to score |
| Attempt: Scored | Attention (accent) | `Badge` color `attention` | Scored — not released |
| Attempt: Released | Success | `Badge` color `success` | Released |
| Manual answer: Unassigned | Warning | `Badge` color `warning` | Unassigned |
| Manual answer: Assigned | Attention (accent) | `Badge` color `attention` | Assigned |
| Manual answer: Scored | Success | `Badge` color `success` | Scored |
| Result: Pass | Success | `InfoBar` status `success` | Pass |
| Result: Fail | Danger | `InfoBar` status `critical` | Fail |
| Result: not final (QZ-73) | Warning | `Badge` color `warning` | Not final |
| Evaluation: Pending / In Progress / Pass / Fail (EVL-11) | Neutral / Attention / Success / Danger | `Badge` | — |
| Save state: Saving | Neutral | `ProgressBar` indeterminate + text | Saving… |
| Save state: Saved | Success (subtle) | Text, auto-dismiss | Saved |
| Save state: Unsaved (BAT-16) | Warning | `Badge` color `warning` | Unsaved changes |
| Save state: Failed | Danger | `InfoBar` status `critical` with Retry | Could not save. Retry. |
| Countdown (QZ-22) | Default text → Warning at 25 % → Danger at 10 % | Text + icon | "23:40 remaining" |
| At risk (ANL-07) | Warning | `Badge` color `warning` | At risk |

InfoBar severity guide:

| `status` | Use | Example |
|---|---|---|
| `information` | Neutral information, no action | "Results are released." |
| `attention` | Important, action optional | "This quiz has no subject. Answers stay unassigned until a Moderator assigns them." (ASR-14) |
| `warning` | Risk, action recommended | "The duration is longer than the time window." (QZ-58) |
| `critical` | Error, action necessary | "The close time must be after the open time." (QZ-51) |
| `success` | Completed | "Quiz published." |

### 4.4 Prohibited

- A new primary hue. A gradient on a control. A colored page background.
- Green for a primary button. Gold or red for decoration.
- `#01A54D` or `#FAED21` as text on a light surface (3.24:1 and 1.22:1).
- The accent for a destructive action. The safe action is accent; the destructive action is `standard` with `colorStatusDangerForeground1` text.
- Black text on the brand navy, or white text on a light accent tint, except where `01-tokens.md` says so.

## 5. Layout rules (Fluent 2)

### 5.1 Spacing

Use the ramp in `01-tokens.md`, Section 5.1 (`--lms-space-*`).

| Use | Token |
|---|---|
| Page padding (desktop / tablet / phone) | `space-24` / `space-16` / `space-12` |
| Between page sections | `space-32` |
| Between cards | `space-16` |
| Card padding | `space-16` |
| Between fields in a form | `space-16` (desktop), `space-12` (phone) |
| Label to field | `space-4` |
| Between controls in a toolbar | `space-8` |
| Icon to label | `space-8` (medium), `space-6` (small) |
| Between a page title and its content | `space-16` |

Rules: align on the 4 px grid. Use auto-layout with the token values. Do not use negative space, except for a stacked avatar group and a focus ring.

### 5.2 Window shell

Desktop and tablet: `AppWindow` → `TitleBar` (optional) + `SideNav` + `AppSurface`. The page scrolls inside `AppSurface`.

| ID | Rule |
|---|---|
| L-1 | In a browser, do not show the window buttons (`TitleBarRightControls`). They report a press only. The host (Tauri, Electron) does the action. |
| L-2 | `TitleBarLeftControls globalNav` toggles the `SideNav`. Put the logo (32 px square), the app name, and the search entry (Ctrl+K) in the title bar. |
| L-3 | `SideNav` owns no router. Set `href` and `active` from the current route. A Moderator can show or hide each link (SET-03) and add custom pages (SET-04). |
| L-4 | `AppWindow` clips overflow. Put a long page inside `AppSurface`, not inside a transformed container. |
| L-5 | Set `active` on the window that has focus. The default is `false` (inactive shadow). |

Phone: no `AppWindow` frame. Use a top app bar (logo, page title, profile) and the bottom tab bar (Section 5.4).

### 5.3 Page anatomy

| Region | Content | Rules |
|---|---|---|
| Page header | `Breadcrumb` (optional), title (`title3`), status `Badge` (optional), primary action at the right | One primary action. Title in sentence case. |
| Toolbar | `LiteFilter`, search (`AutoSuggestBox`), `SegmentedControl`, secondary actions | Wrap on a phone. Hide filters that have no result. |
| Content | Cards, tables, lists, forms | Reading column ≤ `720px`. Form column ≤ `640px`. Tables take the full width. |
| Feedback | `InfoBar` at the top of the content, under the header | One InfoBar per region. Dismissible when the user read it. |
| Footer actions | Sticky bar on a phone; inline on a desktop | The primary action is at the right (left in RTL). |

### 5.4 Responsive behavior

| Breakpoint | Shell | Grid | Rules |
|---|---|---|---|
| Phone (< 600 px) | Top app bar + bottom tab bar | One column | Hide settings and the command menu (SET-22). Hide a disabled link (SET-21). Sticky footer actions with `env(safe-area-inset-bottom)`. |
| Tablet (600–1023 px) | `SideNav` collapsed (icon rail) | One or two columns | `SideNav floating` for the overlay. |
| Desktop (1024–1439 px) | `SideNav` expanded or collapsed | Two or three columns | — |
| Wide (≥ 1440 px) | `SideNav` expanded | Three panes for the scoring workspace | `01-tokens.md`, Section 5.8 |

Bottom tab bar (phone): Home, Courses, Batches, Programs, You (SET-21). Use a `TabView`-like selection: icon + label, 24 px icon, `caption` text, minimum 44 × 44 px per item. The selected item uses `colorBrandForegroundLink` for the icon and the label (navy in light mode, light tint in dark mode), with no fill.

| ID | Rule |
|---|---|
| L-6 | Every touch target is at least 44 × 44 px. Add invisible padding to a small icon button. |
| L-7 | Input text is 16 px on a phone. This prevents the zoom on iOS. |
| L-8 | Do not put settings or the command menu on a phone (SET-22). |
| L-9 | The content must reflow at 320 CSS px width and at 200 % zoom (WCAG 1.4.10). |

### 5.5 Right-to-left (SET-08, SET-19)

| ID | Rule |
|---|---|
| L-10 | Use CSS logical properties (`margin-inline-start`, `padding-inline`, `inset-inline-start`, `border-inline-start`, `text-align: start`). Do not use `left`, `right`, `margin-left`, `text-align: left`. |
| L-11 | Set `dir` on `<html>`: Auto (from the language), LTR, or RTL. Auto is RTL for Arabic, Persian, Hebrew, and Pashto (SET-19). |
| L-12 | Mirror a directional icon (arrow, back, forward, send). Use the mirrored icon component or `transform: scaleX(-1)` in `[dir='rtl']`. Do not mirror a non-directional icon (check, warning, logo, clock). |
| L-13 | Numbers, times, codes, and URLs stay LTR. Wrap them with `dir="ltr"` and `unicode-bidi: isolate`. |
| L-14 | Test every Phase 1A pattern in RTL. The RTL support of the library is not verified (Section 17). |

### 5.6 Overlays and scrolling

| ID | Rule |
|---|---|
| L-15 | Menus and tooltips do not use a portal. An ancestor with `transform`, `filter`, or `contain` moves or clips them. Use `Portal` inside a scrolling table or a transformed container. |
| L-16 | The library offset of a `Flyout` is 8 px (`offset={8}`, the default). Set `offset={4}` for a menu or a tooltip. Give a tooltip an arrow (`withArrow`). |
| L-17 | The library dialog is `35vw` wide, with a minimum of 320 px. Set a width on `DialogSurface` only when a pattern needs one. The library drawer sizes are 320 / 592 / 940 px and `full`; the default is `small`. Use `medium` for a form on a tablet. |
| L-18 | Open a modal with `DialogTrigger` or `dialog.openDialog()`. The `open` attribute alone gives no backdrop and no focus trap. |
| L-19 | Keep the exam page free of Acrylic, Mica on a phone, and transformed ancestors. The countdown header uses `position: sticky`, not `transform`. |

### 5.7 Key layouts (details in `03-components-layout.md`)

| Layout | Wide | Tablet | Phone |
|---|---|---|---|
| Scoring workspace (SGD-08) | Pane 1: question + guide (360 px). Pane 2: student answer (flex, reading width). Pane 3: scoring + feedback (360 px). | Pane 1 collapses to an `Expander`. Pane 3 is below the answer. | Stacked. Sticky score bar at the bottom. |
| Quiz attempt (QZ-20 to QZ-28) | Sticky header: question n of N, weight, countdown. Question card. Navigator at the right (answered, unanswered, marked). | Navigator below the question. | Navigator as a `Drawer` from the bottom. |
| Question editor | `Table` of questions (position, type, weight, bonus, penalty) + editor pane | Table, editor as a `Drawer` | Table, editor as a full-screen page |
| Teacher queue (ASR-06) | `Table` with filters (quiz, status, time) + bulk selection | Table | `ListView` |
| Gradebook (GRB) | `Table` with sticky header and first column | Table with horizontal scroll | `ListView` per student |
| Assignment (ASR-16) | `Table` with multi-selection + `SplitButton` "Assign to…" | Same | `ListView` with checkboxes |

## 6. Elevation, surfaces, and materials

| Level | Surface | Shadow | Material | Use |
|---|---|---|---|---|
| 0 | Window | none | Mica (desktop), solid (phone) | `AppWindow` |
| 1 | Page | none | Layer | `AppSurface` |
| 2 | Card, input, standard button | `shadow-2` + control border gradient | Layer, alpha fills | `Card appearance="filled"` (radius 7 px), inputs |
| 3 | Tooltip, teaching tip | none in the library (Acrylic + flyout stroke) | Acrylic | `Tooltip`, `TeachingTip` |
| 4 | Flyout, menu | `shadow-16` + flyout stroke | Acrylic | `Flyout`, `Menu` |
| 5 | Drawer | `shadow-64` (the library uses `--fs-shadow-dialog` for drawers) + smoke when modal | Layer | `Drawer` |
| 6 | Dialog | `shadow-64` + smoke | Layer | `Dialog` |

Rules:

| ID | Rule |
|---|---|
| E-1 | A `Card appearance="outlined"` has no shadow and a 1 px `colorNeutralStroke1`. Use it in a dense list. Use `filled` for emphasis. Use `subtle` only inside a card. |
| E-2 | Do not apply a shadow to an input, a tag, a badge, or a table row. |
| E-3 | Acrylic only on flyouts, menus, and popups. Never on a large area. Never during a quiz attempt (performance, NFR-02). |
| E-4 | Windows-style: a control uses the bottom-weighted border gradient (`--fs-elevation-control-border`), not a key shadow. |
| E-5 | Dark mode: elevation is shown with lighter surfaces (alpha white), not darker shadows. The library does this. |

## 7. Shape, strokes, and focus

- Radius: `01-tokens.md`, Section 5.2. Controls 4 px, overlays 7 px, circular for avatar and round buttons. No other radius.
- Strokes: 1 px for all borders. `shape="square"` only for a table cell button that must align to the cell.
- Focus: the Fluent double ring. 2 px `colorStrokeFocusOuter` with a 1 px offset, and the inner stroke on a dark surface. Hyperlink focus is 3 px.

| ID | Rule |
|---|---|
| E-6 | Never remove a focus outline. Never set `outline: none` without a replacement that meets WCAG 2.4.7. |
| E-7 | Focus order follows the reading order. A dialog traps focus and returns it to the trigger on close (native `<dialog>`). |
| E-8 | The text inputs of the library show focus with the accent underline (`colorBrandFocusUnderline`) and the active input fill. |

## 8. Typography

Use the ramp and the font stack in `01-tokens.md`, Section 5.6.

| Role | Style | Weight |
|---|---|---|
| Page title | `title3` (24 / 32) | 600 |
| Dialog title | `title3` | 600 |
| Section heading | `subtitle` (20 / 28) | 600 |
| Card title | `subtitle2` (18 / 24.75) or `body` | 600 |
| Body, UI | `body` (16 / 22) | 400 |
| Dense table cell, secondary text | `body2` (14 / 20) | 400 |
| Label | `caption` (12 / 16.8) or `body2` | 400 (Label component default) |
| Badge, timestamp, meta | `caption` | 400 |
| Essay, question text (reading) | `body` with `--lms-reading-line-height` (1.6) | 400 |
| Code (LSN-10, COD) | `font-monospace`, `body2` | 400 |

Rules:

| ID | Rule |
|---|---|
| E-9 | Sentence case for all UI text. Title case only for a proper name. |
| E-10 | Line length: ≤ 72 characters for reading text. Use `--lms-reading-width`. |
| E-11 | Use tabular numbers for the countdown, scores, weights, and counts in a column (T1 in `01-tokens.md`). |
| E-12 | Do not use `caption2` (10 px) for text that the user must read. |
| E-13 | Font stack: Segoe UI, then the system stack. Do not load a web font for UI text. This keeps the examination page light. |

## 9. Iconography, logo, and imagery

| ID | Rule |
|---|---|
| I-1 | Icons come from `fluentui-icons-svelte`. Import each icon from its own file. Do not import from the package root (Vite prebundle time). |
| I-2 | Style: Regular for controls and navigation (20 px). Filled only for the selected state of a navigation item. |
| I-3 | Sizes: 16 (inline), 20 (control, navigation), 24 (empty state title, bottom tab bar), 32 (page icon), 48 (empty state, illustration). |
| I-4 | An icon-only button must have an accessible name (`aria-label`). Show a `Tooltip` with `relationship="description"`. |
| I-5 | Do not use an emoji as an icon. Do not mix icon sets. |
| I-6 | Logo slots: title bar 32 px square; `SideNav` header 32 px; PWA icon 192 px and 512 px square (SET-23); favicon 32 px. Use the official green-on-white variant on a light surface and white-on-green on the brand navy. |
| I-7 | A Moderator can replace the logo, the brand name, and the favicon (SET-02). Keep the slot sizes. Show a preview before save. |
| I-8 | Course cards can use the "card color" (CRS-02) as a `CardPreview` background. The card color is a selection from the official palette, not a free color picker. |
| I-9 | Empty states: icon 48 px, `subtitle2` title, `body2` explanation, one action. No illustration during an examination. |

Verified icon set for Phase 1A (`fluentui-icons-svelte` 1.2.0, `dist/<Name>Regular.svelte`; the filled variant exists with the same name):

| Need | Icon |
|---|---|
| Navigation | `Home`, `QuestionCircle` (Quizzes), `ClipboardTask` (scoring queue), `PersonSwap` or `PeopleSwap` (answers to assign), `DataHistogram` (gradebook), `BookOpen` (subjects), `People` (users), `ChartMultiple` (reports), `Settings` |
| Actions | `Add`, `Save`, `Delete`, `Edit`, `Search`, `MoreHorizontal`, `ArrowSort`, `ArrowDownload` (export), `ArrowLeft` / `ArrowRight` (previous, next), `ChevronLeft` / `ChevronRight` / `ChevronUp` / `ChevronDown`, `Copy`, `Link`, `Send`, `Filter`, `Dismiss` (close, clear), `ArrowExit` (sign out) |
| Status | `Checkmark`, `CheckmarkCircle` (done), `ErrorCircle` (danger), `Warning` (warning), `Info` (attention), `Clock` (time), `History` (history), `Flag` (marked for review), `Timer`, `Hourglass` |
| Entities | `Person`, `Quiz`, `Poll`, `Clipboard`, `Document`, `Mail`, `Calendar` / `CalendarLtr`, `Video`, `Certificate`, `Key` (provider key), `Shield` |
| AI | `Sparkle` |

## 10. Motion

| ID | Rule |
|---|---|
| M-1 | Use the library durations and curves. `duration-fast` for state changes, `duration-normal` for overlays, `duration-slow` for drawers and pages. |
| M-2 | Honor reduced motion. The provider follows the operating system. The app can call `getFluentUISvelteContext().methods.setReducedMotion(true \| false \| null)`. |
| M-3 | During a quiz attempt: no decorative motion. No skeleton shimmer that loops more than necessary. No confetti for a result. |
| M-4 | Prefer a skeleton to a spinner for a page region. Use `ProgressRing` only for a short, indeterminate action of one control. Use `ProgressBar` for a known duration (upload, save). |
| M-5 | Do not animate the countdown. Change its color token at the thresholds (QZ-22) and add an icon. |

## 11. Interaction states

Every interactive component has these states: Rest, Hover, Pressed, Focus, Disabled, and (for data) Selected. The values are in `01-tokens.md`, Section 3.

| Component | Hover | Pressed | Focus | Disabled | Selected |
|---|---|---|---|---|---|
| `Button` accent | Fill 84 % | Rest fill + text 70 % (85 % black in dark) + stroke on accent | 2 px outline | `--fs-accent-fill-disabled` | — |
| `Button` standard | `--fs-control-fill-secondary` | Rest fill + text secondary + stroke | 2 px outline | `--fs-control-fill-disabled` | — |
| `Button` subtle | `--fs-subtle-fill-secondary` | `--fs-subtle-fill-tertiary` + text tertiary | 2 px outline | No fill | — |
| Text input | `--fs-control-fill-secondary` | — | Active fill + accent underline | `--fs-control-fill-disabled` | — |
| Text input, invalid | — | — | Underline `--fs-system-critical` | — | — |
| List item, table row, `SideNavItem` | `--fs-subtle-fill-secondary` | `--fs-subtle-fill-tertiary` | 2 px outline | Text disabled | `--lms-brand-tint` + accent indicator bar |

Rules:

| ID | Rule |
|---|---|
| S-1 | Disabled: use `disabled`. Use `disabledFocusable` when a tooltip must explain why the control is disabled. |
| S-2 | Invalid: there is no `invalid` prop. The styles follow `:user-invalid` and `aria-invalid="true"`. Pass `aria-invalid` and `aria-errormessage` for a server error. |
| S-3 | Bound state starts at `null`, not `undefined` (`bind:` to `undefined` throws). |
| S-4 | Each form control has a `Label`. The `required` indicator on the `Label` does not replace the `required` attribute on the field. |
| S-5 | A destructive action (delete draft QST-07, remove student ANL-04, delete user USR-10) needs a confirmation `Dialog` `type="alert"`. The destructive button is `standard` with danger text. The safe button is accent. |
| S-6 | Unsaved changes (SET-17): before a route change or a close, show a dialog "You have unsaved changes." Actions: "Keep editing" (accent), "Discard" (standard, danger text). Do not show this dialog during a quiz attempt; show the autosave state (QZ-27, NFR-03). |

## 12. Accessibility (WCAG 2.1 AA, NFR-10)

| ID | Rule |
|---|---|
| A-1 | Contrast: text ≥ 4.5:1, large text ≥ 3:1, UI components and graphical objects ≥ 3:1. Use only the certified pairs in `01-tokens.md`, Section 8. |
| A-2 | Every function is usable with a keyboard. The library handles arrow keys in lists, menus, tables, and trees through the provider. Do not add a custom key handler that conflicts with Tabspot. |
| A-3 | The command menu (SET-15) opens with Ctrl+K or Cmd+K and closes with Escape. Focus moves to the search field and returns to the trigger. |
| A-4 | Semantic HTML. The library uses native elements (`<dialog>`, `<details>`, `<input>`). Do not replace a native control with a `div`. |
| A-5 | Landmarks: `TitleBar` as banner, `SideNav` as navigation, `AppSurface` as main. One `h1` per page (the page title). |
| A-6 | Language: set `lang` on `<html>` from the user language (SET-09). Translate the UI strings (SET-20). Do not translate the course content. |
| A-7 | Timing (QZ-20 to QZ-26): show the rules, the duration, and the end time before the start. Show the countdown as text, not only as a bar. Extra time (QZ-59) is available to staff. |
| A-8 | Errors: text, not color only. A validation summary at the top of a long form, with a link to each field. |
| A-9 | Tables: a `TableHeader`, a caption or `aria-label`, and no overridden roles on the parts. |
| A-10 | Tooltips: `relationship="label"` only when the target has no name. Use `relationship="description"` for an icon button that has `aria-label`. |
| A-11 | Zoom to 200 % and reflow to 320 CSS px without loss of content or function (WCAG 1.4.10). |
| A-12 | Target size on a touch screen: ≥ 44 × 44 px (L-6). |
| A-13 | Motion: honor `prefers-reduced-motion` (M-2). |
| A-14 | Camera consent before proctoring (NFR-08), with a plain-language dialog. Later phase. |

## 13. Content and voice

| ID | Rule |
|---|---|
| X-1 | Labels are short verbs: "Save", "Publish quiz", "Assign to assessor". No exclamation mark. No all capitals. |
| X-2 | Error message = what happened + what to do. Example: "The close time must be after the open time. Change the close time." |
| X-3 | Confirmation dialog: a title that names the action, one sentence on the result, the action verbs as buttons. |
| X-4 | Date and time: always show the time zone (QZ-50, BAT-03). Example: "30 Dec 2026, 09:30 (UTC+7)". |
| X-5 | Score: show the percentage and the weight. Example: "Essay 1 — weight 3 — 4 of 5 (80 %)". Never show a score to a student before release (REL-04). |
| X-6 | Tell the student: "Do not write your name or student ID in your answer." (AIF-19) Show this in the essay answer editor. |
| X-7 | AI text and assessor text are visually different (FBK-04). Assessor feedback: `Card` filled, `colorBrandBackground2` tint, title "Assessor feedback". AI feedback: `Card` outlined, `Badge` "AI" (outline), title "AI suggestion", footnote "AI text is a suggestion. It is not a score." (AIF-06). |
| X-8 | Students see AI feedback only after release (FBK-05). Students never see the scoring guide (SGD-13, D-15). The server refuses; the UI must also not request it. |
| X-9 | Before the release of AI feedback, show a warning dialog (AIF-16). For a file, image, or audio answer, show "AI feedback not available" (AIF-15). |
| X-10 | AI provider keys: show the field once, then never again (AIF-02). After save, show "Key set" with no characters. |
| X-11 | Students do not see the assessor name by default (TRC-07). When `show_assessor_name` is on, show a `Persona` in the feedback card. |
| X-12 | Languages: Bahasa Indonesia and English at minimum. UI strings in a message file. No hard-coded strings in components. |

## 14. Component architecture rules

When you extract a component from the PRD into `02-components-core.md` or `03-components-layout.md`:

1. **Use the exact export name of the library.** Verified inventory (0.9.2):

| Category | Components |
|---|---|
| Window shell | `AppWindow`, `AppSurface`, `TitleBar`, `TitleBarLeftControls`, `TitleBarRightControls`, `SideNav`, `SideNavItem`, `SideNavBranch`, `TopNav`, `TopNavItem`, `TabView`, `TabViewTab`, `Breadcrumb`, `BreadcrumbItem` |
| Actions | `Button`, `SplitButton`, `PillButton`, `Hyperlink`, `Label`, `Rating` |
| Inputs | `TextBox`, `Textarea`, `NumberBox`, `Dropdown`, `DropdownOption`, `DropdownSelect`, `AutoSuggestBox`, `AutoSuggestBoxOption`, `DatePicker`, `CalendarDatePicker`, `TimePicker`, `CalendarView`, `Checkbox`, `RadioButton`, `ToggleSwitch`, `SegmentedControl`, `Slider`, `TagPicker`, `TagPickerOption`, `FileUploader`, `ColorPicker` |
| Data and surfaces | `Card`, `CardHeader`, `CardFooter`, `CardPreview`, `Expander`, `Divider`, `Table`, `TableHeader`, `TableHeaderCell`, `TableBody`, `TableRow`, `TableCell`, `TableSelectionCell`, `TableCellLayout`, `ListView`, `ListViewItem`, `ItemsView`, `TreeView`, `Tag`, `TagGroup`, `FlipView`, `PipsPager`, `ScrollBar` |
| Feedback | `InfoBar`, `Badge`, `BadgeIcon`, `Avatar`, `AvatarGroup`, `Persona`, `ProgressBar`, `ProgressRing`, `Skeleton`, `MediaPlayer` |
| Overlays | `Dialog`, `DialogTrigger`, `DialogSurface`, `DialogTitle`, `DialogContent`, `DialogActions`, `Drawer`, `DrawerHeader`, `DrawerBody`, `DrawerFooter`, `Flyout`, `Menu`, `MenuTrigger`, `MenuPopover`, `MenuList`, `MenuItem`, `MenuItemCheckbox`, `MenuItemRadio`, `MenuItemSwitch`, `MenuDivider`, `MenuGroup`, `MenuCommandBar`, `ContextMenuTrigger`, `Tooltip`, `TeachingTip`, `TeachingTipHeader`, `Portal` |

2. **Read the library docs before you write a spec.** The installed package ships a guide per component: `node_modules/fluentui-svelte/dist/components/<folder>/docs/llms.md`. Online: `https://fluentui-svelte.dev/docs/components/<folder>.md`, the global guide `https://fluentui-svelte.dev/docs/llms.md`, and the full text `https://fluentui-svelte.dev/llms-full.txt`. The agent skill: `npx skills add JLAcostaEC/fluentui-svelte --skill fluentui-svelte`. Do not copy props from Fluent UI React or WinUI.
3. **Token binding only.** Every color, radius, stroke, shadow, spacing, and duration in a component spec must reference a token from `01-tokens.md`.
4. **States and slots.** Every spec lists: props (from the guide), states (Section 11), sizes, content slots (icon, label, description, media, actions), and the PRD requirement IDs that it serves.
5. **Patterns before pages.** `03-components-layout.md` defines patterns (scoring workspace, quiz attempt, teacher queue, gradebook, assignment). Pages compose patterns.
6. **Phase 1A first.** Give priority to the components that the essay examination needs: shell, `Table`, `ListView`, text inputs, `DatePicker`, `TimePicker`, `Dropdown`, `Checkbox`, `RadioButton`, `ToggleSwitch`, `SegmentedControl`, `Button`, `SplitButton`, `Dialog`, `Flyout`, `Menu`, `Tooltip`, `InfoBar`, `Badge`, `Tag`, `Persona`, `ProgressBar`, `Skeleton`, `Expander`, `Card`, `Breadcrumb`.

## 15. `pen.dev` conversion rules

| ID | Rule |
|---|---|
| P-1 | Build all tokens in `01-tokens.md` as `pen.dev` variables in `design-system.lib.pen`, with the theme axis `mode` = `light` (default) and `dark`, before you draw a component. Use the names and the values of `01-tokens.md`, Section 7. The file has 169 variables (done 30 December 2026). |
| P-2 | Bind every fill, stroke, effect, and text style to a variable. A component in the `.pen` file contains no raw hex value. |
| P-3 | Create one component set for each library component. Variant axes in this order: `size` (S, M, L) → `appearance` (accent, standard, subtle; filled, outlined, subtle) → `state` (Rest, Hover, Pressed, Focus, Disabled, Selected). Name: `Button/M/Accent/Rest`. |
| P-4 | Draw each component on a page surface frame. Toggle the mode to check Light and Dark. The dark accent control is a light tint with black text (D-3). |
| P-5 | Use auto-layout with `space-*` tokens. Use constraints for the responsive behavior (Section 5.4). |
| P-6 | Icons: import the SVG from `fluentui-icons-svelte` (Regular, 20 px). Do not redraw an icon. |
| P-7 | Logo: a locked component with two variants (green-on-white, white-on-green) and a clear-space frame from the brand guide. |
| P-8 | Pages in the `.pen` file: `Tokens`, `Components/Core`, `Components/Layout`, `Patterns/Phase 1A`, `Templates`. |
| P-9 | Text styles bind to the type ramp (`01-tokens.md`, Section 5.6). Use the library font stack. |
| P-10 | The `.pen` file is the visual source of truth for layout and states. `01-tokens.md` and `megalith.css` are the source of truth for values. If they disagree, the token file wins. Correct the `.pen` file. |
| P-11 | The `.pen` file is encrypted. Open and change it only with the Pencil app or the Pencil tools. Never read or write it as text. |

## 16. Deviations from Fluent 2 for web (and why)

| Topic | Fluent 2 web | This system | Reason |
|---|---|---|---|
| Brand ramp | 16 steps (`brand10` to `brand160`) | 7 accent slots | The library reads 7 variables. A 16-step ramp is not implementable. |
| Accent hover and pressed | Darker steps (`brand70`, `brand40`) | Alpha of the fill (Windows style) | The library draws the states with alpha. The design agrees with the library. |
| Dark accent fill | `brand80`, white text | Light tint `#ACBCFB`, black text | WCAG AA. A navy fill cannot pass on a dark surface (`01-tokens.md`, Section 8). |
| Overlay radius | 8 px | 7 px | Library default `--fs-control-overlay-border-radius`. |
| Button text size | 14 px | 16 px (medium) | Library default `--fs-body-font-size`. |
| Dialog width | 320 / 448 / 640 / 960 px | `35vw`, minimum 320 px | Library default on `DialogSurface`. |
| Drawer width | 320 / 480 / 640 px | 320 / 592 / 940 px, `full` | Library `size` presets. |
| Badge colors | `information` means accent | `information` is grey (neutral); `attention` is the accent | The names of the library differ from the meaning (02, Section 3.2). |
| Tertiary text | `grey38` | `#707070` (override) | Library default is 3.32:1. NFR-10 requires 4.5:1. |
| Brand typography | Segoe UI | Library stack (Segoe UI first) | The brand guide fonts do not apply (BR-4). |

## 17. Risks, decisions, and open questions

### 17.1 Risks

| ID | Risk | Effect | Action |
|---|---|---|---|
| R-1 | The library styles depend on CSS that only Chromium ships fully (`field-sizing`, unprefixed `mask`, `backdrop-filter`). The README says: in Firefox and Safari some styles do not render correctly. | The installed phone app (SET-12) on iOS uses WebKit. Visual defects on iPhone. | Test the Phase 1A patterns on iOS Safari and Firefox before I5. Add `-webkit-mask` and `-webkit-backdrop-filter` in `megalith.css` if necessary. Budget a fallback for `Textarea` auto-grow. |
| R-2 | RTL support of the library is not verified. | Defects for Arabic, Persian, Hebrew, Pashto (SET-19). | Test in I0 with a Persian locale. Record the defects. |
| R-3 | Undocumented components are in the 0.x phase. Their API can change. | Rework after an upgrade. | Use documented components in Phase 1A. Pin the version. Read the changelog before an upgrade. |
| R-4 | The brand guide gives green as the primary identity color. This system uses blue as primary. | Possible objection from the brand owner. | Decision D-1 below. Get approval before I5. |

### 17.2 Decisions

| ID | Decision | Source |
|---|---|---|
| D-1 | Biru Tua is the primary of the LMS. The brand guide gives blue to Amal Usaha. Green is the secondary. | Product owner; brand guide |
| D-2 | The accent ramp has 7 slots, not 16. | Library API |
| D-3 | Dark accent fill is a light tint with black text. | WCAG AA (measured) |
| D-4 | The library state model (alpha) stays. No override for hover and pressed. | Minimum divergence from the library |
| D-5 | The overlay radius stays at 7 px. | Library default |
| D-6 | Brand typography does not apply. | Product owner |
| D-7 | `--fs-text-tertiary` is `#707070` in light mode. | NFR-10 |
| D-8 | `--fs-text-on-accent-secondary` is `#000000D9` in dark mode. | NFR-10 |
| D-9 | Status anchors: Success = Hijau, Warning = Kuning Emas, Danger = Merah. | Brand guide |
| D-10 | A neutral status (Draft, Hidden, Submitted) uses `Badge color="information" appearance="tint"`. `information` is the grey badge; `attention` is the accent badge. `--fs-system-neutral` is `#616161` in light mode for AA. | Library `badge.svelte` |

### 17.3 Open questions

| ID | Question | Owner |
|---|---|---|
| Q-1 | Does the brand owner approve blue as the primary of the LMS (D-1)? | Product owner |
| Q-2 | The CSS of the library gives these heights: `Button` small 23 px, medium 36 px, large 43 px; `PillButton` 24 / 32 / 40 / 48 px. Measure the inputs (`TextBox`, `Dropdown`, `DatePicker`, `TimePicker`, `TagPicker`) during the `.pen` build and record them in `02-components-core.md`. | Design |
| Q-3 | Does the library render correctly in RTL for `SideNav`, `Table`, `TopNav`, `Breadcrumb`? | Engineering |
| Q-4 | Closed. `Badge color="information"` is the neutral (grey) badge and `attention` is the accent badge. Both pass AA with the `--fs-system-neutral` override (D-10). | Design |

## 18. Verification checklist

Run this checklist for each component spec and each pattern:

- [ ] Every color, radius, stroke, shadow, spacing, and duration is a token from `01-tokens.md`.
- [ ] Light mode: all text pairs are in the certified list (`01-tokens.md`, Section 8).
- [ ] Dark mode: same check. No `--fs-accent-dark-*` as fill or text.
- [ ] States: Rest, Hover, Pressed, Focus, Disabled (and Selected) are specified and drawn.
- [ ] Keyboard: reachable, operable, focus visible, logical order.
- [ ] Screen reader: name, role, value, description for each control.
- [ ] Phone: 320 px width, 44 × 44 px targets, 16 px input text, sticky actions with safe area.
- [ ] RTL: logical properties, mirrored icons, LTR numbers.
- [ ] Reduced motion: no necessary information in motion.
- [ ] Examination pages: no Acrylic, no decorative motion, no transformed ancestor for overlays.
- [ ] PRD requirement IDs are listed for the component or pattern.

## 19. History

| Version | Change |
|---|---|
| 0.1 | First version. Defines identity, architecture, color rules with LMS status mapping, Fluent 2 layout rules, elevation, type, icons, motion, states, accessibility, content rules, component architecture with the verified library inventory, `pen.dev` rules, deviations, risks, decisions, and open questions. |
| 0.2 | Corrections from the component specs: card radius 7 px; tooltip and teaching tip without shadow; drawer shadow; dialog width and drawer sizes of the library; `Flyout` offset 8 px. `Badge` `information` is the grey badge and `attention` is the accent (D-10). `--fs-system-neutral` override. Verified icon set. Q-2 and Q-4 closed. File map with `02` and `03`. |
