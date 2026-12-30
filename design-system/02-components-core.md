# 02 — Core Components: Actions, Inputs, Feedback, Overlays

| Item | Value |
|---|---|
| Version | 0.1 (Draft) |
| Date | 30 December 2026 |
| Source PRD | 1.1 (folder `PRD/`) |
| Library | `fluentui-svelte` 0.9.2 (props verified against `docs/llms.md` and the component CSS of the repository) |
| Rules | `DESIGN.md` (master spec), `01-tokens.md` (the only file with values) |
| Writing style | Based on ASD-STE100 |

## 0. How to read a component spec

Each spec has the same parts:

1. **Purpose** — one sentence.
2. **Exports** — the exact names to import from `fluentui-svelte`.
3. **Variants** — the props and values that change the look (appearance, size, shape).
4. **States** — Rest, Hover, Pressed, Focus, Disabled, Invalid, Checked or Selected. With the `--fs-*` variables that the component reads, and the semantic token from `01-tokens.md`.
5. **Slots** — icon, label, description, media, actions.
6. **Accessibility** — the rules of the library guide.
7. **PRD use** — the requirement IDs that the component serves.

Rules for every component (from the library guide, `https://fluentui-svelte.dev/docs/llms.md`):

| ID | Rule |
|---|---|
| G-1 | Import from the package root: `import { Button, Dialog } from 'fluentui-svelte'`. |
| G-2 | Icons come from `fluentui-icons-svelte`. Import each icon from its own file: `import AddRegular from 'fluentui-icons-svelte/AddRegular.svelte'`. Never from the package root. |
| G-3 | Bound state starts at `null`, not `undefined`: `let date = $state(null)`. `bind:` to `undefined` throws. |
| G-4 | Plain attributes (`id`, `name`, `required`, `aria-*`, `oninput`) go to the element that holds the value (the native input or the button). Inner parts take `*Attributes` (plain element) or `*Props` (inner component). |
| G-5 | Callbacks are `onXxx(event, data)`. Exceptions: the text inputs keep WinUI names (`textChanged`, `querySubmitted`, `suggestionChosen`, `onClear`). Native events stay lowercase (`onclick`, `oninput`). |
| G-6 | You own the data. A callback that reports a removal (`Tag` `onDismiss`, `TagPicker` `onSelectionChange`) does not remove anything. |
| G-7 | Sub-components throw when they are outside their parent (`DialogTrigger`, `MenuItem`, `CardHeader`, `DropdownOption`, `TagPickerOption`, `ListViewItem`, `SideNavItem`, `TopNavItem`). |
| G-8 | Invalid state has no prop. The styles follow `:user-invalid` and `aria-invalid="true"`. Pass `aria-invalid` and `aria-errormessage` (or `aria-describedby`) for a server error. |
| G-9 | Overlays do not use a portal. An ancestor with `transform`, `filter`, or `contain` moves or clips them. Use `Portal` (Section 4.6) inside a scrolling table. |
| G-10 | Never read `document` or `window` in markup or at the top of `<script>` (SSR). |
| G-11 | Every color, radius, stroke, shadow, spacing, and duration in a spec is a token from `01-tokens.md`. The `--fs-*` column is the implementation. |

Abbreviations in the tables: **fg** = text or icon color, **bg** = fill, **stroke** = 1 px border or underline.

## 1. Actions

### 1.1 Button

**Exports:** `Button`. **Purpose:** one action. The accent appearance is the primary action of a view (DESIGN.md C-2).

**Variants:**

| Prop | Values | Use |
|---|---|---|
| `appearance` | `'accent'` (default) \| `'standard'` \| `'subtle'` | accent = the one primary action; standard = secondary actions and dialogs; subtle = toolbar and row actions |
| `size` | `'small'` \| `'medium'` (default) \| `'large'` | small 23 px (text `caption` 12 px, padding 3 / 8 px, icon 12 px); medium 36 px (text `body` 16 px, padding 6 / 13 / 8 / 13 px, gap 8 px, icon 16 px); large 43 px (text `subtitle2` 18 px, padding 8 / 16 / 10 / 16 px). Heights are computed from the library CSS; verify in the `.pen` import (DESIGN.md Q-2). |
| `shape` | `'rounded'` (default) \| `'circular'` \| `'square'` | circular for an icon-only action; square never, except inside a table cell |
| `as` | `'button'` (default) \| `'a'` \| `'div'` | `'a'` with `href` for a navigation action |
| `disabled`, `disabledFocusable` | boolean | `disabledFocusable` when a tooltip must explain why |
| `isMenuButton`, `indicatorIcon`, `indicatorPosition` | boolean, component, `'before'` \| `'after'` | For a button that opens a `Menu` |

**States and tokens:**

| Appearance | State | bg | fg | Stroke / outline | `--fs-*` (in the order of the columns) | Semantic token |
|---|---|---|---|---|---|---|
| accent | Rest | `#2C368B` | `#FFFFFF` | `--fs-elevation-accent-control-border` (gradient) | `--fs-accent-fill-default`, `--fs-text-on-accent-primary` | `colorBrandBackground`, `colorBrandForegroundOnBrand` |
| accent | Hover | fill at 84 % | `#FFFFFF` | same | `--fs-accent-fill-secondary` | `colorBrandBackgroundHover` |
| accent | Pressed | same as rest | 70 % white (85 % black in dark) | `--fs-control-stroke-on-accent-default` | `--fs-text-on-accent-secondary` | `colorBrandForegroundOnBrandSecondary` |
| accent | Disabled | `#C4C4C4` (light) / `#4C4C4C` (dark) | `#FFFFFF` / `#9B9B9B` | `--fs-elevation-accent-control-disabled` | `--fs-accent-fill-disabled`, `--fs-text-on-accent-disabled` | `colorBrandBackgroundDisabled` |
| standard | Rest | `#FFFFFF` / `#373737` | `--fs-text-primary` | `--fs-elevation-control-border` | `--fs-control-fill-default` | `colorControlFillRest`, `colorNeutralForeground1` |
| standard | Hover | `#EEEEEE` / `#3C3C3C` | same | same | `--fs-control-fill-secondary` | `colorControlFillHover` |
| standard | Pressed | same as rest | `--fs-text-secondary` | `--fs-control-stroke-default` | — | `colorNeutralForeground2` |
| standard | Disabled | `#FCFCFC` / `#343434` | `--fs-text-disabled` | `--fs-control-stroke-default` | `--fs-control-fill-disabled`, `--fs-text-disabled` | `colorControlFillDisabled` |
| subtle | Rest | transparent | `--fs-text-primary` | none | `--fs-control-fill-transparent` | — |
| subtle | Hover | `#EDEDED` / `#373737` | same | — | `--fs-subtle-fill-secondary` | `colorSubtleBackgroundHover` |
| subtle | Pressed | `#F1F1F1` / `#333333` | `--fs-text-tertiary` | `--fs-control-stroke-default` | `--fs-subtle-fill-tertiary`, `--fs-text-tertiary` | `colorSubtleBackgroundPressed` |
| subtle | Disabled | transparent | `--fs-text-disabled` | — | `--fs-text-disabled` | — |
| all | Focus | — | — | 2 px outline, offset 1 px | `--fs-focus-stroke-outer` | `colorStrokeFocusOuter` |

Radius: `--fs-control-border-radius` (4 px). Font: `--fs-caption-*`, `--fs-body-*`, `--fs-subtitle2-*` by size.

**Slots:** icon (before, 16 px Regular), label (children), `indicatorIcon` (after).

**PRD use:** Finalize (QST-02), Publish (QST-04), Hide (QST-05), Start (QZ-20), Submit (QZ-24), Save score (ASR-05), Release (REL-03), Release AI feedback (AIF-16), Clone (QST-08), Retry (save failed), Delete draft (QST-07, destructive, see Section 5.1).

**Rules:** one accent button per view (DESIGN.md C-2). A destructive action is `standard` with `colorStatusDangerForeground1` text (DESIGN.md S-5). An icon-only button has `aria-label` and a `Tooltip` (G, I-4).

### 1.2 SplitButton

**Exports:** `SplitButton`. **Purpose:** one primary action plus a menu of related actions.

**Variants:** `appearance` accent \| standard \| subtle; `shape` rounded \| circular \| square; `disabled`; `primaryButtonProps`; `menuTriggerProps` (give `'aria-label'`, the trigger shows only an arrow); refs `wrapperRef`, `primaryButtonRef`, `menuTriggerRef`.

**States and tokens:** the same as `Button` for each appearance.

**Usage with a menu** (the snippet passes `state` and `menuTriggerProps`):

```svelte
<Menu>
	<MenuTrigger>
		{#snippet children({ state, menuTriggerProps, primaryButtonProps })}
			<SplitButton
				appearance="standard"
				primaryButtonProps={primaryButtonProps}
				menuTriggerProps={{ ...menuTriggerProps, 'aria-label': 'More actions' }}
				menuTriggerRef={state.ref}
			>
				Assign to…
			</SplitButton>
		{/snippet}
	</MenuTrigger>
	<MenuPopover>
		<MenuList>
			<MenuItem onclick={() => assignTo('auto')}>Assign automatically</MenuItem>
			<MenuItem onclick={() => assignTo('manual')}>Select an assessor…</MenuItem>
		</MenuList>
	</MenuPopover>
</Menu>
```

**PRD use:** Assign to… (ASR-16), Publish ▾ (publish / hide, QST-04, QST-05), Export ▾ (Excel / PDF / image, ANL-09; file, GRB-05), New ▾ (question type, QZ-10 to QZ-13).

### 1.3 Hyperlink

**Exports:** `Hyperlink`. **Purpose:** a text link.

**Variants:** `href` (string, default `'#'`), `disabled`.

**States and tokens:**

| State | fg `--fs-*` | Semantic token | Ratio (light / dark) |
|---|---|---|---|
| Rest | `--fs-accent-text-primary` | `colorBrandForegroundLink` | 15.31 / 11.19 |
| Hover | `--fs-accent-text-secondary` | `colorBrandForegroundLinkHover` | — (dark: same color; the underline is the cue) |
| Pressed | `--fs-accent-text-tertiary` | `colorBrandForegroundLinkPressed` | 11.08 / 7.65 |
| Disabled | `--fs-text-disabled` | `colorNeutralForegroundDisabled` | exempt |
| Focus | `--fs-focus-stroke-outer`, 3 px outline | `colorStrokeFocusOuter` | — |

**PRD use:** View history (TRC-03, TRC-06), Help center (SET-25), Contact Us (SET-05), links inside an `InfoBar` (QST-14), "Open attempt" (QZ-62).

**Rules:** a link is underlined. Do not use a link for an action; use a `Button` (DESIGN.md B2).

### 1.4 PillButton

**Exports:** `PillButton`. **Purpose:** a native checkbox styled as a pill. Independent filters and multiple choices.

**Variants:**

| Prop | Values |
|---|---|
| `appearance` | `'filled'` (default) \| `'outline'` \| `'brand'` |
| `size` | `'small'` 24 px / 12 px text \| `'medium'` 32 px / 14 px (default) \| `'large'` 40 px / 16 px \| `'extra-large'` 48 px / 18 px |
| `shape` | `'circular'` (default) \| `'rounded'` \| `'square'` |
| `checked` | bindable boolean \| null |
| `icon`, `media` | decorative icon; decorative media (an `Avatar`). Not both. |

**States and tokens:**

| Appearance | State | bg `--fs-*` | fg `--fs-*` | Stroke `--fs-*` |
|---|---|---|---|---|
| filled | Rest | `--fs-control-fill-secondary` | `--fs-text-primary` | `--fs-control-stroke-default` |
| filled | Hover | `--fs-control-alt-fill-quaternary` | same | same |
| filled | Pressed | `--fs-control-alt-fill-secondary` | same | same |
| outline | Rest | transparent | `--fs-text-primary` | `--fs-control-stroke-secondary` |
| outline | Hover / Pressed | `--fs-subtle-fill-secondary` / `--fs-subtle-fill-tertiary` | same | same |
| brand | Rest | `--fs-system-attention-bg` (`colorBrandBackground2`) | `--fs-accent-text-primary` | `--fs-control-stroke-secondary` |
| brand | Hover / Pressed | attention bg mixed 10 % / 18 % with the accent | same | same |
| all (checked) | Rest / Hover / Pressed | `--fs-accent-fill-default` / `-secondary` / `-tertiary` | `--fs-text-on-accent-primary` | `--fs-control-stroke-on-accent-secondary` |
| all | Disabled | `--fs-control-alt-fill-secondary` | `--fs-text-disabled` | `--fs-control-stroke-default` |
| all | Invalid | — | — | `--fs-system-critical` (`colorStatusDangerForeground1`) |
| all | Focus | 2 px `--fs-focus-stroke-outer` | | |

**PRD use:** independent filters (Pending only, Released only) next to a `Table`; category filters (SET-11) through `LiteFilter`.

### 1.5 LiteFilter

**Exports:** `LiteFilter`, `LiteFilterItem`. **Purpose:** a row of filter pills that scrolls when the pills do not fit.

**Variants:** `LiteFilter`: `selectedValue` (bindable, string or string[]), `multiple`, `name`, `disabled`, `size` small \| medium (default) \| large \| extra-large, `appearance` filled \| outline \| brand, `onSelectionChange(event, value)`, `previousLabel`, `nextLabel`. `LiteFilterItem`: `value`, `icon`, `disabled`, label (children).

**States and tokens:** the items are `PillButton` (Section 1.4). The scroll arrows: hover `--fs-subtle-fill-secondary`, pressed `--fs-subtle-fill-tertiary` + `--fs-text-secondary`.

**PRD use:** course and batch lists by category (SET-11), submissions by status (QZ-41), teacher queue filters (ASR-06), gradebook filters (GRB-05), assignment list by course (LSN-15).

**Rules:** hide a filter that gives no result. Keep one row. On a phone, show a maximum of 4 pills before the scroll arrows.

## 2. Inputs

### 2.0 Input anatomy (shared by all text inputs)

`TextBox`, `Textarea`, `TagPicker`, `Dropdown`, `DropdownSelect`, and `AutoSuggestBox` share one visual model. The bottom-weighted border is the WinUI text input border.

| State | bg `--fs-*` | Stroke `--fs-*` | fg `--fs-*` | Semantic tokens |
|---|---|---|---|---|
| Rest | `--fs-control-fill-default` | `--fs-elevation-text-border` (bottom gradient) + `--fs-control-stroke-default` (sides) | `--fs-text-primary`; placeholder `--fs-text-tertiary` | `colorControlFillRest`, `colorNeutralStroke1`, `colorNeutralForeground1`, `colorNeutralForeground3` |
| Hover | `--fs-control-fill-secondary` | same | same | `colorControlFillHover` |
| Focus | `--fs-control-fill-input-active` | underline `--fs-accent-fill-default` | placeholder `--fs-text-tertiary` | `colorInputFillActive`, `colorBrandFocusUnderline` |
| Open (pickers) | — | underline `--fs-accent-fill-default` | — | `colorBrandFocusUnderline` |
| Invalid (`:user-invalid`, `aria-invalid`) | — | underline `--fs-system-critical` | — | `colorStatusDangerForeground1` |
| Disabled | `--fs-control-fill-disabled` | `--fs-control-stroke-default` | `--fs-text-disabled` | `colorControlFillDisabled` |

Radius `--fs-control-border-radius` (4 px), or `shape="square"` (underline only), or `'circular'`. Transition `--fs-normal-duration` with `--fs-point-to-point`.

### 2.1 Label

**Exports:** `Label`. **Purpose:** the accessible name of a control. Every input has one (DESIGN.md S-4).

**Variants:** `label` (text), `size` small \| medium (default) \| large, `weight` regular (default) \| semibold, `labelPosition` before \| after (default) \| above \| below, `required` `{ abbr?, message }`, `disabled`, `for`, `as` div \| span, `tooltipContent` + `tooltipBadge` + `tooltipProps` (an info badge with a tooltip).

**Tokens:** fg `--fs-text-primary`; size → `--fs-caption-*`, `--fs-body-*`, `--fs-subtitle2-*`; disabled `--fs-text-disabled`; required marker and invalid field label → `--fs-system-critical`; info badge hover `--fs-text-primary`, focus `--fs-focus-stroke-outer`.

**Rules:** the field takes the `id` of the label. Inside a `Label`, the own text of a `Checkbox`, `RadioButton`, or `ToggleSwitch` is not rendered. The `required` on the `Label` draws the indicator only; the field needs `required` too. Use `labelPosition="above"` in a form column and `labelPosition="before"` in a toolbar.

**PRD use:** all forms. `tooltipContent` for "Weight" (WGT-01), "Bonus value" (WGT-11), "Penalty" (WGT-07), "Assessor policy" (ASR-01 to ASR-04).

### 2.2 TextBox

**Exports:** `TextBox`. **Purpose:** one line of text.

**Variants:** `type` text (default) \| search \| email \| url \| tel \| password \| number; `shape` rounded \| square \| circular; `size` small \| medium (default) \| large; `justify` (full width); `placeholder`; `hideActionButtons`; `contentBefore`, `contentAfter` (icon or snippet inside the field); `value` (bindable); `textChanged(event, text)`; `querySubmitted(event, query)` (for `type="search"`); `onClear(event)`.

**States and tokens:** Section 2.0.

**PRD use:** quiz name (QZ-01, unique), email and first name (USR-05), brand name (SET-02), AI provider key with `type="password"` (AIF-02: never show the value again after save), accepted answers (QZ-12), search fields with `type="search"` (USR-09), short text answer of the student (QZ-12).

**Rules:** a search field in a toolbar uses `type="search"`, `size="small"`, and `contentBefore={SearchRegular}`. The clear button calls `onClear`; reset the list.

### 2.3 Textarea

**Exports:** `Textarea`. **Purpose:** multiline text.

**Variants:** `shape` rounded (default) \| square; `resize` none \| both \| horizontal \| vertical (default); `placeholder`; `disabled`; `value` (bindable). The field grows with its content (`field-sizing: content`; no auto-grow in Firefox and Safari, see DESIGN.md R-1).

**States and tokens:** Section 2.0. Transition `--fs-fast-duration`.

**PRD use:** the student essay answer (QZ-13) with `--lms-reading-line-height`, question body (QZ-13), choice explanation (QZ-14), assessor remarks and feedback (FBK-01), extra time reason (QZ-59, mandatory), move reason (ASR-11, mandatory when the answer has a score), announcement text (BAT-37), biography (USR-06), consent text (USR-03), email template content (NTF-05).

**Rules:** the essay answer field shows the hint "Do not write your name or student ID in your answer." (AIF-19, DESIGN.md X-6) as a `caption` below the field. Show a character or word count as `caption` with tabular numbers (T1).

### 2.4 NumberBox

**Exports:** `NumberBox`. **Purpose:** a number with limits and a step.

**Variants:** `variant` inline (default) \| compact; `value` (bindable number \| null); `increaseLabel`, `decreaseLabel`, `openLabel`; plus the props of `TextBox` without `type`. Native `min`, `max`, `step` go to the input.

**States and tokens:** Section 2.0 (it is a `TextBox`).

**PRD use and limits:**

| Field | Min | Max | Step | Default | PRD |
|---|---|---|---|---|---|
| Passing percentage | 0 | 100 | 1 | — | QZ-01 |
| Attempt limit (0 = no limit) | 0 | — | 1 | 0 | QZ-02 |
| Duration, minutes (more than 0) | 1 | — | 5 | — | QZ-03 |
| Questions to show (random order) | 1 | question count | 1 | — | QZ-07 |
| Weight (0 or more) | 0 | — | 1 | 1 | WGT-04 |
| Bonus value | 0 | 100 | 1 | — | WGT-11 |
| Penalty percent, automatic questions | 0 | 100 | 1 | 0 | WGT-07 |
| Level lowest / highest score | 0 | — | 1 | — | SGD-04 |
| Additive rule points (more than 0) | 1 | — | 1 | 1 | SGD-05 |
| Maximum violations | 1 | — | 1 | 3 | PRC-01 |
| Seat count (0 = no limit) | 0 | — | 1 | 0 | BAT-05 |
| Lesson completion time, seconds | 1 | — | 5 | 30 | PRG-04 |
| Extra time, minutes (more than 0) | 1 | — | 5 | — | QZ-59 |
| Amount | 0 | — | 0.01 | — | CRS-09, BAT-10 |

**Rules:** show the unit next to the label ("Duration (minutes)"). Show the weight also as a percentage of the total (WGT-04) as a `caption` with tabular numbers.

### 2.5 Dropdown

**Exports:** `Dropdown`, `DropdownOption`. **Purpose:** select one or more options from a list with rich content.

**Variants:** `Dropdown`: `shape`; `value` (bindable, string or string[]); `multiple`; `placeholder`; `disabled`; `name` (without a name the form does not submit the value); `flyoutMaxHeight`; `listboxProps` (ListViewProps); `buttonAttributes`; `flyoutProps`. `DropdownOption`: `text` (show on the trigger after selection; give it for SSR), plus `ListViewItemProps<'li'>` (`value`, `disabled`, media, description).

**States and tokens:** trigger = Section 2.0. Open: underline `--fs-accent-fill-default`. Flyout: bg `--fs-acrylic-background-default` (`colorNeutralBackgroundFlyout`), shadow `--fs-shadow-card` (`shadow-2`), stroke `--fs-control-surface-stroke-flyout`, radius `--fs-control-overlay-border-radius` (7 px). Options: `ListViewItem` states (03, Section 4.2).

**PRD use:** AI provider (AIF-05), currency (PAY-03), email account (NTF-03), role (USR-08), instructors, multiple (BAT-07), evaluator (CRS-10, BAT-20), language (USR-13), job type and work mode (JOB-04, JOB-05), badge rule (BDG-03).

**Rules:** use `Dropdown` for a list of 4 to 15 options, and for rich options (a `Persona` inside an option for the assessor list, ASR-11). Use `RadioButton` or `SegmentedControl` for 2 to 4 options that must stay visible. Use `AutoSuggestBox` for a long list (time zones).

### 2.6 DropdownSelect

**Exports:** `DropdownSelect`, `DropdownSelectOption`. **Purpose:** a dropdown on the native `<select>`.

**Variants:** `shape`; `value` (bindable); `multiple`; `placeholder`; `hidePlaceholder`. `DropdownSelectOption`: `value`, `text`, `disabled`, children.

**States and tokens:** Section 2.0.

**Rules:** it uses `appearance: base-select`. Chrome or Edge 135+ (145+ with `multiple`), Safari 27+. Other browsers show the native select. Use `Dropdown` when the control must look the same in every browser (DESIGN.md R-1). Use `DropdownSelect` only in a settings form with a long simple list (system language SET-07, time zone SET-07).

### 2.7 AutoSuggestBox

**Exports:** `AutoSuggestBox`, `AutoSuggestBoxOption`. **Purpose:** a text field with suggestions while the user types.

**Variants:** `value` (bindable); `open` (bindable); `multiselect`; `selectOnFocus`; `openOnFocus`; `showTextualMultiselect`; `notFoundText` (default "No results found"); `selectedOptions` (bindable `{ id, value }[]`); `suggestionChosen(event, selection)`; `querySubmitted(event, query)`; `virtualizer` (windowed list); `maxItemsInView` (default 6); `flyoutProps`; `listViewProps`; plus the props of `TextBox`. `AutoSuggestBoxOption`: `value` (give `index` to every option).

**States and tokens:** Section 2.0; open: underline `--fs-accent-fill-default`; flyout as `Dropdown`.

**PRD use:** user search by name or email (USR-09, ENR-04), the command menu (SET-15, 03, Section 2.6), eligible assessor search (ASR-11), student filter in the gradebook (GRB-05), accepted answer entry with suggestions (QZ-12).

**Rules:** `selectOnFocus` with `multiselect` throws. The box submits its form on Enter unless `querySubmitted` calls `preventDefault()`. Debounce the query (200 ms). Show `notFoundText` with an action when the list is empty ("No user found. Add a user.").

### 2.8 TagPicker

**Exports:** `TagPicker`, `TagPickerOption`, `TagPickerOptionGroup`. **Purpose:** several values as removable tags. The user can choose from a list or enter a value.

**Variants:** `shape` rounded (default); `selectedOptions` (bindable string[]); `value` (bindable, the typed text); `open`; `single`; `disabled`; `size` medium (default) \| large \| extra-large; `placeholder`; `notFoundText` ("No options available"); `expandIcon` (default `ChevronDownRegular`, `null` to remove); `secondaryAction` (a button-like element before the arrow); `tag` (snippet `{ value, text }` for a custom tag, for example an `Avatar`); `tagGroupProps` (give `aria-label`); `onSelectionChange(event, selectedOptions)`; `querySubmitted(event, query)`. `TagPickerOption`: `value`, `text`, `id`, `disabled`, `ListViewItemProps`. `TagPickerOptionGroup`: `label`.

**States and tokens:** Section 2.0. Tags inside: `Tag` (Section 3.3). The arrow button: hover `--fs-subtle-fill-secondary`, pressed `--fs-subtle-fill-tertiary` + `--fs-text-tertiary`.

**Free values (pasted emails, ENR-04, ENR-15):** leave out `children` to get a picker without a list. Add the typed value in `querySubmitted`:

```svelte
<script>
	let emails = $state([]);
	function addTyped(event, query) {
		event.preventDefault();
		const next = query.split(/[,;\s]+/).map((s) => s.trim()).filter(Boolean);
		emails = [...emails, ...next.filter((e) => !emails.includes(e))].slice(0, 50);
	}
</script>

<TagPicker bind:selectedOptions={emails} querySubmitted={addTyped} placeholder="Type or paste up to 50 emails" />
```

**PRD use:** enroll up to 50 users by a pasted email list (ENR-04, ENR-15), course tags (CRS-03), batch keywords (BAT-14), several accepted answers (QZ-12), instructors of a batch (BAT-07) with `tag` = `Persona`.

**Rules:** give the input `aria-label` and the tags `tagGroupProps={{ 'aria-label': 'Selected users' }}`. Backspace in an empty input removes the last tag; tell the user. Show the count "12 of 50" as a `caption`.

### 2.9 DatePicker

**Exports:** `DatePicker`. **Purpose:** a date from carousel columns (day, month, year).

**Variants:** `value` (bindable, `YYYY-MM-DD`, as `<input type="date">`); `format` `'MM/dd/yyyy'` \| `'dd/MM/yyyy'` (default); `open`; `hideYears`, `hideMonths`, `hideDays`; `minYear`, `maxYear`; `disabledDates`, `disabledMonths`, `disabledYears`; `popupLabel` ("Choose a date"); `columnLabels`; `locale` (default `'en-US'`; set the user language, SET-09).

**States and tokens:** the trigger is a standard `Button`: rest `--fs-control-fill-default` + `--fs-elevation-control-border`, hover `--fs-control-fill-secondary`, pressed text `--fs-text-secondary` + `--fs-control-stroke-default`, disabled `--fs-control-fill-disabled` + `--fs-text-disabled`, invalid `--fs-system-critical`. Radius 4 px. Text `--fs-body-*`.

**PRD use:** open date and close date (QZ-50), batch start and end (BAT-03), evaluation end date (BAT-12), publish date (CRS-03), certificate expiry (CER-04).

**Rules:** always pair with a `TimePicker` and show the time zone (X-4). Disable dates before today for a future window (`disabledDates`). The end date must not be before the start date (BAT-04, QZ-51): show the error under the field and in the validation summary (A-8).

### 2.10 CalendarDatePicker

**Exports:** `CalendarDatePicker`. **Purpose:** a button with a calendar popup for one date.

**Variants:** `value` (bindable `Date | null`); `format` (`Intl.DateTimeFormatOptions`); `calendarPosition`; `onChange(event, value)`; `popupLabel`; `buttonProps`; plus the props of `CalendarView` (`locale`, `minDate`, `maxDate`, `today`, `weekStart`, `blackoutDates`).

**States and tokens:** the trigger is a `Button` (Section 2.9). The popup: Acrylic surface, `--fs-shadow-card`, flyout stroke, 7 px radius.

**Rules:** pass `today` (built from year, month, day) and the `timeZone` of the visitor so that server and browser agree (SSR rule of the guide). Use `DatePicker` on a phone (columns) and `CalendarDatePicker` on a desktop (calendar). Choose one per form; do not mix.

**PRD use:** same as `DatePicker`. Also the extra time history filter (QZ-61) and the dashboard time range (ANL-09) as a start date.

### 2.11 TimePicker

**Exports:** `TimePicker`. **Purpose:** a time from hour, minute, and second columns.

**Variants:** `value` (bindable, `HH:mm` or `HH:mm:ss`); `format` 12 \| 24 (default); `open`; `hideHours`, `hideMinutes`, `hideSeconds`; `popupLabel`; `columnLabels`; `buttonAttributes`.

**States and tokens:** as `DatePicker` (Section 2.9).

**PRD use:** open and close time (QZ-50), session start and end time (BAT-03), weekly slots and time off (EVL-03), reminder time (BAT-36).

**Rules:** set `hideSeconds`. Use the 24-hour format (`format={24}`) and show the time zone next to the field (X-4). The end time must be after the start time (BAT-04).

### 2.12 Choice controls: Checkbox, RadioButton, ToggleSwitch

**Exports:** `Checkbox`, `RadioButton`, `ToggleSwitch`.

**Choice of control:**

| Need | Use |
|---|---|
| Independent yes / no in a form | `Checkbox` |
| One of 2 to 4 options that stay visible | `RadioButton` with `bind:group` |
| A yes / no with an immediate result (no Save button) | `ToggleSwitch` |
| One of 2 to 4 options, compact | `SegmentedControl` (Section 2.13) |

**Variants:** `Checkbox`: `checked` (bindable), `indeterminate` (bindable), `name`, `group`, `disabled`, label (children). `RadioButton`: `label`, `group` (bindable), `checked` (bindable), `disabled`. `ToggleSwitch`: `checked` (bindable), `label`, `disabled`.

**States and tokens:**

| Control | State | bg `--fs-*` | fg / glyph `--fs-*` | Stroke `--fs-*` |
|---|---|---|---|---|
| Checkbox | Rest | `--fs-control-alt-fill-secondary` | — | `--fs-control-strong-stroke-default` |
| Checkbox | Hover / Pressed | `--fs-control-alt-fill-tertiary` / `-quaternary` | — | — |
| Checkbox | Checked, mixed | `--fs-accent-fill-default` | `--fs-text-on-accent-primary` | — |
| Checkbox | Checked hover / pressed | `--fs-accent-fill-secondary` / `-tertiary` | same | — |
| Checkbox | Invalid | `--fs-system-critical` | — | `--fs-system-critical` |
| Checkbox | Disabled | `--fs-control-alt-fill-disabled` | `--fs-text-disabled` | `--fs-control-strong-stroke-disabled` |
| Checkbox | Disabled, checked | `--fs-accent-fill-disabled` | `--fs-text-on-accent-disabled` | — |
| RadioButton | Rest | `--fs-control-alt-fill-secondary` (track), dot `--fs-control-strong-default` | — | `--fs-control-strong-stroke-default` |
| RadioButton | Hover / Pressed | `--fs-control-alt-fill-tertiary` / `-quaternary` | dot `--fs-control-strong-disabled` (hover) | — |
| RadioButton | Selected | `--fs-accent-fill-default` | `--fs-text-on-accent-primary` | — |
| RadioButton | Selected hover / pressed | `--fs-accent-fill-secondary` / `-tertiary` | same | — |
| RadioButton | Invalid | `--fs-system-critical` | — | `--fs-system-critical` |
| RadioButton | Disabled | `--fs-control-alt-fill-disabled` | `--fs-text-on-accent-disabled` | `--fs-control-strong-stroke-disabled`, label `--fs-text-disabled` |
| ToggleSwitch | Rest (off) | `--fs-control-alt-fill-secondary`, thumb `--fs-control-strong-default` | label `--fs-text-primary` | `--fs-control-strong-stroke-default` |
| ToggleSwitch | Hover / Pressed (off) | `--fs-control-alt-fill-tertiary` / `-quaternary` | — | — |
| ToggleSwitch | On | `--fs-accent-fill-default` | thumb `--fs-text-on-accent-primary` | — |
| ToggleSwitch | On hover / pressed | `--fs-accent-fill-secondary` / `-tertiary` | — | — |
| ToggleSwitch | Invalid | `--fs-system-critical` | — | — |
| ToggleSwitch | Disabled | `--fs-control-alt-fill-disabled` | thumb `--fs-text-disabled`; label `--fs-text-disabled` | `--fs-control-strong-stroke-disabled` |
| ToggleSwitch | Disabled, on | `--fs-accent-fill-disabled` | thumb `--fs-text-on-accent-disabled` | — |
| all | Focus | 2 px outline `--fs-focus-stroke-outer` | | |

Semantic: accent fill = `colorBrandBackground`; alt fills = `colorSubtleBackground*`; strong stroke = `colorNeutralStrokeAccessible`; critical = `colorStatusDangerForeground1`. Radius of the box: `--fs-control-border-radius` (4 px). Transition: `--fs-fast-duration` `--fs-point-to-point`.

**PRD use:**

| Control | PRD |
|---|---|
| `Checkbox` | flags Published, Upcoming, Featured (CRS-04); self-enrollment (CRS-06, BAT-09); force sequence (CRS-07, PGM-02); certificate (CRS-08, BAT-11); paid (CRS-09); quiz settings (QZ-04 to QZ-07, QZ-27, QZ-70, QZ-71, PRC-01, AIF-03); show assessor name (TRC-07); exclude from gradebook (QST-15); consent (USR-03, NFR-08); bulk selection in a table (ASR-16, through `TableSelectionCell`); "I checked that the AI text shows no guide text" (AIF-16) |
| `RadioButton` | assessor policy: Maker only, Same subject, Not the maker (ASR-02 to ASR-04); assignment mode: automatic, manual (ASR-13); guide kind: level, additive (SGD-02); question type (QZ-10 to QZ-13); student answer of a single choice question (QZ-10) |
| `ToggleSwitch` | settings with an immediate result: AI feedback on / off (AIF-03, disabled when no provider is set, AIF-04); guest access (SET-01); self sign-up (USR-02); show a sidebar link (SET-03); allow installation (SET-12); payment during enrollment (ENR-10); prevent video skips (PRG-07); show score automatically (QZ-70); show correct answers automatically (QZ-71); random order (QZ-06) |

**Rules:** a multiple choice answer uses one `Checkbox` per option (QZ-11). `ToggleSwitch` has no `disabledFocusable`. When a switch cannot be on, disable it and show the reason as a `caption` below (AIF-04: "Add an AI provider first."). Do not use a `ToggleSwitch` in a form that has a Save button; use a `Checkbox`.

### 2.13 SegmentedControl

**Exports:** `SegmentedControl`, `SegmentedControlItem`. **Purpose:** one compact selection from 2 to 5 options.

**Variants:** `SegmentedControl`: `selectedValue` (bindable); `name`; `required`; `validationMessage`; `hideIndicator` (hides the accent bar under the selected segment); `selectOnFocus`; `onSelectionChange(event, value)`; `size` small \| medium (default) \| large; `equalWidth` (default true); `disabled`. `SegmentedControlItem`: `value`, `icon` (icon-only items need `aria-label`), `disabled`, label (children).

**States and tokens:**

| State | bg `--fs-*` | fg `--fs-*` | Stroke / indicator `--fs-*` |
|---|---|---|---|
| Rest | transparent | `--fs-text-secondary` | track stroke `--fs-control-stroke-default` |
| Hover | `--fs-subtle-fill-secondary` | `--fs-text-primary` | — |
| Pressed | `--fs-subtle-fill-tertiary` | `--fs-text-tertiary` | — |
| Selected | `--fs-control-fill-default` | `--fs-text-primary` | `--fs-elevation-control-border`; indicator bar `--fs-accent-fill-default` |
| Selected hover / pressed | `--fs-control-fill-secondary` / `-tertiary` | same | — |
| Invalid (`aria-invalid`) | — | `--fs-system-critical` | `--fs-system-critical` |
| Disabled | `--fs-control-fill-disabled` | `--fs-text-disabled` | `--fs-control-stroke-default` |
| Focus | 2 px outline `--fs-focus-stroke-outer` | | |

Radius `--fs-control-border-radius`. Text `--fs-caption-*` (small), `--fs-body2-*` (medium), `--fs-body-*` (large).

**PRD use:** Equal weight / Custom weight (WGT-02, WGT-03); Highest / Latest (REL-01); Light / Dark / System (USR-14); Auto / LTR / RTL (SET-08); Instructor view / Student view (SET-24); All / Pending / Scored / Released in a gradebook filter (GRB-04).

**Rules:** keep the labels to one or two words. Set `equalWidth={false}` for labels of different length.

### 2.14 Rating

**Exports:** `Rating`. **Purpose:** a value from a row of stars.

**Variants:** `value` (bindable number); `max` (default 5, whole number > 1); `step` 1 (default) \| 0.5; `size` small \| medium \| large \| extra-large (default); `iconFilled`, `iconOutline`; `itemLabel(rating)`; `onChange(value)`.

**Tokens:** fg `--fs-text-primary`; glyph color follows the accent (`colorBrandForeground1`); sizes follow `PillButton` sizes.

**PRD use:** course rating (CRS-20); batch content, instructor, and value rating (BAT-40).

**Rules:** show the average with one decimal and the count as `caption` ("4.5 (128)"). `max` that is not a whole number greater than 1 throws.

### 2.15 FileUploader

**Exports:** `FileUploader`. **Purpose:** a drop zone and a file list. Uploads to an S3-compatible storage (MinIO in the stack) through the upup engine.

**Variants:** `files` (bindable); `sources` (default `['local']`; also `'camera'`, `'microphone'`, `'screen'`, `'url'`); `upload` (endpoint or server function); `autoUpload`; `accept` (extensions, MIME types); `maxFiles`, `maxFileSize`, `minFileSize`, `maxTotalFileSize`; `description`; `showLimits`; `labels` (translate for SET-20); `uploader` (bindable, to pause, resume, cancel); `onFilesAdded`, `onFileRemoved`, `onReject(rejections)`, `onUploadComplete`, `onUploadError`.

**States and tokens:** the drop zone and buttons follow `Button` standard and subtle states. The file row: name `--fs-text-primary`, size `--fs-text-secondary`, progress `ProgressBar` (Section 3.4), error `--fs-system-critical`.

**PRD use and limits:**

| Use | `accept` | Limits | PRD |
|---|---|---|---|
| Import a course ZIP | `.zip` | 1 file | CRS-21, CRS-19 |
| SCORM package | `.zip` | 1 file | CRS-14 |
| Import courses or batches from a data file | `.xlsx`, `.csv` | 1 file | CRS-15, BAT-15 |
| Lesson image | `.jpg`, `.jpeg`, `.png` | image size | LSN-02 |
| Lesson video | `.mp4`, `.mov` | video size | LSN-03 |
| Lesson audio | `.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac` | audio size | LSN-04 |
| Lesson PDF | `.pdf` | 1 file | LSN-05 |
| Assignment submission | PDF, image, document; audio with `sources={['local', 'microphone']}` | by type | ASG-02 |
| Logo, favicon, cover image, badge image | `.png`, `.svg`, `.jpg` | size per slot (I-6) | SET-02, USR-12, BDG-01 |

**Rules:** show the accepted types and the size limit in `description` (`showLimits`). A rejected file shows an `InfoBar` `status="warning"` with the reason (A-8). Only users who can open the lesson can get its files (LSN-06): the upload endpoint checks the permission on the server (NFR-05); the UI shows "Uploading…" and then the file.

## 3. Feedback

### 3.1 InfoBar

**Exports:** `InfoBar`. **Purpose:** an inline status message.

**Variants:** `status` information (default) \| attention \| warning \| critical \| success; `style` inline (default) \| multiline; `title`; `headingLevel` 1 to 6 (default 3); `icon` (replace the icon of the status); `iconSize` (default 20); `hideCloseButton`; message (children).

**Tokens:**

| Part | `--fs-*` | Semantic token |
|---|---|---|
| Background | `--fs-card-background-secondary` (`#FAFAFA` / `#323232`) | `colorNeutralCardBackgroundSecondary` |
| Stroke | `--fs-card-stroke-default` | `colorNeutralStroke1` |
| Radius | `--fs-control-border-radius` (4 px) | `radius-control` |
| Text | `--fs-text-primary` | `colorNeutralForeground1` |
| Icon | a `BadgeIcon` with `color={status}`: the tokens of `Badge` (Section 3.2) | as `Badge` |
| Background, information and attention | `--fs-card-background-secondary` (grey); no status tint | `colorNeutralCardBackgroundSecondary` |
| Background, warning | `--fs-system-caution-bg` | `colorStatusWarningBackground1` |
| Background, critical | `--fs-system-critical-bg` | `colorStatusDangerBackground1` |
| Background, success | `--fs-system-success-bg` | `colorStatusSuccessBackground1` |

Default icons of the library: information `InfoFilled`, attention `ErrorCircleFilled`, warning `WarningFilled`, critical `DismissCircleFilled`, success `CheckmarkFilled`. Pass a custom `icon` for `attention` (for example `InfoRegular`): the default error circle reads as an error, and attention is not an error (DESIGN.md Section 4.3).

Accessibility: the container has `role="alert"` for `critical` and `role="status"` for the other severities (library). The close button has an accessible name.

**PRD use:** see the table in DESIGN.md, Section 4.3. Put one `InfoBar` at the top of the content region (DESIGN.md Section 5.3). An action inside the message is a `Button appearance="subtle"` or a `Hyperlink`.

**Rules:** a message that the user must act on uses `critical` or `warning` and has an action. A message that closes itself (success) dismisses after 4 s; a warning or an error stays until the user closes it. Do not use an `InfoBar` for a field error; show the field error under the field (A-8).

### 3.2 Badge

**Exports:** `Badge`, `BadgeIcon`. **Purpose:** a status, a count, or a short attribute on an element.

**Variants:** `Badge`: `size` (default 20 px; use 20 for a status with text, 16 for a count), `shape` circular (default) \| rounded \| square, `appearance` filled (default) \| outline \| ghost \| tint, `iconPosition` before \| after, `color` information (default) \| attention \| warning \| success \| critical, `icon`. `BadgeIcon`: presence on an `Avatar` (`status` of `Statuses`).

**Tokens by `color` (from `badge.svelte`).** The names differ from the meaning: `information` is **grey (neutral)**; `attention` is the **accent**.

| `color` | Meaning | `appearance="filled"` bg | Text on the fill | Text when not filled (tint, outline) | `appearance="tint"` bg | Semantic |
|---|---|---|---|---|---|---|
| `information` | Neutral (grey) | `--fs-system-neutral` (`#616161` / `#9F9F9F`) | `--fs-text-on-accent-primary` | `--fs-system-neutral` | `--fs-system-neutral-bg` | `colorStatusNeutralForeground1`, `…Background1` |
| `attention` | Accent | `--fs-system-attention` (`#2C368B` / `#DDE4FD`) | `--fs-text-on-accent-primary` | `--fs-accent-text-primary` | `--fs-system-attention-bg` | `colorStatusAttentionForeground1`, `…Background1` |
| `warning` | Caution | `--fs-system-caution` | `--fs-text-on-accent-primary` | `--fs-system-caution-text` (automatic: 50 % darker) | `--fs-system-caution-bg` | `colorStatusWarningForeground1`, `…Background1` |
| `success` | Success | `--fs-system-success` | `--fs-text-on-accent-primary` | `--fs-system-success-text` | `--fs-system-success-bg` | `colorStatusSuccessForeground1`, `…Background1` |
| `critical` | Danger | `--fs-system-critical` | `--fs-text-on-accent-primary` | `--fs-system-critical-text` | `--fs-system-critical-bg` | `colorStatusDangerForeground1`, `…Background1` |

Size rules of the library: the text size is the badge size ÷ 2; the icon width is the size ÷ 1.5; line height `--fs-caption-line-height`. A 20 px badge shows 10 px text. **A status with text uses `size={24}` (12 px text, 16 px icon) and `shape="rounded"` (pill).** A count uses `size={16}` or `{20}`, `shape="circular"`, no text icon.

**Status badge recipe (DESIGN.md Section 4.3):** `<Badge appearance="tint" color="success" size={24} shape="rounded" icon={CheckmarkRegular}>Published</Badge>`. Neutral statuses (Draft, Hidden, Submitted) use `color="information"`.

**The AI badge:** `<Badge appearance="outline" size={24} shape="rounded" icon={SparkleRegular}>AI</Badge>`. The default `color` (`information`, grey) is correct: the badge is neutral and must not imply approval (FBK-04).

**PRD use:** all statuses (quiz, attempt, answer, result, evaluation, save state), "Not final" (QZ-73), notification counts, "Pending — 3 answers to score".

**Rules:** `information` = grey, `attention` = accent (DESIGN.md D-10). `--fs-system-neutral` is `#616161` in light mode (override, `01-tokens.md` Section 6) so that the grey badge passes AA in every appearance. Use `tint` for a status on a light surface, `filled` in a page header or on an image, `outline` for the AI badge. Do not use `ghost`. A badge with only a count has an `aria-label`.

### 3.3 Tag and TagGroup

**Exports:** `Tag`, `TagGroup`. **Purpose:** an attribute, a person, or a removable value.

**Variants:** `Tag`: `appearance` filled (default) \| outline \| brand; `size` extra-small \| small \| medium (default); `shape` circular (default) \| rounded \| square; `disabled`; `selected`; `dismissible`; `interactive` (a primary action); `value`; `icon` or `media` (not both); `secondaryText`; `dismissLabel`; `onDismiss`; `onclick`. `TagGroup`: `shape`, `size`, `appearance`, `disabled`, `dismissible`, `selectedValues` (bindable), `onTagSelect`, `onDismiss`, `role` (default `toolbar`).

**States and tokens:** the same as `PillButton` (Section 1.4): filled rest `--fs-control-fill-secondary`, brand `--fs-system-attention-bg` + `--fs-accent-text-primary`, selected `--fs-accent-fill-default` + `--fs-text-on-accent-primary`, focus `--fs-focus-stroke-outer`. Shape circular (pill).

**PRD use:** subjects (SUB-01 to SUB-03), course tags (CRS-03), keywords (BAT-14), the question type in a table (QZ-10 to QZ-13), a user role (USR-08), the chosen values of a `TagPicker` (Section 2.8), instructors of a batch (BAT-07) with `media` = `Avatar`.

**Rules:** a plain tag is a static `span`. Use `dismissible` only where the user removes the value (then you remove it from your data in `onDismiss`, G-6). Use `interactive` only for a tag with a primary action (open the subject). Do not put an interactive `Tag` inside a `TagPicker`.

### 3.4 ProgressBar

**Exports:** `ProgressBar`. **Purpose:** the progress of an operation or a measure.

**Variants:** `value` (bindable number; leave unset for indeterminate), `min` (0), `max` (100), `hideRail`, `status` paused \| error \| success.

**Tokens:** track `--fs-accent-fill-default` (`colorBrandBackground`); rail `--fs-control-stroke-default` (`colorNeutralStroke1`); paused `--fs-system-caution`; error `--fs-system-critical`; success `--fs-system-success`. Transition `--fs-slow-duration` `--fs-point-to-point`.

**PRD use:** course progress (PRG-12), program progress (PGM-05), scoring progress ("42 of 60 answers scored"), time remaining during an attempt (QZ-21, with the countdown text, never alone), upload progress (Section 2.15), saving (indeterminate, NFR-03), enrollment completion (ENR).

**Rules:** a determinate bar has a text label with the percentage (tabular numbers). The exam bar uses `status` for the color thresholds: default → `paused` (warning) at 25 % → `error` (danger) at 10 % (QZ-22), with the text and an icon (A-7, M-5). Do not animate the bar in reduced motion.

### 3.5 ProgressRing

**Exports:** `ProgressRing`. **Purpose:** a short, indeterminate action of one control.

**Variants:** `value`, `min`, `max`, `indeterminate`, `hideRail`, `size` (default 32; use 16 inline), `status` paused \| error \| success.

**Tokens:** as `ProgressBar`.

**PRD use:** "Checking…" during the finalize checks (QST-02), "Generating AI suggestion…" (AIF-10, background task), the sign-in wait (I0).

**Rules:** prefer a `Skeleton` for a page region (M-4). A ring has an accessible name (`aria-label="Checking"` or `role="status"` text next to it).

### 3.6 Skeleton

**Exports:** `Skeleton`. **Purpose:** a placeholder while content loads.

**Variants:** `as` div \| span; `animation` wave (default) \| pulse; `shape` circular \| rounded (default) \| square; `justify` (full width); size through `width`, `height`, `style`, `class`.

**Tokens:** fill `--fs-system-neutral-bg` (`colorStatusNeutralBackground1`); `--fs-control-on-image-fill-default` on an image; duration `--fs-extra-slow-duration`.

**PRD use:** the table region before the first page of data (teacher queue, gradebook), the quiz summary card, the student answer pane.

**Rules:** the skeleton has the size and the layout of the content it replaces. Reduced motion sets the animation duration to 0 (the library). No skeleton shimmer loop during an attempt after the question is loaded (M-3).

### 3.7 Avatar, AvatarGroup, Persona

**Exports:** `Avatar`, `AvatarGroup`, `Persona`. **Purpose:** a person or an entity.

**Variants:** `Avatar`: `name` (gives the initials), `image={{ src }}`, `size` (default 48; use 24 in a table cell, 32 in a list, 42 in a header), `shape` circular (default) \| rounded \| square, `color` (a `Colors` value or `'colorful'`; default attention), `initials`, `idForColor`, `icon`, `badge` (`{ status, outOfOffice }`), `active`, `activeAppearance` ring \| shadow \| ring-shadow. `AvatarGroup`: `items` (AvatarProps[]), `max`, `size` (default 32), `layout` stack (default) \| spread \| pie \| stack-pie, `overflowLabel`, `overflowTooltip`. `Persona`: `name`, `size` (default 42), `primaryText`, `secondaryText`, `tertiaryText`, `textPosition` right (default) \| top \| bottom \| left, `textAlign`, `presence`, `presenceOnly`, `avatarProps`.

**Tokens:** initials or icon fg `--fs-text-on-accent-primary` on `--fs-system-attention` (or the system color of `color`); presence `--fs-system-neutral`, `-attention`, `-caution`, `-success`, `-critical` and their `-text` variants; text `--fs-text-primary`, `--fs-text-secondary`; overflow button `--fs-control-fill-*`; active ring `--fs-shadow-flyout`.

**PRD use:** the student column of the gradebook (GRB-05) and of a submission row (QZ-41); the assessor in a feedback card when `show_assessor_name` is on (TRC-07, X-11); instructors of a batch as an `AvatarGroup` (BAT-02); the current user in the title bar (SET-24 view switch nearby); the public profile header (USR-12); the unassigned-answer count is not a presence (use a `Badge`).

**Rules:** in a table, a `Persona` with `size={24}` and `secondaryText` = email. When the assessor name is hidden (TRC-07), show "Assessor" with a neutral `Avatar` without initials.

## 4. Overlays

### 4.1 Tooltip

**Exports:** `Tooltip`. **Purpose:** a short description of a control.

**Variants:** `content` (string, snippet, or component); `relationship` label (default) \| description \| inaccessible; `placement`; `withArrow`; `openDelay` (100), `hideDelay` (300); `preventClose`; `target` (an element elsewhere); `positionConfig`.

**Tokens:** bg `--fs-acrylic-background-default` (`colorNeutralBackgroundFlyout`); stroke `--fs-control-surface-stroke-flyout`; no shadow in the library; radius `--fs-control-overlay-border-radius` (7 px); text `--fs-text-primary`; noise `--fs-acrilic-noise`.

**Usage:**

```svelte
<Tooltip content="Delete the draft" relationship="description" withArrow>
	{#snippet children(attrs)}
		<Button {...attrs} appearance="subtle" icon={DeleteRegular} aria-label="Delete draft" />
	{/snippet}
</Tooltip>
```

**PRD use:** icon-only buttons (I-4), the info badge of a `Label` (`tooltipContent`), a truncated essay preview in a table cell, "Why is this disabled?" with `disabledFocusable`.

**Rules:** `relationship="description"` when the target has a name. `relationship="label"` only when the target has no name. A tooltip is not a substitute for a label. Not on a phone (no hover): show the text inline.

### 4.2 Flyout

**Exports:** `Flyout`. **Purpose:** a floating surface without a trigger. You anchor it and close it yourself.

**Variants:** `floating` (positions with floating-ui), `reference` (the element), `placement` (default `bottom`), `offset` (default 8; set 4 for a menu-like anchor), `roundCorners` all \| top \| bottom \| left \| right, `placementConfig`, `onPlacementChange`.

**Tokens:** bg `--fs-acrylic-background-default` (`colorNeutralBackgroundFlyout`); shadow `--fs-shadow-flyout` (`shadow-16`); stroke `--fs-control-surface-stroke-flyout`; radius `--fs-control-overlay-border-radius`; noise `--fs-acrilic-noise`; text `--fs-text-primary`.

**PRD use:** the surface of the command menu (SET-15, 03, Section 2.6); the palette picker for the card color (CRS-02, I-8); the history popover of a score (TRC-03).

**Rules:** show and hide with `hidden` or `{#if}`; close on Escape and on an outside click. The content has a 16 px padding (`space-16`) and a maximum width of 360 px, except the command menu (480 px).

### 4.3 Menu

**Exports:** `Menu`, `MenuTrigger`, `MenuPopover`, `MenuList`, `MenuItem`, `MenuItemCheckbox`, `MenuItemRadio`, `MenuItemSwitch`, `MenuDivider`, `MenuGroup`, `MenuCommandBar`, `MenuCommandBarItem`, `ContextMenuTrigger`.

**Variants:** `Menu`: `hasIcons`, `hasCheckmarks`, `open`, `onOpenChange(event, open)`, `checkedValues` (`Record<name, string[]>`), `onCheckedValueChange`, `openOnHover`, `openingDelay`, `persistOnItemActivation`, `positionConfig`. `MenuTrigger`: `disabled`, `shape`, `icon`, or a custom trigger snippet that receives `{ state, menuTriggerProps }`. `MenuPopover`: `placement`, `keepMounted`, `positionConfig`. `MenuItem`: `icon`, `secondaryContent`, `subText`, `href`, `disabled`, `onclick` (ButtonProps). `MenuItemCheckbox` / `MenuItemSwitch` / `MenuItemRadio`: `checked` (bindable), `value`, `name`. `MenuGroup`: `header`. `MenuDivider`. `MenuCommandBar`: `position` top \| bottom, `label`, `overflow`, `showLabels`, `showDividers`; `MenuCommandBarItem`: `icon`, `label` (names the item and shows as its tooltip).

**States and tokens:** the popover is a `Flyout` (Section 4.2). Items: rest fg `--fs-text-primary`, bg transparent; hover `--fs-subtle-fill-secondary`; focus 2 px `--fs-focus-stroke-outer`; disabled `--fs-text-disabled`; a checked item shows a checkmark in `--fs-accent-fill-default`. Item radius `--fs-control-inner-border-radius` (3 px). Checkmark transition `--fs-normal-duration`.

**Usage (the pattern of the guide):**

```svelte
<Menu hasCheckmarks bind:checkedValues={sort} onCheckedValueChange={(e, values) => (sort = values)}>
	<MenuTrigger>
		{#snippet children({ state, menuTriggerProps })}
			<Button bind:ref={state.ref} {...menuTriggerProps} appearance="subtle" icon={ArrowSortRegular}>Sort</Button>
		{/snippet}
	</MenuTrigger>
	<MenuPopover>
		<MenuList>
			<MenuItemRadio name="sort" value="student">Student</MenuItemRadio>
			<MenuItemRadio name="sort" value="score" checked>Score</MenuItemRadio>
			<MenuDivider />
			<MenuItemSwitch name="released" checked={showReleased}>Released only</MenuItemSwitch>
		</MenuList>
	</MenuPopover>
</Menu>
```

**PRD use:** the row actions of a table (Open, Move to…, View history, Open attempt again QZ-62); the user menu in the title bar (profile USR-12, color mode USR-14, sign out); sort menus; `ContextMenuTrigger` on a table row for the same actions with a right click; `MenuCommandBar` for the formatting commands of the question editor (LSN-01, later phase).

**Rules:** `checkedValues` and `open` are one-way: write them back from the callbacks. A radio item closes the menu; a checkbox or switch item keeps it open. A destructive item ("Delete draft") has `colorStatusDangerForeground1` text through a class on the item. On a phone, open the same items in a `Drawer position="bottom"` (03, Section 3.4).

### 4.4 Dialog

**Exports:** `Dialog`, `DialogTrigger`, `DialogSurface`, `DialogTitle`, `DialogContent`, `DialogActions`. **Purpose:** a modal task that needs the attention of the user.

**Variants:** `Dialog`: `type` modal (default) \| non-modal \| alert (no dismissal by Escape or outside click), `position` (default `middle-center`; also top-start, top-center, top-end, middle-start, middle-end, bottom-start, bottom-center, bottom-end), `animation` fade \| zoom (default) \| slide \| bounce, `duration` fast \| normal \| slow \| slower \| very-slow \| extra-slow \| ms \| `--var`, `open` (bindable; the attribute alone gives no backdrop and no focus trap), `onOpenChange(open)`. `DialogTrigger`: ButtonProps. `DialogSurface`: the native `<dialog>`; set `style="width: 640px"` when a pattern needs a width. `DialogTitle`: `as` div \| h1 to h6 (default h3). `DialogActions`: `fluid`, `position` start \| center \| end (default).

**Tokens:**

| Part | `--fs-*` | Semantic token |
|---|---|---|
| Surface bg | `--fs-layer-alt` (`#FFFFFF` / `#2B2B2B`) | `colorNeutralBackground1` |
| Surface stroke | `--fs-card-stroke-default` + `--fs-control-surface-stroke-flyout` | `colorNeutralStroke1` |
| Shadow | `--fs-shadow-dialog` (`shadow-64`) | `shadow-64` |
| Backdrop | `--fs-smoke-background-default` | `colorNeutralBackgroundInverted` |
| Radius | `--fs-control-overlay-border-radius` (7 px) | `radius-overlay` |
| Title | `title3`, weight 600, `--fs-text-primary` | — |
| Body | `body`, `--fs-text-primary` | — |
| Actions | `--fs-divider-stroke-default` above; `Button` standard (cancel) and accent (confirm) | — |
| Motion | `--fs-strong-invoke` enter, `--fs-soft-dismiss` / `--fs-fast-dismiss` exit; 0 ms in reduced motion | `duration-normal` |

Width: 35 vw, minimum 320 px, maximum 100 vw − 2 rem (library).

**Usage:**

```svelte
<script>
	let dialog = $state(null);
</script>

<Dialog bind:this={dialog} onOpenChange={(open) => console.log(open)}>
	<DialogTrigger>Finalize quiz</DialogTrigger>
	<DialogSurface>
		<DialogTitle>Finalize this quiz?</DialogTitle>
		<DialogContent>A finalized quiz cannot change. Teachers can see it.</DialogContent>
		<DialogActions>
			<Button onclick={() => dialog.closeDialog()}>Cancel</Button>
			<Button onclick={finalize}>Finalize</Button>
		</DialogActions>
	</DialogSurface>
</Dialog>
```

**PRD use:** Section 5.1 (confirmation), 5.2 (finalize), clone with a new name (QST-09), extra time with minutes and reason (QZ-59), assign or move answers (ASR-11, ASR-16), open an attempt again (QZ-62), release AI feedback warning (AIF-16), camera consent (NFR-08), unsaved changes (SET-17), discard a re-open (SET-17).

**Rules:** the safe action is accent; the destructive action is standard with danger text (S-5). A dialog title names the action ("Delete this draft?"). One dialog at a time; a stacked dialog uses `Drawer` or an `InfoBar` instead. `type="alert"` only when the user must answer (SET-17, AIF-16).

### 4.5 TeachingTip

**Exports:** `TeachingTip`, `TeachingTipHeader`, `TeachingTipFooter`, `TeachingTipPreview`. **Purpose:** a guided hint that points at an element.

**Variants:** `TeachingTip`: `open` (bindable), `onOpenChange`, `target` (element), `placement` (default top), `lightDismiss`, `withArrow`, `positionConfig`. `TeachingTipHeader`: `title`, `headingLevel` (3), `icon`, `description`, `step`, `totalSteps`, `formatStep`. `TeachingTipFooter`: `action` (snippet; put the buttons). `TeachingTipPreview`: media.

**Tokens:** as `Flyout` (Section 4.2): Acrylic bg, flyout stroke, 7 px radius, no shadow in the library.

**PRD use:** the setup checklist for Moderators (SET-13), the first scoring session (a tour of the three panes, SGD-08), the help center highlights (SET-25), "New: release AI feedback" (I4).

**Rules:** a tour has 3 to 5 steps and a skip button. Not during a quiz attempt (M-3). Not on a phone; show the tip as an `InfoBar` instead.

### 4.6 Portal

**Exports:** `Portal`. **Purpose:** render content out of a clipped or stacked container.

**Variants:** `mountNode` (element or selector; default `document.body`), `disabled`.

**Tokens:** none.

**PRD use:** the row-action `Menu` of a scrolling `Table` (teacher queue, gradebook, assignment), the `Tooltip` of a cell inside a virtualized list (G-9).

**Rules:** use `Portal` only when an overlay is clipped. The dialog and the drawer are native `<dialog>` elements; they do not need it.

## 5. Patterns for Phase 1A (compositions of this file)

### 5.1 Confirmation of a destructive action (DESIGN.md S-5)

`Dialog type="alert"`, title = the action in question form, content = one sentence on the result, actions: "Cancel" (standard, first) and the verb (standard, `colorStatusDangerForeground1` text). Use for: Delete draft (QST-07), Remove student (ANL-04), Delete user (USR-10, after a confirmation), Delete batch (BAT-24), Hide quiz (QST-05, not destructive but irreversible in the other direction: use accent for "Hide").

### 5.2 Finalize quiz with a validation summary (QST-02, ASR-09, SGD-06)

`Dialog` with `DialogSurface style="width: 640px"`. `DialogTitle` "Finalize this quiz?". `DialogContent`: an `InfoBar status="critical"` with the list of failed checks; each item is a `Hyperlink` to the field (A-8). When all checks pass: a summary `Card appearance="outlined"` with rows: questions, weights, guide kind per manual question, policy, assignment mode, AI provider. `DialogActions`: Cancel (standard), Finalize (accent, disabled while `ProgressRing` "Checking…" runs). Checks: unique name (QZ-01), close after open (QZ-51), duration more than 0 (QZ-03), one weight more than 0 (WGT-04), a valid guide per manual question (SGD-06), one eligible teacher (ASR-09), "Same subject" has a subject (ASR-03), AI on → provider (AIF-05), duration against the time window (QZ-58 → `InfoBar status="warning"`, not a block).

### 5.3 Form field (A-8, S-2)

`Label` (above, `required` when needed) → the control (full width in a form column) → `caption` hint → `caption` error with an icon (fg `colorStatusDangerForeground1`), `id` linked by `aria-errormessage`. Gap: `space-4` between label and control, `space-4` between control and message, `space-16` between fields.

### 5.4 Assessor feedback and AI suggestion (FBK-01, FBK-03, FBK-04, X-7)

Two `Card`s, stacked with `space-16`:

| Card | Appearance | Background | Title | Content |
|---|---|---|---|---|
| Assessor feedback | `appearance="filled"` | `--lms-brand-tint` (`colorBrandBackground2`) through a class | "Assessor feedback" (`subtitle2`) + `Persona` when `show_assessor_name` (TRC-07) | `Textarea` for the assessor (SGD-08) or static text for the student (FBK-02) |
| AI suggestion | `appearance="outlined"` | `colorNeutralCardBackground` | `Badge appearance="outline" icon={SparkleRegular}` "AI" + "AI suggestion" | Static text; footnote `caption`: "AI text is a suggestion. It is not a score." (AIF-06). State "Generating…" with `ProgressRing size={16}` (AIF-10). State "AI feedback not available" for a file, image, or audio (AIF-15). |

The scoring guide is never in the student view (SGD-13, X-8). The assessor sees the guide in pane 1 of the scoring workspace (03, Section 5.1).

### 5.5 Autosave indicator (BAT-16, NFR-03, S-6)

A `caption` with a 16 px glyph at the right of the page header: "Saving…" (`ProgressRing size={16}` indeterminate) → "Saved" (`CheckmarkRegular`, `colorStatusSuccessForeground1`, dismiss after 2 s) → "Unsaved changes" (`Badge color="warning" appearance="tint"`) → "Could not save. Retry." (`InfoBar status="critical"` with a Retry button). Never a dialog during an attempt (QZ-27).

### 5.6 Validation summary (A-8)

An `InfoBar status="critical"` with `title="Fix {n} items before you continue"` and a list of `Hyperlink`s, one per error, each to the field `id`. It sits at the top of the content region, under the page header. The first error field gets the focus.

## 6. Components by increment (PRD `05-development-and-release-plan.md`)

| Increment | Components of this file |
|---|---|
| I0 Foundation | `Button`, `Hyperlink`, `Label`, `TextBox`, `Dropdown`, `Checkbox`, `ToggleSwitch`, `Avatar`, `Persona`, `InfoBar`, `Dialog`, `Tooltip` |
| I1 Authoring | `NumberBox`, `Textarea`, `RadioButton`, `SegmentedControl`, `TagPicker`, `DatePicker`, `CalendarDatePicker`, `TimePicker`, `Tag`, `Badge`, `Menu`, `Skeleton`, `ProgressRing` |
| I2 Examination | `Textarea` (essay), `RadioButton`, `Checkbox`, `ProgressBar` (countdown), `InfoBar`, `Dialog` |
| I3 Manual scoring | `SplitButton`, `Menu` + `ContextMenuTrigger`, `Portal`, `Tooltip`, `Persona`, `Badge`, `ProgressBar`, `Dialog` |
| I4 AI feedback | `ToggleSwitch`, `Dropdown`, `TextBox` (password), `Badge` (AI), `ProgressRing`, `InfoBar`, `Dialog` (release warning) |
| I5 Production readiness | `Flyout`, `AutoSuggestBox` (command menu), `TeachingTip`, `Skeleton`, all phone variants |
| I6 Complete ENR | `LiteFilter`, `PillButton`, `TagPicker` (bulk enroll), `Tag`, `FileUploader` |
| Later | `Rating` (CRS-20, BAT-40), `FileUploader` (lesson content, SCORM), `AvatarGroup` |

## 7. Components of the library that this system does not use

| Component | Reason |
|---|---|
| `ColorPicker` | The brand guide does not permit free colors. The card color is a palette selection (DESIGN.md I-8). |
| `Slider` | No PRD need. Audio speed is in `MediaPlayer`. |
| `FlipView`, `PipsPager`, `ScrollBar`, `AnnotatedScrollBar` | No PRD need. Lists use "Load more" or a page number `NumberBox`. |
| `DropdownSelect` | Only in settings forms on Chromium (Section 2.6). |
| `MediaPlayer` | Later phase only (LSN-03, LSN-04); see 03, Section 3.6. |

## 8. Rules of this file

| ID | Rule |
|---|---|
| R-1 | One accent `Button` per view (DESIGN.md C-2). |
| R-2 | Every input has a `Label` (S-4). An icon-only button has `aria-label` and a `Tooltip relationship="description"`. |
| R-3 | Field errors are under the field; a summary is at the top of a long form (A-8). |
| R-4 | A destructive action is confirmed with a `Dialog type="alert"`; the destructive button is standard with danger text (S-5). |
| R-5 | Use `Dropdown` by default. `RadioButton` or `SegmentedControl` for 2 to 4 visible options. `AutoSuggestBox` for a long list. |
| R-6 | A `ToggleSwitch` is for an immediate result. A `Checkbox` is for a form with a Save button. |
| R-7 | A status is a `Badge` (`information` = grey, `attention` = accent, `warning`, `success`, `critical`), `size={24}`, `shape="rounded"`, with an icon (D-10, C-5). An attribute (subject, tag, role, type) is a `Tag`. |
| R-8 | Status colors come only from the `status` / `color` props. Never set a status color with a class. |
| R-9 | Pick a date with `DatePicker` on a phone and `CalendarDatePicker` on a desktop; always with a `TimePicker` and the time zone (X-4). |
| R-10 | Not on a phone: `Tooltip`, `TeachingTip`, a hover `Menu` (open it from a button), `SplitButton` (use two buttons). |

## 9. History

| Version | Change |
|---|---|
| 0.1 | First version. Specs for 5 action, 17 input, 7 feedback, and 6 overlay components, with variants, states, `--fs-*` bindings, PRD use, and the Phase 1A patterns. Excludes the components without a PRD use. |
