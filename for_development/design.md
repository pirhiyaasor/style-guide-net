# Net HaMishpat: Design Spec

> Handoff document for the development team, written from the live prototype.
>
> | Screen | Link | File |
> |---|---|---|
> | Home: guest | https://case-view-lawyer-docs-inline.vercel.app/home.html | `home.html` |
> | Home: signed-in lawyer | https://case-view-lawyer-docs-inline.vercel.app/home.html#as=lawyer | `home.html` |
> | Decision search | https://case-view-lawyer-docs-inline.vercel.app/decisions.html | `decisions.html` |
> | Case screen | https://case-view-lawyer-docs-inline.vercel.app/index.html | `index.html` |
>
> **QA rules:** [qa.md](qa.md). Every implementation is checked against that file before merge and before release.
>
> **Figma file:** https://www.figma.com/design/KiNz97JVhOrwxV4AjTYWgM. Pages: Foundations (variables, text and shadow styles) · App Shell (Header ×3, Rail Item ×4 states, Fly-out, Rail, assembled frames) · Components (Button, Input, Radio, Segment, Tab, Tag, Case Menu Row, Table Row) · Screens (39 state screenshots). Note: the Figma file still has the colour values from before the accessibility fixes in section 7.2. **This document wins.**
>
> Every value here was checked against `styles.css`, against each page's own `<style>`, and against computed styles in the browser at 1440×900 and 375×812. State screenshots are in [`screenshots/`](screenshots/).

> [!IMPORTANT]
> **This document defines design only, not content.**
>
> **What it defines:** look and behaviour. Colours, typography, spacing, sizes, structure and layout, components and their states (hover, focus, active, open, disabled), motion, responsiveness and accessibility. Also **behaviour mechanisms**, such as "choosing a case type changes the header fields" or "a fly-out opens to the left of the rail".
>
> **What it does not define:** content. **All content comes from the original site (Net HaMishpat), not from this document and not from the prototype:**
> - Texts, headings and labels
> - Menu items: rail items and their sub-menus, the user menu
> - Select options: case types, courts, proceedings, etc.
> - Table columns, document and decision types, categories
> - Messages, links and navigation targets
> - Case-number formats, data, names and numbers
>
> Any content example in this document, in the screenshots or in Figma (for example "70137-09-24", "ישראל כהן", "תיק בית משפט / תעבורה / ישן", the menu lists) **comes from the prototype and is for illustration only**. Hebrew UI strings are quoted as they appear in the prototype.
>
> **When the original site has an item with no match here:** design it with the matching component in this document. For example, an extra rail item gets the "Rail item" spec, and an extra select option gets the select spec.

---

## Contents
1. [Principles](#1-principles)
2. [Design Tokens](#2-design-tokens)
3. [Page Frame (App Shell): top header + right rail](#3-page-frame-app-shell)
4. [Components and States](#4-components-and-states)
5. [Screens](#5-screens)
6. [Responsiveness](#6-responsiveness)
7. [Accessibility](#7-accessibility)
8. [Supplementary UX Guidelines](#8-supplementary-ux-guidelines)
9. [Appendix: CSS Variables](#9-appendix-css-variables)
10. [Appendix: Screenshot Index](#10-appendix-screenshot-index)

---

## 1. Principles

- **RTL and Hebrew first.** `dir="rtl"`. All spacing and positioning uses logical properties (`margin-inline-start`, `inset-inline-start`, `border-inline-start`), not left/right (IGDS R-RTL-02). In RTL, inline-start = right and inline-end = left, so every value in this document draws exactly as the prototype does today. Numbers (case numbers, dates) keep their own direction.
- **Base: monday Vibe**, with a judiciary brand layer on top: institutional navy `#0a3b8f` instead of Vibe's blue.
- **Two token layers:** primitives (`--brand-navy`, `--ui-border-color` …), and semantic tokens above them (`--fg-1`, `--bg-2`, `--border-1`, `--h1` …). **Code uses only the semantic layer.**
- **Three shades that must never be mixed up:**
  - `--cvs-hover` `#d6e6fa`: hover only.
  - `--brand-tint` `#e8eff9`: "you are here", meaning an active or selected item.
  - `#cadcf5`: the table row whose document is currently open.
- **Shapes:** rectangles with soft corners. Pill (`999px`) only for tags, badges and radios.
- **One font:** Rubik. It covers both Hebrew and Latin.
- **Hebrew only (decided 29.11.2026).** Net HaMishpat is an internal system for lawyers, not a service to the general public, so IGDS R-I18N-01 (Hebrew, Arabic and English for public services) does not apply. There is no LTR or Arabic version at this stage. Logical properties are kept anyway, so one can be added later without rewriting the CSS.

---

## 2. Design Tokens

> **Tokens only (IGDS R-IGDS-03).** Component CSS references a token, never a literal value: no hex, `rgb()`/`rgba()` or shadow literal outside the `:root` block in section 9. Every value that appears in this document has a token name. A value that has none is added to section 9 first, then used. This changes no colour; it means a future colour fix is one line.

### 2.1 Colours: brand

| Token | Value | Use |
|---|---|---|
| `--brand-navy` | `#0a3b8f` | Primary: main button, brand text, rail icons, headings |
| `--brand-navy-hover` | `#082e6f` | Hover on primary |
| `--brand-navy-deep` | `#062356` | Primary pressed or open (login button while its menu is open) |
| `--brand-azure` | `#2a6fdb` | Links **on white only**, focus ring. On any other background a link is `--brand-navy` (see the rule after this table) |
| `--brand-azure-hover` | `#1f5cba` | Hover on links |
| `--brand-tint` | `#e8eff9` | Background of an active or selected item; soft secondary button |
| `--brand-tint-strong` | `#cfdcf0` | Hover border on tint; guest search button |
| `--brand-gold` | `#c8a24a` | Emblem highlight (reserved) |
| `--cvs-hover` | `#d6e6fa` | **Hover** on rows, menu items and rail items |
| `--row-active` | `#cadcf5` | Active row: document open beside the table |
| `--row-last-viewed` | `#e3ecf9` | "Last viewed" row (`.cvs-doclast` / `.dc-rowlast`) |
| `--table-header-bg` | `#eff5fd` | Table header background (`th`) |
| `--table-text` | `#001E40` | Text inside tables and lists (dark blue-black) |

> **Rule: azure text on white only (WCAG 1.4.3, IGDS design-igds §3.3).** `--brand-azure` reaches 4.78:1 on white but fails on every tinted background: `#f4f8fc` 4.48 · `#eff5fd` 4.36 · `#f2f6fd` 4.41 · `#eef3fb` 4.29 · tint 4.13 · hover 3.77 · active row 3.43. On any background other than `#fff`, link and link-button text is `--brand-navy` (7.4:1 or better on all of them). The focus ring stays azure: it is a non-text indicator and needs only 3:1.

### 2.2 Colours: neutrals, text, backgrounds, borders

| Semantic | Primitive | Value |
|---|---|---|
| `--fg-1` | `--primary-text-color` | `#323338` |
| `--fg-2` | `--secondary-text-color` | `#676879` |
| `--fg-3` | `--tertiary-text-color` | `#6c6e81` **(changed from `#9699a6` to meet WCAG 1.4.3: 4.58:1 or better on every neutral background)** |
| `--fg-disabled` **(new)** | – | `#9699a6`: **only** for text and icons in a disabled or unavailable state. Exempt from contrast requirements |
| `--fg-link` | `--link-color` | `#2a6fdb` |
| `--bg-1` | `--primary-background-color` | `#ffffff` |
| `--bg-2` | `--allgrey-background-color` | `#f6f7fb` |
| `--bg-3` | `--ui-background-color` | `#e7e9ef` |
| `--bg-app` | – | `#f4f8fc`: app background (inner screens) |
| Home background | – | `#fff` with a bottom gradient to `#e6eef9` |
| `--border-1` | `--ui-border-color` | `#c3c6d4` |
| `--border-2` | `--layout-border-color` | `#d0d4e4` |
| `--border-field` **(new)** | – | `#878ca0`: border of **input fields** only (input, select, underline, filters). 3.04:1 or better on every neutral background (WCAG 1.4.11). `--border-1` stays for decorative lines: cards, dividers and buttons |
| `--rail-divider` | – | `#e1e6ef`: rail divider |
| `--row-divider` / `--row-divider-alt` | – | `#eef1f6` / `#eceef2`: dividers inside rows |
| `--disabled-background-color` | – | `#ecedf5` (disabled select: `#f7f9fc`) |
| `--backdrop-color` | – | `rgba(41,47,76,.7)` (mobile drawer: `--backdrop-drawer` `rgba(6,30,64,.32)`) |

> ⚠️ **Scope of `--border-field` and the darker placeholder: input fields only.**
> - **Applies to:** form controls the user types into or picks from: `input`, `select`, the underline input (`.dc-input`), the header search fields and the table filter controls (`.cvs-filtbtn` / `.cvs-filt`). The darker placeholder (`--fg-3`) applies only to text **inside** those fields.
> - **Does not apply to:** table borders and row dividers (`--row-divider`, `--border-2`), cards, panels, dividers, buttons, the rail divider, or any other line. Those keep their current values (`--border-1`, `--border-2`, `--rail-divider`, `--row-divider*`) and **do not get darker**.
> - **Why:** WCAG 1.4.11 asks for 3:1 only on the border that identifies a control. Decorative and structural lines are exempt, so darkening them would add visual weight with no accessibility gain.

### 2.3 Colours: semantic states and tags

| State | Value |
|---|---|
| `--positive-color` | `#00854d` |
| `--negative-color` | `#d83a52`: **fills and borders only** (notification badge, error border on a field). Not for text |
| `--negative-text` **(new)** | `#b8233a`: **error text** (field messages, error summaries). 6.29:1 on white, 5.89 on `#f4f8fc`, 5.43 on tint. Replaces `--negative-color` wherever red is used as text (4.23:1 on `#f4f8fc`, below 4.5) |
| `--warning-color` | `#fdab3d`: **background only**, with dark text (`--fg-1` or `#854f0b`) on it. Never as text, as the only colour of an icon, or as a border that carries information (1.9:1 on white; 1.4.3 / 1.4.11). The prototype has no such use today; this rule prevents one |
| Case status "open" `--status-open-bg` / `-fg` | bg `#e8f6ee` / fg `#00734a` |
| Status "closed" / `cvs-statusdone` `--status-closed-bg` / `-fg` | bg `#ffe4d9` / fg `#b4310f` **(changed from `#c2410c`, 4.28:1, to meet 1.4.3: 5.12:1; the same colour as `--status-late-date`)** |
| `cvs-statuswait` `--status-wait-bg` / `-fg` | bg `#fdeeda` / fg `#854f0b` |
| `cvs-statusprog` | bg `--brand-tint` / fg `--brand-navy` |
| Late (`cvs-state-late`) `--status-late-bg` / `-fg`; `--status-late-date` | bg `#f7ded6` / fg `#9e2b12`; late date `#b4310f` |
| Soon (`cvs-state-soon`) `--status-soon-bg` | bg `#e3ecfa` / fg navy |
| Announcement date (home) | bg `#fdeeeb` / fg `#b33d2b` (`--hp-accent-*`) |

**Document-type tags** (`.cvs-typetag`, pill, `400 13px`, padding `2px 9px`). Tokens: `--doctag-<type>-bg` / `-fg`, with `<type>` = `protocols`, `affidavits`, `pleadings`, `decisions`, `motions`, `summations`, `experts`:

| Type (prototype label) | Background | Text |
|---|---|---|
| Protocols (פרוטוקולים) | `#e4f1f8` | `#15728c` |
| Affidavits (תצהירים) | `#ddf2ec` | `#167859` |
| Pleadings (כתבי טענות) | `#eaf2fc` | `#366fac` |
| Case decisions (החלטות בתיק) | `#fbf0d6` | `#8d650c` |
| Motions and orders (בקשות והוראות) | `#ffe9e0` | `#b14a27` |
| Summations (סיכומים) | `#f3edf8` | `#8654a6` |
| Expert opinions (חוות דעת) | `#efecfa` | `#655cbd` |

**Decision-type tags** (`.dc-tag`, pill `400 13px`, padding `2px 10px`; tokens `--dectag-<type>-bg` / `-fg`, `<type>` = `decision`, `judgment`, `order`, `protocol`): Decision (החלטה): tint/navy · Judgment (פסק דין): `#e8f6ee`/`#00734a` · Order (צו): `#fff1e0`/`#b45309` · Protocol and decision (פרוטוקול והחלטה): `#f3f0fb`/`#5b3fa0`.

### 2.4 Typography

Font: `"Rubik", "Segoe UI", Roboto, sans-serif`. Mono: `ui-monospace, "SF Mono", Menlo, Consolas`.

| Role token | Weight / Size / Line-height | Use |
|---|---|---|
| `--display` | 600 / 40 / 52 | – |
| `--h1` | 600 / 30 / 42 | |
| `--h2` | 600 / 24 / 32 | |
| `--h3` | 600 / 18 / 26 | Service card titles |
| `--h4` | 600 / 16 / 22 | |
| `--h5` | 600 / 14 / 20 | |
| `--body-lg` | 400 / 16 / 24 | |
| `--body` | 400 / 14 / 20 | **Default for body** |
| `--body-sm` | 400 / 12 / 16 | |
| `--label` | 500 / 13 / 18 | |
| `--button` | 500 / 14 / 20 | |

Sizes actually used on screens:

| Element | Value |
|---|---|
| Home title `.hp-h1` | 700 35px, navy, centred (mobile 26px) |
| Inner screen title `.dc-title` | 700 26px/1.25, `#1a1a1a` |
| Case title `.cvs-casetitle` | 700 21px/1.3, `#1a1a1a` |
| Card or panel title | 500 17px (`--fg-2` or navy) |
| Field label | 500 12px `--fg-2` (home) / 400 13px `--fg-2` (inner) |
| Rail label | 400 11px/1.25, navy |

> **Small sizes stay (decided 29.11.2026).** The rail label (11px) and the bell badge (10px) are **not** enlarged to the IGDS minimum (12px). No WCAG criterion fails at these sizes; text zoom (1.4.4) still enlarges them.
| Table cell | 400 15px; table header 500 14px `--fg-2` |
| Heading letter-spacing | `--tracking-tight: -0.2px` |

### 2.5 Spacing, radius, shadows and motion

**Spacing scale:** `2 4 8 12 16 20 24 32 40 48 64 80` (`--space-N`).

**Radius:**

| Token | Value | Use |
|---|---|---|
| `--border-radius-small` | 4px | Menu items, rail items |
| – | 6px | Buttons, inputs, selects, icon buttons |
| `--border-radius-medium` | 8px | Dropdowns / fly-outs, table buttons |
| – | 12px | Cards on inner screens |
| – | 14px | Login menu, info popover |
| `--border-radius-big` | 16px | – |
| – | 18–20px | Home cards |
| `--border-radius-pill` | 999px | Tags, radios, case number |

**Shadows:**

| Token | Value | Use |
|---|---|---|
| `--box-shadow-xs` | `0 4px 6px -4px rgba(0,0,0,.1)` | Floating buttons inside the PDF viewer |
| `--box-shadow-small` | `0 4px 8px rgba(0,0,0,.12)` | |
| `--box-shadow-medium` | `0 6px 20px rgba(0,0,0,.15)` | **All dropdowns and fly-outs** |
| `--box-shadow-large` | `0 15px 50px rgba(0,0,0,.22)` | Documents table in expanded mode |
| `--box-shadow-focus` | `0 0 0 2px #e8eff9, 0 0 0 4px #2a6fdb` | Focus ring |
| `--shadow-header` | `0 1px 6px rgba(20,40,80,.07)` | Header |
| `--shadow-card` | `0 2px 10px rgba(20,40,80,.07)` | Inner card |
| `--shadow-card-home` | `0 2px 4px rgba(20,40,80,.04), 0 14px 38px rgba(20,40,80,.08)` | Home card |

**Motion:**

| Token | Value |
|---|---|
| `--motion-productive-short / medium / long` | 70 / 100 / 150ms |
| `--motion-expressive-short / long` | 250 / 400ms |
| `--motion-timing-enter` | `cubic-bezier(0,0,.35,1)` |
| `--motion-timing-exit` | `cubic-bezier(.4,0,1,1)` |
| `--motion-timing-transition` | `cubic-bezier(.4,0,.2,1)` |
| `--motion-timing-emphasize` | `cubic-bezier(0,0,.2,1.4)` |

Default: every `input, select, button, summary, a` gets a `background-color / border-color / color` transition of `100ms` with `--motion-timing-transition`. Hover on rows and rail items: `.12s ease`.

---

## 3. Page Frame (App Shell)

> **Source of truth for the frame: the "Decision search" page** (`docs-inline/decisions.html` in the repo [HannaHuri/case-view-lawyer](https://github.com/HannaHuri/case-view-lawyer), branch `main`). The exact same frame, with identical markup, is used by the case screen (`index.html`). The only difference is the header's "חיפוש" (Search) button. Every new inner screen inherits this frame **as is**, including the logo, the header search fields and the user menu.
>
> Full frame: [`45-frame-decisions.png`](screenshots/45-frame-decisions.png)

The frame is made of a **fixed icon rail on the right** and a **top header**. Together they form one white "frame" around the content, with no line at the corner where they meet.

```
┌──────────────────────────────────────────────────────────────────────────┬───────┐
│ [▾ Lawyer (YK)] [🔔3] │ [Clear][Search][00000]-[00-00][(old-case fields)][Case type ▾] │ [Logo]│My     │ ← Header 62px
│   User area           │             Search bar (flex:1)                   │ 260px │area   │   sticky, z 30
├──────────────────────────────────────────────────────────────────────────┤───────│
│                                                                          │Find   │
│               Page content  (bg #f4f8fc, max-width 1840, padding 0 32)   │cases  │ ← Rail 68px
│                                                                          │ ...   │   fixed, z 40
└──────────────────────────────────────────────────────────────────────────┴───────┘
```

### 3.1 Layout

| Property | Value |
|---|---|
| `body` | `display:flex; flex-direction:column; min-height:100vh; padding-inline-start:68px` (room for the rail). Background `#f4f8fc` |
| Header (`#cvsTopHeader`) | `background:#fff; position:sticky; top:0; z-index:30`; shadow `0 1px 6px rgba(20,40,80,.07)` |
| Header inner | `max-width:1840px; margin:0 auto; padding:12px 32px; display:flex; align-items:center; gap:0; dir="rtl"`. **Fixed height 62px** (`height:62px`; vertical padding is reset in `styles.css`) so the logo never moves between pages |
| Page content | `max-width:1840px; margin:0 auto; padding:0 32px 110px` |
| Rail | `position:fixed; top:0; inset-inline-start:0; bottom:0; width:68px; background:#fff; z-index:40; overflow:visible` |
| Line between rail and content | `::before`, 1px wide, `#e1e6ef`, full rail height (including the header band) |
| `--cvs-hdr-h` | JS measures the header height (ResizeObserver) and writes it to a CSS variable, so the "My area" rail item lines up exactly with the header band |
| Footer | Shared dark footer at the bottom (`#siteFooter`), see 3.6 |

### 3.2 Header: three-column structure (RTL, right to left)

| # | Column | Spec |
|---|---|---|
| 1 | **Logo** | `width:260px; flex-shrink:0; justify-content:flex-start`. The column width equals the case menu width (260) below it, so their right edges align |
| 2 | **Search bar** | `flex:1; min-width:0; display:flex; align-items:center; gap:8px; padding-inline-start:6px`. Its starting edge aligns with the main content edge |
| 3 | **User area** | `display:flex; align-items:center; gap:6px; flex-shrink:0` |

#### 3.2.1 Logo

| Property | Value |
|---|---|
| File | `assets/42f818ae-3d00-4df0-9bfa-da8197a00c3c.png` (PNG 178×43, transparent). Contains the state emblem and "הרשות השופטת / מדינת ישראל" |
| Display | `<img id="cvsLogo" style="height:36px">` → 149×36 |
| Link | `<a href="home.html" title="לדף הבית">` |
| alt | "מדינת ישראל, הרשות השופטת — לדף הבית" |

#### 3.2.2 Search bar: fields change by case type

> Content: the list of case types, the fields each type needs and the number format come from the original site. What is binding here is **the mechanism and the design**: fields change in place, on the same line, with no second layout.

**The rule:** the first select ("סוג תיק", case type) decides which fields appear and in what format the case number is typed. Fields keep the same order and position; only the "old case" fields are added, and the month-year field narrows.

Field order (RTL, right to left):
`[Case type ▾]` → *(old case only: `[Court ▾]` `[Case kind ▾]`)* → `[Number A]` `-` `[Number B]` → `[Search]` → `Clear`

| Case type (`#cvsCaseType`) | Extra fields | Number A (`#cvsCaseNumA`) | Number B (`#cvsCaseNumB`) | Screenshot |
|---|---|---|---|---|
| **Court case** (`court`, default) | – | **Month and year**: width 56, `maxlength=5`, placeholder `00-00`, title/aria-label "חודש ושנה" | Serial number: width 64, `maxlength=5`, placeholder `00000` | [`40-header-court.png`](screenshots/40-header-court.png) |
| **Traffic case** (`traffic`) | – | Same as court case (56, `00-00`) | Same (64, `00000`) | [`41-header-traffic.png`](screenshots/41-header-traffic.png) |
| **Old case** (`old`) | **Court** (select 176px) + **Case kind** (select 120px), shown **before** the number (`#cvsOldCaseFields`, `display:flex; gap:8px`) | **Year only**: width **44**, `maxlength=2`, placeholder `00`, title/aria-label "שנה" | Unchanged (64, `00000`) | Empty: [`42-header-old-empty.png`](screenshots/42-header-old-empty.png) · Filled: [`43-header-old-filled.png`](screenshots/43-header-old-filled.png) |

**Behaviour when the case type changes:**
- Every change **clears both number fields**, because a number typed in one format means nothing in the other. The reset does not run on page load, so the open case's number is not wiped.
- The placeholder shows the **shape of the value** (`00-00` / `00`), not a field name. This matches the "Decision search" form.
- Field A changes width in place (56↔44). No second layout is built.

**Field spec:**

| Field | Spec |
|---|---|
| "Case type" select | `select.cvs-select` (appearance:none), 150×36, `padding:4px 28px 4px 10px`, `1px solid --border-field`, radius 6, `400 14px Rubik`, colour `--fg-1`, bg `#fff`. Prototype options: תיק בית משפט / תיק תעבורה / תיק ישן |
| Select chevron | SVG chevron-down 14px, `stroke-width:2`, `--fg-2`, positioned `position:absolute; inset-inline-end:8px; top:50%` with `pointer-events:none` |
| "Court" select (old case) | 176×36, `padding:4px 12px 4px 28px`, colour `--fg-2` while the placeholder shows (first option `disabled selected` "בית משפט"). Example option: "בית משפט השלום חדרה" |
| "Case kind" select (old case) | 120×36, same design; placeholder "סוג תיק"; example option: "אזרחי" |
| Number inputs | Height 36, `padding:4px 6px`, `1px solid --border-field`, radius 6, `400 14px Rubik`, **`text-align:center`**, bg `#fff`; placeholder in `--fg-3` (not the browser default) |
| Separator | `-` in `--fg-3` |
| **Search** button (`#cvsHeaderSearch`, `.cvs-btn`) | Height 36, `padding:0 16px`, bg `--brand-tint`, text `--brand-navy` `500 14px`, `1px solid --brand-tint`, radius 6. Hover: bg and border `--primary-selected-hover-color` `#b8cdec`. Action: go to the case screen (`index.html`) |
| **Clear** (`#cvsHeaderClear`, `.cvs-headerclear`) | Link-button: height 36, `padding:0 4px`, no background, `400 14px` navy, `underline`, `text-underline-offset:3px`. Hover: `--brand-navy-hover`. Action: resets case type to "court case", clears both numbers and the old-case fields, and focuses the serial number (B), which is typed first [`44-header-cleared.png`](screenshots/44-header-cleared.png) |

**Field states (global, `styles.css`):** hover: `border-color: --fg-2` · focus: `outline:none; border-color:#0073ea` · `100ms` transition on background, border and colour.

#### 3.2.3 User area

[`46-header-avatar-menu.png`](screenshots/46-header-avatar-menu.png)

| Element | Spec |
|---|---|
| **Bell** `.cvs-bellbtn` | 34×34 circle, `1px solid --border-1`, bg `#fff`, bell icon (Lucide) **20px** navy. Hover: bg `--brand-tint`, border `--brand-tint-strong`. `aria-label="הודעות"` |
| Badge `.cvs-bellbadge` | 16×16 circle, `--negative-color` `#d83a52`, white `400 10px/16px`, `top:-8px; inset-inline-end:-3px` |
| **User trigger** `summary.cvs-avatartrig` | flex, gap 7, `padding:2px 4px 2px 6px`, radius 6 (**not a pill**). Hover `rgba(0,30,64,.05)`, Open `rgba(0,30,64,.06)` |
| ↳ `.cvs-avatarcircle` | 34×34, bg tint, initials "יכ" `600 14px` navy |
| ↳ `.cvs-avatarrole` | "עו"ד" (lawyer), `500 13px` navy. Shows **in which capacity** the user is acting |
| ↳ `.cvs-avatarchev` | 14px, `--fg-3`, `stroke-width:2.2`; rotates 180° when the menu is open (`.15s`) |
| **Menu** | `position:absolute; top:calc(100% + 6px); inset-inline-end:0`, bg `#fff`, radius 8, `--box-shadow-medium`, padding 8, `min-width:210px`, z 30 |
| ↳ Active account | `.cvs-menuitem.cvs-acctactive`: steady bg `--brand-tint`, padding `8px 12px`. First line "עו"ד ישראל כהן" `600 15px --fg-1`, second line "מ.ר 45213" `400 13px --fg-3`, and a navy ✓ 17px. No divider between accounts: the tint does the separating |
| ↳ Other account | "ת.ז 012345678" `600 15px`, padding `8px 12px`; hover `rgba(103,104,121,.1)` |
| ↳ Divider | `border-top:1px solid --border-1; margin:4px -8px` |
| ↳ **Sign out** | log-out icon 16px + "יציאה" `400 15px`, padding `9px 12px`, gap 8 |
| Closing | Clicking anywhere outside the menu closes it, and also closes any open rail fly-out |

> On the home page (`home.html`) the header is different: no search bar, and guests see a "התחברות" (Log in) button. See 3.5.

### 3.3 Rail (right sidebar with action buttons)

[`45-frame-decisions.png`](screenshots/45-frame-decisions.png) · hover and active: [`48-rail-hover-active.png`](screenshots/48-rail-hover-active.png) · fly-out: [`47-rail-flyout-decisions.png`](screenshots/47-rail-flyout-decisions.png)

**Structure:** `.cvs-thinscroll` (fixed) containing `.cvs-railInner`: `display:flex; flex-direction:column; align-items:center; gap:4px; padding:20px 3px 4px; min-height:100%`. When "My area" is present, padding-top is reset so the item sits in the header band.

> Content: the items, labels, icons and sub-menus in this table are the prototype example. The real list comes from the original site, and every item gets the "Rail item" and "Fly-out" specs below.

| # | Item (prototype label) | Icon (Lucide, 19px) | Type | Sub-menu (fly-out) |
|---|---|---|---|---|
| 0 | **My area** (האזור שלי) `.cvs-raildash` | Illustration `illus-card.svg` 26×26 | `div role="button" tabindex="0"` | – (link to the personal area) |
| 1 | **Find cases** (איתור תיקים) | search | `details.cvs-railnav` | תיקים לפי מס' תיק מקור · תיקים לתאריך פתיחה · התיקים שלי |
| 2 | **Open a case** (פתיחת תיק) | file-plus | `details` | פתיחת תיק · הגשת תביעה בדיון מהיר בבית הדין לעבודה |
| 3 | **Filings** (הגשות) | download | `details` | בקשה חדשה · כתב טענות לבקשה קיימת · הגשות אחרות · איתור הגשות לפי אסמכתא |
| 4 | **Hearings calendar** (יומן דיונים) | calendar | `details` | יומן בית משפט · דיונים לשופט ליום דיונים · הדיונים שלי |
| 5 | **Decision search** (איתור החלטות) | file-check | `div.dc-railactive aria-current="page"` (on this page) | – |
| 6 | **Payments** (תשלומים) | credit-card | `details` | תשלום שוברים · תשלום אגרת בקשה מראש |

**Rail item** (`summary` / `div`):

| Property | Value |
|---|---|
| Layout | `display:flex; flex-direction:column; align-items:center; gap:5px; padding:10px 4px; border-radius:4px` (`!important` from `styles.css`; also on the active item); `width:100%` (62px) |
| Height | 58 (one-line label) / 72 (two lines; deliberate break with `<br>`) |
| Icon | SVG 19×19, `stroke-width:2`, `stroke:currentColor` |
| Label | `400 11px Rubik`, `line-height:1.25`, centred |
| Colour | Icon and label **`--brand-navy`** (the inline `--fg-2` is overridden in `styles.css` with `!important`) |

**States:**

| State | Look |
|---|---|
| default | Transparent; navy |
| hover | bg `--cvs-hover` `#d6e6fa`, transition `.12s ease` |
| open (fly-out open) | The hover background stays while `details[open]` |
| **active / current page** (`.dc-railactive`, `aria-current="page"`) | bg `--brand-tint` `#e8eff9`, svg stroke navy, label navy **500**, `cursor:default` |
| focus-visible | `outline:2px solid --brand-azure; outline-offset:2px` |

**"My area"** (`.cvs-raildash`): height `calc(var(--cvs-hdr-h) - 8px)` = 54, `margin:4px 2px 2px`, `padding:8px 2px 2px`, radius 8. Label `400 11px` navy. **No background in its default state**, because the illustration is what makes it stand out. The tint is reserved for "you are here". Hover `--cvs-hover`.

**Fly-out** (`details > div`):

| Property | Value |
|---|---|
| Position | `position:absolute; top:0; inset-inline-end:calc(100% + 10px)`: opens **to the left** of the rail, aligned to the top of its item; z 30 |
| Container | `width:230px`, bg `#fff`, radius 8, padding 8, `--box-shadow-medium` |
| Item | `padding:9px 12px; border-radius:4px; font:400 15px/1.35 Rubik; color:--fg-1`; hover `--cvs-hover` |
| Closing | Clicking the same item, clicking anywhere outside, or Esc. Only one fly-out is open at a time |

### 3.4 Z-index

| Layer | z |
|---|---|
| Fly-outs inside the rail, sub-menus, svcmenu | 20–30 |
| Header | 30 |
| Mobile drawer backdrop, `#cvsSidebarReopen` | 35 |
| Rail | 40 |
| Dropdowns (login, why, info, columns) | 40 |
| Expanded documents table (`.cvs-docspinned`) | 45 |
| Tooltip (`#cvsProcTip`) | 60 |

### 3.5 Home page header (`home.html`): variation

The home page header has no search bar, because search lives in the main card. The user area depends on sign-in state. Guests **see no rail**, and `body` gets no `padding-inline-start`.

#### A. Guest (home, not signed in) [`01-home-guest.png`](screenshots/01-home-guest.png)

| Element | Spec |
|---|---|
| Logo | Image, height 36px (mobile 32px; at ≤359px 28px). alt: "מדינת ישראל, הרשות השופטת — לדף הבית". Click goes to `home.html` |
| Link "רישום עו"ד חדש" (new lawyer registration) | `.hp-reglink`: 400 13.5px, `--brand-azure`; hover: underline |
| Divider | 1×18px, `--border-1` |
| Link "למה להתחבר?" (why log in?) | `.hp-whylink`: same as above. Hover or focus opens `.hp-whypanel` (312px, radius 14, shadow-medium, padding 16/18, fade `.15s`) |
| **Log in** button | `.hp-loginbtn`: height 42, padding `0 24px`, radius 6, bg navy, white 500 15px text, login icon 8px apart, shadow `0 2px 6px rgba(10,59,143,.16)` |

**Login button states:**

| State | Look |
|---|---|
| default | bg `--brand-navy` |
| hover | bg `--brand-navy-hover`, shadow `0 3px 9px rgba(10,59,143,.2)` |
| open (menu open) | bg `--brand-navy-deep` |

**Login menu** (`#hpLogin`, `<details>`) [`02-home-guest-login-menu.png`](screenshots/02-home-guest-login-menu.png)
- **Opens on hover** (on devices with hover) with a short close delay, and also on click or keyboard. Closes on Esc and on a click outside. On touch: a tap opens it and another tap closes it.
- Box: width 316px, `top:100%; inset-inline-end:0`, padding-top 8 (hover bridge), box: `#fff`, radius 14, shadow-medium, padding 8.
- Caption "בחירת שיטת הזדהות" (choose a sign-in method): 500 12px `--fg-3`.
- Option `.hp-loginopt`: padding `11px 12px`, radius 8, gap 12. Icon 38×38 radius 9 bg tint. Title 500 15px, subtitle 400 12px `--fg-3`.
  - hover: bg `--brand-tint`, and the icon square turns `#fff`.
  - Options: **Smart card** (כרטיס חכם, "למורשי גישה ועורכי דין") · **Government ID** (הזדהות ממשלתית, "כניסה באמצעות קוד ה־SMS").
- Actions that need sign-in (`[data-auth]`) open this menu and scroll to the top, instead of navigating to a login page.

#### B. Signed-in user [`06-home-lawyer.png`](screenshots/06-home-lawyer.png)

On the left side, left to right: **avatar + role ▾**, **bell**.

| Element | Spec |
|---|---|
| Bell `.cvs-bellbtn` | 34×34 circle, `1px solid --border-1`, bg `#fff`, navy icon |
| ↳ hover | bg `--brand-tint`, border `--brand-tint-strong` |
| Badge `.cvs-bellbadge` | 16×16 circle, `--negative-color`, white 400 10px/16px, positioned `top:-8px; inset-inline-end:-3px` |
| Avatar trigger `.cvs-avatartrig` | flex gap 7, padding `2px 4px 2px 6px`, radius 6 (**not a pill**) |
| ↳ Circle `.cvs-avatarcircle` | 34×34, bg tint, initials 600 14px navy |
| ↳ Role `.cvs-avatarrole` | 500 13px navy ("עו"ד") |
| ↳ Chevron `.cvs-avatarchev` | 14px `--fg-3`; rotates 180° when open (`.15s`) |
| ↳ hover / open | bg `rgba(0,30,64,.05)` / `.06` |
| Organisation chip (`#as=org`) `.hp-orgchip` | padding `2px 8px`, radius 6, bg `--brand-tint-strong`; at ≤640 icon only |

**Avatar menu** [`07-home-lawyer-avatar-menu.png`](screenshots/07-home-lawyer-avatar-menu.png)
- Panel: width 282, bg `#fff`, radius 8, padding 8, shadow-medium.
- User name: 600 16px, padding `8px 12px 6px`.
- `.cvs-menuitem` rows (account switching): height 34, padding `8px 12px`, radius 4, gap 8.
  - hover: `rgba(103,104,121,.1)`.
  - **Active account** `.cvs-acctactive`: steady bg `--brand-tint` and ✓. It does not react to hover.
  - Prototype accounts: `עו"ד, מ.ר 45213` · `ת.ז 012345678` · `ת.ז 012345678, חברת אלפא בע"מ`.
- Divider, then **Sign out** (sign-out icon, 400 15px).
- Switching accounts changes only the hash (`#as=lawyer|id|org`). The page does not reload, and every open menu closes.

User variations: [`11-home-id-user.png`](screenshots/11-home-id-user.png) (ID holder), [`12-home-org-user.png`](screenshots/12-home-org-user.png) (company).

### 3.6 Footer

Shared dark footer on every page (`#siteFooter`). Contains links, contact details and icons. Responsive: at ≤1180 padding `56px 40px` and columns wrap; at ≤860 padding `44px 20px` and a single column. [`01-home-guest.png`](screenshots/01-home-guest.png) (full-page screenshot).

### 3.7 Guest and signed-in on inner pages (`site.js`)

Every inner page shows the header according to sign-in state, like the home page:

| State | Header | Rail |
|---|---|---|
| Guest | Case search bar + "התחברות" (Log in) button (menu: smart card / government ID) | Normal, without "My area" |
| Signed in (lawyer / ID holder / ID on behalf of a company) | Case search bar + bell + user menu (switch account, sign out) | Normal, with "My area" |

- The state is passed from the home page in the URL: `?as=lawyer` / `id` / `org` / `guest`. Between inner pages it is kept in `sessionStorage`, and a link back to the home page adds `#as=…`.
- `site.js` loads in `<head>` and writes `data-user` and `data-org` on `<html>`. The header's user area is `<div class="nh-user" id="nhUser"></div>`, followed immediately by `NH.renderUser(...)`, so no wrong state flashes.
- The CSS is in `styles.css` ("Signed-in state"). Log in, account switching and sign out happen in place, without leaving the page.

---

## 4. Components and States

### 4.1 Buttons

| Variant | Class | Size | Default | Hover | Other |
|---|---|---|---|---|---|
| **Primary** | `.dc-btn-primary` / `.hp-searchbtn` | h38 (inner) / h46 (home), padding `0 22–28px`, radius 6, 500 14–15px | bg navy, white | bg `--brand-navy-hover` (+ shadow on home) | – |
| **Primary: guest** | `body:not([data-user]) .hp-searchbtn` | | bg `--brand-tint-strong`, navy, no shadow | `#c2d3ec` | The button works; this is only a visual cue that results will be partial |
| **Secondary / Outline** | `.dc-btn-ghost` / `.hp-morelink` / `.cvs-dmorebtn` | h38/46, radius 6–8 | bg `#fff`, `1px --border-1`, navy | bg and border `--brand-tint` (or navy border) | |
| **Soft** | `.cvs-btn` (header search) | h36 | bg tint, navy | `#b8cdec` | |
| **Neutral** | `.hp-clearbtn` | h46 radius 11 | bg `--bg-2`, `--fg-2` | bg `#e7ebf3`, `--fg-1` | |
| **Link-button** | `.cvs-headerclear`, `.cvs-dmore`, `.hp-newsmorebtn` | – | navy (azure only when the background is white **and** the hover state keeps the text navy), 400 13–14px | underline / bg `#f2f6fd` | |
| **Icon** | `.cvs-iconbtn` / `.dc-iconbtn` | 28×28 radius 6, svg 16 | transparent, `--fg-2/3` | bg `--bg-2` or tint, navy | `-on`: bg `#e8f0fb`, `#001E40` |
| **Icon outlined** | `.cvs-filtertoggle`, `.cvs-expandbtn` | 28–30, radius 8, `1px --border-1` | `#fff`, `--fg-2` | navy border, navy (expand: bg navy, white) | `.cvs-toggle-on`: bg tint, navy |
| **Round** | `.cvs-casecollapse`, `.cvs-bellbtn` | 28 / 34, circle | `#fff` + border | tint | |
| **Download** | `.cvs-dlhead` | h30 padding `0 12px` radius 8, 500 13px | `#fff` border | tint | `[hidden]` until rows are selected |

### 4.2 Form fields

| Component | Spec | States |
|---|---|---|
| **Input (home)** `.hp-input` | h46, radius 11, `1px --border-field`, bg `#fbfcfe`, 400 15px, padding `0 13px`; number `.hp-num` 74 wide and centred | focus: bg `#fff` + ring `0 0 0 4px rgba(42,111,219,.1)` |
| **Select (home)** `.hp-select` | Like the input; SVG chevron 14px `#676879`, 11px from the left | Same |
| **Select (inner)** `.dc-select` | h38, radius 6, `1px --border-field`, padding `4px 11px`, 12px chevron on the left | hover border `--fg-2`; focus border navy; **disabled**: bg `#f7f9fc`, text `--fg-disabled`, `not-allowed`, no hover change |
| **Underline input** `.dc-input` | h38, transparent bg, only `border-bottom: 1.5px solid --border-field`, 400 15px; placeholder `--fg-3` | hover `--fg-2`; focus navy |
| **Date** `.dc-input.dc-date` | Like `.dc-select` | |
| Label `.dc-label` / `.hp-label` | 400 13px / 500 12px `--fg-2`, 6px gap to the field | `.dc-field-off .dc-label` → `--fg-disabled` |
| Helper text `.dc-fieldhint` | 400 12.5px `--fg-3` (prototype: "מקלידים את מספר התיק, ואחריו חודש ושנה") | |
| **Checkbox** | native, `accent-color: --brand-navy`, 15×15 | |

### 4.3 Radio pills `.dc-radio`

h38, padding `0 10px`, radius 999, gap 7, 400 14px. Hover: bg `#f1f5fa`. **Checked**: navy text, weight 500. The input is native with a navy accent. [`14-decisions-empty.png`](screenshots/14-decisions-empty.png)

### 4.4 Segment control `.hp-seg` (home: decisions / cases)

Container: padding 3, bg `--bg-2`, radius 9, gap 2. Button: padding `8px 30px`, radius 7, 500 15px `--fg-2`. Hover: `--fg-1`. **Selected** (`aria-selected="true"`): bg `#fff`, navy 600, shadow `0 1px 3px rgba(20,40,80,.13)`. [`04-home-guest-tab-cases.png`](screenshots/04-home-guest-tab-cases.png)

### 4.5 Tabs `.dc-tab` (decision search: by case / by parameters)

Tab row with `border-bottom: 1.5px solid --border-1`. Tab: padding `13px 14px 12px`, 500 15px `--fg-2`, radius `8 8 0 0`, `border-bottom 2.5px transparent`.
- Hover (not active): navy + tint underline.
- **Active**: navy + navy underline.

[`15-decisions-params-tab.png`](screenshots/15-decisions-params-tab.png)

### 4.6 Icon toggle group `.cvs-toggle-group`

Container bg `--bg-2` radius 7 padding 2. Button 28×24 radius 5. Active: `#fff` + shadow-xs + navy. Hover: `rgba(255,255,255,.55)`.

### 4.7 Dropdown / Menu (shared pattern)

| Property | Value |
|---|---|
| Container | `#fff`, radius 8 (menus) or 14 (rich popovers), shadow-medium, padding 6–8 |
| Item | padding `9–10px 12px`, radius 4–7, 400 14–15px |
| Hover | `--cvs-hover`, or `--brand-tint` (item with an icon) |
| Selected | bg `--brand-tint` + ✓ |
| Implementation | `<details><summary>`, closes on a click outside and on Esc |

Examples: columns menu [`23-index-docs-columns.png`](screenshots/23-index-docs-columns.png), filter menu [`23b-index-docs-filter-menu.png`](screenshots/23b-index-docs-filter-menu.png), services menu [`09-home-lawyer-svc-menu.png`](screenshots/09-home-lawyer-svc-menu.png).

### 4.8 Info popover (ⓘ)

- `.hp-info` (in the search card, `top:20px; inset-inline-end:24px`): button `--fg-3`, navy on hover. Popover 292 wide, radius 14, padding `16px 18px`, text 400 13.5px/1.6. Opens on hover/focus; on touch, on click (`.is-open`). [`03-home-guest-info-panel.png`](screenshots/03-home-guest-info-panel.png)
- `.dc-info` (next to "old case"): 24×24 circle, hover/expanded: bg `#f1f5fa` navy. Popover 300 wide, radius 10, padding `14px 16px`.

### 4.9 Cards

| Card | Spec |
|---|---|
| Home search card `.hp-card` | radius 20, padding `30px 38px 24px`, home-card shadow |
| Service card `.hp-svc` (hearings, payments, forms) | bg `#eef3fb`, **`border-inline-start: 5px solid navy`**, radius 18, padding `24px 26px`, 44px illustration. Hover: `translateY(-2px)`, bg `#e6eef9`, shadow `0 12px 26px rgba(20,40,80,.1)`, illustration `scale(1.07)`. Links inside: 500 14px **navy** with a ‹ arrow (the card background is tinted, so azure would be 4.29:1) |
| Announcements `.hp-news` | radius 18, padding `22px 26px 18px`. Item: padding `11px 13px` radius 11; hover bg `#f2f6fd` and navy text. Date: pill 600 11px on `#fdeeeb`/`#b33d2b`. "הצג עוד ▾" (show more): reveals older announcements in place, and the chevron rotates [`10-home-lawyer-news-more.png`](screenshots/10-home-lawyer-news-more.png) |
| Tile `.hp-tile` (registers and lists) | `#fff`, radius 18, padding `22px 12px`, min-h 148, icon 46×46 radius 14 tint. Hover: `translateY(-3px)` and a deeper shadow, icon to tint-strong. Open (`details`): navy border + tint bg. Grid: 7 → 4 (≤1080) → 2 (≤860) |
| Experts banner `.hp-expert` | gradient `#e8eff9→#f6f9fd`, `1px #dbe5f3`, radius 18. Badge "open for registration" green or "closed" grey (`?experts=closed`) [`13-home-experts-closed.png`](screenshots/13-home-experts-closed.png) |
| Inner card `.dc-card` / panels | `#fff`, radius 12, `0 2px 10px rgba(20,40,80,.07)`, padding `0 22px` |
| Case overview panel `.cvs-dpanel` | transparent, `1.5px solid --brand-tint-strong`, radius 10, padding `14px 12px 12px`; title 500 17px navy with a 17px icon |

### 4.10 Case strip `.cvs-casestrip`

[`18-index-case-overview.png`](screenshots/18-index-case-overview.png) · collapsed: [`25-index-casestrip-collapsed.png`](screenshots/25-index-casestrip-collapsed.png)

- Card: radius 12, padding `12px 18px`, margin `28px 0 16px`.
- **Case number** pill: 600 14px navy on tint, padding `6px 13px`.
- Parties title: 700 21px.
- Meta: 400 14px `--fg-2`, with 1×15px separators.
- **Next hearing** `.cvs-hearing`: bg navy, radius 7, label 13px `rgba(255,255,255,.75)` and value 500 14px white.
- **Status**: "open" green pill.
- Activity line `.cvs-activityline` (✓ icon and navy 500 14px text): links to "parties' activities"; hover adds an underline.
- Round 28px collapse button (⌃).
  - **Collapsed** (`body.cvs-case-collapsed`): padding `7px 16px`, one line with number · parties · hearing.

### 4.11 In-case menu (second sidebar, right of the content) `#cvsSidebarCol`

Width 260, padding `8px 8px 20px 14px`, white card.

| Item | Spec |
|---|---|
| Nav row `.cvs-navrow` | padding `10px 16px`, icon `--icon-color`, navy on hover |
| Hover | `--cvs-hover` |
| **Active** `.cvs-navactive` | bg `--brand-tint`, **`border-inline-start: 3px solid navy`**, radius on the inline-end corners only (`border-start-end-radius:4px; border-end-end-radius:4px`), navy icon |
| Folder `.cvs-catfolder` (details) | padding `8px 43px 8px 16px`, 400 15px `#001E40`, chevron rotates 180° when open |
| Category `.cvs-doccat` | Like a folder; count `(n)` 13px `--fg-3`; active: navy 600; sub-category `padding-inline-start` 58, 14px |
| Collapse button `.cvs-sbtoggle` | 22×40, radius 8, `1px --border-1`, navy ›› icon; hover tint |
| Collapsed state | `body.cvs-sb-collapsed`: sidebar at width 0 (`.34s`), and `#cvsSidebarReopen` appears against the rail (`inset-inline-start:68px`) with radius on the inline-end corners (`border-start-end-radius:8px; border-end-end-radius:8px`) [`24-index-sidebar-collapsed.png`](screenshots/24-index-sidebar-collapsed.png) |

Prototype menu tree: פרטים כלליים · מסמכים ▾ (תיק נייר / כתבי טענות ▾ / בקשות והוראות / בקשות לסעד זמני / בקשות אחרי סגירה / תצהירים / חוות דעת ▾ / החלטות בתיק / פסקי דין / פרוטוקולים ▾ / מוצגים / סיכומים / מזכירות ▾) · מועדי דיון · פעילויות לצדדים · גורמים ▾ (צדדים, באי כח, עדים ומומחים, מחזיקים) · דיון מקדמי בין בעלי הדין · תיק כספי ▾ (מצב חשבון, ערבויות ופקדונות) · תיקים קשורים.
Items with no content show a **Placeholder panel** [`26-index-placeholder.png`](screenshots/26-index-placeholder.png).

### 4.12 Tables (`#cvsDocsTable`, `#dcTable`)

[`20-index-docs-all.png`](screenshots/20-index-docs-all.png) · [`16-decisions-results.png`](screenshots/16-decisions-results.png)

| Part | Spec |
|---|---|
| Table | `table-layout:fixed`, `border-collapse:collapse` |
| `th` | sticky top, bg `#eff5fd`, 500 14px `--fg-2`, padding 8 |
| Sort `.th-sort` | 12px navy arrow; idle `#a8b6cb` at 80%; hover navy; sorted column: navy |
| `td` | 400 15px `#001E40`, padding 8, `border-bottom 1px #eef1f6`, ellipsis |
| Unread document name | 600 `#001E40` |
| Row hover | `--cvs-hover`, document name navy + underline |
| **Row active** (document open) | `#cadcf5` |
| Row last-viewed | `#e3ecf9`, name navy 500 |
| Unavailable row `.cvs-docrow-na` | name `--fg-disabled`, no hover, `cursor:default` |
| Sticky columns | checkbox + name, bg `#fff`, shadow `-7px 0 7px -7px rgba(20,40,80,.22)` while scrolling |
| Column resize | 9px handle; hover: 2px navy line at 45% opacity |
| Column drag | `.cvs-col-dragging` opacity, and a shadow marking the drop position |
| Row actions | 28px icons: "open beside" / "open in window" (`scaleX(-1)`) |
| Attachments `.cvs-attinline` | 📎 + chevron, 500 12.5px; open: child rows on `#eef4fb` [`23e-index-attachments-open.png`](screenshots/23e-index-attachments-open.png) |
| Filter row | Opens with `.cvs-filtertoggle` below the headers [`22-index-docs-filters.png`](screenshots/22-index-docs-filters.png). `.cvs-filtbtn` / `.cvs-filt` h30 radius 6 `1px --border-field` (underline `.cvs-filttext`: `border-bottom 1.5px --border-field`); active: tint/navy 500. Menu: 230–320 wide, max-h 320, search + checkboxes + counts; date range + "clear range" |
| Row selection | checkbox → a **"הורדת מסמכים (n)"** (download documents) button `.cvs-dlhead` appears; the header checkbox goes indeterminate (−); attachments are selected separately [`23d-index-docs-selected.png`](screenshots/23d-index-docs-selected.png) |
| Column settings | ⋮ `.cvs-colscfg` **24×24** (changed from 22 to meet WCAG 2.5.8), `top:6px; inset-inline-start:5px` so the 17px icon's centre does not move, radius 5 → menu with checkboxes, drag handle and "reset" |
| Views list | ‹ in the "who viewed" column (`.cvs-reltrig`) opens the views panel: "‹ חזרה לרשימת המסמכים" (back to documents, `.cvs-viewsback`, hover tint), kicker 13px `--fg-3`, document name 17px, and a grid table (`1px --border-1`, radius 8, header `#eff5fd`, even rows `#f8fafd`) with columns role / user name / office / date / viewing method [`23c-index-views-list.png`](screenshots/23c-index-views-list.png) |
| Expand (CSS exists, button not shown in this version) | `.cvs-expandbtn` → the table floats (`position:fixed`, z 45, shadow-large) and extra columns appear |
| Empty state | `.cvs-docsempty` / `.dc-norows`: centred, 400 14px `--fg-3` |

### 4.13 PDF viewer beside the table

[`21-index-doc-pdf-open.png`](screenshots/21-index-doc-pdf-open.png) · wide: [`21b-index-doc-pdf-wide.png`](screenshots/21b-index-doc-pdf-wide.png)

- Opens on a row click. width `0 → var(--pdf-w,46%)` (max 640–760), opacity, `.34s`. Padding `16px 5px 0 16px`.
- Splitter `.cvs-docssplit`: 9px, 2px `--border-1` line and a white 9×34 handle; hover `--fg-2`. Draggable.
- Floating buttons: **close ✕** and **widen ⤢**, 26×26 radius 6 on tint, shadow-xs; hover tint-strong. In wide mode ⤢: bg navy, white.
- **Vertical toolbar** `.cvs-pdftool`: `inset-inline-end:24px`, vertically centred, bg `rgba(255,255,255,.92)` + blur 4, `1px --border-1`, radius 8, shadow `0 4px 16px rgba(0,0,0,.18)`. Contains: rotate · first/prev · page input (28×24) / total · next/last · zoom + / 100% / − · drag grip. Buttons 32×32; hover `rgba(0,0,0,.05)`.
- In the table while the PDF is open: cell padding shrinks to 3–4px, and the table min-width is 592px with horizontal scroll.

### 4.14 Search summary strip (after a search)

`.dc-summary` [`16-decisions-results.png`](screenshots/16-decisions-results.png): one line, padding `14px 22px`, navy 🔍 icon, mode ("לפי תיק", by case) navy 500, values `--fg-2` with ellipsis, and "עריכת חיפוש ▾" (edit search) at the end. Hover: bg tint. Opening it brings the form back and the control becomes "סגירה ▴" (close) [`17-decisions-edit-search.png`](screenshots/17-decisions-edit-search.png).

### 4.15 Empty state

`.dc-empty`: icon 34px `--fg-3`, title 500 16px `--fg-2` (prototype: "עדיין לא בוצע חיפוש"), subtitle 400 14px `--fg-3` (prototype: "יש למלא שדה אחד לפחות וללחוץ אתר"), padding-top 110.

### 4.16 Tags, badges and pills

See 2.3. Rule: pill = `border-radius:999px`, 400–600 11–13px, padding `2–4px 8–13px`. Status tags "late" / "in 6 days": radius **4** (not a pill), 500 11px. Party in an activity: "defendant" grey `#f1f3f6`, "plaintiff" (me) solid navy, white.

### 4.17 Breadcrumbs `.dc-crumbs`

**Rule: every inner page gets breadcrumbs**, above the page title (`.dc-title`). The only exception is the home page (`home.html`), which is where every trail starts.

| Topic | Guideline |
|---|---|
| Structure | `<nav class="dc-crumbs" aria-label="פירורי לחם"><ol><li><a href="…/home.html">דף הבית</a></li><li><span aria-current="page">Page name</span></li></ol></nav>` |
| First item | Always "דף הבית" (Home), linking to the live home page: `https://case-view-lawyer-docs-inline.vercel.app/home.html` |
| Middle steps | Only if the step has a real page to go back to (for example case ‹ document). Do not add a step that is only a group heading, such as "פנקסים, רשימות והנחיות", and no `href="#"` links |
| Last item | The current page name, identical to `.dc-title`. Plain text (not a link) with `aria-current="page"` |
| Separator | `‹` generated in CSS (`li + li::before`), so screen readers don't announce it |
| Typography | 400 13px. Links `--fg-2`, current item `--fg-1`, separator `--fg-3` |
| hover / focus | hover: navy with an underline (offset 3px). focus: `--box-shadow-focus` |
| Spacing | `margin-top: 18px` below the header, and 8px to the title (`.dc-crumbs + .dc-pagehead`) |
| Mobile | Stays visible and wraps (`flex-wrap`), never truncated |

The CSS is in `styles.css`. A page that doesn't load `styles.css` copies exactly the same rules.

---

## 5. Screens

> This section describes the **layout and structure** of each screen: areas, order, grid and states. The headings, fields, columns, links and texts mentioned here are prototype examples. The real ones come from the original site.

### 5.1 Home: `home.html`

| State | Screenshot |
|---|---|
| Guest | [`01-home-guest.png`](screenshots/01-home-guest.png) |
| Signed-in lawyer | [`06-home-lawyer.png`](screenshots/06-home-lawyer.png) |

**Structure** (container `max-width:1180px; padding:0 32px`):
1. **Hero / search card**: "איתור החלטות ותיקים" (find decisions and cases), decisions|cases segment, fields (case type, case number: month-year + serial), search, advanced search, ⓘ. Guests also see a note: "חיפוש ללא התחברות מציג מידע פומבי בלבד. **למידע מלא והזדהות**" (searching without signing in shows public information only).
   - "Old case" reveals court + case-kind fields [`05-home-guest-oldcase.png`](screenshots/05-home-guest-oldcase.png).
   - Enter in a field = search. A decisions search goes to `index.html#decisions`, a cases search to `index.html`.
2. **Service cards**: guest: 2 (hearings, payments). Lawyer: 3 (+ forms), in a 3-column grid.
3. **Announcements** + "show more".
4. **Registers, lists and guidelines**: 7 tiles (+ "court statistics" with a menu that opens upward).
5. **Experts banner** (open / closed).
6. **Claims**: 2 white cards with an arrow.
7. Footer.

### 5.2 Decision search: `decisions.html`

1. Header with the search bar, and the rail with **"Decision search" active**.
2. Title "איתור החלטות" (`.dc-title`).
3. **Search card**: tabs by case / by parameters.
   - *By case*: case-type radios (court / traffic / old + ⓘ), case number (two underline inputs), helper text.
   - *By parameters*: 4-column grid (2 at ≤1180, 1 at ≤700): court, proceeding, case type (disabled until a proceeding is chosen), subject, judge, decision type, dates…
   - Footer: **Clear** (ghost) + **Find** (primary).
4. **Results**: `height: calc(100vh - 260px)`, min 420. Before a search an empty state shows; after a search the card folds into the summary strip and the table appears (date, name, type, nature, case number (navy link), case name, judge, court, proceeding, case type). Clicking a row opens the PDF beside it.

### 5.3 Case screen: `index.html`

1. Header with the search bar (filled with the current case number).
2. **Case strip**.
3. **Two columns**: case menu (260, on the right) + main panel (flexible, `gap:24px`).
4. Main panel states (`setMainPanel`):
   - `case`: general details. Facts line (opened · proceeding · claim amount · privilege) + "more details", and 3 columns: **parties' activities**, **latest decisions**, **latest filings** (each with "all …"). Grid: 3 → 2 (≤1400) → 1 (≤1000).
   - `docs`: documents table for a category [`19-index-docs-table.png`](screenshots/19-index-docs-table.png).
   - `views`: views list (grid table) with "back".
   - `placeholder`: for screens that don't exist yet.
5. `index.html#decisions` opens "case decisions" directly.

### 5.4 Flows between screens

```
home (search: cases)       ──► index.html
home (search: decisions)   ──► index.html#decisions
Rail "Decision search"     ──► decisions.html
decisions → case number    ──► index.html
case strip "activity"      ──► index › parties' activities
logo                       ──► home.html
action that needs sign-in  ──► opens the login menu (no navigation)
```

---

## 6. Responsiveness

> **Status of this section.** 6.1–6.2 document what the prototype does today. 6.3 records where the prototype has **no** responsive definition. 6.4 adds general rules for development, marked **[Recommendation]**. Like section 8, 6.4 introduces no new tokens or components and changes no desktop value. If it seems to conflict with sections 2–5, those sections win.
>
> **Sources:** WCAG 2.2 SC 1.4.4 (Resize Text), 1.4.10 (Reflow), 1.3.4 (Orientation), 2.5.8 (Target Size, Minimum) and 1.4.13 (Content on Hover or Focus); Wathan & Schoger, *Refactoring UI* (mobile-first principles, truncation); Santa Maria, *On Web Typography* (line length, reading distance on phones); Krug, *Don't Make Me Think* ("Hover-only information" and consistent navigation).

### 6.1 Breakpoints in the prototype

| Breakpoint | Change |
|---|---|
| ≤1400 | Case overview columns: 3 → 2 |
| ≤1180 | Footer wraps; decision parameters: 4 → 2 columns |
| ≤1080 | Tiles: 7 → 4; lawyer service cards: 2 + one full width |
| ≤1000 | Case overview columns: 1 |
| **≤860** | **The rail becomes a drawer** (see below); cards in one column; tiles 2; `.hp-wrap` padding 18; the header wraps to two lines |
| ≤700 | Decision parameters: one column |
| ≤640 | Header links (registration / why) disappear and move into the login menu (`.hp-loginextra`); logo 32px; login menu `min(316px, 100vw-32px)` |
| ≤359 | Logo 28px; login button padding 14 |

Which page each row belongs to: 1080, 860, 640, 374 and 359 are in `home.html`; 1180 and 700 are in `decisions.html`; 1400, 1180 and 1000 are in `index.html`. Shared `styles.css` has no width breakpoints (only `prefers-reduced-motion`).

**Breakpoint set for new rules (IGDS, decided 29.11.2026).** The breakpoints above **stay where they are**, so no existing screen changes. Every **new** responsive rule (6.4) uses only the IGDS set:

| Token (documentation name) | Width | Use in this spec |
|---|---|---|
| `--bp-mobile` | 360 | Smallest supported phone (plus the 320 reflow test) |
| `--bp-mobile-l` | 425 | Large phone |
| `--bp-tablet` | 768 | Below it: phone rules (6.4 rules 6 and 11) |
| `--bp-desktop-s` | 1200 | Below it: areas that sit side by side stack (6.4 rule 5) |
| `--bp-desktop-m` | 1440 | – |
| `--bp-desktop-l` | 1920 | – |

CSS variables can't be used inside `@media`, so these widths are written as literals in media queries (`@media (max-width: 1199.98px)`), the one place a literal is allowed (TOK-08). **Exception:** the drawer on inner pages (6.4 rule 1) opens at the home page's existing 860, because it is the same component and the frame must switch at the same width on every page.

### 6.2 Mobile drawer (home page only)

**This drawer exists only in `home.html`.** The inner pages (`decisions.html`, `index.html`) have no ☰ and no drawer; see 6.3.

[`32-mobile-drawer.png`](screenshots/32-mobile-drawer.png):
- ☰ button `.hp-burger` 40×40 radius 8 navy in the header; hover `--cvs-hover`.
- Rail: width 284 (max 86vw), `translateX(100%)` → 0 in `.22s ease`, shadow `-8px 0 24px rgba(20,40,80,.14)`. Backdrop `rgba(6,30,64,.32)` (z 35); `body{overflow:hidden}`.
- Drawer head: height 56, "תפריט" (menu) 600 17px, ✕ 40×40, bottom line.
- Items become rows: icon with the label beside it, 400 16px, padding 12, gap 12. Fly-outs open **inside** the drawer (static, 31px indent).
- "App" pinned to the bottom with a top line.
- Closes on a backdrop click, on ✕, on an item that needs sign-in, or on a hash change.

Screenshots: [`30`](screenshots/30-mobile-home-guest.png) · [`31`](screenshots/31-mobile-home-lawyer.png) · [`33`](screenshots/33-mobile-login-menu.png).

**Touch without hover [Exists]:** on `(hover: none)` devices, the home ⓘ info panel and the login menu open and close on tap instead of hover (`.hp-info.is-open`; the login `<details>` toggles on tap). On hover devices the login menu opens on hover, also opens on click and keyboard, and closes after a 160ms delay, with Esc or a click outside.

### 6.3 Gaps: what the prototype does not define

| # | Area | What happens today | Impact |
|---|---|---|---|
| R1 | **Inner pages below 1000px** (`decisions.html`, `index.html`) | No breakpoint below 1000 (decisions: below 700). The rail stays fixed at 68px, there is no ☰ or drawer, and the header search bar does not wrap: at 375px it overflows, so the logo and user area are cut off and the content area is empty | Inner pages can't be used on a phone |
| R2 | **Header on inner pages on mobile** | Not defined | **Decided (29.11.2026): the header stays as it is**, at every width. This document does not define a mobile header. Consequence: below about 1000px the header search bar does not fit (R1); the rest of the frame (rail, content, tables) follows 6.4 |
| R3 | **Documents table and decisions table on mobile** | The table scrolls horizontally inside its container (`overflow-x:auto`); with the PDF open the min-width is 592px | Not defined below 1000 |
| R4 | **PDF side viewer on a narrow screen** | Opens beside the table at every width | No room beside the table below ~1000 |
| R5 | **Case menu (260) on a narrow screen** | Stays open; collapsing it is manual (`.cvs-casecollapse`) | Takes about 70% of a phone's width |

### 6.4 General responsive rules **[Recommendation]**

These rules apply to every page, at every width. None of them changes a desktop value or the sticky header.

| # | Rule | How it applies here | Source |
|---|---|---|---|
| 1 | **One frame at every width.** The same navigation sits in the same place on every page | Below 860, inner pages use the **existing** drawer from 6.2 (same component, same values), not a new pattern. This closes R1 for the rail. The header stays as defined in 3.2 (see R2) | Krug: consistent navigation; Nielsen #4 |
| 2 | **No horizontal page scroll at 320px** (= 1280px at 400% zoom) | Only a data table may scroll horizontally, **inside its own container**, never the page. Breadcrumbs wrap and are never truncated | WCAG 1.4.10 |
| 3 | **200% text zoom without loss** | No fixed heights on containers that hold text (except the 62px header, which is not changed). Text wraps and doesn't clip | WCAG 1.4.4 |
| 4 | **Portrait and landscape** | Nothing is locked to one orientation | WCAG 1.3.4 |
| 5 | **Stack on narrow screens; side by side on wide** | Areas placed side by side on desktop (case menu + content, table + PDF) stack vertically below **1200** (`--bp-desktop-s`): the case menu collapses by default (the existing collapsed state), and the PDF opens over the full content area, with the existing ✕ to go back to the table. This closes R4 and R5 | *Refactoring UI*: mobile-first principles |
| 6 | **Tables on narrow screens** | The table keeps its structure (no conversion to cards without a design decision). It scrolls inside its container; below **768** (`--bp-tablet`) the first column (title or number) stays visible (`position:sticky; inset-inline-start:0`) and a fade at the scrolling edge shows that more columns exist. This closes R3 | Norman: signifiers (a scroll area must look scrollable) |
| 7 | **No information only on hover** | Everything that opens on hover also opens on tap, click and keyboard focus. Already true for the login menu and ⓘ (6.2) and for rail fly-outs (Enter/Space). Popovers opened on hover or focus stay open while the pointer is on them and close with Esc | WCAG 1.4.13; Krug: "Hover-only information" |
| 8 | **Don't shrink text on phones** | Font sizes from section 2 stay the same at every width. Phones are held further away, so smaller text is harder to read | Santa Maria: reading distance |
| 9 | **Line length** | Running text (news, info panel, empty states) is no wider than about 75 characters. The existing 1840 max-width still applies to the frame | Santa Maria: measure |
| 10 | **Touch targets** | See 8.8 | WCAG 2.5.8; Fitts's law |
| 11 | **Truncation** | Truncate (`…`) only where the full value is available elsewhere (a `title` and the opened item). Never truncate case numbers, dates, error messages or breadcrumbs | *Refactoring UI*: text truncation |
| 12 | **Test widths** | Test on both sides of every breakpoint in 6.1, the IGDS set (360, 425, 768, 1200, 1440, 1920), and 320 for reflow | – |

---

## 7. Accessibility

### 7.1 Standards

| Standard | Status | What it requires |
|---|---|---|
| **Israeli Standard IS 5568: web content accessibility guidelines** ([Part 1, 2023 edition, gov.il](https://www.gov.il/BlobFolder/legalinfo/israeli_accessibility_standards_pdf/he/sitedocs_si-5568-1-september-2023.pdf)) | **Mandatory.** The Equal Rights for Persons with Disabilities (Service Accessibility Adjustments) Regulations, 2013, require public online services to meet it | Based on WCAG 2.0 level AA, with Israeli adjustments. **Part 2** covers digital documents, which applies to PDFs opened in the viewer. An **accessibility statement** on the site is also required |
| **WCAG 2.2, level AA** (W3C) | **Working target.** Contains all of 2.0 and 2.1, so meeting it covers IS 5568 with margin | New criteria relevant to the frame: 2.4.11 Focus Not Obscured (because of the sticky header), 2.5.8 Target Size at least 24×24, 1.4.11 Non-text Contrast 3:1, 1.4.10 Reflow at 320px |
| **WAI-ARIA 1.2 + ARIA Authoring Practices (APG)** | **Implementation standard** for custom components | Required patterns for our components: **Disclosure** (rail fly-out, user menu, "show more", attachments), **Tabs** (`.dc-tab`), **Radio Group**, **Grid/Table with sorting** (`aria-sort`), **Dialog** (ⓘ popovers), **Live Region** (messages and toasts) |

> Note: some sources describe IS 5568 as based on WCAG 2.1, but the official edition checked (2023) refers to WCAG 2.0. Confirm the binding version with the Standards Institution of Israel or the Commission for Equal Rights of Persons with Disabilities before writing the accessibility statement. Working to WCAG 2.2 AA covers both.

### 7.2 Gaps against the standard

| # | Gap | Measured before | Criterion | Status |
|---|---|---|---|---|
| 1 | **Field borders** too weak against the background (**input fields only**, see the scope rule in 2.2) | `--border-1` `#c3c6d4`: 1.7:1; filters `#cfdaea`: 1.41:1; underline `#cbd6e6`: 1.47:1; home field `#dce4f0`: 1.25:1. Required 3:1 | 1.4.11 | ✅ **Fixed.** New token `--border-field` `#878ca0` for all field borders: **3.34:1** on white and 3.04:1 or better on every neutral background. `--border-1` is unchanged and stays for decorative lines. Hover (`--fg-2`) and focus (navy) stay darker than the default border |
| 2 | **`--fg-3` text** `#9699a6` | 2.84:1 on white, 2.66:1 on `#f4f8fc`. Required 4.5:1 | 1.4.3 | ✅ **Fixed.** `--fg-3` = `#6c6e81`: **5.02:1** on white and 4.58:1 or better on every neutral background (`#f4f8fc`, `#eff5fd`, `#f6f7fb`). The old value is kept as `--fg-disabled` for disabled states only, which are exempt |
| 3 | **Placeholder** `#c2c9d4` | 1.67:1. It shows the number format, so it carries information | 1.4.3 | ✅ **Fixed.** All placeholders (forms and the header search bar; text inside input fields only) use `--fg-3` `#6c6e81`, 5.02:1. The difference from a typed value (`--fg-1`) is kept |
| 4 | **Columns button** `.cvs-colscfg` | 22×22 | 2.5.8 | ✅ **Fixed.** 24×24. The 17px icon and its centre do not move: `top:6px; inset-inline-start:5px` |
| 5 | **Sticky header hides focus** | An element that receives focus while scrolling can be hidden under the header | 2.4.11 | ✅ **Fixed without touching the header.** `html { scroll-padding-top: var(--cvs-hdr-h, 62px); }`: when focus moves to an element, the browser scrolls it below the header instead of under it. The header itself (height, position, content) is unchanged |
| 6 | **Fixed-height header at 200% zoom** | `height:62px` may clip text when enlarged | 1.4.4 / 1.4.12 | ⏸ **Decided (29.11.2026): the header stays as it is.** Note: 1.4.4 is part of WCAG 2.0, so this is also a gap against IS 5568 itself, and a non-waivable control in IGDS (R-A11Y-01). It is listed as a known limitation in the accessibility statement |
| 7 | **No "skip to content" link** | Every inner page starts with the header and the 7-item rail before the content | 2.4.1 (level A) | ✅ **Specified (7.5).** The first focusable element on every page, placed **before** the header, not inside it |
| 8 | **No landmarks; no `<h1>` on the case screen** | Header, rail, content and footer are `div`s on all pages. `index.html` has no `<h1>` | 1.3.1, 2.4.6 | ✅ **Specified (7.5).** Tag changes only: `<header>`, `<nav>`, `<main>`, `<footer>`, one `<h1>` per page. No visual change |
| 9 | **Navigation built from `div`s** | Rail items are `div[data-href]` with `role="button"`; fly-out items are `div`s. Screen readers announce "button", and they can't be opened in a new tab | 4.1.2 | ✅ **Specified (7.5).** An item that goes to a page is `<a href>`; an item that opens a menu is `<button aria-expanded>` (or the existing `summary`). No visual change |
| 10 | **Azure links on tinted backgrounds** | `#2a6fdb`: 4.48 on `#f4f8fc`, 4.13 on tint, 3.43 on the active row | 1.4.3 | ✅ **Fixed by a usage rule (2.1).** Azure text on white only; navy everywhere else. No colour value changed |
| 11 | **Error text in red** | `#d83a52`: 4.23 on `#f4f8fc`, 3.9 on tint | 1.4.3 | ✅ **Fixed.** New token `--negative-text` `#b8233a` for error text (5.43:1 or better on white, `#f4f8fc` and tint). The bell badge and the field border keep `--negative-color` |
| 12 | **"Closed" status tag** | `#c2410c` on `#ffe4d9`: 4.28 | 1.4.3 | ✅ **Fixed.** `--status-closed-fg` = `#b4310f`: 5.12:1. Background unchanged |
| 13 | **Warning colour** | `#fdab3d` on white: 1.9 | 1.4.3 / 1.4.11 | ✅ **Prevented by a usage rule (2.3).** Background only, with dark text. Not used as text, icon or border |

> **Usage rule on tinted backgrounds:** the new values were checked on every neutral background (white, `#fbfcfe`, `#f4f8fc`, `#eff5fd`, `#f6f7fb`). On the light-blue state backgrounds, tint `#e8eff9` (4.34:1), hover `#d6e6fa` (3.96:1) and active row `#cadcf5` (3.6:1), `--fg-3` no longer reaches 4.5:1. There, text that carries information uses `--fg-1` / `#001E40`, as table rows already do. This is a usage rule, not a colour change. `--fg-2` also fails on the active row (3.93:1), so the rule applies to it as well.
>
> **Visual effect of the fixes:** input-field borders are darker (table, card and divider lines are **not**: see 2.2); tertiary text (counts, dates, helper text, placeholders) is darker and close in tone to `--fg-2`, so the hierarchy between the two relies more on size and weight; the columns button grew by 2px; error text and the "closed" tag text are slightly darker red; links on tinted backgrounds are navy instead of azure. All other colours, sizes and the header are unchanged.

Other measured values that **pass**: `--fg-2` on white 5.48:1 · navy on tint 8.92:1 · navy on hover 8.14:1 · azure link on white 4.78:1 · white badge on red 4.52:1 · all tag pairs 4.6–5.8:1 · azure focus ring against tint 4.13:1 (3:1 required).

### 7.3 Testing with NVDA

**Environment:** current NVDA on Windows, with **Chrome** and **Firefox** (both combinations). Hebrew voice (eSpeak NG or Microsoft Hebrew). Every screen is tested in **Browse** mode and **Focus** mode.

**Main test keys:**
- `Tab` / `Shift+Tab`: move between components.
- `H`: jump between headings. `D`: jump between landmarks.
- `NVDA+F7`: elements list (links, headings, landmarks).
- `NVDA+Space`: toggle Browse / Focus mode.
- `Enter` / `Space` / `Esc`: activate and close.
- `Ctrl+Alt+arrows`: table navigation.

**What NVDA should announce, per component:**

| Component | Expected announcement | Required implementation |
|---|---|---|
| **Landmarks** | "banner" (header), "navigation" (rail), "main" (content), "contentinfo" (footer) | `<header>`, `<nav aria-label="ניווט ראשי">`, `<main id="main" tabindex="-1">`, `<footer>`. **Required** (7.2 #8, 7.5). Today these are `div`s |
| **Logo** | "link, מדינת ישראל, הרשות השופטת — לדף הבית" | **[Exists]** alt inside `<a>` |
| **Rail item with fly-out** | "איתור תיקים, button, collapsed". After opening: "expanded", and the items are announced as links | `details/summary` provides expanded/collapsed natively. Fly-out items are `<a href>`, not `div`. **Required** (7.2 #9) |
| **Active rail item** | "איתור החלטות, current page" | **[Exists]** `aria-current="page"` |
| **"My area"** | "האזור שלי, button" | **[Exists]** `role="button"` + `aria-label` |
| **Header fields** | "סוג תיק, combo box, תיק בית משפט" · "חודש ושנה, edit" · "מספר התיק, edit" | The select is missing `aria-label="סוג תיק"` **[Recommendation]**. Number fields **[Exists]** |
| **Case type change** | An announcement of the added fields, for example "נוספו שדות: בית משפט, סוג תיק" | A visually hidden `aria-live="polite"` region **[Recommendation]** |
| **Bell** | "הודעות, 3 new, button" | Dynamic `aria-label` including the count, and the badge `aria-hidden="true"` **[Recommendation]**. Today it reads "הודעות 3" |
| **User menu** | "עו"ד, יכ, button, collapsed". Inside the menu the active account is announced as "selected" | `aria-current="true"` on the active account **[Recommendation]** |
| **Tabs** | "לפי תיק, tab, selected, 1 of 2" | `role="tablist"`, `tab` and `aria-selected` **[Exists]**; `tabpanel` + `aria-controls` and arrow-key navigation missing **[Recommendation]** |
| **Radios** | "תיק בית משפט, radio button, checked, 1 of 3" | **[Exists]** `radiogroup` + native radio |
| **Table** | The table name, row and column counts, and the column header on every cell move. On a sorted column: "sorted ascending" | `<caption>` or `aria-label`, `aria-sort` on the sorted th **[Recommendation]**, and `aria-selected` on the open row |
| **PDF viewer** | "frame, <document name>" | The iframe has `title="תצוגת מסמך"` **[Exists]**. The document's own name is recommended **[Recommendation]**. Toolbar buttons with `aria-label` ("zoom out", "next page") |
| **Loading / error / toast** | "loading…", and the message itself when it appears | `aria-busy`, `role="status"`, `role="alert"` (see 8.2–8.4) |
| **Mobile drawer** | "menu, dialog". Focus moves into the drawer, stays there until it closes, and returns to ☰ | `role="dialog" aria-modal="true"` + focus trap **[Recommendation]** |

**Acceptance criterion:** every key task can be done **with the keyboard and NVDA only, no mouse**, with no information missing from the announcements. The tasks: find a case from the header, switch case types, open a fly-out and choose an item, switch accounts, search decisions, sort and filter a table, and open a document beside it.

### 7.4 Existing implementation in the prototype

- **Focus:** `--box-shadow-focus` (2px tint ring + 4px azure) or `outline: 2px solid --brand-azure; outline-offset: 2–3px`. Never remove an outline without a replacement. This ring meets IGDS R-A11Y-03 (at least 2px, at least 3:1: 4.78 against white, 4.13 against tint), so it must not be thinned or lightened.
- **Keyboard:**
  - Rail items that are `div role="button"` respond to Enter and Space.
  - Esc closes menus.
  - Enter in search fields runs the search (on the home page; not yet in the header search bar, see 8.5).
  - Popovers also open on `:focus-within`.
- **ARIA:**
  - `aria-current="page"` on the active rail item.
  - `aria-selected` on the segment control and tabs.
  - `aria-expanded` on "show more", ⓘ, ☰ and attachments.
  - `aria-label` on icon-only controls (for example "סגירת התפריט").
- **Touch:** `@media (hover:none)`: popovers open on click, not on hover.
- **Motion:** `prefers-reduced-motion: reduce` turns off the table and PDF transitions.
- **Contrast:** secondary text `#676879` on white passes AA (5.48:1). `--fg-3` was changed to `#6c6e81` (4.58:1 or better). `#9699a6` stays only as `--fg-disabled` for disabled states. See 7.2.

### 7.5 Page structure: skip link, landmarks, headings, links

Required on every page (7.2 #7–#9). Source: WCAG 2.4.1, 1.3.1, 2.4.6, 4.1.2; IGDS R-A11Y-04. **Nothing here changes how a page looks**, except the skip link, which is visible only while it has keyboard focus.

**Skip link `.skip-link`**
- Markup: `<a class="skip-link" href="#main">דילוג לתוכן הראשי</a>` (wording from the original site), the **first element in `<body>`**, before `<header>`.
- Hidden until focused: `position:absolute; inset-inline-start:8px; top:8px; transform:translateY(-200%)`; on `:focus-visible`, `transform:none`.
- Look (existing tokens only): the Primary button: bg `--brand-navy`, white `500 14px`, height 36, `padding:0 16px`, radius 6, `--box-shadow-focus`. z-index above the header (z 60).
- On activation, focus goes to `<main id="main" tabindex="-1">` (no visible outline on `main` itself).
- It sits outside the header, so the header is unchanged.

**Landmarks** (one of each per page):

| Area | Element | Note |
|---|---|---|
| Header | `<header>` | Tag change only. The header's design, size and content are unchanged |
| Rail | `<nav aria-label="ניווט ראשי">` | |
| Case menu (260) | `<nav aria-label="תפריט התיק">` | Second `nav` needs its own label |
| Breadcrumbs | `<nav aria-label="פירורי לחם">` | Already specified in 4.17 |
| Content | `<main id="main" tabindex="-1">` | Target of the skip link |
| Footer | `<footer>` | |

**Headings:** exactly one `<h1>` per page: `.hp-h1` (home), `.dc-title` (inner pages), and **`.cvs-casetitle` on the case screen** (today a `div`). Levels go down without skipping (h1 → h2 → h3). Visual size comes from the class, not the tag, so nothing moves.

**Links vs. buttons:** goes to another page or URL = `<a href>`. Opens, closes or changes something on the page = `<button>` (or `summary`). `div`/`span` with `role` and a click handler is not used for either. Rail items that navigate (`[data-href]` today) become `<a href>`, keeping their class and look.

---

## 8. Supplementary UX Guidelines

> **What this section is and isn't.** Behaviour guidelines the prototype doesn't define explicitly: loading, errors, feedback, forms, search and navigation. Each guideline names its source (see 8.0).
> - **They change no existing design definition.** Every new state uses only tokens and components already defined in sections 2–4: colours, radii, shadows, typography and motion timing. If a guideline here seems to conflict with sections 2–7, **the existing sections win**.
> - **Wording** (error messages, empty-state texts, toasts) comes from the original site, like all content. This section defines only **structure, placement and timing**.
> - A line marked **[Exists]** documents behaviour the prototype already has. A line marked **[Recommendation]** is an addition for development.

### 8.0 Sources

| Code | Source | Used for |
|---|---|---|
| **N1–N10** | Jakob Nielsen, *10 Usability Heuristics for User Interface Design* (Nielsen Norman Group, 1994, updated 2020) | System status, consistency, error prevention and recovery, recognition over recall |
| **N-RT** | Jakob Nielsen, *Response Times: The 3 Important Limits* (0.1s / 1s / 10s), based on Miller (1968) and Card et al. (1991) | Loading thresholds (8.2) |
| **K** | Steve Krug, *Don't Make Me Think, Revisited* (2014) | Self-evident UI, the Trunk Test, navigation, search |
| **DN** | Don Norman, *The Design of Everyday Things* (revised 2013) | Signifiers, feedback, constraints, mapping, slips vs. mistakes |
| **DS** | Dan Saffer, *Microinteractions* (2013) | Trigger states, feedback scaled to the event, modes |
| **RUI** | Adam Wathan & Steve Schoger, *Refactoring UI* (2018) | Visual hierarchy, button hierarchy, empty states, truncation |
| **F** | Fitts's law (Paul Fitts, 1954) with WCAG 2.2 SC 2.5.8 | Touch targets (8.8) |
| **W** | WCAG 2.2 (W3C) and WAI-ARIA APG | Accessibility requirements the guideline depends on |

Each code is a pointer to the principle behind the guideline. The guideline itself, as written here, is what development implements.

### 8.1 Core principles

| Principle | How it applies | Source |
|---|---|---|
| **Orientation: "where am I?"** | At any moment there is exactly one "you are here" marker: the active rail item (`aria-current="page"`), the active case-menu row, and the page title. **[Exists]** | K (Trunk Test), N1 |
| **Consistency** | The frame (header + rail) is identical on every inner screen: position, order and 62px height. Nothing is added to or moved in the frame from page to page. **[Exists]** | N4, K |
| **Every action gets a response** | Every click gets an immediate state change (hover, active, open) before any server result. **[Exists / Recommendation]** | N1, DN (feedback), DS |
| **Not colour alone** | Active or selected states are marked by more than colour: weight 500/600, a 3px navy bar, ✓ or an underline. **[Exists]** On Table Row, where the marker is colour only (`#cadcf5`), add `aria-selected="true"`. **[Recommendation]** | W (1.4.1), RUI (design in grayscale first) |
| **Keep context** | Actions that need sign-in open the login menu in place (no navigation). A document opens beside the table, not instead of it. **[Exists]** | N6, DN (gulf of evaluation) |
| **Never erase user input** | An error, going "back" or refreshing results does not erase typed values. **[Recommendation]** The deliberate exception: changing "case type" clears the number, because the format changes (3.2.2). **[Exists]** | N9, DN (design for error) |
| **Recognition over recall** | Show options instead of requiring users to remember them: selects with visible options, the open case's number kept in the header, the search summary line. **[Exists]** | N6 |
| **Hierarchy: one primary action per area** | Each area has at most one filled navy button; other actions are secondary (outlined or tint) or link-buttons. **[Exists]** in the home search card (`.hp-searchbtn`) and decision search (`.dc-btn-primary`). The header Search button is tint on purpose, so the frame doesn't compete with the page's main action | N8, RUI (button hierarchy) |

### 8.2 Loading states

Source: N-RT, N1, DN (feedback).

| Expected duration | What to show | Design (from existing tokens) |
|---|---|---|
| < 100ms | Nothing | – |
| 100ms – 1s | A subtle indicator: the activated button enters a "loading" state | The button keeps its width, its text is replaced by a spinner at icon size (16px) in that variant's text colour, `aria-busy="true"`, and double clicks are blocked |
| 1 – 10s | **Skeleton** in the shape of the expected content, for example table rows and overview cards | Blocks in `--bg-3` `#e7e9ef` with the original component's radius, at the same heights (table row 44, `--cvs-ovline` 5px for text). A subtle shimmer, turned off under `prefers-reduced-motion` |
| > 10s | Detailed progress and a cancel option | – |

Rules: **[Recommendation]**
- **No blank screen.** The frame (header + rail) always appears immediately, and the skeleton appears only in the content area.
- **No layout shifts.** The skeleton takes the same height as the final content (for example `.dc-results` keeps `min-height:420px`).
- Content fades in over `--motion-expressive-short` (250ms). In lists: a 30–50ms stagger per item, up to 10 items.
- **One** loading indicator per area at a time.
- PDF beside the table: the frame opens immediately (the existing `.34s` animation), with a page skeleton inside (`.cvs-docspdfpage` with `.cvs-ovline`) until the file loads. **[Component exists]**

### 8.3 Errors

Source: N5, N9, DN (human error: slips and mistakes), W (3.3.1, 3.3.3).

**Hierarchy:** prevent first, then detect, explain, and finally help recover.

| Context | Placement and pattern | Design |
|---|---|---|
| **Form field** (including the header search bar) | Message **below the field**. Validate on **blur** (when leaving the field), not on every keystroke, and also on clicking "Search" or "Find" | Field border `--negative-color` `#d83a52` (3:1 or better as a border); 400 12.5px text in `--negative-text` `#b8233a` (the `.dc-fieldhint` size); 14px info icon. The field gets `aria-invalid="true"` and `aria-describedby` pointing to the message |
| **Header search bar** | There's no room below a field at 62px, so: error border on the field + a tooltip below it (`#cvsProcTip` structure: 230 wide, radius 10, shadow-medium) | The header height **does not change** |
| **Form with several errors** | A summary at the top of the card, linking to each field, plus messages next to the fields | `.dc-notice` structure (radius 8, padding `9px 14px`) with bg `#f7ded6` and text `#9e2b12`, the `cvs-state-late` colour pair |
| **Network / server failure** | A banner at the top of the content area with "try again". The frame stays usable | `.dc-notice` structure; a "try again" button in the `.dc-notice button` link-button style |
| **No results** | An empty state with the searched values + a suggested action (widen the range, switch to "by parameters", clear filters) | The `.dc-empty` component **[Exists]**; action as a Secondary button |
| **No permission** | Explain what is missing and how to get it | An action that needs sign-in opens the login menu **[Exists]** |

Rules: **[Recommendation]**
- **The message answers three questions:** what happened, why (if it helps), what to do now. No error codes and no "something went wrong". The wording comes from the original site.
- **Input is always kept** after an error.
- An error never disappears on its own. It stays until it is fixed.
- **Not colour alone:** every error gets both an icon and text.

### 8.4 Feedback and confirmations

Source: N1, N3 (user control: undo), DS (feedback scaled to the event), W (4.1.3 status messages).

| Type | When | Structure | Duration |
|---|---|---|---|
| **Immediate** | Every click, hover or open | The hover/active/open states defined for each component **[Exists]** | Immediate (`100ms`) |
| **Action confirmation** | Filing, payment, a finished download | **Toast: a new component, not in the prototype; needs design approval before development.** Proposal built from the existing component language: a box styled like the dropdowns (bg `#fff`, radius 8, `--box-shadow-medium`, padding `12px 16px`), text `400 14px --fg-1`, and a ✓ icon in `--positive-color`. An "undo" action in the navy link-button style. Placement: bottom of the content area, on the left (the side away from the rail) | 4 seconds, and stays while the pointer is over it |
| **Ongoing status** | A document "processing", "late", "in X days" | The existing tags (2.3 / 4.16) **[Exists]** | While the state applies |
| **Notifications** | New events | Count badge on the bell **[Exists]** (16×16 circle). **[Recommendation, component extension]** Above 9, two digits don't fit the circle: the badge widens to a pill at the same 16 height and colours, and above 99 it shows "99+" | Until read |

Rules: **[Recommendation]**
- **Prefer "undo" after the action over "are you sure?" before it.** A confirmation dialog only for an irreversible action, such as a final filing to the court or a payment.
- **Feedback strength matches the action's importance.** A small action (ticking a checkbox) gets no toast.
- Toasts are announced to screen readers: `role="status"` / `aria-live="polite"`. Errors: `role="alert"`.

### 8.5 Forms and fields

Source: N5, N6, DN (constraints, mapping), W (3.3.2 labels, 2.4.3 focus order).

| Topic | Guideline | Status |
|---|---|---|
| Labels | Every field has a **persistent label** (`.dc-label` / `.hp-label`) above it. A placeholder never replaces a label | **[Exists]** in forms |
| Header fields | No visible label because of space, so `aria-label` + `title` are mandatory (for example "חודש ושנה", "מספר התיק") | **[Exists]** |
| Placeholder | Shows the **shape of the value** (`00-00`, `00000`), not an explanation | **[Exists]** |
| Field width | Width reflects the expected value length (number 64, month-year 56, year 44) | **[Exists]** |
| Choosing from few options (≤5) | **In forms with enough space** (like "by case" in decision search): visible radios (`.dc-radio`). **In tight areas** (the header search bar and the home search card) the select defined in 3.2.2 and 4.2 stays, even with 3 options. This rule changes no existing component | **[Exists]** |
| Choosing from many (more than ~15) | A select with search inside the list (the `.cvs-filtmenu` + `.cvs-filtsearch` structure) | **[Recommendation]** for court, proceeding and subject |
| Dependent fields | A field that depends on another is shown disabled with an explanation, not hidden (like "case type" until a proceeding is chosen) | **[Exists]** |
| Enter | Enter in a field = clicking the main action button | **[Exists]** on the home page; **[Recommendation]** add to the header search bar |
| Auto-advance | In fixed-length case-number fields: when a field is full (5 characters) focus moves to the next field. Backspace in an empty field returns to the previous one | **[Recommendation]** |
| Focus order | Matches the visual order in RTL: right to left, then top to bottom | **[Recommendation]** verify |
| Default value | Default = the most common option ("תיק בית משפט") | **[Exists]** |

### 8.6 Search and results

Source: K (search), N6, N7, N1.

| Topic | Guideline | Status |
|---|---|---|
| Keep the query | After a search, values stay in the fields (and in the header: the open case's number) so users can refine without retyping | **[Exists]** |
| Search summary | After a search the form folds into a summary line with "edit search" | **[Exists]** (`.dc-summary`) |
| Result count | "Found N …" next to the results title | **[Exists]** |
| Filters | Show only values present in the results, with a count per value. An active filter is marked (`.cvs-filtbtn-on`), with "clear" per filter and "clear all" | **[Exists]** |
| Sorting | The sorted column and direction are always visible | **[Exists]** |
| No results | See 8.3: show what was searched + a suggested action | **[Recommendation]** |
| Multi-select | Selecting rows shows a bulk action ("הורדת מסמכים (n)"). The header checkbox goes indeterminate | **[Exists]** |
| Keep state on navigation | Returning to a table (for example after "back to documents") keeps scroll position, sorting and filters | **[Recommendation]** |

### 8.7 Navigation

Source: K (persistent navigation, Trunk Test), N4, W (2.4.8 location).

| Topic | Guideline | Status |
|---|---|---|
| Primary navigation | The rail: 6–7 destinations at most. A new item from the original site is added only after checking there's no better place in a sub-menu | **[Recommendation]** |
| Secondary navigation | Fly-out, one level at most. No fly-out inside a fly-out | **[Exists]** |
| Utility navigation | Account, notifications and case search in the header, visually separate from the rail | **[Exists]** |
| Local navigation | The case menu (260) for navigating inside a case. Tabs or a segment for parallel views on the same page | **[Exists]** |
| Mobile | The drawer (≤860) **shows only via the hamburger**, for lack of space. On desktop the rail is always visible | **[Exists]** on the home page; inner pages **[Recommendation]** (6.3 R1, 6.4 rule 1) |
| Labels predict the destination | An item's label describes where it leads. Labels come from the original site | – |
| Active state | Identical on every page: tint + weight 500 on the rail, tint + 3px bar in the case menu | **[Exists]** |
| Breadcrumbs | On every inner page, above the title, starting with "דף הבית". See 4.17 | **[Exists]** |

### 8.8 Touch targets (Fitts)

Source: F, W (2.5.8: at least 24×24; 44×44 is the AAA level in 2.5.5 and the target used here on touch).

**[Recommendation]**
- **On touch** (`@media (pointer: coarse)`): the hit area of every interactive component is at least **44×44px**. Enlarge the hit area only (transparent padding or an `::after` with negative `inset`), **without changing the visual size** defined in section 4. This mainly affects `.cvs-iconbtn` (28), `.cvs-colscfg` (24), `.cvs-casecollapse` (28), the bell badge and the "Clear" link.
- **When buttons sit close together** (for example `.dc-rowactions` and `.cvs-attacts` with a 2px gap): enlarge the hit area **only toward sides with no neighbour** (up and down), so hit areas of adjacent buttons don't overlap. The visual gap does not change.
- **On desktop** existing sizes and spacing stay as they are.

### 8.9 Orientation check (Trunk Test)

Source: K (Trunk Test), N1, N4.

Land on any inner page with no context. Within a few seconds a user must be able to answer these six questions. Each answer comes from an element that already exists. **[Exists]** The check is part of QA (`UX-14`).

| Question | Element that answers it |
|---|---|
| What site is this? | Logo in the header (3.2) |
| What page am I on? | Page title + the active rail item (`aria-current="page"`) |
| What are the main sections? | The rail (3.3) |
| What can I do here? | One primary action per area (8.1) |
| Where am I in the structure? | Breadcrumbs (4.17) and the active case-menu row |
| How do I search? | The case search bar in the header (3.2) |

### 8.10 Signifiers: what is clickable must look clickable

Source: DN (affordances and signifiers), K ("Don't make me think"), DS (trigger states).

| Topic | Guideline | Status |
|---|---|---|
| Clickable elements | Every clickable element has `cursor:pointer`, a hover state and a focus ring. This includes rail items built as `div[data-href]` | **[Exists]** |
| Non-clickable elements | Decorative and read-only elements (tags, overview values, table headers that don't sort) get no hover state and no pointer, so they don't look clickable | **[Recommendation]** verify |
| Icon-only buttons | Every icon without a visible label (`.cvs-iconbtn`, `.cvs-colscfg`, `.cvs-casecollapse`, the bell) has an `aria-label` and a `title` tooltip from the original site's wording. The rail always shows text under the icon | Rail **[Exists]**; icon buttons **[Recommendation]** verify each |
| Distinct trigger states | Default, hover, focus, active/open, disabled and loading look different from each other for every button and menu trigger (the state tables in section 4) | **[Exists]**; loading **[Recommendation]** (8.2) |
| Scrollable areas | An area that scrolls (a wide table, the case menu) shows that more content exists: a fade at the scrolling edge or a partly visible row or column | **[Recommendation]** (6.4 rule 6) |
| Disabled, not hidden | An option that isn't available yet is shown disabled with the reason, not removed (8.5) | **[Exists]** |

### 8.11 Preventing slips

Source: DN (slips vs. mistakes, constraints), N5, N3.

| Topic | Guideline | Status |
|---|---|---|
| Constraints over messages | Limit input where the format is known: `maxlength` on case-number fields. Add `inputmode="numeric"` so phones open the number keypad. This is an attribute only, with no visual change; in the header it needs approval under the no-header-change decision | `maxlength` **[Exists]**; `inputmode` **[Recommendation]** |
| Visible mode | When one control changes how others behave ("case type" changes the number fields), its current value is always visible next to the fields it affects | **[Exists]** (3.2.2) |
| Separate rare actions from frequent ones | An irreversible action (final filing, payment, deleting an attachment) is never the button next to a frequent one with the same look. It is placed apart or styled differently, and it is the only case that gets a confirmation dialog (8.4) | **[Recommendation]** |
| Undo before "are you sure?" | Reversible actions run at once and offer undo (8.4) | **[Recommendation]** |
| Safe defaults | The default value is the most common and least risky option (8.5) | **[Exists]** |

### 8.12 Before release: heuristic review

Source: N1–N10 (severity scale), K (usability testing with a few users).

- Before each release, a designer who did not build the screen reviews each changed screen against N1–N10 and the 8.9 check. Findings are logged with the [qa.md](qa.md) bug template.
- Nielsen's severity scale maps to the QA levels: 4 Catastrophic → **S1**, 3 Major → **S2**, 2 Minor → **S3**, 1 Cosmetic → **S4**.
- For a new flow, also watch 3–5 real users (lawyers, members of the public) try the main task. This finds problems a heuristic review misses.

---

## 9. Appendix: CSS Variables

```css
:root {
  /* Brand */
  --brand-navy:#0a3b8f; --brand-navy-hover:#082e6f; --brand-navy-deep:#062356;
  --brand-azure:#2a6fdb; --brand-azure-hover:#1f5cba;
  --brand-tint:#e8eff9; --brand-tint-strong:#cfdcf0; --brand-gold:#c8a24a;
  --cvs-hover:#d6e6fa;
  /* Primary mapping */
  --primary-color:var(--brand-navy); --primary-hover-color:var(--brand-navy-hover);
  --primary-selected-color:var(--brand-tint-strong); --primary-selected-hover-color:#b8cdec;
  --primary-highlighted-color:var(--brand-tint); --link-color:var(--brand-azure);
  /* Text */
  --primary-text-color:#323338; --secondary-text-color:#676879; --tertiary-text-color:#6c6e81; --fg-disabled:#9699a6;
  --disabled-text-color:rgba(50,51,56,.4);
  /* Backgrounds & borders */
  --primary-background-color:#fff; --primary-background-hover-color:rgba(103,104,121,.1);
  --allgrey-background-color:#f6f7fb; --ui-background-color:#e7e9ef;
  --ui-border-color:#c3c6d4; --layout-border-color:#d0d4e4; --icon-color:#676879;
  --disabled-background-color:#ecedf5; --backdrop-color:rgba(41,47,76,.7);
  /* State */
  --positive-color:#00854d; --negative-color:#d83a52; --negative-text:#b8233a; --warning-color:#fdab3d;
  /* Shadows */
  --box-shadow-xs:0 4px 6px -4px rgba(0,0,0,.1);
  --box-shadow-small:0 4px 8px rgba(0,0,0,.12);
  --box-shadow-medium:0 6px 20px rgba(0,0,0,.15);
  --box-shadow-large:0 15px 50px rgba(0,0,0,.22);
  --box-shadow-focus:0 0 0 2px var(--brand-tint), 0 0 0 4px var(--brand-azure);
  /* Type */
  --font-family:"Rubik","Segoe UI",Roboto,sans-serif;
  --font-size-10:12px; --font-size-20:14px; --font-size-30:16px; --font-size-40:18px;
  --font-size-50:24px; --font-size-60:30px; --font-size-70:40px;
  /* Space & shape */
  --space-4:4px; --space-8:8px; --space-12:12px; --space-16:16px; --space-20:20px;
  --space-24:24px; --space-32:32px; --space-40:40px; --space-48:48px;
  --border-radius-small:4px; --border-radius-medium:8px; --border-radius-big:16px; --border-radius-pill:999px;
  /* Motion */
  --motion-productive-medium:100ms; --motion-productive-long:150ms;
  --motion-timing-transition:cubic-bezier(.4,0,.2,1);
  /* Semantic aliases */
  --fg-1:var(--primary-text-color); --fg-2:var(--secondary-text-color); --fg-3:var(--tertiary-text-color);
  --bg-1:#fff; --bg-2:#f6f7fb; --bg-3:#e7e9ef; --bg-app:#f4f8fc;
  --border-1:var(--ui-border-color); --border-2:var(--layout-border-color); --border-field:#878ca0;
  /* Rows and tables */
  --row-active:#cadcf5; --row-last-viewed:#e3ecf9; --table-header-bg:#eff5fd; --table-text:#001E40;
  --rail-divider:#e1e6ef; --row-divider:#eef1f6; --row-divider-alt:#eceef2; --backdrop-drawer:rgba(6,30,64,.32);
  /* Status pairs */
  --status-open-bg:#e8f6ee; --status-open-fg:#00734a;
  --status-closed-bg:#ffe4d9; --status-closed-fg:#b4310f;
  --status-wait-bg:#fdeeda; --status-wait-fg:#854f0b;
  --status-late-bg:#f7ded6; --status-late-fg:#9e2b12; --status-late-date:#b4310f;
  --status-soon-bg:#e3ecfa;
  /* Document-type tags */
  --doctag-protocols-bg:#e4f1f8; --doctag-protocols-fg:#15728c;
  --doctag-affidavits-bg:#ddf2ec; --doctag-affidavits-fg:#167859;
  --doctag-pleadings-bg:#eaf2fc; --doctag-pleadings-fg:#366fac;
  --doctag-decisions-bg:#fbf0d6; --doctag-decisions-fg:#8d650c;
  --doctag-motions-bg:#ffe9e0; --doctag-motions-fg:#b14a27;
  --doctag-summations-bg:#f3edf8; --doctag-summations-fg:#8654a6;
  --doctag-experts-bg:#efecfa; --doctag-experts-fg:#655cbd;
  /* Decision-type tags */
  --dectag-decision-bg:var(--brand-tint); --dectag-decision-fg:var(--brand-navy);
  --dectag-judgment-bg:#e8f6ee; --dectag-judgment-fg:#00734a;
  --dectag-order-bg:#fff1e0; --dectag-order-fg:#b45309;
  --dectag-protocol-bg:#f3f0fb; --dectag-protocol-fg:#5b3fa0;
  /* Frame and card shadows */
  --shadow-header:0 1px 6px rgba(20,40,80,.07);
  --shadow-card:0 2px 10px rgba(20,40,80,.07);
  --shadow-card-home:0 2px 4px rgba(20,40,80,.04), 0 14px 38px rgba(20,40,80,.08);
  /* Shell */
  --shell-header-h:62px; --shell-rail-w:68px; --shell-flyout-w:230px;
}
```

> The full original file: `styles.css` in the prototype (`https://case-view-lawyer-docs-inline.vercel.app/styles.css`). Note that the live prototype still has the pre-fix values for `--tertiary-text-color` and field borders; the values above are the ones to build.

---

## 10. Appendix: Screenshot Index

| File | State |
|---|---|
| `01-home-guest.png` | Home, guest (full page) |
| `02-home-guest-login-menu.png` | Login menu open |
| `03-home-guest-info-panel.png` | ⓘ popover |
| `04-home-guest-tab-cases.png` | "Cases" segment |
| `05-home-guest-oldcase.png` | "Old case" with extra fields |
| `06-home-lawyer.png` | Home, lawyer (full page) |
| `07-home-lawyer-avatar-menu.png` | Avatar menu / account switching |
| `08-home-lawyer-rail-flyout.png` | Rail fly-out |
| `09-home-lawyer-svc-menu.png` | "Forms" menu |
| `10-home-lawyer-news-more.png` | Announcements, "show more" open |
| `11-home-id-user.png` / `12-home-org-user.png` | ID-holder user / company user |
| `13-home-experts-closed.png` | Experts banner, registration closed |
| `14-decisions-empty.png` | Decision search, empty state |
| `15-decisions-params-tab.png` | Parameters tab |
| `16-decisions-results.png` | Results + summary strip |
| `17-decisions-edit-search.png` | Edit search above results |
| `18-index-case-overview.png` | Case screen, general details |
| `19-index-docs-table.png` / `20-index-docs-all.png` | Documents table |
| `21-index-doc-pdf-open.png` / `21b-index-doc-pdf-wide.png` | PDF beside the table / wide |
| `22-index-docs-filters.png` / `23b-index-docs-filter-menu.png` | Filter row / filter menu |
| `23-index-docs-columns.png` | Column settings |
| `23c-index-views-list.png` | Document views list |
| `23d-index-docs-selected.png` | Selected rows + download |
| `23e-index-attachments-open.png` | Attachments open |
| `24-index-sidebar-collapsed.png` | Case menu collapsed |
| `25-index-casestrip-collapsed.png` | Case strip collapsed |
| `26-index-placeholder.png` | Placeholder |
| `27-index-avatar-menu.png` | Avatar menu on an inner screen |
| `28-index-oldcase-header.png` | "Old case" in the header search bar |
| `40-header-court.png` | Header: court case (default) |
| `41-header-traffic.png` | Header: traffic case |
| `42-header-old-empty.png` / `43-header-old-filled.png` | Header: old case, empty / filled |
| `44-header-cleared.png` | Header after "Clear" |
| `45-frame-decisions.png` | Full frame: decision search page (source of truth) |
| `46-header-avatar-menu.png` | User menu in the frame |
| `47-rail-flyout-decisions.png` | Rail fly-out |
| `48-rail-hover-active.png` | Rail: hover + active item |
| `30–33-mobile-*.png` | Mobile 375px: home guest/lawyer, drawer, login menu |

> Screenshots are from the live prototype, so they show the colour values from before the fixes in section 7.2.
