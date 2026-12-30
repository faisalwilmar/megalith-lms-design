# 03 — Layout Components: Window Shell, Navigation, Containers, Data Collections

| Item | Value |
|---|---|
| Version | 0.1 (Draft) |
| Date | 30 December 2026 |
| Source PRD | 1.1 (folder `PRD/`); increments and releases from `05-development-and-release-plan.md` |
| Library | `fluentui-svelte` 0.9.2 (props verified against `docs/llms.md` and the component CSS of the repository) |
| Rules | `DESIGN.md` (layout rules, Section 5), `01-tokens.md` (values), `02-components-core.md` (G-1 to G-11) |
| Writing style | Based on ASD-STE100 |

## 0. How to read this file

Sections 1 to 4 are component specs. Each has: exports, variants, states with `--fs-*` bindings and semantic tokens, PRD use, and rules. Section 5 gives the Phase 1A patterns: a pattern is a composition of components with regions, tokens, behavior, and PRD IDs. Pages are instances of patterns.

Rules G-1 to G-11 of `02-components-core.md`, Section 0, apply. Layout tokens come from `01-tokens.md`, Section 5: `space-*` (`--lms-space-*`), `radius-*`, `shadow-*`, materials (Section 5.5), `breakpoint-*` (Section 5.8).

## 1. Window shell

### 1.1 AppWindow

**Exports:** `AppWindow`. **Purpose:** the frame of the app: a Mica window with a border and the shell shadow of an active or an inactive window.

**Variants:** `width`, `height` (default `'100%'`; a number is pixels), `active` (default false → inactive shadow), `maximized`, `minimized` (reported by the host).

**Tokens:**

| Part | `--fs-*` | Semantic token |
|---|---|---|
| Background (Mica base) | `--fs-solid-background-base` (`#F3F3F3` / `#202020`) | `colorNeutralBackground2` |
| Border | `--fs-control-surface-stroke-default` | `colorNeutralStrokeAccessible` |
| Shadow, active | `--fs-shell-shadow-active` | — |
| Shadow, inactive | `--fs-shell-shadow-inactive` | `shadow-28` |

**Rules:** the window clips overflow. Put a long page inside `AppSurface`, not inside a transformed container (L-4). Set `active` from the window focus (L-5). The window is `100 %` wide and tall; its container needs a height (`100dvh`). On a phone, do not use `AppWindow` (Section 1.4).

**PRD use:** the shell of every page on a desktop and a tablet (I0).

### 1.2 TitleBar

**Exports:** `TitleBar`, `TitleBarLeftControls`, `TitleBarRightControls`. **Purpose:** the top bar: app identity and navigation at the start, a search at the center, the user at the end.

**Variants:** `TitleBar`: snippets `leftControls`, `search`, `rightControls` (all optional); `tall`; `searchMinWidth` (200), `searchMaxWidth` (480); `searchCollapsed` (bindable); `searchLabel` ('Search'); `tabbable` (true); `dragRegionProps` (host only). `TitleBarLeftControls`: `back`, `backDisabled`, `onBack`, `backLabel`; `globalNav` (boolean or snippet), `globalNavExpanded`, `onGlobalNav`, `globalNavLabel`; `appIcon` (image URL, icon component, or snippet), `appIconLabel`, `appName`, `releaseTag`. `TitleBarRightControls`: `hideMinimize`, `hideWindowToggle`, `hideClose`, and the callbacks that report a press.

**Tokens:** text `--fs-text-primary`; buttons transparent; height `--fs-title-bar-height`.

**Recipe (browser):**

```svelte
<TitleBar>
	{#snippet leftControls()}
		<TitleBarLeftControls globalNav appIcon={logoUrl} appName={brandName} />
	{/snippet}
	{#snippet search()}
		<AutoSuggestBox type="search" placeholder="Search (Ctrl+K)" aria-label="Search" />
	{/snippet}
	{#snippet rightControls()}
		<Menu>{/* profile, color mode, sign out */}</Menu>
	{/snippet}
</TitleBar>
```

**Rules:** in a browser, do not show the window buttons (L-1); pass a `rightControls` snippet with the user `Menu` instead. `globalNav` toggles the `SideNav` of the window. The logo slot is 32 px square (I-6); `appIcon` takes the URL of the logo that the Moderator sets (SET-02). `appName` is the brand name (SET-02) and the name of the installed app (SET-23). The search snippet is the entry of the command menu (SET-15, Section 2.4): it opens on click and on Ctrl+K.

**PRD use:** SET-02, SET-15, SET-23, USR-14 (color mode in the user menu), USR-12 (profile link).

### 1.3 AppSurface

**Exports:** `AppSurface`. **Purpose:** the area that holds the page, next to the navigation.

**Variants:** `mode` layer (default) \| mica; `active` (inherits the window state inside `AppWindow`).

**Tokens:**

| Part | `--fs-*` | Semantic token |
|---|---|---|
| Background, layer | `--fs-layer-default` (`--fs-app-surface-background`) | `colorNeutralBackground1` |
| Background, inactive window | `--fs-layer-default` | — |
| Background, mica mode | `--fs-solid-background-tertiary` | `colorNeutralBackground4` |
| Stroke | `--fs-app-surface-stroke` (`--fs-card-stroke-default` or `--fs-control-surface-stroke-default`) | `colorNeutralStroke1` |
| Radius | `--fs-control-overlay-border-radius` (7 px) on the corners next to a `SideNav` | `radius-overlay` |
| Text | `--fs-text-primary` | `colorNeutralForeground1` |

**Rules:** the surface grows to fill the room that the navigation leaves; the page scrolls inside it. Page padding: `space-24` (desktop), `space-16` (tablet), `space-12` (phone). The surface is the `main` landmark (A-5).

### 1.4 Phone shell (app component)

The library has no phone shell. Build it from the tokens; do not style the parts of `AppWindow` for a phone.

| Region | Composition | Tokens | Rules |
|---|---|---|---|
| Top app bar (48 px) | logo 32 px, page title (`subtitle2`), overflow `Menu` button | bg `colorNeutralBackground1`; stroke `colorNeutralStroke1` at the bottom | Sticky. No title bar buttons. |
| Content | the page, one column | — | Scrolls. Padding `space-12`. |
| Bottom tab bar (56 px + safe area) | 5 items: icon 24 px + `caption` label | bg `colorNeutralCardBackground`; stroke `colorNeutralStroke1` at the top; selected item fg `colorBrandForegroundLink`; unselected fg `colorNeutralForeground2` | Home, Courses, Batches, Programs, You (SET-21). Hide a disabled link (SET-21). Minimum 44 × 44 px per item (L-6). `env(safe-area-inset-bottom)`. |
| Sticky action bar | the primary `Button` (accent), full width | bg `colorNeutralCardBackground`; stroke `colorNeutralStroke1` | For Submit (QZ-24), Save score (SGD-08). |

Rules: settings and the command menu are not available on a phone (SET-22, L-8). The installed app uses the brand name and a square logo (SET-23) and `<meta name="theme-color">` (D-5). Keep the nav model of Section 2.1 as the data source: the tab bar shows the items with `tab: true`.

## 2. Navigation

### 2.1 SideNav

**Exports:** `SideNav`, `SideNavItem`, `SideNavBranch`. **Purpose:** the main navigation of the app on a desktop and a tablet.

**Variants:** `SideNav`: `label` ('Main navigation'), `collapsed` (bindable; icon rail), `position` left (default) \| right (it mirrors in RTL), `showToggle` (automatic), `floating` (overlays a positioned parent), `width` (default 200), `closeOnSelect` (true), `onCollapsedChange(event, collapsed)`, `selectedItems` (bindable string[]), `header`, `topContent`, `footerContent`, `footer` (snippet), `listViewProps`. `SideNavItem`: `as` a (default) \| button \| li \| div, `label`, `icon`, plus `ListViewItemProps` (`value`, `active`, `disabled`). `SideNavBranch`: `label`, `icon`, `expanded` (bindable), `onExpandedChange`, `disabled`.

**States and tokens:** items are `ListViewItem` (Section 4.2): rest text `--fs-text-primary`; hover `--fs-subtle-fill-secondary`; pressed `--fs-subtle-fill-tertiary`; selected: indicator bar `--fs-accent-fill-default` (`colorBrandBackground`) + bg `--fs-subtle-fill-tertiary`; disabled `--fs-text-disabled`; focus 2 px `--fs-focus-stroke-outer`. Radius `--fs-control-border-radius`. Width `--fs-side-nav-width`. Floating: bg `--fs-acrylic-background-default`, stroke `--fs-control-surface-stroke-flyout`, shadow `--fs-shadow-flyout`, radius `--fs-control-overlay-border-radius`.

**Navigation model (data, not markup):** the shell reads a list of items. A Moderator shows or hides each item (SET-03) and adds custom pages (SET-04).

| Field | Values |
|---|---|
| `id`, `label`, `href`, `icon` | — |
| `roles` | guest, student, course-creator, evaluator, moderator, admin (PRD Section 5) |
| `visible` | Moderator switch (SET-03) |
| `tab` | true for the phone tab bar (SET-21) |
| `parent` | for an item inside a `SideNavBranch` |

**Phase 1A items (proposal, see Q-5):**

| Order | Item | Icon (Regular) | Roles | Notes |
|---|---|---|---|---|
| 1 | Home | `HomeRegular` | all | Student: my quizzes. Teacher: my queue. |
| 2 | Quizzes | `QuestionCircleRegular` | course-creator, evaluator, moderator | `SideNavBranch`: My quizzes, All quizzes (Moderator) |
| 3 | Scoring queue | `ClipboardTaskRegular` | teachers | ASR-06 |
| 4 | Answers to assign | `PeopleSwapRegular` | moderator | ASR-16; shows a `Badge` count (ASR-17) |
| 5 | Gradebook | `DataHistogramRegular` | all (GRB-01 to GRB-03) | — |
| 6 | Subjects | `BookOpenRegular` | moderator | SUB-01 |
| 7 | Users | `PeopleRegular` | moderator | USR-08 to USR-11 |
| 8 | Reports | `ChartMultipleRegular` | moderator | GRB-05, later ANL |
| — | Settings (`footer`) | `SettingsRegular` | moderator, admin | `SideNavBranch`: General, AI providers (admin, AIF-01), Email (NTF-03), Appearance (SET-02), Navigation (SET-03), Help (SET-25) |
| Later phases | Courses, Batches, Programs, Jobs, Certificates | — | — | CRS, BAT, PGM, JOB, CER |

**Rules:** `SideNav` owns no router: set `href` and `active` from the current route (L-3). On a tablet, `collapsed` (icon rail) with `tooltip` labels. `closeOnSelect` for the floating nav. The footer holds Settings and the color mode (USR-14). Icon names in the table are verified against `fluentui-icons-svelte` 1.2.0 (`dist/<Name>Regular.svelte`).

### 2.2 TopNav

**Exports:** `TopNav`, `TopNavItem`. **Purpose:** section navigation inside one page (one selection from a row).

**Variants:** `TopNav`: `selectedValue` (bindable), `onTabSelect(event, value)`, `appearance` transparent (default) \| subtle \| subtle-circular \| filled-circular, `size` small \| medium (default) \| large, `vertical`, `disabled`, `selectTabOnFocus`, `reserveSelectedTabSpace` (true). `TopNavItem`: `as` button (default) \| a, `value`, `icon`, `disabled`.

**States and tokens:**

| State | fg `--fs-*` | Fill `--fs-*` | Indicator |
|---|---|---|---|
| Rest | `--fs-text-secondary` | none (transparent) | — |
| Hover | `--fs-text-primary` | `--fs-subtle-fill-secondary` (subtle, filled-circular) | hover line `--fs-control-strong-stroke-disabled` |
| Pressed | `--fs-text-secondary` | `--fs-subtle-fill-tertiary` | — |
| Selected | `--fs-text-primary` (semibold) | `--fs-subtle-fill-secondary` (filled-circular) | bar 3 px `--fs-accent-fill-default` (`colorBrandBackground`); pill `--fs-system-attention-bg` + `--fs-system-attention-text` (subtle-circular) |
| Disabled | `--fs-text-disabled` | — | — |
| Focus | 2 px outline `--fs-focus-stroke-outer` | | |

Text `--fs-body2-*` (14 px). Radius `--fs-control-border-radius`. Transition `--fs-fast-duration` `--fs-point-to-point`.

**PRD use:** quiz editor sections (Settings, Questions, Weights, Guide and policy, Results); course views Overview, Dashboard, Content editor, Settings (CRS-11); batch tabs Overview, Dashboard, Classes, Announcements, Discussions, Settings (BAT-30); settings sub-panels.

**Rules:** each section has its own URL (SET-16): `TopNavItem as="a" href`. Give the strip `aria-label`; the panel has `role="tabpanel"`. On a phone, the strip scrolls horizontally under the page header.

### 2.3 Breadcrumb

**Exports:** `Breadcrumb`, `BreadcrumbItem`, `BreadcrumbButton`, `BreadcrumbDivider`. **Purpose:** where the page is in the hierarchy.

**Variants:** `Breadcrumb`: `size` small \| medium (default) \| large, `focusMode` tab (default) \| arrow. `BreadcrumbButton`: `as` button \| a, `icon`, `iconPosition`, `current`, `disabled`, `disabledFocusable`. `BreadcrumbItem`, `BreadcrumbDivider`: layout parts.

**States and tokens:** button fg `--fs-text-secondary`; hover `--fs-subtle-fill-secondary` + `--fs-text-primary`; pressed `--fs-subtle-fill-tertiary` + `--fs-text-secondary`; current `--fs-text-primary` (semibold, `aria-current="page"`); disabled `--fs-text-disabled`; focus 2 px `--fs-focus-stroke-outer`. Radius 4 px. Dividers are decorative and hidden from assistive technology.

**PRD use:** every page under Settings (SET-16), the scoring workspace (Quizzes › quiz › Scoring), the quiz editor, a course and a batch page.

**Rules:** the last step is the page. Three levels maximum; collapse the middle levels into an overflow `Menu` (the app wires it). The landmark is named `Breadcrumb`; give `aria-label` when a page has two trails.

### 2.4 Command menu (app component, SET-15)

Opens with Ctrl+K or Cmd+K, and from the search of the title bar.

| Part | Component | Tokens | Behavior |
|---|---|---|---|
| Surface | `Flyout floating reference={anchor} placement="bottom-start" offset={4}` | `colorNeutralBackgroundFlyout`, `shadow-16`, flyout stroke, `radius-overlay` | Width 480 px, max 60 vh. Top-center under the title bar. |
| Input | `AutoSuggestBox type="search" openOnFocus` | Section 2.0 of `02` | Placeholder "Search pages, quizzes, students, actions". |
| Results | `AutoSuggestBoxOption` in groups: Pages, Actions, Quizzes, Students (teachers and Moderators only) | `ListViewItem` states | Enter opens; arrow keys move; Escape closes. |
| Footer | `caption` with the key hints | `colorNeutralForeground3` | "↑↓ move · Enter open · Esc close" |

Rules: no result → `notFoundText` "No result for '{query}'". Actions include: New quiz, Open scoring queue, Switch color mode (USR-14). Not on a phone (SET-22). Focus returns to the trigger (A-3). Students do not see users in the results (NFR-05 on the server too).

### 2.5 TabView — not used

`TabView` is a strip of closable document tabs. The PRD has no document tabs. Section navigation uses `TopNav` (DESIGN.md Section 5.7, 03 Section 9).

## 3. Containers

### 3.1 Card

**Exports:** `Card`, `CardHeader`, `CardFooter`, `CardPreview`. **Purpose:** content and actions on one topic.

**Variants:** `Card`: `as` div \| article \| section \| a, `orientation` horizontal (default) \| vertical, `appearance` filled (default) \| outlined \| subtle, `selectable`, `showFloatingAction`, `selected` (bindable), `disabled`, `onSelectionChange(id, selected)`. `CardHeader`: `title`, `image`, `description`, `action`. `CardFooter`: `action` (snippet with the buttons). `CardPreview`: `logoSrc`, `logoAlt`, media (children).

**States and tokens:**

| Appearance | State | bg `--fs-*` | Shadow `--fs-*` | Stroke `--fs-*` |
|---|---|---|---|---|
| filled | Rest | `--fs-card-background-default` (`colorNeutralCardBackground`) | `--fs-shadow-card` (`shadow-2`) | — |
| filled | Hover | same | `--fs-shadow-card-hover` (`shadow-4`) | — |
| filled | Pressed (actionable) | `--fs-card-background-tertiary` | — | `--fs-control-surface-stroke-default`; text `--fs-text-secondary` |
| outlined | Rest | — | none | `--fs-control-stroke-default` (`colorNeutralStroke1`) |
| outlined | Hover | — | none | `--fs-control-stroke-secondary` |
| subtle | Rest / Hover / Pressed | transparent / `--fs-subtle-fill-secondary` / `--fs-subtle-fill-tertiary` | none | text `--fs-text-tertiary` when pressed |
| all | Disabled (filled) | `--fs-control-fill-disabled` | — | `--fs-control-stroke-secondary`; text `--fs-text-disabled` |
| all | Focus | 2 px outline `--fs-focus-stroke-outer` | | |

Radius `--fs-control-overlay-border-radius` (7 px). Text `--fs-text-primary`. Transition `--fs-fast-duration` `--fs-point-to-point`.

**Rules:** `CardPreview`, `CardHeader`, `CardFooter` throw outside a `Card`. Rejected at runtime: `showFloatingAction` without `selectable`; `selected` without `selectable`; `as="a"` with `selectable`; an `action` inside a selectable card. Padding `space-16`. Use `filled` for emphasis (quiz rules, student answer), `outlined` in a dense list, `subtle` only inside a card (E-1).

**PRD use:** quiz rules before the start (QZ-20), the panes of the scoring workspace (SGD-08), feedback cards (FBK-04), the result summary (QZ-28), settings sections, the course card with `CardPreview` (CRS-02, Phase 1B).

### 3.2 Expander

**Exports:** `Expander`. **Purpose:** a header with collapsible content (native `<details>`).

**Variants:** `header`, `description`, `direction` down (default) \| up, `justify`, `disabled`, `animation` (duration, easing; reduced motion honored), `expanded` (bindable), `Icon`.

**States and tokens:** bg `--fs-card-background-default`; hover `--fs-card-background-secondary`; stroke `--fs-card-stroke-default`; radius `--fs-control-border-radius` (4 px); title `--fs-text-primary`; description `--fs-text-secondary`; focus 2 px `--fs-focus-stroke-outer`; disabled `--fs-text-disabled`. Animation `--fs-slow-duration` with `--fs-fast-dismiss`.

**PRD use:** the scoring guide on a tablet (SGD-08), the history of a score (TRC-03), the history of extra time (QZ-61), a question in the student result (QZ-28), settings sections on a phone.

### 3.3 Divider

**Exports:** `Divider`. **Purpose:** a separator, with an optional label.

**Variants:** `as` div \| hr \| span, `vertical`, `alignContent` start \| center \| end, `inset`, `appearance` accent \| standard \| subtle \| default (default). Label: children.

**Tokens:** default and subtle line `--fs-control-stroke-secondary` (`colorNeutralStroke2`); standard `--fs-control-strong-stroke-default` (`colorNeutralStrokeAccessible`); accent line `--fs-accent-fill-default` with label `--fs-accent-text-primary`; disabled line `--fs-control-strong-stroke-disabled`; label `--fs-text-secondary` (default) or `--fs-text-primary`.

**PRD use:** between the question and the guide in pane 1 (label "Scoring guide"), between sections of a form, between list rows when `noRowBorders` is set.

**Rules:** prefer space to a line (Fluent 2). Use a `Divider` with a label where space is not enough.

### 3.4 Drawer

**Exports:** `Drawer`, `DrawerHeader`, `DrawerBody`, `DrawerFooter`. **Purpose:** a panel from an edge for a task that adds to the page.

**Variants:** `Drawer`: `type` modal (default) \| non-modal \| alert \| inline, `position` start (default) \| end \| top \| bottom (start and end follow the text direction), `size` small (320 px, default) \| medium (592 px) \| large (940 px) \| full \| a CSS length, `floating`, `hideBackdrop`, `resizable`, `resizeLabel`, `open` (bindable), `onOpenChange`, `onBeforeClose(reason)` (return `false` to keep it open; `reason` = escape \| backdrop \| close-button \| parent). `DrawerHeader`: `title`, `headingLevel` (2), `action`, `hideCloseButton`, `closeLabel`. `DrawerBody`. `DrawerFooter` (the buttons).

**Tokens:**

| Part | `--fs-*` | Semantic token |
|---|---|---|
| Background | `--fs-layer-alt` | `colorNeutralBackground1` |
| Stroke | `--fs-control-surface-stroke-flyout` | `colorNeutralStroke1` |
| Radius (floating) | `--fs-control-overlay-border-radius` | `radius-overlay` |
| Shadow (overlay) | `--fs-shadow-dialog` | `shadow-64` |
| Backdrop (modal) | `--fs-smoke-background-default` | `colorNeutralBackgroundInverted` |
| Footer line | `--fs-divider-stroke-default` | `colorNeutralDividerStroke` |
| Resize handle | `--fs-control-strong-stroke-default`; focus `--fs-focus-stroke-outer` | `colorNeutralStrokeAccessible` |
| Text | `--fs-text-primary` | `colorNeutralForeground1` |
| Motion | `--fs-normal-duration`, `--fs-soft-dismiss`, `--fs-fast-dismiss`; 0 ms in reduced motion | `duration-normal` |

**PRD use:** the question editor on a tablet (size `medium`) and on a phone (`full`); the question navigator on a phone during an attempt (position `bottom`); the row actions on a phone (position `bottom`); the subject assignment form (size `small`).

**Rules:** `onBeforeClose` returns `false` when the form has unsaved changes, then the app shows the unsaved-changes `Dialog` (SET-17, S-6). A `Drawer` is native `<dialog>`; it needs no `Portal`. Body padding `space-16`; footer buttons at the end (primary at the right, left in RTL).

### 3.5 MediaPlayer (later phase)

**Exports:** `MediaPlayer`, `MediaPlayerButton`. **Purpose:** a video player with Fluent controls: seek, volume, subtitles, playback speed, full screen, picture in picture.

**PRD use:** lesson video (LSN-03), video with quizzes (LSN-08), audio with a speed control (LSN-04: verify that the player accepts an audio file; if not, use a native `<audio>` with the same transport tokens).

**Rules:** tokens follow the library component; verify them in the `.pen` build of R5. Never in an examination page.

## 4. Data collections

### 4.1 Table

**Exports:** `Table`, `TableHeader`, `TableHeaderCell`, `TableBody`, `TableRow`, `TableCell`, `TableSelectionCell`, `TableCellLayout`, `TableCellActions`. **Purpose:** two-dimensional data. The parts are primitives; sorting, selection, and data are the work of the app.

**Variants:** `Table`: `size` extra-small \| small \| medium (default), `sortable`, `resizableColumns`, `columnWidths` (bindable), `columnSizing`, `onColumnResize`, `noRowBorders`, `enableTabspot` (arrow keys between cells, grid pattern), `virtualizer` (windowed rows), `noNativeElements`, `as` table \| div. `TableHeaderCell`: `sortable`, `sortDirection` ascending \| descending, `sortIcon`, `aside` (a filter after the label), `focusMode`, `resizable`, `resizeLabel`. `TableRow`: `appearance` none (default) \| brand \| neutral. `TableCell`: `rowHeader` (the first column as a header), `focusMode`. `TableSelectionCell`: `type` checkbox \| radio, `checked` boolean \| 'mixed', `subtle`, `invisible`, `checkboxProps`, `radioProps`. `TableCellLayout`: `media`, `description`, `appearance` 'primary', `truncate`. `TableCellActions`: `visible`.

**States and tokens:**

| Part | State | `--fs-*` | Semantic token |
|---|---|---|---|
| Row | Rest | text `--fs-text-primary`; border-bottom `--fs-table-row-border` | `colorNeutralForeground1`, `colorNeutralDividerStroke` |
| Row | Hover, focus within | bg `--fs-subtle-fill-secondary` | `colorSubtleBackgroundHover` |
| Row | Selected (`appearance="brand"`) | bg = accent at 12 % (`color-mix` of `--fs-accent-fill-default`) | `colorBrandBackground2` (library value; do not override) |
| Row | Neutral (`appearance="neutral"`) | bg `--fs-subtle-fill-tertiary` | `colorSubtleBackgroundPressed` |
| Cell | Focus | 2 px `--fs-focus-stroke-outer` | `colorStrokeFocusOuter` |
| Header cell | Sort button focus | `--fs-focus-stroke-outer` | — |
| Header cell | Resize handle, focus | `--fs-accent-fill-default` | `colorBrandBackground` |
| Selection cell | Checkbox | as `Checkbox` (02, Section 2.12) | — |

Secondary text in a cell: `--fs-text-secondary`. Radius of the selection cell: `--fs-control-inner-border-radius`. Transition `--fs-fast-duration`.

**Column recipes:**

| Content | Use | Tokens |
|---|---|---|
| Person | `TableCellLayout media={<Avatar size={24} />}` or `Persona size={24}` with `secondaryText` = email | 02, Section 3.7 |
| Status | `Badge appearance="tint" size={24} shape="rounded"` with icon; neutral (Draft, Hidden, Submitted) = `color="information"`; accent = `color="attention"` | 02, Section 3.2 |
| Score, percent, weight | right-aligned text with tabular numbers (T1) | `colorNeutralForeground1` |
| Long text (essay preview) | `TableCellLayout truncate` + `Tooltip` with the full text | 02, Section 4.1 |
| Actions | `TableCellActions` with a `Button appearance="subtle" icon={MoreHorizontalRegular} aria-label="Actions"` + `Menu` inside a `Portal` | 02, Sections 4.3, 4.6 |
| Selection | `TableSelectionCell` (first column) | — |

**Rules:** always include a `TableHeader`. Point `aria-labelledby` at the heading before the table, or give `aria-label`. Set a `min-width` so that the table reads at high zoom (A-11). Do not override the roles of the parts. Sticky header: a class on `TableHeader` with `position: sticky; top: 0` and the bg `colorNeutralCardBackground`. More than 200 rows: pass a `virtualizer` (gradebook, NFR-01). On a phone, replace the table with a `ListView` of cards (Section 7).

**PRD use:** teacher queue (ASR-06), answers to assign (ASR-16), gradebook (GRB), submissions (QZ-41), users (USR-09), subjects and teachers (SUB-02), question list (WGT), history records (TRC-03, QZ-61), AI providers (AIF-01), email accounts (NTF-03), students of a course or batch (ANL-03, Phase 1B).

### 4.2 ListView

**Exports:** `ListView`, `ListViewItem`, `ListViewItemBranch`. **Purpose:** a vertical set of items with focus, selection, and keyboard navigation.

**Variants:** `ListView`: `selectionMode` none (default) \| single \| multiselect \| extended, `navigationMode` items \| composite, `toggleOnClick`, `selectedItems` (bindable string[]), `onSelectionChange(event, selectedItems)`, `shape` rounded (default), `as` ul \| ol \| div, `role`. `ListViewItem`: `as` li (default) \| a \| button \| div, `value`, `active`, `disabled`, `checkmark` (CheckboxProps when the list has checkboxes), `onAction(event, value)`. `ListViewItemBranch`: `label`, `icon`, `expanded` (bindable), `onExpandedChange`, `disabled`.

**States and tokens:**

| State | bg `--fs-*` | fg `--fs-*` | Other |
|---|---|---|---|
| Rest | `--fs-subtle-fill-transparent` | `--fs-text-primary` | radius 4 px; text `body2` 14 px |
| Hover | `--fs-subtle-fill-secondary` | same | — |
| Pressed, active | `--fs-subtle-fill-tertiary` | `--fs-text-tertiary` | — |
| Selected | `--fs-subtle-fill-tertiary` | `--fs-text-primary` | indicator bar `--fs-accent-fill-default` (`colorBrandBackground`) |
| Disabled | transparent | `--fs-text-disabled` | — |
| Focus | 2 px outline `--fs-focus-stroke-outer` | | |

Indicator transition: `--fs-normal-duration` with `--fs-fast-dismiss`.

**Content of an item:** `media` (an `Avatar` 32 px), main text, secondary text (`--fs-text-secondary`), a trailing `Badge` or a `Button appearance="subtle"`.

**PRD use:** the teacher queue on a phone, the gradebook for a student (GRB-03), the history records (TRC-03, QZ-61), the setup checklist (SET-13), the suggestion lists of `AutoSuggestBox` and `Dropdown` (through `listViewProps`), the options of the command menu.

**Rules:** `navigationMode="composite"` for a queue (one tab stop, arrow keys) and `'items'` for a short list. Give the list an `aria-label`.

### 4.3 ItemsView

**Exports:** `ItemsView`, `ItemsViewItem`. **Purpose:** a collection as a stack, a grid, or lines, with selection.

**Variants:** `ItemsView`: `layout` stack (default) \| grid \| flow, `orientation`, `spacing` (4), `minItemWidth` (160), `lineHeight` (160), `selectionMode` none \| single \| multiselect \| extended, `showCheckboxes`, `selectedItems` (bindable), `onSelectionChange`, `onItemInvoke(event, value)`. `ItemsViewItem`: `value`, `disabled`; content: a `Card`.

**States and tokens (item):** rest no border; hover border `--fs-control-strong-stroke-default` (`colorNeutralStrokeAccessible`); pressed border `--fs-control-strong-stroke-disabled` + bg `--fs-subtle-fill-tertiary`; selected border `--fs-accent-fill-default` (`colorBrandBackground`) + inner `--fs-focus-stroke-inner`; focus 2 px `--fs-focus-stroke-outer`; checkbox bg `--fs-control-on-image-fill-default`. Radius `--fs-control-border-radius`. Gap `--fs-items-view-spacing` = `space-4`.

**PRD use (Phase 1B and later):** the course catalog as a grid of `Card` with `CardPreview` (CRS-02), the batch list (BAT-30), with `LiteFilter` by category (SET-11). Later: programs (PGM-03), job listings (JOB-01).

**Rules:** `minItemWidth` 240 px for a course card. Invoke (double click, Enter) opens the course. Not during Phase 1A.

### 4.4 TreeView

**Exports:** `TreeView`, `TreeViewItem`. **Purpose:** a hierarchy with open branches and checked items.

**Variants:** `TreeView`: `size` small \| medium (default) \| large, `navigationMode` tree \| treegrid, `selectionMode` single \| multiple (default), `openItems` (bindable), `checkedItems` (bindable), `onOpenChange`, `onCheckedChange`, `virtualizer`. `TreeViewItem`: `id`, `type` item \| branch, `value`, `text` (type-ahead), `open`, `checked`.

**States and tokens:** items follow `ListViewItem` (Section 4.2). Focus 2 px `--fs-focus-stroke-outer`.

**PRD use (later, R5):** the course outline: chapters as branches, lessons as items (CRS-12, LSN-01). Phase 1A has no hierarchy.

**Rules:** reordering is the work of the app (buttons "Move up", "Move down" in a `Menu`); the tree reports only open and checked items.

## 5. Phase 1A patterns

### 5.1 Scoring workspace (SGD-08, SGD-09, ASR-05, TRC-08, FBK-01 to FBK-05, AIF-15, AIF-16)

One screen shows the question, the answer, and the guide (SGD-08). Route: `/quizzes/{quiz}/score/{answerId}`.

| Region | Wide (≥ 1440 px) | Tablet | Phone |
|---|---|---|---|
| Header (sticky, 48 px) | `Breadcrumb` (Quizzes › {quiz} › Scoring); title "Score answer"; `Badge` answer status; "Answer {n} of {m}" (`caption`, tabular); buttons Previous, Next (subtle), Save score (accent, "Save and next" with shortcut Ctrl+Enter) | Same, buttons collapse to icons | Top app bar; actions in the sticky action bar |
| Pane 1: question and guide (360 px, scrolls) | `Card appearance="filled"`: "Question {n} · weight {w}" (`subtitle2`); question body (`body`, `--lms-reading-line-height`); `Divider` with label "Scoring guide"; the guide control (below); score "4 of 5 (80 %)" (`caption`, tabular) | Above the answer as an `Expander` "Question and guide", open by default | `Expander`, closed by default |
| Pane 2: student answer (flex, max `--lms-reading-width`) | `Card appearance="filled"`: "Student answer" + "Saved {time}" (`caption`); the text (`body`, 1.6); for a non-text answer, `InfoBar status="information"` "AI feedback not available" (AIF-15); for an empty answer, `InfoBar status="warning"` "Empty answer. Score 0." (SGD-12) | Same | Same |
| Pane 3: scoring and feedback (360 px, scrolls) | Score control; `Card` assessor feedback; `Card` AI suggestion; `Expander` "History ({n})" with a `ListView` of records (who, when, old → new; TRC-03) | Below pane 2 | Below pane 2; Save in the sticky action bar |

Guide control (SGD-03 to SGD-09):

| Guide kind | Control | Rule |
|---|---|---|
| Level | `RadioButton` per level: "{min}–{max}" + description; one selection | A score in the range of the level; the assessor can set the exact score with a `NumberBox` (min, max) when the range has more than one value |
| Additive | `Checkbox` per rule: "+{points}" + description | Score = sum of the selected points |

Save score is disabled until the guide permits a score (SGD-09). An impossible selection shows `InfoBar status="critical"` "Select a score that the guide permits." under the control.

Feedback pane (02, Section 5.4): assessor feedback `Textarea` (FBK-01); AI suggestion card with the AI `Badge`, states: Generating (`ProgressRing` 16), Available, Not available (AIF-15); button "Release AI feedback" (standard) → `Dialog type="alert"` with the warning (AIF-16) and a `Checkbox` "I checked that the text shows no guide text"; the release writes `released_by` and `released_at` (AIF-11 data).

Permission and trace (ASR-05, TRC-08): when the user is not the assigned assessor, the page shows `InfoBar status="critical"` "You are not the assigned assessor of this answer." and no Save button; the server refuses too (ASR-05). After a move by a Moderator, `InfoBar status="attention"` "Moved by a Moderator on {date}. Only the new assessor can change the score." (TRC-08).

Tokens: panes are Cards on `colorNeutralBackground1`; gap `space-16`; pane padding `space-16`; header bg `colorNeutralBackground1` with a `colorNeutralStroke1` bottom line; brand tint `--lms-brand-tint` on the assessor feedback card (X-7). No Acrylic (L-19). Reduced motion (M-3).

### 5.2 Quiz attempt (QZ-20 to QZ-28, QZ-53 to QZ-57, QZ-73, NFR-03)

Route: `/quizzes/{quiz}/attempt/{attemptId}`.

| State | Layout | Components | Tokens |
|---|---|---|---|
| Before the start | One `Card appearance="filled"`, max width `--lms-form-width` | Title (`title3`); a definition list: open time, close time, duration, question count, pass mark, remaining attempts, rules (QZ-20); `InfoBar status="warning"` when the time to the close is less than the duration (QZ-54); `InfoBar status="warning"` "You can start at {time}" before the open time (QZ-52); `Button appearance="accent"` "Start"; later: the proctoring consent `Dialog type="alert"` (NFR-08, PRC) | Card tokens (3.1) |
| In progress | Sticky header (no `transform`, L-19) + question `Card` + navigator | Header: "Question {n} of {N}" (`subtitle2`), weight `Badge appearance="outline"`, countdown text (`body`, tabular, `colorNeutralForeground1` → `colorStatusWarningForeground1` at 25 % → `colorStatusDangerForeground1` at 10 %, with an icon; QZ-21, QZ-22), `ProgressBar` of the time with `status` paused / error at the same thresholds, the autosave indicator (02, Section 5.5). Body: question (`body`, 1.6); the answer control by type: `RadioButton` list (single, QZ-10), `Checkbox` list (multiple, QZ-11), `TextBox` (short text, QZ-12), `Textarea` with the hint AIF-19 (open-ended, QZ-13); explanation when QZ-04 is on (QZ-14). Navigator (right, 240 px; phone: `Drawer position="bottom"`): a grid of 32 px buttons per question: answered = bg `--lms-brand-tint` + text `colorNeutralForeground1`; unanswered = outline `colorNeutralStroke2`; marked for review = icon `colorStatusWarningForeground1` (QZ-23); legend below; "Submit" (accent) | No Acrylic, no SideNav expansion (collapsed rail), no decorative motion (M-3) |
| Submit confirmation | `Dialog type="alert"` | Title "Submit your attempt?"; counts answered, unanswered, marked (QZ-24); actions "Keep working" (standard), "Submit" (accent) | 02, Section 4.4 |
| Time ended | `InfoBar status="information"` | "Time is up. Your saved answers were submitted." (QZ-26, QZ-57) | — |
| Result | `Card` + `Expander` per question | Pass: `InfoBar status="success"`; Fail: `InfoBar status="critical"`; score (`title3`, tabular); correct, wrong, unanswered counts (`caption`); remaining attempts; `Badge color="warning"` "Not final" when the quiz has manual questions and only the automatic part is shown (QZ-73); `InfoBar status="information"` "A teacher will score the open answers." (QZ-48); per question: your answer, correct answer when QZ-71 or release permits (REL-04), assessor feedback (FBK-02) (02, Section 5.4) | Card, Expander tokens |

Rules: a page refresh loads the same attempt; no unsaved-changes dialog (QZ-27, S-6). The countdown uses the server `ends_at`, not the start time of the page (QZ-55). When answers are hidden, the student moves freely (QZ-23); when answers show, one question at a time with no return (QZ-25). Before the result is released and QZ-70 is off, the result page shows `InfoBar status="information"` "Results are not released." (REL-04) and no score. The notification of release (QZ-29) links here.

### 5.3 Quiz editor (I1: QZ-01 to QZ-08, QZ-70, QZ-71, WGT, SGD, ASR-01 to ASR-13, QST-01 to QST-15, REL-01, AIF-03 to AIF-05, TRC-07)

Route: `/quizzes/{id}` with a section in the path (SET-16).

| Region | Components | Rules |
|---|---|---|
| Header | `Breadcrumb` (Quizzes › {quiz}); title; status `Badge` (`information` for Draft and Hidden, `attention` for Finalized, `success` for Published; DESIGN.md Section 4.3); actions by status: Draft: Clone (subtle → `Dialog` "New name" `TextBox`, QST-09), Delete (subtle, danger text → confirmation, QST-07), Finalize (accent → 02, Section 5.2); Finalized: Publish (accent, QST-04), Change times (standard → `Dialog` with `DatePicker`, `TimePicker`, reason; QST-13); Published: Hide (standard → confirmation, QST-05), Change times before the first attempt (QST-13, QST-14); Hidden: Clone, Exclude from gradebook (`ToggleSwitch`, QST-15) | A finalized quiz is read-only: all fields disabled with an `InfoBar status="attention"` "This quiz is finalized. Clone it to make changes." (QST-03, QST-11) |
| Sections | `TopNav`: Settings · Questions · Weights · Guide and policy · Results (published or later) | Each `TopNavItem as="a"`; the panel has `role="tabpanel"` |
| Settings | Form column (`--lms-form-width`): `Label` + `TextBox` name (unique, QZ-01); `DatePicker` + `TimePicker` + time zone (`AutoSuggestBox`) for open and close (QZ-50, X-4); `NumberBox` duration (QZ-03), passing percentage (QZ-01), attempt limit (QZ-02); `Checkbox` random order + `NumberBox` questions to show (QZ-06, QZ-07); `ToggleSwitch` show score automatically, show correct answers automatically (QZ-70, QZ-71), submit at page close (QZ-27, default off); `SegmentedControl` gradebook result: Highest \| Latest (REL-01); `Dropdown` subject, optional (SUB-03); `RadioButton` assessor policy (ASR-02 to ASR-04); `SegmentedControl` assignment mode, only with a subject (ASR-13); `ToggleSwitch` AI feedback + `Dropdown` provider (AIF-03, AIF-04, AIF-05); `Checkbox` show assessor name (TRC-07) | Gap `space-16` between fields; sections with `subtitle` headings and `space-32`; the autosave indicator (02, Section 5.5) |
| Questions | Toolbar: `Button appearance="accent"` "New question" → `Menu` of types (single choice, multiple choice, short text, open-ended; QZ-10 to QZ-13); `SegmentedControl` Equal weight \| Custom weight (WGT-02, WGT-03). `Table size="small"`, `min-width` 960 px: # · Type (`Tag appearance="outline"`) · Question (`truncate`) · Weight (`NumberBox` inline, disabled when Equal) · % of total (`caption`, tabular; WGT-04) · Bonus (`Checkbox` + `NumberBox` value, WGT-11) · Penalty (`NumberBox`, automatic questions only, WGT-07) · Guide (`Tag`: Level, Additive, or `Badge color="warning"` "Missing") · Actions (`Menu`: Edit, Move up, Move down, Delete) | Footer row: "Total weight {sum}" and `InfoBar status="critical"` "At least one question must have a weight more than 0." (WGT-04). A weight cannot change after finalize (WGT-08): the column is read-only |
| Question editor | `Drawer size="medium"` (`full` on a phone): `DrawerHeader` title "Question {n}"; `DrawerBody`: `Tag` type; `Textarea` body; for choice types: rows of `TextBox` option + `RadioButton` correct + `Textarea` explanation (QZ-14); for short text: `TagPicker` accepted answers (QZ-12); for open-ended: the guide editor; `DrawerFooter`: Cancel, Save | Guide editor (SGD): `SegmentedControl` Level \| Additive (one kind per question, SGD-02); Level → rows: lowest `NumberBox`, highest `NumberBox`, description `Textarea`, "Add level" (minimum 2, SGD-03; no overlap, SGD-04); Additive → rows: points `NumberBox` (more than 0, SGD-05), description; "Add rule" (minimum 1); the highest score shows as `caption` (SGD-07). Only the maker can change the guide, and only in draft (SGD-01, SGD-10) |

### 5.4 Teacher queue (ASR-06, TRC-08)

Route: `/scoring`. Regions: page header with a count "N answers to score"; toolbar: `LiteFilter` (To score, Scored, All), `AutoSuggestBox type="search"` (student), `Dropdown` quiz; `Table` (virtualizer when more than 200 rows): Student (`Persona size={24}`) · Quiz · Question · Submitted (`caption`, X-4) · Score · Status `Badge` · Actions: Open (accent-tinted text button, or the row action). Row invoke (double click, Enter) opens 5.1. A row that the teacher cannot score (moved away) shows `Tag appearance="outline"` "Moved" and no Open.

### 5.5 Answers to assign (ASR-11, ASR-16, ASR-17, ASR-18, D-18)

Route: `/assignments`. Regions: page header with `Badge color="warning"` count of unassigned answers (ASR-17); toolbar: `SplitButton appearance="accent"` "Assign to…" (primary: the last assessor; menu: Search an assessor…, Assign automatically), `LiteFilter` (Unassigned, Assigned, Scored), `Dropdown` quiz, `AutoSuggestBox` student; `Table` with `TableSelectionCell` (checkbox; header cell 'mixed'): Student · Quiz · Question · Submitted · Assessor (`Persona`, or `Badge color="warning"` "Unassigned") · Assigned by (System, Moderator) · Status · History. The "Search an assessor…" action opens a `Dialog` with an `AutoSuggestBox` of eligible teachers (the policy filters the list, ASR-02 to ASR-04; a teacher never gets their own answer, ASR-10) and, when a selected row has a score, a `Textarea` "Reason" (mandatory, ASR-11). The dialog shows "Assign {n} answers to {name}". After the action, an `InfoBar status="success"` and a history record (TRC-03). The split view of the automatic mode: a `Card` "Automatic distribution" with a `Table` of assessors and counts (ASR-08); the Moderator can still move one answer (D-18).

### 5.6 Gradebook (GRB-01 to GRB-05, REL-01, QST-15, NFR-01)

Route: `/gradebook`. Regions: toolbar: `AutoSuggestBox type="search"` student, `Dropdown` subject, `LiteFilter` All / Pending / Scored / Released, `SplitButton appearance="standard"` Export (Excel, CSV; GRB-05); `Table size="small"` with a sticky header and a sticky first column: Student (`Persona`) · one column per quiz: final percentage (tabular) + `Badge` Pass / Fail + status `Badge` (Pending, Scored, Released). The result per quiz follows the rule of the quiz (highest or latest, REL-01). Hidden quizzes with `exclude_from_gradebook` are not columns (QST-15). Roles: a teacher sees the quizzes that they made (GRB-01); a Moderator sees all (GRB-02); a student sees their own results that are released or shown automatically, as a `ListView` of cards (GRB-03; phone and student view). More than 200 students: `virtualizer`.

### 5.7 Extra time and attempt corrections (QZ-59 to QZ-62, QZ-61)

From the row of a student in the quiz "Students" list (`Table`: Student · Attempt · State `Badge` · Started · Ends · Score · Actions: Extra time, Open again). Extra time: `Dialog` with `NumberBox` minutes (more than 0), `Textarea` reason (mandatory), `InfoBar status="information"` "Extra time can end after the close time. It applies only to this student." (QZ-60); after save: `InfoBar status="success"` and a record. Open again: `Dialog type="alert"` "Open this attempt again? The saved answers stay." (QZ-62), only when the system submitted the attempt at the end time. History: an `Expander` "History" with a `ListView` of records (who, when, minutes, reason; QZ-61).

### 5.8 Subjects and teachers (SUB-01, SUB-02)

Route: `/subjects`. `Table`: Subject · Active (`ToggleSwitch`, immediate) · Teachers (`AvatarGroup` + count) · Actions (Edit teachers, Disable). Edit teachers: `Drawer size="small"` with a `TagPicker` of teachers (`tag` = `Persona`; `secondaryAction` = search). Disable a subject: confirmation; assessments keep their subject (SUB-03).

### 5.9 Users and roles (USR-05 to USR-11)

Route: `/users`. Toolbar: `AutoSuggestBox type="search"` (name or email, USR-09), `Dropdown` role (USR-09), `Button appearance="accent"` "Add user" → `Drawer size="small"` (first name, email mandatory; optional fields USR-06; role `Checkbox` list). `Table`: User (`Persona`) · Roles (`Tag appearance="outline"`) · Status · Last activity · Actions (`Menu`: Edit roles, Disable, Delete). Delete → `Dialog type="alert"` with the rule "A user with score history can only be disabled" shown as `InfoBar status="warning"` when it applies (USR-10, TRC-05); a user cannot delete their own account or the main administrator (USR-11): the action is disabled with a `Tooltip`.

### 5.10 Settings (SET-01 to SET-17, USR-02, USR-14, NTF-03, AIF-01, AIF-02)

Route: `/settings/{panel}` (SET-16). Layout: `Breadcrumb` (Settings › {panel}); a form column (`--lms-form-width`); one `Card appearance="outlined"` per group with a `subtitle` heading; fields with `Label` above; the autosave indicator in the header (BAT-16 model). Panels and fields:

| Panel | Fields | PRD |
|---|---|---|
| General | Brand name, logo, favicon (`FileUploader`); guest access, self sign-up (`ToggleSwitch`) | SET-01, SET-02, USR-02 |
| Appearance | Color mode (`SegmentedControl` Light \| Dark \| System); text direction (`SegmentedControl` Auto \| LTR \| RTL) | USR-14, SET-08 |
| Navigation | A list (`ListView` multiselect) of sidebar links with `ToggleSwitch` visible; custom pages (`Table` + `Drawer`) | SET-03, SET-04 |
| Contact and search | Contact email or URL; search description; share image | SET-05, SET-06 |
| System (admin) | System language (`Dropdown`), time zone (`AutoSuggestBox`), base path (read-only, server file) | SET-07, SET-18 |
| AI providers (admin) | `Table`: Name · Model · Status · Actions (Test, Disable, Remove); Add → `Drawer`: name, model, key (`TextBox type="password"`; after save "Key set" with no characters, AIF-02); Test → `ProgressRing` then `InfoBar` success or critical | AIF-01, AIF-02, AIF-14 |
| Email accounts | `Table` of accounts (type `Tag`: Gmail, Outlook.com, SendGrid, SparkPost, Yahoo, Yandex, custom); default account `RadioButton`; templates (`Table` + `Drawer`) | NTF-03, NTF-04, NTF-05 |
| Help | `Hyperlink` list to the help center | SET-25 |

Rules: a route change with unsaved changes opens the unsaved-changes `Dialog` (SET-17, S-6).

### 5.11 Setup checklist and wizard (SET-13, SET-26)

Wizard (first run, no shell): a centered `Card appearance="filled"`, width 448 px: title `title-large` once, steps (country, name, email, password) as one field group per step, Back (standard) and Continue (accent). Checklist (Moderator, Home): a `Card` with a `ListView` of items: a leading icon (done = `colorStatusSuccessForeground1` check; open = `colorNeutralStrokeAccessible` circle), text, an action link; a `TeachingTip` with `step` and `totalSteps` on the first open item.

## 6. Phase 1B and later layouts (summary)

| Layout | Composition | PRD |
|---|---|---|
| Course catalog | `ItemsView layout="grid" minItemWidth={240}` of `Card orientation="vertical"` with `CardPreview` (card color from the palette, I-8) + `CardHeader` + `CardFooter` (Enroll); `LiteFilter` by category; `AutoSuggestBox type="search"` | CRS-02, CRS-03, SET-11, ENR-01 |
| Course page | `TopNav`: Overview · Dashboard · Content editor · Settings; `SegmentedControl` Instructor view \| Student view; flags as `Badge` (Published, Upcoming, Featured) | CRS-11, SET-24, CRS-04 |
| Enrollment dialog | `Dialog` with `TagPicker` (search or pasted emails, up to 50; ENR-04); already enrolled users are not offered (ENR-05); failed enrollments stay in the dialog with the reason (`InfoBar status="warning"` per row; ENR-06); seat count shown as `caption` (BAT-05, ENR-07) | ENR-02 to ENR-07 |
| Batch page | `TopNav`: Overview · Dashboard · Classes · Announcements · Discussions · Settings (staff only, hidden by role; BAT-30, BAT-31); enrollment `Card` with dates, time, time zone, remaining seats or "Sold Out" (BAT-33) and one accent action (BAT-34); instructors `AvatarGroup` | BAT-30 to BAT-34 |
| Student progress | `ListView` of courses with `ProgressBar` per course (PGM-05); program progress = average | PRG-12, PRG-13, PGM-05 |
| Course outline (later) | `TreeView` of chapters and lessons | CRS-12, LSN-01 |

## 7. Responsive behavior of the patterns

| Pattern | Desktop and wide | Tablet | Phone |
|---|---|---|---|
| Scoring workspace | 3 panes (5.1) | Guide as `Expander`; feedback below | Stacked; sticky Save bar |
| Quiz attempt | Navigator at the right | Navigator below the question | Navigator in a `Drawer position="bottom"` |
| Quiz editor | `TopNav` + `Drawer size="medium"` | `Drawer size="full"` | `Drawer size="full"`; sections through the tab bar of the editor |
| Queue, assignment, gradebook | `Table` (+ `virtualizer`) | `Table` with horizontal scroll; sticky first column | `ListView` of cards; bulk selection through `selectionMode="multiselect"` |
| Users, subjects | `Table` + `Drawer size="small"` | `Drawer size="medium"` | `Drawer size="full"` |
| Settings | Form column 640 px + `SideNavBranch` | Form column | Form column; `Expander` groups |
| Row actions | `Menu` from a subtle button (in a `Portal`) | Same | `Drawer position="bottom"` with a `ListView` of actions |

## 8. Components of the library that this file does not use

| Component | Reason |
|---|---|
| `TabView`, `TabViewTab` | Closable document tabs. The PRD has none. Section navigation is `TopNav`. |
| `CalendarView` (standalone) | Date selection only; it is inside `CalendarDatePicker`. The weekly schedule of an evaluator (EVL-03, EVL-05) is a custom grid (later phase). |
| `FlipView`, `PipsPager`, `ScrollBar`, `AnnotatedScrollBar` | No PRD need. |
| `ListViewItemBranch` in the queue | The queue is flat. Branches are for the `SideNav`. |

## 9. Rules of this file

| ID | Rule |
|---|---|
| LR-1 | The shell is `AppWindow` + `TitleBar` + `SideNav` + `AppSurface` on a desktop and a tablet; the phone shell (1.4) on a phone. |
| LR-2 | No window buttons in the browser (L-1). The user menu is in `rightControls`. |
| LR-3 | Navigation is data (2.1). The Moderator controls it (SET-03, SET-04). |
| LR-4 | A page has one `h1` (the page title), a `Breadcrumb` from level 2, and one accent action (C-2, A-5). |
| LR-5 | Section navigation is `TopNav`; each section has its own URL (SET-16). |
| LR-6 | A `Table` has a `TableHeader`, a name, a `min-width`, and a `virtualizer` above 200 rows. On a phone it is a `ListView`. |
| LR-7 | Row actions are a subtle button with `Menu` in a `Portal`; on a phone a `Drawer position="bottom"`. |
| LR-8 | A task that adds to a page is a `Drawer`; a decision is a `Dialog`; a status is an `InfoBar`. |
| LR-9 | Examination pages: no Acrylic, no `transform` on the sticky header, no decorative motion (L-19, M-3). |
| LR-10 | Every date and time shows the time zone (X-4). Every count and score uses tabular numbers (T1). |

## 10. Open points for the product owner

| ID | Question |
|---|---|
| Q-5 | Section 2.1 proposes the sidebar items of Phase 1A. Confirm the names and the icons. |
| Q-6 | SET-21 names the phone tabs Home, Courses, Batches, Programs, You. Phase 1A has no courses. Confirm that students reach their quizzes from Home on a phone, or permit a "Quizzes" tab in Phase 1A. The PRD does not change here; this is a question for the next PRD version. |

## 11. History

| Version | Change |
|---|---|
| 0.1 | First version. Specs for the shell (3), navigation (3 + 2 app components), containers (5), and data collections (4). Eleven Phase 1A patterns with regions, components, tokens, behavior, and PRD IDs. Responsive table and rules. |
