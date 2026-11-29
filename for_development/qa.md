# Net HaMishpat: QA Guide

> QA rules for every screen built from the design spec. Read together with **[design.md](design.md)**.
>
> - **design.md is the source of truth for values.** This file says *what to check and how*. It quotes a value only when the check needs it, and always names the design.md section it comes from. If the two ever disagree, **design.md wins**, and the QA file gets fixed.
> - **Screenshots** for visual comparison are in [`screenshots/`](screenshots/) (index: [design.md §10](design.md#10-appendix-screenshot-index)).
> - **Figma:** https://www.figma.com/design/KiNz97JVhOrwxV4AjTYWgM (reference only; its colours predate the accessibility fixes in design.md §7.2).

---

## Contents
1. [How to use this guide](#1-how-to-use-this-guide)
2. [Severity levels](#2-severity-levels)
3. [Test environment](#3-test-environment)
4. [Checklists](#4-checklists)
5. [Visual comparison method](#5-visual-comparison-method)
6. [Bug report template](#6-bug-report-template)
7. [Sign-off](#7-sign-off)

---

## 1. How to use this guide

### 1.1 When to test

| Stage | What runs | Who |
|---|---|---|
| **Before merge** (every PR that touches UI) | The checklists for the components and screens the PR changes, plus **all of 4.1 (Frame)** if the header, rail or footer were touched | Developer (self-check), then a reviewer |
| **Before release** | Every checklist in section 4, on the full environment matrix (section 3) | QA |
| **After a design.md change** | The checklists linked to the changed sections | QA |

### 1.2 Check IDs

Every check has an ID (for example `SHELL-03`). Use it in bug reports and PR descriptions, so a bug can be traced to the check and from there to the design.md section.

| Prefix | Area | design.md |
|---|---|---|
| `CNT` | Content source | [Opening note](design.md) |
| `TOK` | Design tokens | [§2](design.md#2-design-tokens) |
| `SHELL` | Page frame: layout | [§3](design.md#3-page-frame-app-shell) (3.1, 3.4) |
| `HDR` | Header | [§3](design.md#3-page-frame-app-shell) (3.2, 3.5, 3.7) |
| `RAIL` | Right rail | [§3](design.md#3-page-frame-app-shell) (3.3) |
| `CMP` | Components | [§4](design.md#4-components-and-states) |
| `SCR` | Screens and flows | [§5](design.md#5-screens) |
| `RSP` | Responsiveness | [§6](design.md#6-responsiveness) |
| `A11Y` | Accessibility | [§7](design.md#7-accessibility) |
| `UX` | Loading, errors, feedback, forms, search, navigation | [§8](design.md#8-supplementary-ux-guidelines) |

### 1.3 Pass / fail rule

- A check **passes** only if it passes in **every** environment listed for it in section 3.
- A check marked **[Rec]** tests a design.md item marked **[Recommendation]**. It is tested only once the team has agreed to build it. Until then, mark it `N/A`, not as a failure.
- A screen is **done** when every applicable check passes, or every failure is logged with a severity and accepted by the design owner.

---

## 2. Severity levels

| Level | Meaning | Examples | Release |
|---|---|---|---|
| **S1: Blocker** | A task can't be completed, data is lost, or a legal accessibility requirement fails | The header search does nothing; a keyboard user can't leave a menu; a field fails WCAG contrast | **Blocks release** |
| **S2: Major** | The task works but differs clearly from design.md, or an accessibility issue makes it hard | Wrong active state on the rail; wrong breakpoint behaviour; NVDA announces a button with no name | Blocks release unless the design owner signs a waiver |
| **S3: Minor** | Visible deviation that doesn't affect use | Off by 2–4px; a hover colour that is close but not the token | Fix in the next release |
| **S4: Cosmetic** | Hard to notice, no effect on use | 1px misalignment; animation timing slightly off | Backlog |

**Rule:** any deviation from the frame (`SHELL`, `HDR`, `RAIL`) is at least **S2**, because the frame must be identical on every page.

---

## 3. Test environment

### 3.1 Browsers

| Browser | Versions | Required for |
|---|---|---|
| Chrome (Windows) | Current + previous | All checks |
| Edge (Windows) | Current | All checks |
| Firefox (Windows) | Current | All checks + NVDA |
| Safari (macOS) | Current | Visual and responsive checks |
| Safari (iOS) / Chrome (Android) | Current | `RSP` and touch checks |

### 3.2 Viewports

Test at each breakpoint from design.md §6, **on both sides** of it (for example 861 and 860):

| Width | Why |
|---|---|
| **1440** | Main desktop reference; screenshots were taken at this width |
| 1400 / 1401 | Case overview columns 3 → 2 |
| 1180 / 1181 | Footer and decision parameters change |
| 1080 / 1081 | Tiles 7 → 4 |
| 1000 / 1001 | Case overview to 1 column |
| **860 / 861** | **Rail becomes a drawer** |
| 700 / 701 | Decision parameters to 1 column |
| 640 / 641 | Header links move into the login menu |
| **375** | Mobile reference; mobile screenshots were taken at this width |
| 359 / 320 | Smallest logo; WCAG reflow at 320 |

### 3.3 Settings

| Setting | Required for |
|---|---|
| Browser zoom 100% and **200%** | `A11Y` |
| OS text size enlarged | `A11Y` |
| `prefers-reduced-motion: reduce` | `A11Y`, `UX` (loading) |
| Keyboard only (no mouse) | `A11Y`, `RAIL`, `HDR` |
| **NVDA** (current) + Chrome, and + Firefox, Hebrew voice | `A11Y` (see design.md §7.3) |
| Throttled network ("Slow 3G" in DevTools) | `UX` (loading, errors) |
| Signed-in states: guest / lawyer / ID holder / ID on behalf of a company | `HDR`, `RAIL`, `SCR` |

---

## 4. Checklists

Each check states **what to do** and **what must be true**. Values come from the design.md section in brackets.

### 4.0 Content (`CNT`)

| ID | Check | Pass when |
|---|---|---|
| CNT-01 | Compare every text, label, menu item and select option on the screen with the original Net HaMishpat site | All content comes from the original site, none from the prototype |
| CNT-02 | Look for prototype example data: "70137-09-24", "ישראל כהן", "מ.ר 45213", "חברת אלפא בע"מ" | None of it appears in the build |
| CNT-03 | Find an item that exists on the original site but has no example in design.md | It uses the matching component spec (for example an extra rail item looks exactly like a rail item) |

### 4.1 Tokens (`TOK`) [§2](design.md#2-design-tokens)

| ID | Check | Pass when |
|---|---|---|
| TOK-01 | In DevTools, inspect `:root` | Every variable in design.md §9 exists with the listed value |
| TOK-02 | Search the CSS for hard-coded colours that have a token | Components use semantic tokens (`--fg-*`, `--bg-*`, `--border-*`), not raw hex, except the literals listed in §2.1 |
| TOK-03 | Inspect any text using tertiary colour | It is `#6c6e81` (`--fg-3`), **not** the old `#9699a6` |
| TOK-04 | Inspect disabled text (disabled select, unavailable row) | It uses `--fg-disabled` `#9699a6` |
| TOK-05 | Inspect the border of every input, select, underline input and filter control | It uses `--border-field` `#878ca0`. Cards, dividers and buttons still use `--border-1` |
| TOK-05b | Inspect table borders, row dividers, cards, panels and the rail divider (design §2.2 scope rule) | **Not** `--border-field`, and **not** darker than in the prototype: they keep `--border-1`, `--border-2`, `--row-divider*`, `--rail-divider`. `--border-field` appears only on input fields |
| TOK-06 | Hover a row, a menu item and a rail item; then look at an active item and an open-document row | Hover = `#d6e6fa`, active = `#e8eff9`, open row = `#cadcf5`. The three are never swapped (§1) |
| TOK-07 | Check the font on Hebrew and Latin text | Rubik everywhere, with the listed fallbacks |
| TOK-08 | Search component CSS for hex, `rgb()`/`rgba()` and shadow values | None outside the `:root` token block (design §2, IGDS R-IGDS-03). Exception: width literals inside `@media` (design §6.1) |
| TOK-09 | Search CSS for `left`, `right`, `margin-left/right`, `padding-left/right`, `border-left/right`, `text-align:left/right` | None; logical properties only (design §1, IGDS R-RTL-02). Visual result in RTL is unchanged |

### 4.2 Page frame: layout (`SHELL`) [§3.1, §3.4](design.md#3-page-frame-app-shell)

Run on **every inner page**. Compare with [`45-frame-decisions.png`](screenshots/45-frame-decisions.png).

| ID | Check | Pass when |
|---|---|---|
| SHELL-01 | Measure the header on every page | Exactly 62px high on every page. The logo does not move when switching pages |
| SHELL-02 | Scroll the page | The header stays at the top (sticky); the rail stays fixed on the right |
| SHELL-03 | Measure the rail | 68px wide, full viewport height, white, with a 1px `#e1e6ef` line on its left running the full height, including the header band |
| SHELL-04 | Look at the corner where header and rail meet | No line or gap: they read as one white frame |
| SHELL-05 | Check content width at 1920+ | Header inner and content stop at `max-width:1840px`, centred |
| SHELL-06 | Open a rail fly-out, the user menu and a table dropdown together with the sticky header | Stacking follows §3.4: no menu is hidden behind the header or the rail |
| SHELL-07 | Compare the frame on the decision search page and the case screen | Identical, except the header "Search" button behaviour |
| SHELL-08 | Check the footer | Present on every page, matching §3.6 |

### 4.3 Header (`HDR`) [§3.2, §3.5, §3.7](design.md#3-page-frame-app-shell)

| ID | Check | Pass when |
|---|---|---|
| HDR-01 | Inspect the logo | Correct file, 36px high, alt text as in §3.2.1, links to the home page |
| HDR-02 | Check the logo column width | 260px; its right edge aligns with the case menu below (case screen) |
| HDR-03 | Load an inner page with the default case type | Fields: case type select (150), month-year (56, placeholder `00-00`), `-`, serial (64, placeholder `00000`), Search, Clear. Compare [`40-header-court.png`](screenshots/40-header-court.png) |
| HDR-04 | Switch case type to traffic | Same fields as court; compare [`41-header-traffic.png`](screenshots/41-header-traffic.png) |
| HDR-05 | Switch case type to old case | Court (176) and case kind (120) selects appear **before** the number; month-year narrows to 44 with placeholder `00`, maxlength 2, label "שנה". Compare [`42-header-old-empty.png`](screenshots/42-header-old-empty.png) |
| HDR-06 | Type a number, then switch case type | Both number fields are cleared |
| HDR-07 | Load a case page that has an open case number | The number is **not** cleared on load |
| HDR-08 | Click "Clear" with every field filled (old case) | Case type back to court case; all fields empty; focus on the serial field. Compare [`44-header-cleared.png`](screenshots/44-header-cleared.png) |
| HDR-09 | Hover and focus each field | Hover: border `--fg-2`. Focus: border `#0073ea`, no default outline |
| HDR-10 | Check placeholders in the header fields | `--fg-3`, not the browser default grey |
| HDR-11 | Click Search | Goes to the case screen |
| HDR-12 | Hover the bell | bg tint, border tint-strong. Badge 16×16 red, white number, top-left of the bell |
| HDR-13 | Open the user menu | Matches [`46-header-avatar-menu.png`](screenshots/46-header-avatar-menu.png): active account tinted with ✓, other account, divider, sign out. Chevron rotated 180° |
| HDR-14 | With the user menu open, click outside it | The menu closes |
| HDR-15 | Switch account from the user menu | The page doesn't reload; the header updates; open menus close |
| HDR-16 | Load an inner page as a guest (`?as=guest`) | Search bar + Log in button; no bell, no user menu (§3.7) |
| HDR-17 | Move between inner pages after signing in | The sign-in state is kept (sessionStorage); no wrong state flashes on load |
| HDR-18 | Home page as guest | No search bar in the header; links + Log in button; no rail. Compare [`01-home-guest.png`](screenshots/01-home-guest.png) |
| HDR-19 | Hover the Log in button on desktop | The login menu opens on hover, stays open while moving into it, and the button turns navy-deep while open. Compare [`02-home-guest-login-menu.png`](screenshots/02-home-guest-login-menu.png) |
| HDR-20 | Click an action that needs sign-in, as a guest | The login menu opens and the page scrolls to the top; no navigation to another page |

### 4.4 Right rail (`RAIL`) [§3.3](design.md#3-page-frame-app-shell)

| ID | Check | Pass when |
|---|---|---|
| RAIL-01 | Compare the rail items with the original site | Items, order and sub-menus match the original site (content), and every item uses the rail-item spec |
| RAIL-02 | Measure a rail item | 62 wide; 58 high with a one-line label, 72 with two; 19px navy icon; 11px navy label |
| RAIL-03 | Hover each item | bg `#d6e6fa`, 0.12s transition |
| RAIL-04 | Open a fly-out | It opens **to the left** of the rail, aligned to the item's top, 230 wide, radius 8, medium shadow. The item keeps the hover background while open. Compare [`47-rail-flyout-decisions.png`](screenshots/47-rail-flyout-decisions.png) |
| RAIL-05 | Open a second fly-out while one is open | Only one fly-out is open at a time |
| RAIL-06 | Close a fly-out: click the item again, click outside, press Esc | Each one closes it |
| RAIL-07 | Look at the item for the current page | bg `#e8eff9`, label weight 500, `aria-current="page"`, not clickable. Compare [`48-rail-hover-active.png`](screenshots/48-rail-hover-active.png) |
| RAIL-08 | Check "My area" when signed in | Sits inside the header band, 54 high, illustration + label, **no background** by default, hover `#d6e6fa` |
| RAIL-09 | Check "My area" as a guest | Not shown (§3.7) |
| RAIL-10 | Tab to each rail item | A visible focus outline (2px azure, offset 2) on every item; Enter and Space activate it |

### 4.5 Components (`CMP`) [§4](design.md#4-components-and-states)

For each component, check **every state** in its design.md table: default, hover, focus, active/selected, open, disabled.

| ID | Component | Check | Pass when |
|---|---|---|---|
| CMP-01 | Buttons (§4.1) | Every variant used on the screen, in every state | Size, colours and radius match the variant row |
| CMP-02 | Buttons | Focus each button with the keyboard | A visible focus ring (`--box-shadow-focus` or 2px azure outline) |
| CMP-03 | Form fields (§4.2) | Every field type, in every state, including disabled | Matches the table; disabled select uses `--fg-disabled` and `not-allowed` |
| CMP-04 | Radio pills (§4.3) | Hover, check | Hover bg `#f1f5fa`; checked text navy 500 |
| CMP-05 | Segment (§4.4) | Switch segments | Selected: white, navy 600, light shadow |
| CMP-06 | Tabs (§4.5) | Hover and select tabs | Hover: navy + tint underline. Active: navy + navy underline |
| CMP-07 | Dropdowns (§4.7) | Open each dropdown | White, radius 8 (14 for rich popovers), medium shadow; closes on click outside and Esc |
| CMP-08 | Info popover (§4.8) | Hover / focus ⓘ on desktop; tap on touch | Opens on hover/focus on desktop, on tap on touch |
| CMP-09 | Cards (§4.9) | Hover service cards and tiles | Lift and shadow as listed; illustration scales on service cards |
| CMP-10 | Case strip (§4.10) | Collapse and expand | Collapsed: one line with number · parties · hearing. Compare [`25-index-casestrip-collapsed.png`](screenshots/25-index-casestrip-collapsed.png) |
| CMP-11 | Case menu (§4.11) | Hover rows, open folders, select a row, collapse the menu | Active row: tint + 3px navy bar on the right. Collapse: menu animates to 0 and the reopen tab appears against the rail |
| CMP-12 | Tables (§4.12) | Hover, open a document, sort, resize and drag columns, select rows | Row states match the table (hover / active / last viewed / unavailable); sorted column shows navy arrow; selecting rows shows the download button |
| CMP-13 | Tables | Open the filter row and a filter menu | Filters use `--border-field`; active filter tinted; counts shown |
| CMP-14 | Tables | Measure the columns button | **24×24**; the icon's centre is where it was at 22×22 |
| CMP-15 | PDF viewer (§4.13) | Open a document, drag the splitter, widen, close, use the toolbar | Opens beside the table in 0.34s; every toolbar button works; widen button turns navy in wide mode |
| CMP-16 | Summary strip (§4.14) | Run a search, then open "edit search" | The form folds to one line and opens again on click |
| CMP-17 | Empty state (§4.15) | Load the results area before a search | Icon, title and subtitle as listed |
| CMP-18 | Tags (§4.16, §2.3) | Check every tag type on the screen | Colours match the tag tables; status tags have radius 4, others are pills |
| CMP-19 | Breadcrumbs (§4.17) | Check every inner page | Present above the title, starting with the home page, last item = page title, not a link, `aria-current="page"`; separator from CSS |

### 4.6 Screens and flows (`SCR`) [§5](design.md#5-screens)

| ID | Check | Pass when |
|---|---|---|
| SCR-01 | Compare each screen at 1440 with its screenshot (section 5 below) | Layout, areas and order match |
| SCR-02 | Home: search for cases | Goes to the case screen |
| SCR-03 | Home: search for decisions | Goes to the case screen with case decisions open |
| SCR-04 | Rail "Decision search" | Goes to the decision search page, with that rail item active |
| SCR-05 | Decision results: click a case number | Goes to the case screen |
| SCR-06 | Case strip: click the activity line | Opens "parties' activities" in the case menu |
| SCR-07 | Click the logo on any page | Goes to the home page |
| SCR-08 | Every placeholder item in the case menu | Shows the placeholder panel, and the menu highlights the item |

### 4.7 Responsiveness (`RSP`) [§6](design.md#6-responsiveness)

| ID | Check | Pass when |
|---|---|---|
| RSP-01 | Resize across every breakpoint in design §6.1 | Each change in the §6.1 table happens at the listed width, not before or after. New rules (RSP-08..10) switch only at an IGDS width (768, 1200) or at 860 for the drawer |
| RSP-02 | Home page, at 860 and below: open the drawer | ☰ in the header; drawer slides in from the right (284, max 86vw), dark backdrop, page scroll locked. Compare [`32-mobile-drawer.png`](screenshots/32-mobile-drawer.png) |
| RSP-03 | In the drawer, open an item with a sub-menu | The sub-menu opens **inside** the drawer, indented, not as a floating fly-out |
| RSP-04 | Close the drawer: backdrop, ✕, an item that needs sign-in, a hash change | Each one closes it |
| RSP-05 | At 320px | No horizontal scroll of the page; nothing cut off (WCAG 1.4.10) |
| RSP-06 | At 640 and below, as a guest | Registration and "why log in" links are inside the login menu |
| RSP-07 | Breadcrumbs on mobile | Wrap to more lines; never truncated |
| RSP-08 | Inner pages (`decisions.html`, `index.html`) at 860 and below | The rail becomes the same drawer as the home page (design §6.4 rule 1). The header is **not** checked against a mobile spec until the open decision in design §6.3 R2 is made **[Rec]** |
| RSP-09 | Below 1200 (`--bp-desktop-s`), open a case and a document | The case menu starts collapsed; the PDF opens over the full content area, and ✕ returns to the table **[Rec]** |
| RSP-10 | Wide tables below 768 (`--bp-tablet`), e.g. at 375 | Only the table scrolls, inside its container; the first column stays visible; a fade shows more columns exist **[Rec]** |
| RSP-11 | Browser text zoom 200% | No text is clipped or overlapping; nothing is lost (WCAG 1.4.4) |
| RSP-12 | Rotate a phone or tablet | Works in portrait and landscape (WCAG 1.3.4) |
| RSP-13 | On a touch device, open everything that opens on hover on desktop (login menu, ⓘ, fly-outs) | Each one opens on tap and closes on a second tap or a tap outside |
| RSP-14 | Compare font sizes at 375 and 1440 | The same sizes from design §2 at both widths; text isn't shrunk on mobile |
| RSP-15 | Long values (case names, document titles) | Truncated with `…` only where the full value is available elsewhere; case numbers, dates, errors and breadcrumbs are never truncated **[Rec]** |

### 4.8 Accessibility (`A11Y`) [§7](design.md#7-accessibility)

**Target: WCAG 2.2 AA**, which covers IS 5568. An `A11Y` failure that breaks a WCAG AA criterion is **S1**.

| ID | Check | Pass when |
|---|---|---|
| A11Y-01 | Run an automated scan (axe DevTools or Lighthouse) on every screen and every open state | No serious or critical violations. Automated scans don't replace the manual checks below. Recommended: run the same scan automatically on every PR (`@axe-core/playwright`), as IGDS R-A11Y-02 requires |
| A11Y-02 | Measure text contrast with a contrast checker | ≥ 4.5:1 for normal text, ≥ 3:1 for large text. Pay attention to `--fg-3` text, placeholders, azure links on tinted backgrounds and red error text (A11Y-19, A11Y-20) |
| A11Y-03 | Measure field-border contrast (input fields only) | ≥ 3:1 against the background (`--border-field`). Table, card and divider lines are out of scope (TOK-05b) |
| A11Y-04 | Check text on tinted backgrounds (hover, active item, open row) | Text that carries information uses `--fg-1` / `#001E40`, not `--fg-2` or `--fg-3` (§7.2 usage rule) |
| A11Y-05 | Measure interactive targets on desktop | ≥ 24×24 (WCAG 2.5.8) |
| A11Y-06 | Keyboard only: complete every acceptance task in §7.3 | All tasks complete without a mouse; focus is always visible; no keyboard trap |
| A11Y-07 | Check focus order | Follows the visual RTL order |
| A11Y-08 | NVDA + Chrome and NVDA + Firefox: go through the §7.3 table | Every component announces as in the "Expected announcement" column (items marked **[Rec]** only once built) |
| A11Y-09 | Zoom to 200% | All content readable and usable. **Known gap 6 in §7.2** (fixed header height; the header stays as it is by decision) is logged, not re-reported |
| A11Y-10 | Turn on `prefers-reduced-motion` | Table and PDF transitions and any shimmer are off |
| A11Y-11 | Check states without colour | Every active, selected or error state has a non-colour marker too (weight, bar, ✓, icon or text) |
| A11Y-12 | Check every image and icon-only button | Meaningful alt text or `aria-label`; decorative images have empty alt |
| A11Y-13 | Check PDFs opened in the viewer | The document itself meets IS 5568 Part 2 (tagged, readable by NVDA) |
| A11Y-14 | Load each page and press Tab once (design §7.5) | The first focus is the "skip to content" link, shown at the top inline-start corner in the Primary button style. Enter moves focus to `<main>`; the next Tab reaches the first control in the content, not the header or rail |
| A11Y-15 | Scroll down a long page, then Tab and Shift+Tab through the content | The focused element is never hidden under the sticky header (`scroll-padding-top`, §7.2 #5). The header looks and behaves as before |
| A11Y-16 | NVDA: press `D` and `NVDA+F7` → Landmarks on each page | banner, navigation (rail, and the case menu on the case screen, each with its own name), main, contentinfo. Breadcrumbs are a named navigation |
| A11Y-17 | NVDA: press `H` / `1` on each page, or check the heading outline | Exactly one `<h1>` per page (on the case screen: the case title); no skipped levels; nothing moved visually |
| A11Y-18 | Inspect rail items, fly-out items and other navigation | Items that go to a page are `<a href>` (announced "link", can open in a new tab); items that open a menu are buttons with `aria-expanded`. No `div` with a click handler |
| A11Y-19 | Find every link and link-button and check its background (design §2.1 rule) | Azure `#2a6fdb` text appears **only on white**. On `#f4f8fc`, `#eff5fd`, `#f2f6fd`, `#eef3fb` (service cards), tint, hover or the active row, the text is navy `#0a3b8f` |
| A11Y-20 | Trigger a field error and an error summary; measure the text | Error text is `--negative-text` `#b8233a` (≥ 5.4:1 on white, `#f4f8fc` and tint). `#d83a52` appears only as the field border and the bell badge, never as text |
| A11Y-21 | Measure the "closed" status tag (`cvs-statusdone`) | Text `#b4310f` on `#ffe4d9`: 5.12:1. Not `#c2410c` |
| A11Y-22 | Search the CSS and screens for `--warning-color` / `#fdab3d` | Used only as a background with dark text on it. Never as text, as an icon's only colour or as an information-carrying border |

### 4.9 UX behaviour (`UX`) [§8](design.md#8-supplementary-ux-guidelines)

Checks marked **[Rec]** apply only once the team builds that recommendation.

| ID | Check | Pass when |
|---|---|---|
| UX-01 | With a throttled network, run a search | The frame shows immediately; the button shows a loading state without changing width; a skeleton appears in the content area; no layout shift when results arrive **[Rec]** |
| UX-02 | Double-click a submit button | Only one request is sent **[Rec]** |
| UX-03 | Enter an invalid value and leave the field | An error appears **below** the field on blur (not on every keystroke), with icon + text, `aria-invalid` and `aria-describedby` **[Rec]** |
| UX-04 | Trigger an error in the header search bar | Error border + tooltip below; **the header height doesn't change** **[Rec]** |
| UX-05 | Trigger an error, then fix it | Typed input is kept after the error; the message stays until fixed **[Rec]** |
| UX-06 | Simulate a network failure | A banner with "try again" at the top of the content; the frame stays usable **[Rec]** |
| UX-07 | Search with no results | Empty state with the searched values and a suggested action **[Rec]** |
| UX-08 | Complete a filing, payment or download | Toast at the bottom left, 4 seconds, stays while hovered, announced as a status. **Only after the toast design is approved** **[Rec]** |
| UX-09 | Get 10+ notifications | Badge widens to a pill; 100+ shows "99+" **[Rec]** |
| UX-10 | Press Enter in each search field | Runs the search (home: exists; header: **[Rec]**) |
| UX-11 | Type a full case number | Focus moves to the next field; backspace in an empty field goes back **[Rec]** |
| UX-12 | Sort and filter a table, open a document's views list, go back | Scroll, sort and filters are kept **[Rec]** |
| UX-13 | On a touch device, tap small controls (icon buttons, columns button, collapse button, Clear) | Hit area ≥ 44×44 without the visual size changing; neighbouring controls don't get tapped by mistake **[Rec]** |
| UX-14 | Land on each inner page with no context (Trunk Test, design §8.9) | Within a few seconds you can tell the site, the page, the main sections, the main action, your place in the structure (breadcrumbs, active rail item) and where search is |
| UX-15 | Hover over non-clickable elements (tags, overview values, non-sorting headers) | No hover state and no pointer cursor **[Rec]** |
| UX-16 | Inspect every icon-only button | It has an `aria-label` and a `title` tooltip **[Rec]** |
| UX-17 | On a phone, focus a case-number field | The number keypad opens (`inputmode="numeric"`); header fields only after approval **[Rec]** |
| UX-18 | Find each irreversible action (filing, payment, deleting an attachment) | It isn't next to a frequent action with the same look, and it is the only kind that asks for confirmation **[Rec]** |

---

## 5. Visual comparison method

1. Set the viewport to the screenshot's width: **1440×900** for desktop, **375×812** for mobile.
2. Put the app in the same state as the screenshot (signed-in state, case type, open menu). The screenshot index in [design.md §10](design.md#10-appendix-screenshot-index) says which state each file shows.
3. Compare side by side, or overlay at 50% opacity (for example with an overlay browser extension).
4. **What must match:** layout, spacing, sizes, order, states, icons, typography.
5. **What may differ, by design:**
   - **Content**: texts and menu items come from the original site (`CNT`), so they will differ from the prototype.
   - **Colours fixed in design.md §7.2**: field borders, tertiary text and placeholders are darker in the build than in the screenshots, and the columns button is 24px. The build follows design.md, not the screenshot.
6. Every difference outside point 5 is a bug. Log it with the check ID and the screenshot file name.

---

## 6. Bug report template

```
Title:        [Check ID] Short description
              e.g. [RAIL-04] Fly-out opens to the right instead of the left

Severity:     S1 / S2 / S3 / S4  (section 2)
Screen:       e.g. decisions.html
State:        e.g. signed in as lawyer, case type "old case", fly-out open
Environment:  Browser + version, OS, viewport width, zoom, NVDA (if used)

Steps:
1.
2.
3.

Expected:     What design.md says, with the section (e.g. design.md §3.3, Fly-out: "opens to the left")
Actual:       What happened
Evidence:     Screenshot or recording of the build + the matching file from screenshots/ (if there is one)
```

---

## 7. Sign-off

A release can go out when every row below is signed.

| Area | Checks | Result (pass / fail with accepted waivers) | Tester | Date |
|---|---|---|---|---|
| Content | `CNT` | | | |
| Tokens | `TOK` | | | |
| Page frame | `SHELL`, `HDR`, `RAIL` | | | |
| Components | `CMP` | | | |
| Screens and flows | `SCR` | | | |
| Responsiveness | `RSP` | | | |
| Accessibility (incl. NVDA) | `A11Y` | | | |
| UX behaviour | `UX` | | | |
| **Design owner approval** | All S2 waivers reviewed | | | |
