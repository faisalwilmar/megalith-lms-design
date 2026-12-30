# 01 — Design Tokens: Muhammadiyah × Fluent 2 × FluentUI Svelte

| Item | Value |
|---|---|
| Version | 0.2 (Draft) |
| Date | 30 December 2026 |
| Source PRD | 1.1 (folder `PRD/`) |
| Component library | `fluentui-svelte` 0.9.2, `fluentui-icons-svelte` |
| Design guide | Fluent 2, <https://fluent2.microsoft.design> |
| Brand guide | PP Muhammadiyah No. 33/KEP/I.0/B/2024, <https://muhammadiyah.or.id/brand-guideline-muhammadiyah/> |
| Writing style | Based on ASD-STE100 |

## 0. How to read this file

A token has three layers. Use the name of the layer that your task needs.

| Layer | Name pattern | Used by | Source of truth |
|---|---|---|---|
| 1. Global | `brand.*`, `green`, `gold`, `red`, `grey` | The accent generator, pen.dev swatches | Section 1 and Section 2 |
| 2. Semantic | `colorBrandBackground`, `colorNeutralForeground1`, `colorStatusSuccessForeground1` | Designers, component specs (`02`, `03`) | Section 4 and Section 5 |
| 3. Implementation | `--fs-*` (library), `--lms-*` (app) | Svelte code and CSS | Section 6 |

Rules:

- R1. A component spec must use a semantic token name. It must not use a hex value.
- R2. Code must use a `--fs-*` or `--lms-*` variable. It must not use a hex value.
- R3. A hex value is correct only when it is in this file.
- R4. The library has no 16-step brand ramp. It has 7 accent slots. Section 2 explains the change from the earlier draft.

## 1. Brand core palette (official)

Source: the brand guide of PP Muhammadiyah (16 July 2024).

| Name | Hex | Official role | Role in the LMS |
|---|---|---|---|
| Hijau Muhammadiyah | `#01A54D` | Primary identity color of the organization. Color of the flag (ART). | Secondary brand. Success status. Certificates. Highlights. |
| Biru Tua (Biru Muhammadiyah) | `#2C368B` | Formal secondary color. Base color of many Amal Usaha identities. | **Primary.** Accent, links, selection, primary actions. |
| Kuning Emas | `#FAED21` | Highlight accent (sun rays). | Warning status. Highlights on dark surfaces. Charts. |
| Merah | `#E8242A` | Contrast accent. | Danger status. Errors. Fail. |
| Black, White | `#000000`, `#FFFFFF` | Base colors. | Neutral surfaces and text. |

The brand guide also gives two ranges for gradients and data. Section 4.5 uses them for charts.

| Range | Steps |
|---|---|
| Cool (blue to yellow) | `#2C368B` `#1D5F82` `#10816F` `#01A54D` `#7CB947` `#BCD03B` `#FAED21` |
| Warm (red to yellow) | `#E8242A` `#EA572D` `#EC782E` `#EE942E` `#F1B12D` `#F4CE2A` `#FAED21` |

Brand constraint (strict):

- C1. Do not introduce a new hue. Derive all tints, shades, and states from the four anchors and from black and white.
- C2. Biru Tua is the primary because the brand guide gives blue to Amal Usaha (schools and universities). Green stays the color of the organization logo. Do not use green for primary actions.
- C3. The typography of the brand guide (El Messiri, LT Internet) does not apply. The LMS uses the font stack of the library (Section 5.6). This is a decision of the product owner.

## 2. Accent ramp (7 slots)

The library reads 7 CSS variables for the accent. The values are RGB triplets, not hex. The library needs triplets to apply alpha.

Method: the accent generator of the library (OKLCH), anchor `base`, input `#2C368B`. The generator is on the home page and on the Getting started page of <https://fluentui-svelte.dev> ("Accent tokens"). The source is `src/site/utils/accent-ramp.ts` in the library repository. Do not calculate the slots by hand.

| Slot | Hex | RGB triplet | OKLCH L | Role (Light) | Role (Dark) |
|---|---|---|---|---|---|
| `--fs-accent-light-3` | `#DDE4FD` | `221, 228, 253` | 0.92 | Brand tint for a light wash | Link text (rest, hover). Attention status text. |
| `--fs-accent-light-2` | `#ACBCFB` | `172, 188, 251` | 0.81 | Subtle brand border (`colorBrandStroke2`) | Accent control fill (rest). Link text (pressed). |
| `--fs-accent-light-1` | `#7387E4` | `115, 135, 228` | 0.65 | Decorative accent only | Focus underline of text inputs. Not for text (4.26:1). |
| `--fs-accent-base` | `#2C368B` | `44, 54, 139` | 0.38 | **Brand anchor.** Accent fill (with override, Section 6). Selected text background. Information status. Brand stroke 1. | Selected text background. |
| `--fs-accent-dark-1` | `#293383` | `41, 51, 131` | 0.36 | Accent fill (library default). Link text (pressed). | — |
| `--fs-accent-dark-2` | `#171C60` | `23, 28, 96` | 0.27 | Link text (rest). Strong text on light surfaces. | — |
| `--fs-accent-dark-3` | `#07043A` | `7, 4, 58` | 0.17 | Link text (hover). Deepest shade. | — |

Notes:

- N1. `dark-1` is visually the same as `base`. The library scales the dark steps from the lightness of the input color. This is normal.
- N2. In dark mode, the accent fill is the light tint `#ACBCFB` with black text. A navy fill with white text cannot pass WCAG AA on a dark surface (the brand navy has 1.35:1 against the dark page). Section 8 shows the measurements.
- N3. `--fs-accent-base` is the only slot that is equal to the official brand hex.

## 3. Accent control states (composited values for pen.dev)

The library uses alpha for hover and pressed. pen.dev needs a solid color. The table gives the color after the alpha is over the page surface. Light page = `#FFFFFF`. Dark page = `#2B2B2B`.

Accent `Button` (reads `--fs-accent-fill-*` and `--fs-text-on-accent-*`):

| State | Light fill | Light text | Dark fill | Dark text |
|---|---|---|---|---|
| Rest | `#293383` → `#2C368B` with override (Section 6) | `#FFFFFF` | `#ACBCFB` | `#000000` |
| Hover | `#4B5497` (fill at 84 %) | `#FFFFFF` | `#8591BD` (fill at 70 %) | `#000000` |
| Pressed | Same as rest. The text is 70 % white → `#C0C3DC`. Stroke `#FFFFFF14`. | `#C0C3DC` | Same as rest. The text is 85 % black → `#1A1C26` (override). Stroke `#00000023`. | `#1A1C26` |
| Focus | Outline 2 px `#1B1B1B`, offset 1 px | — | Outline 2 px `#FFFFFF`, offset 1 px | — |
| Disabled | `#C4C4C4` | `#FFFFFF` | `#4C4C4C` | `#9B9B9B` |

Standard `Button`:

| State | Light fill | Dark fill | Text |
|---|---|---|---|
| Rest | `#FFFFFF`, stroke `#F0F0F0` + bottom-weighted border gradient | `#373737`, stroke `#3A3A3A` | `--fs-text-primary` |
| Hover | `#EEEEEE` | `#3C3C3C` | `--fs-text-primary` |
| Pressed | Same as rest. Stroke `#F0F0F0`. | Same as rest. | `--fs-text-secondary` |
| Disabled | `#FCFCFC`, stroke `#F0F0F0` | `#343434` | `--fs-text-disabled` |

Subtle `Button`, list item, `SideNavItem` (rest is transparent):

| State | Light | Dark |
|---|---|---|
| Hover | `#EDEDED` | `#373737` |
| Pressed | `#F1F1F1`, text `--fs-text-tertiary` | `#333333`, text `--fs-text-tertiary` |
| Disabled | No fill. Text `--fs-text-disabled`. | Same. |

## 4. Semantic color tokens

### 4.1 Brand semantics

| Semantic token (Fluent 2 name) | Light | Dark | `--fs-*` variable |
|---|---|---|---|
| `colorBrandBackground` (rest) | `#2C368B` (10.46:1 with white text) | `#ACBCFB` (11.34:1 with black text) | `--fs-accent-fill-default` |
| `colorBrandBackgroundHover` | `#4B5497` | `#8591BD` | `--fs-accent-fill-secondary` |
| `colorBrandBackgroundPressed` (`Button`) | `#2C368B` (the fill does not change) | `#ACBCFB` | — |
| `colorBrandBackgroundPressed` (other controls) | `#7278B1` (fill at 67 %). White on it is 4.16:1. Use for a glyph only, not for text. | `#7882A8` (fill at 60 %) | `--fs-accent-fill-tertiary` |
| `colorBrandBackgroundDisabled` | `#C4C4C4` | `#4C4C4C` | `--fs-accent-fill-disabled` |
| `colorBrandForegroundOnBrand` (text on accent) | `#FFFFFF` | `#000000` | `--fs-text-on-accent-primary` |
| `colorBrandForegroundOnBrandSecondary` (pressed text) | `#FFFFFFB3` → `#C0C3DC` on rest (6.00:1) | `#000000D9` → `#1A1C26` (override, 9.15:1) | `--fs-text-on-accent-secondary` |
| `colorBrandForegroundLink` (rest) | `#171C60` (15.31:1) | `#DDE4FD` (11.19:1) | `--fs-accent-text-primary` |
| `colorBrandForegroundLinkHover` | `#07043A` | `#DDE4FD` (no change; the underline is the cue) | `--fs-accent-text-secondary` |
| `colorBrandForegroundLinkPressed` | `#293383` | `#ACBCFB` | `--fs-accent-text-tertiary` |
| `colorBrandForeground1` (icons, non-text) | `#2C368B` | `#7387E4` | `--fs-accent-base`, `--fs-accent-light-1` |
| `colorBrandStroke1` (accent control border) | `--fs-elevation-accent-control-border` (gradient) | same | `--fs-elevation-accent-control-border` |
| `colorBrandStroke2` (subtle brand border) | `#ACBCFB` | `rgba(172, 188, 251, 0.3)` → `#525669` on page | app: `--lms-brand-stroke-2` |
| `colorBrandBackground2` (subtle tint) | `#EEEFF6` (selected), `#DFE1EE` (information background) | `#383A40` (selected), `#313131` (information background) | `--fs-system-attention-bg`, app: `--lms-brand-tint` |
| `colorBrandBackgroundSelectedText` | `#2C368B`, text `#FFFFFF` | same | `--fs-accent-fill-selected-text-bg`, `--fs-text-on-accent-selected` |
| `colorBrandFocusUnderline` (text inputs) | `#293383` | `#7387E4` | `--fs-elevation-text-border-focused` |
| `colorBrandStrokeOnBrand` | `#FFFFFF14` (rest), `#FFFFFF66` (hover) | `#FFFFFF14`, `#00000023` | `--fs-control-stroke-on-accent-*` |

Rules:

- B1. Use `colorBrandBackground` for one primary action per view. Do not use it for large surfaces, page backgrounds, or decoration.
- B2. Links use `colorBrandForegroundLink` and an underline. A link must not differ from body text by color only.
- B3. The brand navy on a dark surface has 1.35:1. Do not use `--fs-accent-base` or `--fs-accent-dark-*` as a fill or text color in dark mode.

### 4.2 Neutral semantics

Where the library uses alpha, the table gives the color over the page surface.

| Semantic token | Light | Dark | `--fs-*` variable |
|---|---|---|---|
| `colorNeutralBackground1` (page, `AppSurface`) | `#FFFFFF` | `#2B2B2B` | `--fs-layer-alt` (over `--fs-solid-background-base`) |
| `colorNeutralBackground2` (window, Mica base) | `#F3F3F3` | `#202020` | `--fs-solid-background-base` |
| `colorNeutralBackground3` (title bar) | `#EEEEEE` | `#1C1C1C` | `--fs-solid-background-secondary` |
| `colorNeutralBackground4` (tertiary solid) | `#F9F9F9` | `#282828` | `--fs-solid-background-tertiary` |
| `colorNeutralBackground5` (quaternary solid) | `#FFFFFF` | `#2C2C2C` | `--fs-solid-background-quaternary` |
| `colorNeutralBackgroundFlyout` (Acrylic) | `#FCFCFC` | `#2C2C2C` | `--fs-acrylic-background-default` |
| `colorNeutralCardBackground` (`Card` filled) | `#FFFFFF` | `#363636` | `--fs-card-background-default` |
| `colorNeutralCardBackgroundSecondary` | `#FAFAFA` | `#323232` | `--fs-card-background-secondary` |
| `colorNeutralCardBackgroundTertiary` | `#FFFFFF` | ≈ `#424242` | `--fs-card-background-tertiary` |
| `colorControlFillRest` (standard control, input) | `#FFFFFF` | `#373737` | `--fs-control-fill-default` |
| `colorControlFillHover` | `#EEEEEE` | `#3C3C3C` | `--fs-control-fill-secondary` |
| `colorControlFillPressed` | `--fs-control-fill-tertiary` (`Button` standard keeps the rest fill) | same | `--fs-control-fill-tertiary` |
| `colorControlFillDisabled` | `#FCFCFC` | `#343434` | `--fs-control-fill-disabled` |
| `colorInputFillActive` (focus) | `#FFFFFF` | `#222222` | `--fs-control-fill-input-active` |
| `colorSubtleBackgroundHover` (list item, subtle button, `SideNavItem`) | `#EDEDED` | `#373737` | `--fs-subtle-fill-secondary` |
| `colorSubtleBackgroundPressed` | `#F1F1F1` | `#333333` | `--fs-subtle-fill-tertiary` |
| `colorNeutralBackgroundInverted` (dialog smoke) | `#0000004D` → `#B2B2B2` | `#0000004D` → `#1E1E1E` | `--fs-smoke-background-default` |
| `colorNeutralForeground1` | `#1B1B1B` (17.22:1) | `#FFFFFF` (14.16:1) | `--fs-text-primary` |
| `colorNeutralForeground2` | `#616161` (6.19:1) | `#CFCFCF` (9.07:1) | `--fs-text-secondary` |
| `colorNeutralForeground3` | `#707070` (override, 4.95:1) | `#9B9B9B` (5.11:1) | `--fs-text-tertiary` |
| `colorNeutralForegroundDisabled` | `#A3A3A3` | `#787878` | `--fs-text-disabled` |
| `colorNeutralStroke1` (control, card outlined) | `#F0F0F0` | `#3A3A3A` | `--fs-control-stroke-default` |
| `colorNeutralStroke2` (hover, disabled) | `#D6D6D6` | `#3F3F3F` | `--fs-control-stroke-secondary` |
| `colorNeutralStrokeAccessible` (scroll bar, slider) | `#636363` | `#9F9F9F` | `--fs-control-strong-stroke-default` |
| `colorNeutralStrokeDisabled` | `#00000037` | `#FFFFFF28` | `--fs-control-strong-stroke-disabled` |
| `colorNeutralStrokeCardSolid` | `#EBEBEB` | `#1C1C1C` | `--fs-card-stroke-solid` |
| `colorNeutralDividerStroke` | `#F0F0F0` | `#3C3C3C` | `--fs-divider-stroke-default` |
| `colorStrokeFocusOuter` | `#1B1B1B` | `#FFFFFF` | `--fs-focus-stroke-outer` |
| `colorStrokeFocusInner` | `#FFFFFFB3` | `#000000B3` | `--fs-focus-stroke-inner` |

Rules:

- N1. The library default for `--fs-text-tertiary` in light mode is `#8D8D8D` (3.32:1). Section 6 overrides it to `#707070` (4.95:1) for NFR-10.
- N2. Disabled text is exempt from WCAG 1.4.3. Do not use the disabled color for information that the user must read.
- N3. Use `colorNeutralForeground3` for placeholders and tertiary metadata only. Use `colorNeutralForeground2` for metadata that the user must read ( assessor name, dates, counts).

### 4.3 Status semantics

Each status has one official anchor. The system derives the other values from the anchor in OKLCH. The rule for each value is in the table "Derivation".

| Token | Derivation |
|---|---|
| `*Foreground1` | Anchor, changed in lightness in steps of 0.005, until the contrast with `*Background2` is ≥ 4.5:1 |
| `*Background1` | Anchor at the tint ratio over the page surface |
| `*Background2` | Anchor at the strong tint ratio over the page surface |
| `*Background3` | Equal to `*Foreground1`. White text (light) or black text (dark). |
| `*Border1` | Anchor, if the contrast with the page is ≥ 3:1. If not, the anchor changed in lightness until it is ≥ 3:1 |

**Success (anchor Hijau `#01A54D`; light tints 12 % and 22 %; dark tints 18 % and 30 %)**

| Token | Light | Dark | `--fs-*` variable |
|---|---|---|---|
| `colorStatusSuccessForeground1` | `#147438` (5.86:1 on page, 4.55:1 on Background2) | `#4ACD73` (6.93:1, 4.56:1) | `--fs-system-success` |
| `colorStatusSuccessBackground1` | `#E1F4EA` | `#234131` | `--fs-system-success-bg` |
| `colorStatusSuccessBackground2` | `#C7EBD8` | `#1E5035` | app: `--lms-success-bg-2` |
| `colorStatusSuccessBackground3` | `#147438`, white text | `#4ACD73`, black text | app: `--lms-success-bg-3` |
| `colorStatusSuccessBorder1` | `#01A54D` (3.24:1) | `#01A54D` (4.38:1) | app: `--lms-success-border` |

**Warning (anchor Kuning Emas `#FAED21`; light tints 24 % and 40 %; dark tints 18 % and 30 %).** The library token name is `caution`. The component prop value is `warning`.

| Token | Light | Dark | `--fs-*` variable |
|---|---|---|---|
| `colorStatusWarningForeground1` | `#797206` (4.97:1, 4.54:1) | `#FAED21` (11.60:1, 4.92:1) | `--fs-system-caution` |
| `colorStatusWarningBackground1` | `#FEFBCA` | `#504E29` | `--fs-system-caution-bg` |
| `colorStatusWarningBackground2` | `#FDF8A6` | `#696528` | app: `--lms-warning-bg-2` |
| `colorStatusWarningBackground3` | `#797206`, white text | `#FAED21`, black text | app: `--lms-warning-bg-3` |
| `colorStatusWarningBorder1` | `#A09704` (3.03:1) | `#FAED21` (11.60:1) | app: `--lms-warning-border` |

**Danger (anchor Merah `#E8242A`; light tints 10 % and 20 %; dark tints 18 % and 30 %).** The library token name is `critical`. The component prop value is `critical`.

| Token | Light | Dark | `--fs-*` variable |
|---|---|---|---|
| `colorStatusDangerForeground1` | `#C2111C` (6.19:1, 4.52:1) | `#FC8378` (5.84:1, 4.57:1) | `--fs-system-critical` |
| `colorStatusDangerBackground1` | `#FDE9EA` | `#4D2A2B` | `--fs-system-critical-bg` |
| `colorStatusDangerBackground2` | `#FAD3D4` | `#64292B` | app: `--lms-danger-bg-2` |
| `colorStatusDangerBackground3` | `#C2111C`, white text | `#FC8378`, black text | app: `--lms-danger-bg-3` |
| `colorStatusDangerBorder1` | `#E8242A` (4.45:1) | `#E8242A` (3.18:1) | app: `--lms-danger-border` |

**Information (accent) and neutral (grey).** The library names differ from the meaning: `Badge` / `Avatar` `color="information"` is **grey** (neutral); `color="attention"` is the **accent**. `InfoBar` `status="information"` is also the accent.

| Token | Light | Dark | `--fs-*` variable |
|---|---|---|---|
| `colorStatusAttentionForeground1` | `#2C368B` | `#DDE4FD` | `--fs-system-attention` |
| `colorStatusAttentionBackground1` | `#DFE1EE` (auto: accent 15 % over white) | `#313131` | `--fs-system-attention-bg` |
| `colorStatusNeutralForeground1` | `#616161` (override, 6.19:1; on the tint 5.9:1) | `#9F9F9F` (5.3:1) | `--fs-system-neutral` |
| `colorStatusNeutralBackground1` | `#EDEDED` | `#323232` | `--fs-system-neutral-bg` |

Rules:

- S1. Status text and icons use `*Foreground1`. A status `InfoBar` uses `*Background1`. A tinted `Badge` uses `*Background2`. A filled `Badge` or `Tag` uses `*Background3`.
- S2. Do not use the anchor `#01A54D` as text on a light surface (3.24:1). Use `colorStatusSuccessForeground1`.
- S3. Do not use the anchor `#FAED21` as text on a light surface (1.22:1). Use `colorStatusWarningForeground1`.
- S4. The `*-text` variants of the library (`--fs-system-success-text`, and so on) are automatic. The library calculates them with `color-mix`. Do not override them.
- S5. Status is not color only. Each status also shows an icon or a text label (WCAG 1.4.1).

### 4.4 App-level brand tokens (`--lms-*`)

The library has no variable for these values. Define them in the app theme file (Section 6).

| Token | Light | Dark | Use |
|---|---|---|---|
| `--lms-brand-tint` | `#EEEFF6` | `#383A40` | Selected list row, selected sidebar item, brand tag |
| `--lms-brand-tint-hover` | `#F7F7FA` | `#333437` | Hover of a brand-tinted item |
| `--lms-brand-stroke-2` | `#ACBCFB` | `#525669` | Subtle brand border |
| `--lms-brand-focus-wash` | `#F4F5F9` | `#313131` | Focus wash for large containers |

### 4.5 Data visualization palette

Use the official cool range, in this order. The numbers are the contrast with the page surface.

| Series | Light (on `#FFFFFF`) | Dark (on `#2B2B2B`) |
|---|---|---|
| 1 | `#2C368B` (10.46) | `#FAED21` (11.60) |
| 2 | `#1D5F82` (6.97) | `#BCD03B` (8.24) |
| 3 | `#10816F` (4.78) | `#7CB947` (5.99) |
| 4 | `#01A54D` (3.24) | `#4ACD73` (6.93) |
| 5 | `#7CB947` (2.36; add a 1 px stroke `#10816F` or a label) | `#ACBCFB` (7.65) |
| 6 | `#BCD03B` (1.72; add a stroke or a label) | `#7387E4` (4.26) |
| 7 | `#FAED21` (1.22; add a stroke or a label) | `#FC8378` (5.84) |

Rules:

- V1. Do not use more than 5 series in one chart. Group the other data as "Other".
- V2. Use the status colors for a status meaning only: pass, fail, pending, at risk.
- V3. Chart text uses the neutral text tokens. Chart text does not use the series colors.

## 5. Non-color tokens

### 5.1 Spacing (4 px grid)

Global ramp from Fluent 2. The app variables are `--lms-space-*`.

| Token | px | Common use |
|---|---|---|
| `space-0` | 0 | — |
| `space-2` | 2 | Icon to text inside a badge |
| `space-4` | 4 | Label to field. Between related chips. |
| `space-6` | 6 | Button icon to label (library small) |
| `space-8` | 8 | Between controls in a toolbar. Between list items. |
| `space-10` | 10 | — |
| `space-12` | 12 | Between fields in a form. Card gap on a phone. |
| `space-16` | 16 | Card padding. Between cards. Page padding on a tablet. |
| `space-20` | 20 | Between form sections |
| `space-24` | 24 | Page padding on a desktop. Between sections. |
| `space-28` | 28 | — |
| `space-32` | 32 | Between page sections |
| `space-36` | 36 | — |
| `space-40` | 40 | — |
| `space-48` | 48 | Between large regions |
| `space-56` | 56 | — |

Rules: use a value from the ramp. Do not use 1, 3, 5, 7, 9, or a value that is not in the ramp, except for optical alignment of an icon.

### 5.2 Radius

| Token | Value | `--fs-*` variable | Use |
|---|---|---|---|
| `radius-inner` | 3 px (`0.188rem`) | `--fs-control-inner-border-radius` | Inner element of a control |
| `radius-control` | 4 px (`0.25rem`) | `--fs-control-border-radius` | Buttons, inputs, tags, badges (rounded), expanders, info bars, list items, table sort buttons |
| `radius-overlay` | 7 px (`0.4375rem`) | `--fs-control-overlay-border-radius` | Cards, flyouts, menus, dialogs, drawers, tooltips, teaching tips |
| `radius-circular` | 9999 px | none (`shape="circular"`, `50 %`) | Avatar, circular button, badge |

Note: Fluent 2 for web uses 8 px for overlays. The library uses 7 px (Windows convention). Keep 7 px so that the design agrees with the library. Do not override `--fs-control-overlay-border-radius`.

### 5.3 Stroke width

| Token | Value | Use |
|---|---|---|
| `stroke-thin` | 1 px | All control strokes, card outlined, dividers, table lines |
| `stroke-thick` | 2 px | Focus outline of buttons and controls (`0.125rem`) |
| `stroke-focus-link` | 3 px | Focus outline of a hyperlink (`0.188rem`) |

### 5.4 Elevation and shadows

| Token | Library variable | Light value | Use |
|---|---|---|---|
| `shadow-2` | `--fs-shadow-card` | `0 2px 4px #0000000A` | Card filled (rest) |
| `shadow-4` | `--fs-shadow-card-hover` | `0 2px 4px #0000001A` | Card filled (hover) |
| `shadow-8` | `--fs-shadow-tooltip` | `0 4px 8px #00000024` | Tooltip |
| `shadow-16` | `--fs-shadow-flyout` | `0 8px 16px #00000024` | Flyout, menu, teaching tip |
| `shadow-28` | `--fs-shell-shadow-inactive` | `0 16px 32px #00000030, 0 2px 10px #00000026` | Drawer, floating side navigation |
| `shadow-64` | `--fs-shadow-dialog` | `0 32px 64px #00000030, 0 18px 21px #00000026` | Dialog |
| `elevation-control-border` | `--fs-elevation-control-border` | gradient, black 6 % to 16 % | Bottom-weighted border of a standard control (in place of a key shadow) |

The dark values are in `class-darkmode.css`. Use the variable; do not copy the value.

### 5.5 Materials

| Material | Library variables | Use |
|---|---|---|
| Mica (window) | `--fs-solid-background-base`, `--fs-radial-mica-bg` | `AppWindow`. Desktop only. |
| Layer | `--fs-layer-default`, `--fs-layer-alt` | `AppSurface`, dialog surface |
| Acrylic | `--fs-acrylic-background-default`, `--fs-layer-on-acrylic-default`, `--fs-acrilic-noise` | Flyouts, menus, popups. Not on large areas. Not during a quiz attempt. |
| Smoke | `--fs-smoke-background-default` | Dialog backdrop |

### 5.6 Typography

Font stack of the library. Do not override it.

| Token | `--fs-*` variable | Value |
|---|---|---|
| `font-base` | `--fs-font-family-base` | `'Segoe UI'`, then `--fs-font-family-fallback` |
| `font-fallback` | `--fs-font-family-fallback` | `'Selawik', -apple-system, ui-sans-serif, system-ui, BlinkMacSystemFont, Roboto, Oxygen-Sans, Ubuntu, Cantarell, Helvetica Neue, sans-serif` |
| `font-monospace` | `--fs-font-family-monospace` | `'Consolas', 'Courier New', Courier, monospace` |
| `font-numeric` | `--fs-font-family-numeric` | `Bahnschrift`, Segoe UI, fallback |

Type ramp:

| Style | Size / line height | `--fs-*` variables | Use |
|---|---|---|---|
| `display` | 68 / 92 px | `--fs-display-font-size`, `--fs-display-line-height` | Not used in the portal. Marketing only. |
| `title-large` | 40 / 52 px | `--fs-title-large-*` | Setup wizard title (SET-26). Maximum one per page. |
| `title` | 32 / 40 px | `--fs-title-*` | Not used in the portal. |
| `title2` | 28 / 36 px | `--fs-title2-*` | Page title on a wide screen |
| `title3` | 24 / 32 px | `--fs-title3-*` | Page title (default). Dialog title. |
| `subtitle` | 20 / 28 px | `--fs-subtitle-*` | Section heading |
| `subtitle2` | 18 / 24.75 px | `--fs-subtitle2-*` | Card title. `Button` large. |
| `body` | 16 / 22 px | `--fs-body-*` | UI text. `Button` medium. Input text. Essay reading text (with `reading-line-height`). |
| `body2` | 14 / 20 px | `--fs-body2-*` | Dense table cells. Secondary UI text. |
| `caption` | 12 / 16.8 px | `--fs-caption-*` | Labels. Timestamps. Badges. `Button` small. |
| `caption2` | 10 / 14 px | `--fs-caption2-*` | Charts only. Never for text that the user must read. |

App tokens:

| Token | Value | Use |
|---|---|---|
| `--lms-reading-line-height` | `1.6` | Essay text, question text, lesson content (`body` size) |
| `--lms-reading-width` | `720px` | Maximum width of a reading column |
| `--lms-form-width` | `640px` | Maximum width of a form column |
| `font-weight-regular` | 400 | Body |
| `font-weight-semibold` | 600 | Headings (library `typography.css`) |
| `font-weight-bold` | 700 | Emphasis only (`stronger`) |

Rules:

- T1. Use `font-variant-numeric: tabular-nums` for the countdown, scores, weights, and counts in a column.
- T2. Use sentence case for all UI text. Do not use all capitals.
- T3. The minimum size for text that the user must read is 12 px. The minimum for body text on a phone is 16 px.

### 5.7 Motion

| Token | `--fs-*` variable | Value | Use |
|---|---|---|---|
| `duration-fast` | `--fs-fast-duration` | 167 ms | Hover and pressed transitions |
| `duration-normal` | `--fs-normal-duration` | 333 ms | Flyout, menu, tooltip enter and exit |
| `duration-slow` | `--fs-slow-duration` | 500 ms | Drawer, dialog, page transition |
| `curve-invoke` | `--fs-strong-invoke` | `cubic-bezier(0.13, 1.62, 0, 0.92)` | Control invoke |
| `curve-fast-dismiss` | `--fs-fast-dismiss` | `cubic-bezier(0, 0, 0, 1)` | Fast dismiss |
| `curve-soft-dismiss` | `--fs-soft-dismiss` | `cubic-bezier(1, 0, 1, 1)` | Soft dismiss |
| `curve-point-to-point` | `--fs-point-to-point` | `cubic-bezier(0.55, 0.55, 0, 1)` | Move from point to point |

Reduced motion: `:root[data-fs-reduced-motion='true']` sets all durations to 0 ms. The app sets it with `getFluentUISvelteContext().methods.setReducedMotion(true | false | null)`. `null` follows the operating system.

### 5.8 Layout constants

| Token | Value | Use |
|---|---|---|
| `breakpoint-phone` | < 600 px | One column. Bottom tab bar (SET-21). |
| `breakpoint-tablet` | 600 px to 1023 px | Side navigation as an icon rail. Two columns where possible. |
| `breakpoint-desktop` | 1024 px to 1439 px | Side navigation expanded or collapsed. |
| `breakpoint-wide` | ≥ 1440 px | Three-pane scoring workspace (SGD-08). |
| `page-padding` | 24 / 16 / 12 px (desktop / tablet / phone) | `AppSurface` padding |
| `touch-target-min` | 44 × 44 px | Minimum size of a touch target on a phone |
| `dialog-width` | Library default: `35vw`, minimum `320px` (20 rem), maximum `100vw − 2rem`. | Set a width on `DialogSurface` only when a pattern needs one (for example `640px` for the finalize summary). |
| `drawer-size` | `small` 320 px (default), `medium` 592 px, `large` 940 px, `full` 100 %, or a CSS length | `Drawer` `size` prop. Use `small` for a form, `medium` for the question editor on a tablet. |
| `table-size` | `extra-small` / `small` / `medium` (default) | `Table` `size` prop. Use `small` for the gradebook. |
| `side-nav-width` | Library default. `bind:collapsed` for the icon rail. | Do not set a custom width. |

## 6. Theme file (implementation)

Create `src/lib/theme/megalith.css`. Import it after the library files, in `+layout.svelte`:

```svelte
<script>
	import 'fluentui-svelte/theme.css';
	import 'fluentui-svelte/reset.css';
	import 'fluentui-svelte/typography.css';
	import 'fluentui-svelte/class-darkmode.css';
	import '$lib/theme/megalith.css';
</script>
```

`class-darkmode.css` is necessary because USR-14 needs light, dark, and system mode. Use `mode-watcher` (`<ModeWatcher />`, `setMode('dark' | 'light' | 'system')`).

Content of `src/lib/theme/megalith.css`:

```css
/* Megalith LMS theme. Import AFTER the fluentui-svelte stylesheets. */

:root {
	/* Accent ramp: Biru Muhammadiyah #2C368B. Source: library accent generator, anchor 'base'. */
	--fs-accent-light-3: 221, 228, 253; /* #DDE4FD */
	--fs-accent-light-2: 172, 188, 251; /* #ACBCFB */
	--fs-accent-light-1: 115, 135, 228; /* #7387E4 */
	--fs-accent-base: 44, 54, 139; /* #2C368B */
	--fs-accent-dark-1: 41, 51, 131; /* #293383 */
	--fs-accent-dark-2: 23, 28, 96; /* #171C60 */
	--fs-accent-dark-3: 7, 4, 58; /* #07043A */

	/* The primary control shows the exact brand hex (C1, C2). */
	--fs-accent-fill-default: rgb(var(--fs-accent-base));

	/* WCAG 2.1 AA (NFR-10). Library defaults are 3.32:1 on white. */
	--fs-text-tertiary: #707070;
	--fs-system-neutral: #616161; /* Badge / Avatar color="information" (grey) */

	/* Status: Success from Hijau Muhammadiyah #01A54D */
	--fs-system-success: #147438;
	--fs-system-success-bg: #e1f4ea;
	/* Status: Warning from Kuning Emas #FAED21 (library name: caution) */
	--fs-system-caution: #797206;
	--fs-system-caution-bg: #fefbca;
	/* Status: Danger from Merah #E8242A (library name: critical) */
	--fs-system-critical: #c2111c;
	--fs-system-critical-bg: #fde9ea;

	/* App tokens */
	--lms-brand-tint: #eeeff6;
	--lms-brand-tint-hover: #f7f7fa;
	--lms-brand-stroke-2: #acbcfb;
	--lms-brand-focus-wash: #f4f5f9;
	--lms-success-bg-2: #c7ebd8;
	--lms-success-bg-3: #147438;
	--lms-success-border: #01a54d;
	--lms-warning-bg-2: #fdf8a6;
	--lms-warning-bg-3: #797206;
	--lms-warning-border: #a09704;
	--lms-danger-bg-2: #fad3d4;
	--lms-danger-bg-3: #c2111c;
	--lms-danger-border: #e8242a;
	--lms-reading-line-height: 1.6;
	--lms-reading-width: 720px;
	--lms-form-width: 640px;
	--lms-space-0: 0px;
	--lms-space-2: 2px;
	--lms-space-4: 4px;
	--lms-space-6: 6px;
	--lms-space-8: 8px;
	--lms-space-10: 10px;
	--lms-space-12: 12px;
	--lms-space-16: 16px;
	--lms-space-20: 20px;
	--lms-space-24: 24px;
	--lms-space-28: 28px;
	--lms-space-32: 32px;
	--lms-space-36: 36px;
	--lms-space-40: 40px;
	--lms-space-48: 48px;
	--lms-space-56: 56px;
}

/* Same selector as class-darkmode.css. Same specificity, so the later file wins. */
:is(html:has(.dark), html.dark):root {
	/* WCAG 2.1 AA. Library default is #00000080 (3.44:1 on the accent fill). */
	--fs-text-on-accent-secondary: #000000d9;

	--fs-system-success: #4acd73;
	--fs-system-success-bg: #234131;
	--fs-system-caution: #faed21;
	--fs-system-caution-bg: #504e29;
	--fs-system-critical: #fc8378;
	--fs-system-critical-bg: #4d2a2b;

	--lms-brand-tint: #383a40;
	--lms-brand-tint-hover: #333437;
	--lms-brand-stroke-2: #525669;
	--lms-brand-focus-wash: #313131;
	--lms-success-bg-2: #1e5035;
	--lms-success-bg-3: #4acd73;
	--lms-success-border: #01a54d;
	--lms-warning-bg-2: #696528;
	--lms-warning-bg-3: #faed21;
	--lms-warning-border: #faed21;
	--lms-danger-bg-2: #64292b;
	--lms-danger-bg-3: #fc8378;
	--lms-danger-border: #e8242a;
}
```

Progressive web app (SET-12, SET-23):

```html
<meta name="theme-color" content="#2C368B" media="(prefers-color-scheme: light)" />
<meta name="theme-color" content="#202020" media="(prefers-color-scheme: dark)" />
```

## 7. pen.dev variables

Create the variables before you draw a component (DESIGN.md, Section 15). The variables are in `design-system.lib.pen`. Read them with `Print(GetVariables())` in the Pencil `execute` tool before you add one.

- pen.dev keeps variables in one flat map per file. There is no named collection. The file is the collection (`megalith-lms`).
- Theme axis: `mode`, values `light` (default) and `dark`. pen.dev registers the axis from the first themed variable.
- Name: the semantic token name from Section 4 and Section 5. Do not change the name.
- Value: the hex from the column "Light" or "Dark". Use the composited value (the color after alpha), because pen.dev does not composite the library alpha. Exceptions, where the token keeps its alpha or needs a flat value:
  - `colorNeutralBackgroundInverted` = `#0000004D` in both modes, so that pen.dev composites the smoke over the page.
  - `colorStrokeFocusInner`, `colorBrandStrokeOnBrand`, `colorBrandStrokeOnBrandHover` keep the 8-digit hex of Section 4.
  - `colorBrandStroke1` = `#00000040` in both modes: the bottom edge of the border gradient of the library.
  - `colorControlFillPressed` = `#FDFDFD` / `#343434` (the tertiary fill over the page). A standard `Button` keeps the rest fill when pressed.
  - `type-*-leading` is a multiple of the font size (the `lineHeight` of pen.dev), not pixels.
- Type: color for `color*`, `accent-*`, `brand-*`, `range-*`, `chart-series-*`; number for `space-*`, `radius-*`, `stroke-*`, the layout and type sizes; string for `font-base`, `font-monospace`, `font-numeric`.
- Shadows are effects on the node, not variables (`shadow-2` to `shadow-64`, Section 5.4).

The file has 169 variables (verified 30 December 2026):

| Group | Count | Variables |
|---|---|---|
| Brand (themed) | 19 | `colorBrandBackground`, `…Hover`, `…Pressed`, `…Disabled`, `…2`, `…SelectedText`, `colorBrandTintHover`, `colorBrandFocusWash`, `colorBrandForegroundOnBrand`, `…OnBrandSecondary`, `…Link`, `…LinkHover`, `…LinkPressed`, `colorBrandForeground1`, `colorBrandStroke1`, `…2`, `colorBrandStrokeOnBrand`, `…OnBrandHover`, `colorBrandFocusUnderline` |
| Neutral background (themed) | 17 | `colorNeutralBackground1` to `5`, `colorNeutralBackgroundFlyout`, `colorNeutralCardBackground`, `…Secondary`, `…Tertiary`, `colorControlFillRest`, `…Hover`, `…Pressed`, `…Disabled`, `colorInputFillActive`, `colorSubtleBackgroundHover`, `…Pressed`, `colorNeutralBackgroundInverted` |
| Neutral foreground (themed) | 4 | `colorNeutralForeground1`, `2`, `3`, `Disabled` |
| Neutral stroke (themed) | 8 | `colorNeutralStroke1`, `2`, `Accessible`, `Disabled`, `CardSolid`, `colorNeutralDividerStroke`, `colorStrokeFocusOuter`, `colorStrokeFocusInner` |
| Status (themed) | 22 | `colorStatusSuccess`, `Warning`, `Danger`: each `…Foreground1`, `…Background1`, `…Background2`, `…Background3`, `…Border1` (15); `colorStatusAttentionForeground1`, `…Background1`; `colorStatusNeutralForeground1`, `…Background1` |
| Charts (themed) | 7 | `chart-series-1` to `7` (Section 4.5; the dark column) |
| Brand anchors | 6 | `brand-blue`, `brand-green`, `brand-gold`, `brand-red`, `brand-black`, `brand-white` |
| Accent ramp (Section 2) | 7 | `accent-light-3`, `accent-light-2`, `accent-light-1`, `accent-base`, `accent-dark-1`, `accent-dark-2`, `accent-dark-3` |
| Brand ranges (Section 1) | 14 | `range-cool-1` to `7`, `range-warm-1` to `7` |
| Spacing | 16 | `space-0`, `space-2`, `space-4`, `space-6`, `space-8`, `space-10`, `space-12`, `space-16`, `space-20`, `space-24`, `space-28`, `space-32`, `space-36`, `space-40`, `space-48`, `space-56` |
| Radius and stroke | 7 | `radius-inner` 3, `radius-control` 4, `radius-overlay` 7, `radius-circular` 9999, `stroke-thin` 1, `stroke-thick` 2, `stroke-focus-link` 3 |
| Layout | 13 | `touch-target-min` 44, `reading-width` 720, `form-width` 640, `page-padding-desktop` 24, `page-padding-tablet` 16, `page-padding-phone` 12, `breakpoint-phone` 600, `breakpoint-tablet` 1024, `breakpoint-wide` 1440, `drawer-size-small` 320, `drawer-size-medium` 592, `drawer-size-large` 940, `dialog-min-width` 320 |
| Type | 23 | `type-<style>-size` and `type-<style>-leading` for `display`, `title-large`, `title`, `title2`, `title3`, `subtitle`, `subtitle2`, `body`, `body2`, `caption`, `caption2`; `reading-line-height` 1.6 |
| Weight and motion | 6 | `font-weight-regular` 400, `font-weight-semibold` 600, `font-weight-bold` 700, `duration-fast` 167, `duration-normal` 333, `duration-slow` 500 |
| Fonts | 3 | `font-base` `Segoe UI`, `font-monospace` `Consolas`, `font-numeric` `Bahnschrift` |

Reference a variable with `$name`: `fill: "$colorBrandBackground"`, `stroke: "$colorNeutralStroke1"`, `padding: "$space-16"`, `cornerRadius: "$radius-overlay"`, `fontFamily: "$font-base"`.

## 8. Contrast certification (WCAG 2.1 AA, NFR-10)

Target: text ≥ 4.5:1, large text ≥ 3:1, UI components and graphical objects ≥ 3:1. Measurements are from the values in this file, over the page surface of each mode.

| Pair | Ratio | Result |
|---|---|---|
| White on `#2C368B` (accent rest, light) | 10.46:1 | Pass |
| White on `#4B5497` (accent hover, light) | 6.99:1 | Pass |
| `#C0C3DC` on `#2C368B` (accent pressed text, light) | 6.00:1 | Pass |
| Black on `#ACBCFB` (accent rest, dark) | 11.34:1 | Pass |
| Black on `#8591BD` (accent hover, dark) | 6.75:1 | Pass |
| `#1A1C26` on `#ACBCFB` (accent pressed text, dark, override) | 9.15:1 | Pass |
| `#616161` on white / on `#EDEDED` (neutral badge, override) | 6.19 / 5.90 | Pass |
| `#ACBCFB` on `#2B2B2B` (accent fill against dark page, UI) | 7.65:1 | Pass |
| `#171C60` on white (link, light) | 15.31:1 | Pass |
| `#DDE4FD` on `#2B2B2B` (link, dark) | 11.19:1 | Pass |
| `#1B1B1B` / `#616161` / `#707070` on white (text 1 / 2 / 3) | 17.22 / 6.19 / 4.95 | Pass |
| `#FFFFFF` / `#CFCFCF` / `#9B9B9B` on `#2B2B2B` (text 1 / 2 / 3) | 14.16 / 9.07 / 5.11 | Pass |
| `#147438` on white / on `#C7EBD8` (success) | 5.86 / 4.55 | Pass |
| `#4ACD73` on `#2B2B2B` / on `#1E5035` (success, dark) | 6.93 / 4.56 | Pass |
| `#797206` on white / on `#FDF8A6` (warning) | 4.97 / 4.54 | Pass |
| `#FAED21` on `#2B2B2B` / on `#696528` (warning, dark) | 11.60 / 4.92 | Pass |
| `#C2111C` on white / on `#FAD3D4` (danger) | 6.19 / 4.52 | Pass |
| `#FC8378` on `#2B2B2B` / on `#64292B` (danger, dark) | 5.84 / 4.57 | Pass |
| `#E8242A` on `#2B2B2B` (danger border, dark, UI) | 3.18:1 | Pass (≥ 3:1) |
| `#01A54D` on `#2B2B2B` (success border, dark, UI) | 4.38:1 | Pass (≥ 3:1) |
| `#2C368B` on `#2B2B2B` (brand navy on dark page) | 1.35:1 | **Fail. Do not use (B3).** |
| `#01A54D` on white (green as text) | 3.24:1 | **Fail. Do not use (S2).** |
| `#FAED21` on white (gold as text) | 1.22:1 | **Fail. Do not use (S3).** |
| `#7387E4` on `#2B2B2B` (light-1 as text, dark) | 4.26:1 | **Fail. Non-text only (N2 note, Section 2).** |
| `#8D8D8D` on white (library default tertiary text and neutral badge) | 3.32:1 | **Fail. Override (N1, Section 6).** |
| `#565E7E` on `#ACBCFB` (library default pressed accent text, dark) | 3.44:1 | **Fail. Override (Section 6).** |

## 9. Rules for change

- G1. Change a value only in this file. Then change `megalith.css` and the pen.dev variable in the same change.
- G2. To change the brand anchor: change the input of the accent generator. Copy the 7 new slots into Section 2 and Section 6. Run the contrast check (Section 8) again.
- G3. Do not add a new semantic token when a token in Section 4 has the same meaning.
- G4. A new token needs an entry in this file, a value for Light and Dark, and a contrast result (if it is a text or UI color).
- G5. When the library version changes, read `node_modules/fluentui-svelte/dist/.../docs/llms.md`. The installed guides win over this file for component props. This file wins for token values.

## 10. History

| Version | Change |
|---|---|
| 0.1 | First version. Corrects the `--fs-*` names of the earlier draft to the real library variables. Replaces the 16-step ramp with the 7 slots of the library. Adds status tokens from the four brand anchors, composited state values for pen.dev, the theme file, and the contrast certification. |
| 0.2 | From the component CSS: cards use the overlay radius (7 px); dialog width and drawer sizes follow the library (`35vw`; 320 / 592 / 940 px, `full`); `--fs-system-neutral` is `#616161` in light mode (the grey badge `color="information"`); the attention and neutral tokens are named by their meaning. Section 7 now lists the 169 variables of `design-system.lib.pen` and the five value exceptions for pen.dev. |
