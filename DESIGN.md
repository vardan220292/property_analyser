---
name: Property Analyser — Signed-in App
description: A calm consumer-grade finance surface — white cards on a warm ground, Figtree with tabular figures, one action green.
world: "digital-design-canon-warm-consumer-app-surface"
colors:
  ground: "#f6f1ea"
  card: "#ffffff"
  sunken: "#fbf8f4"
  ink: "#2b2724"
  muted: "#6b6560"
  action: "#1b7a4b"
  action-pressed: "#14613f"
  action-text: "#14613f"
  action-tint: "#e7f2ec"
  action-tint-ink: "#14603e"
  good: "#15703f"
  good-tint: "#e6f2ea"
  bad: "#b91c1c"
  bad-tint: "#fbeae8"
  amber: "#92400e"
  amber-tint: "#fdf0dc"
  amber-line: "#e8c88f"
  line: "#ede6dc"
  line-strong: "#dcd1c2"
  hover-wash: "#f1eae0"
  chart-amber: "#a8641a"
  chart-slate: "#4a6484"
  chart-sand: "#8a7d70"
  dark-ground: "#171412"
  dark-card: "#211d19"
  dark-sunken: "#1b1815"
  dark-raised: "#262019"
  dark-ink: "#f3eee8"
  dark-muted: "#a79c90"
  dark-action-text: "#5fcb96"
  dark-good: "#7bdca6"
  dark-bad: "#f2928e"
  dark-amber: "#e9b872"
  dark-amber-tint: "#33291b"
  dark-amber-line: "#6b5326"
  dark-line: "#362f29"
  dark-line-strong: "#4a423a"
  dark-hover-wash: "#2b2520"
  dark-chart-slate: "#9fb6d4"
typography:
  display:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "clamp(1.4rem, 1.1rem + 0.9vw, 1.75rem)"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "clamp(1.3rem, 1.05rem + 0.75vw, 1.6rem)"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "-0.035em"
  title:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 650
    lineHeight: 1.35
    letterSpacing: "-0.02em"
  figure:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "1.625rem"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "-0.03em"
    fontFeature: "tnum"
  stat:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 650
    lineHeight: 1.25
    letterSpacing: "-0.03em"
    fontFeature: "tnum"
  body:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "-0.006em"
    fontFeature: "tnum"
  control:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "0em"
  label:
    fontFamily: "Figtree, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 600
    lineHeight: 1.55
    letterSpacing: "0em"
rounded:
  sm: "0.55rem"
  md: "0.8rem"
  lg: "1rem"
  pill: "999px"
spacing:
  xs: "0.25rem"
  sm: "0.5rem"
  md: "0.85rem"
  lg: "1rem"
  xl: "1.25rem"
  "2xl": "1.5rem"
components:
  button-primary:
    backgroundColor: "{colors.action}"
    textColor: "#ffffff"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0.45rem 0.85rem"
    height: "2.4rem"
  button-primary-hover:
    backgroundColor: "{colors.action-pressed}"
  button-secondary:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0.45rem 0.85rem"
    height: "2.4rem"
  button-ghost:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0.45rem 0.85rem"
  button-link:
    textColor: "{colors.action-text}"
    typography: "{typography.label}"
    rounded: "0"
    padding: "0"
    height: "1.75rem"
  input:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.ink}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0.45rem 0.65rem"
    height: "2.5rem"
  chip:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0.3rem 0.7rem"
    height: "2.1rem"
  chip-active:
    backgroundColor: "{colors.action-tint}"
    textColor: "{colors.action-tint-ink}"
  pill-status:
    backgroundColor: "{colors.amber-tint}"
    textColor: "{colors.amber}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0.1rem 0.5rem"
  card:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.lg}"
    padding: "1.25rem"
  section-card:
    backgroundColor: "{colors.card}"
    typography: "{typography.title}"
    rounded: "{rounded.lg}"
    padding: "1.5rem"
  inner-group:
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0.85rem 1rem"
  well:
    backgroundColor: "{colors.sunken}"
    rounded: "{rounded.md}"
    padding: "0.85rem 1rem"
  popover:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.md}"
    padding: "0.75rem"
  topbar-search:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0.35rem 0.7rem"
    height: "2.35rem"
  scenario-select:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "0.625rem"
    padding: "0.35rem 0.75rem"
    height: "2.35rem"
  save-state:
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "0.625rem"
    padding: "0.35rem 0.7rem"
    height: "2.35rem"
  save-state-edited:
    textColor: "{colors.amber}"
  account-menu:
    rounded: "{rounded.pill}"
    padding: "0.2rem 0.45rem 0.2rem 0.2rem"
    height: "2.35rem"
  score-track:
    backgroundColor: "{colors.amber}"
    rounded: "{rounded.pill}"
    height: "8px"
  nav-item:
    textColor: "{colors.muted}"
    typography: "{typography.body}"
    rounded: "0.6rem"
    padding: "0.4rem 0.7rem"
    height: "2.3rem"
  nav-item-active:
    backgroundColor: "{colors.action-tint}"
    textColor: "{colors.action-tint-ink}"
  table-head-cell:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    padding: "0.6rem 0.75rem"
  table-cell:
    typography: "{typography.label}"
    padding: "0.6rem 0.75rem"
  toast:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.ground}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "0.65rem 1rem"
---

# Design System: Property Analyser — Signed-in App

Scope: the signed-in single-page app (`static/index.html` with `static/design-system.css` over the older structural `static/styles.css`). The client portal, the client PDF and buyer's-agent branding are separate surfaces and are not described here.

## Overview

**Creative North Star: "The Warm Ledger"**

The app is a ledger laid on a warm desk: a soft oat-tinted ground, pure-white sheets set down on it, and every number written in its place with its source beside it. It deliberately refuses the category default — a dense analytics dashboard that shows everything at once in equal weight. Each card carries one idea, says it in a plain sentence, and puts the figure that matters in large tabular numerals.

Colour is rationed. Warm ink on white does all the reading; a single action green marks the things you can act on (buttons, links, the active navigation item, keyboard focus) and nothing else; green, red and amber as *verdict* tints say whether a number is positive, negative or conditional. Nothing is decorated: surfaces are flat colours, there are no gradients, no glass and no glows, and depth comes from one soft offset-and-blur shadow under top-level cards. Inside a card there is no second card and no neutral tint — inner groups sit flat, divided by a hairline rule — so a tint always means something: a state, a verdict, a warning.

The typeface is Figtree (self-hosted, variable weight 300–900, OFL), used at comfortable sizes with a tight 13-to-28px ramp. Labels sit inline with what they name; nothing is uppercase and nothing is tracked out. Icons are drawn — inline SVG in the chrome and templates, CSS-drawn chevrons and bars in the rail — never a typed character standing in for a mark. Motion is almost absent on purpose: one authored press on buttons, 140–200ms colour and disclosure transitions, no entry animation, and reduced-motion honoured.

**Key Characteristics:**
- Warm ground, white cards, flat inner groups with a hairline rule — tint means state
- One action green for things you can act on; separate verdict tints for good / bad / conditional
- Figtree only, tabular numerals everywhere, sentence case everywhere
- Hairline tables with tinted sticky heads that sit flush inside cards
- Inside a card, nothing else is a card and no neutral well appears
- One 64px top bar carries search, the open scenario and the account; the sheet starts right under it
- Sources and dates sit beside evidence; missing data is never shown as zero
- Light and dark themes plus a text-size control, both preserved across every surface

## Colors

A warm neutral field with one green and three verdict tints; every colour is a flat fill, never a gradient.

### Primary
- **Action Green** (#1b7a4b): the only saturated fill in the app. Primary buttons ("+ Add property" in the top bar, Save in the scenario popover), toggle thumbs, factor bars and the filled dot on the selected colour metric.
- **Deep Action Green** (#14613f): the primary button's hover and pressed fill.
- **Action Green Text** (#14613f): links, inline text links, keyboard outline and focus ring colour, the "home" marker in the portfolio table. 7.5:1 on white.
- **Green Tint** (#e7f2ec) with **Green Tint Ink** (#14603e): the active navigation pill, the active property tab, the active chip, badges. In dark theme the fill green stays #1b7a4b and its hover lightens to #219060, while green text becomes #5fcb96 and the tint becomes a 13% wash of it.

### Secondary — verdict colours
- **Verdict Green** (#15703f) on **Verdict Green Tint** (#e6f2ea): positive figures, "purchased" status, a Pass verdict's score chip and score track, the dots on "working for it" points, the save-state dot.
- **Brick Red** (#b91c1c) on **Brick Red Tint** (#fbeae8): negative or critical figures, problem rows, a Caution verdict's score chip and score track, the dots on "working against it" points. Buttons flagged as danger turn this red on hover only.
- **Burnt Amber** (#92400e) on **Amber Wash** (#fdf0dc): a Conditional verdict's score chip and score track, the "Edited" save state, a heads-up, "under offer", the default status pill and the highlighted totals row in tables. Its hairline is **Sand Line** (#e8c88f).
- In dark theme the verdict inks lift to #7bdca6 / #f2928e / #e9b872 and their tints become 13% washes (amber keeps a solid #33291b wash with a #6b5326 line).

### Tertiary — chart series
- **Ochre** (#a8641a), **Slate** (#4a6484), **Sand** (#8a7d70): the extra Chart.js series colours for categories (operating expenses, rates, insurance). Chart ink, chart red and chart green reuse the ink, Brick Red and Verdict Green values; Ochre is deliberately a step brighter than Burnt Amber so it reads on a white plot.

### Neutral
- **Warm Oat Ground** (#f6f1ea): the page and the rail. Everything sits on it.
- **Pure White Card** (#ffffff): cards, the top bar, popovers, the scenario select, the stat tiles inside a tinted panel.
- **Sunken Well** (#fbf8f4): table heads, text inputs, the quick-search pill, the score track's bed, wells laid directly on the warm ground, "considering" status. A well is one step below the card and never appears as a neutral fill inside a card.
- **Warm Ink** (#2b2724): all primary text; also the inverted plate of the RV monogram, the avatar and the toast block (text in ground colour on ink).
- **Ash Muted** (#6b6560): labels, hints, source notes, units, table heads, inactive navigation, the save state when the scenario is a draft.
- **Hairline** (#ede6dc): every 1px card border, popover border, table row rule, inner-group rule and divider.
- **Strong Hairline** (#dcd1c2): control borders (buttons, inputs, the scenario select), the hover state of card borders, scrollbars.
- **Hover Wash** (#f1eae0): the hover background of chips, icon buttons, the save state and navigation items.
- **Dark theme** under `:root[data-theme="dark"]`: ground #171412, card #211d19, well #1b1815, raised #262019, ink #f3eee8, muted #a79c90, hairline #362f29, strong hairline #4a423a, hover wash #2b2520.

### Named Rules
**The One Action Colour Rule.** Green fill means "you can act on this" — a button, a toggle. Green text means a link or keyboard focus. Green as a *value* colour is the separate Verdict Green; never use Action Green to colour a number, an icon or a decoration.

**The No-Second-Palette Rule.** Chart series are read from the chart tokens at draw time (`--chart-ink`, `--chart-good`, `--chart-bad`, `--chart-amber`, `--chart-slate`, `--chart-sand`, grid `--chart-grid`, ticks `--chart-tick`). No chart sets a colour literal; the theme switch recolours every plot.

## Typography

**Display / Body / Label Font:** Figtree (self-hosted variable, 300–900), fallback `ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`. There is no second family; keyboard hints and code-like values inherit Figtree too.

**Character:** A friendly geometric sans with open counters — consumer-app comfortable rather than institutional. Weight 650 carries every title and figure (it is the dominant weight in the stylesheet), 600 is secondary emphasis, 500 is body-weight navigation, 700 and above are rare (status chips, the monogram).

### Hierarchy
- **Display** (650, clamp 22.4px → 28px `1.4rem, 1.1rem + 0.9vw, 1.75rem`, line-height 1.2, tracking −0.035em): the dashboard title only.
- **Headline** (650, clamp 20.8px → 25.6px, line-height 1.2, tracking −0.035em): page titles on every other section, each with one muted line of context beneath (15px, max 68ch). Each page prints its own heading; the section label above the sheet is screen-reader only.
- **Title** (650, 18px, line-height 1.35, tracking −0.02em): card titles.
- **Figure** (650, 26px, line-height 1.2, tracking −0.03em, tabular): the verdict word and the Deal Check score. **Stat figure** (650, 24px, line-height 1.25, tabular): card values and the verdict's stat row. Smaller steps are 22px (home-card value, guide progress), 18px (portfolio KPIs), 17px (analytics takeaways, fluid to 19px), 16px (market tile values, decision panel heading).
- **Body** (400, 15px, line-height 1.5, tracking −0.006em): sentences, attention-list copy, the verdict basis. Tabular numerals are set on the body element, so every number in the app is tabular.
- **Control** (600, 14px, line-height 1.25): buttons, text inputs (including the scenario name in its popover), navigation child links, chart ticks and legends.
- **Label** (600, 13px, line-height 1.55, tracking 0): the workhorse size — hints, source notes, table text, table heads (650), chips, pills, units, kv rows, sidebar group labels, the quick-search pill, the scenario select, the save state, the account name. 13px is the floor; nothing is smaller except the chart's own 13px ticks.

### Named Rules
**The Inline-Label Rule.** No kicker or eyebrow above a heading. A label sits on the same line as the value it names, or directly above it inside the same block, in sentence case at 13px muted. `text-transform` is never uppercase and letter-spacing is never positive on text (the one tracked value, 0.15rem, is the dot mask on hidden dollar fields).

**The Tabular Figure Rule.** Every figure is tabular and set in weight 650; only figures of 24px and larger take the tight −0.03em tracking. Units beside a figure are 13px, weight 500, tracking 0.

**The Plain-Words Rule.** Each card says its one idea in a sentence at 15px, never in a label, and never above its title. Explanatory copy is capped at 62–68ch. Verdict words are written in title case in the app — "Pass", "Conditional", "Caution" — the same words on the dashboard card and the Deal Check banner.

## Layout

A fixed shell with a scrolling sheet under one top bar. The bar is 64px of white, sticky, with a bottom hairline, and holds everything that is global: the rail toggle, the RV mark and wordmark, the "Quick search ⌘K" pill, the open scenario's select with its save state beside it, then Compare (ghost), "+ Add property" (primary) and the account menu. There is no second bar — the scenario's name field and its Save / Save as new / Reset buttons open in a popover under the save state, so the sheet starts directly under the bar. The rail is fixed below the bar, 232px wide, transparent on the warm ground with no fill and no border. The canvas starts beside the rail with 24px top padding, `clamp(1rem, 2vw, 1.75rem)` side padding, 56px bottom padding, and a 92rem maximum column width. A footer credit row closes the page.

**Page order:** every analysis page is a page head (title plus one line of context) followed immediately by its decision band, then its cards.

**Density:** cards stack with 16px between them; grids of stat cards use `auto-fit, minmax(13rem, 1fr)` with a 13.6px gap; two-up chart grids and the dashboard's 2fr / 1fr work-and-snapshot columns use a 16px gap. Card padding is 24px on section cards and 20px on inner cards (tightened to about 17–18px on phones).

**Dashboard:** every row is full width except the work column ("needs attention", "pick up where you left off") and the portfolio snapshot, which share a 2 : 1 row. The verdict card opens the page: verdict line and the points list side by side, then a four-column stat row beneath a hairline.

**Reading lengths:** hints and page descriptions max 68ch; the verdict sentence max 62ch; decision-panel copy max 42rem.

**Text size:** the root font size is `100% × --ui-scale`, set by the A− / A+ control inside the account popover; every size in the system is in rem, so the whole interface scales together.

**Responsive:**
- ≤1240px — dashboard goes to one column; verdict stats go 2-up; chart grids go 2-up.
- ≤1080px — decision panels stack; chart rows stack.
- ≤900px — verdict card stacks; quick search keeps only its search icon.
- ≤760px — the bar wraps to two rows (about 99px; minimum 56px): the toggle, mark, search icon, Add property and account stay on the first row, the scenario select takes the second; Compare leaves the bar and joins Refresh in the dashboard head. The rail becomes a drawer `min(18rem, 84vw)` over a 38% ink backdrop with the lift shadow; canvas margins go to zero.
- ≤640px — dashboard actions become a two-column grid; verdict word 22px; stat figures 20px; verdict points go to one column.
- ≤480px — user name and wordmark hidden (the RV mark stays).

## Elevation & Depth

A hybrid of one soft shadow and tonal layering. Depth is structural only at the top level: a white card on the warm ground carries a 1px hairline and the resting shadow; everything inside a card is separated by hairlines and spacing, not by more shadows or more tints. Overlays — popovers, the command palette, the report dialog, the phone drawer — are white cards lifted on the lift shadow. Wells are the inverse move, a sunken tint with no border, and are used only directly on the ground. There are no hard offset shadows, no glows and no stacked-paper effects.

### Shadow Vocabulary
- **Card shadow** (`0 1px 2px rgba(43, 39, 36, 0.05), 0 6px 18px rgba(43, 39, 36, 0.055)`): every top-level card, panel and chart card at rest.
- **Lift shadow** (`0 10px 28px rgba(43, 39, 36, 0.1)`): the hover state of top-level cards; popovers, the collapsed rail's group fly-out, the command palette, the report dialog, the tour card and the phone drawer.
- **Focus ring** (`0 0 0 3px rgba(27, 122, 75, 0.22)`): text fields, selects and textareas on focus, together with an action-green border.
- **Focus outline** (`2px solid` action green text, offset 2px): buttons, links, summaries and anything tabbable. The outline and the ring are never swapped — a ring on a button would be displaced by its own shadow.
- **No small-element shadows.** The what-if switch knob (formerly the lone `0 1px 2px` exception) was retired with the Portfolio page; chips, selects and small controls sit flat on a border.
- Dark theme keeps the same geometry at higher alpha (0.4 / 0.32 resting, 0.45 lift).

### Named Rules
**The Flat-Surface Rule.** Surfaces are flat colours. No gradients, no backdrop blur, no glow. The older base layer's gradients and blurs are explicitly switched off by the world layer; the one gradient in the system is the translucent sweep on skeleton loading rows.

**The Inside-a-Card Rule.** Inside a card, nothing else is a card and no neutral tint appears. Inner cards, Deal Check lens cards, plain takeaway notes, market tiles, key-value groups, disclosure groups, stat tiles, property control groups and nested sections lose their border paint, their shadow and their fill; they sit transparent with a hairline rule above. Tints inside a card are reserved for state — the verdict banner, good / warn / bad bands, risk rows, warnings — and for the decision panel, whose white stat tiles sit on its green tint. Wells belong directly on the warm ground.

**The Lift-On-Hover Rule.** Only a top-level card lifts (border to strong hairline, shadow to lift, 160ms). Elements inside it never do.

## Shapes

Gently curved corners throughout — 16px on cards, 12.8px on popovers and wells, 8.8px on buttons and fields, pills for chips, status and the quick-search field. Nothing is sharp except table heads, key-value and disclosure rules, which are flush by design, and the toggle and brand plate, which use one-off radii.

- **Corner strategy:** card 1rem; popover, well, toast, command palette, Deal Check lens card 0.8rem; button, input, property photo hero, market tile 0.55rem; chip, pill, badge, quick-search field, account menu, icon button 999px; navigation item 0.6rem; scenario select, save state and the scenario-name field inside its popover 0.625rem (10px); inner card inside a portfolio column 0.55rem.
- **Borders:** always a full 1px hairline around a rounded box, a single hairline rule above a flat inner group, or none. No one-sided accent bars on rounded boxes — a tint, a full border or a leading mark (the drawn dot before a verdict point, the icon before an attention row) does the emphasis instead. The only left rule is the hairline tree guide under a navigation group, which is not a box.
- **Form language:** filled sunken fields with a strong-hairline border; the active chip, tab and nav item are tints with a 30–35% green border; the "add property" tab is the one dashed border.
- **Tables:** flush. The tinted sticky head and the row hairlines carry the table; the wrap draws no second box.

### Named Rules
**The Drawn-Mark Rule.** An icon is always drawn — an inline SVG in `currentColor`, or a CSS-drawn chevron, bar or dot — never a typed character such as ×, ▸ or › standing in for a mark. The search, chevron, refresh, close and check / warning / info marks are all SVG, in the chrome and in the templates alike: the property-remove and danger-button marks at 14.4px (0.9rem), the report-dialog, tour and announce closes at 16px (1rem), and the scenario-building checklist's checks at 15.2px (0.95rem). A button whose label changes with state keeps its SVG outside the label's span — the Refresh button writes "Refreshing…" into its span and the mark stays.

## Components

### Buttons
Quiet, confident, and pressed rather than popped.
- **Shape:** 8.8px radius (0.55rem), minimum 38.4px tall, padding 7.2px 13.6px.
- **Primary:** Action Green fill, white text, weight 650, no glow. Hover: Deep Action Green.
- **Secondary (the default button):** white fill, strong-hairline border, ink text, weight 600. Hover on any non-primary button: border and text turn Action Green Text.
- **Ghost:** same as secondary at 13px, weight 600, never wraps (Compare in the top bar, Sign out in the account popover).
- **Link:** no chrome; Action Green Text, weight 650, underlined with an 0.18em offset; darkens on hover.
- **Danger:** secondary until hover, then Brick Red border and text. **Disabled:** 50% opacity, no press.
- **Focus:** 2px action-green outline, offset 2px.
- **Press:** scale 0.98 → 1 over 140ms `cubic-bezier(0.2, 0.8, 0.3, 1)`; colour and border transitions 140ms ease.

### Top bar
One 64px white bar, sticky, bottom hairline, 20px side padding, 13.6px between its groups.
- **Left:** a 36px rail toggle (three CSS-drawn bars in a sunken square), then the brand — the RV monogram on an inverted ink plate (36px, 10.4px radius, weight 700) and the wordmark (weight 750, −0.03em).
- **Centre:** the **Quick search** pill — sunken fill, hairline border, a 16px search SVG, muted 13px label, and a `⌘ K` key hint in a small white 5.6px-radius box; hover goes white with a strong border. Beside it the **scenario select** — white, strong-hairline border, 10px radius, 37.6px tall, 13px weight 600, at most 16rem wide — and the **save state** button: a borderless 10px-radius control with the text "Draft" (muted), "Edited" (Burnt Amber) or "Saved n min ago" (muted, with a 7px Verdict Green dot before it), and a muted chevron SVG. Hover on either: Hover Wash.
- **Right:** Compare (ghost), "+ Add property" (primary), then the **account menu** button — a pill holding the avatar (32px ink circle, weight 750), the user's name (13px weight 600) and a chevron; hover washes.
- **Popover** (shared): a white card with a 1px hairline, 12.8px radius, the lift shadow, 12px padding and an 8px grid gap, anchored 7.2px below its trigger. The scenario popover holds the name field (14px weight 600, 10px radius to match the select above it), Save (primary, full width), Save as new and Reset. The account popover, right-aligned to its trigger, holds the quiet text-size pill (A−, 100%, A+), the theme toggle (sun / moon SVGs) and Sign out (ghost, full width).

### Chips and status
- **Filter chip:** pill, well fill, hairline border, Ash Muted text 13px weight 600, minimum 33.6px tall. Hover: white fill, strong border, ink. Active: Green Tint fill, 35% green border, Green Tint Ink, weight 650. The selected colour metric gains a filled green dot.
- **Badge:** Green Tint pill with a 25% green border. **Status pill:** Amber Wash pill with Burnt Amber text — the default for a conditional state.
- **Ownership status:** purchased = Verdict Green on its tint; under offer = Burnt Amber on Amber Wash; considering = well fill, Ash Muted. Weight 700, no tracking, sentence case.
- **Verdict score chip:** well fill at 15px; takes the verdict's tint and ink (green / amber / red) and nothing else.

### Cards and containers
- **Section card:** 16px radius, white, hairline border, card shadow, 24px padding, 18px title, optional 13px muted hint under it (max 68ch), 16px below to the next card.
- **Inner group:** inside a section card, any grouped content — an inner card, a Deal Check lens card, a plain takeaway note, a market tile, a key-value grid, a disclosure group, a property control group — is flat: no border paint, no shadow, no fill, a hairline rule above, 13.6px × 16px padding and the content radius kept. State-coloured takeaways keep their good / warn / bad tint and their 30% border.
- **Well:** well colour, 12.8px radius, no border; 13.6px × 16px padding. Used only directly on the warm ground.
- **Stat card:** muted 13px label, 24px figure, 13px sub-line; the figure takes good / bad / amber ink by state.
- **Property photo cards** sit directly on the ground with the card shadow; their image keeps an 8.8px radius. Inside a card, property rows are flat — a top hairline each, no box.

### Inputs and fields
- **Style:** well fill, strong-hairline border, 8.8px radius, 40px tall, 14px text, `padding 7.2px 10.4px`. The one exception is the scenario-name field in its popover, at 10px to match its trigger.
- **Focus:** action-green border plus the 3px ring; no outline. Checkboxes take `accent-color` Action Green.
- **Disclosure group:** flat, a hairline rule above, a summary row with a CSS-drawn diamond marker that opens the real form; marker rotates 160ms, the group opens 200ms ease-out. Hidden dollar fields show dot masks (0.15rem tracking) with an inline reveal toggle.
- **Disabled / invalid:** disabled controls at 50% opacity; a property tab carrying a warning gets a small amber marker; a disclosure summary carrying a warning turns Burnt Amber.

### Tables
- 13px, tabular, first column left-aligned and everything else right-aligned and nowrap. Head: sticky, well fill, Ash Muted, weight 650. Rows: 1px hairline bottom rule, last row without one, hover = well fill. Totals rows: Amber Wash, weight 650. A key-value grid is a flat two-column list with a hairline rule above (label muted, value 650).
- A table inside a card sits flush with the card's padding; it never draws its own border or radius.

### Navigation
- **Rail:** transparent, 232px, fixed under the bar, with no footer. Dashboard and Portfolio first; then three groups — Analyse, Research, Manage — open by default on desktop. Items are 15px weight 500 Ash Muted, 36.8px tall, 9.6px radius, Hover Wash on hover; the active item is a Green Tint pill in Green Tint Ink at weight 650. Group summaries are ink at weight 600 with a CSS-drawn chevron; their children are 14px behind a hairline tree guide, and an active child is Action Green Text at weight 650.
- **Collapsed rail:** 68px wide; labels hidden, group chevrons hidden; an open group lifts a white fly-out card (hairline, 12.8px radius, lift shadow) beside the rail so every page stays reachable.
- **Property tabs:** a quiet row; the active tab is the same Green Tint pill; "add" is dashed.

### Verdict card (signature)
The first thing on the dashboard. A full-width section card with a two-area grid. Left: the muted 13px label "Deal Check", the verdict word at 26px in the verdict ink in title case (Pass = green, Conditional = amber, Caution = red; "Not scored yet" = muted), the score chip "57 / 100" in the same tint. Directly under that heading line an 8px score track runs the full width in the verdict's colour on a well-colour bed; the "Open Deal Check" link and the one-sentence basis at 15px follow beneath it. Right: the points as one list, one point per line with a 7px dot — green for "working for it", red for "working against it" — the group name leading its first line, in two columns on desktop and one on a phone. A hairline, then four stats (label 13px, figure 24px tabular, unit 13px). A multi-property scenario shows the count and the link without a word or score. An empty verdict shows an 18px title and one muted sentence.

### Decision panel (signature)
One opening thought per analysis page, placed directly after the page head: a green-tinted panel (Green Tint mixed 55% into white) with the card shadow, a 16px heading and 13px muted copy on the left, and up to four white stat tiles on the right. The tiles have no border and no shadow — the tint behind them is the box.

### Charts
Chart.js, themed from tokens. Lines are 0.15–0.2 tension with no point markers; bars use the series palette directly (cash-flow bars: ink for the first year, Verdict Green for the marked year, Brick Red for the rest; after-tax bars: green when positive, Ochre when negative); ticks and legend are 13px in muted, grid lines are 8% ink. Every chart card is a section card with an 18px title and a 13px hint.

### Attention and resume lists
Flat lists inside a card: each row is a leading 21.6px SVG icon coloured by kind (problem = red, heads-up = amber, review = green text), one 15px sentence, and small well-tinted property tags (13px, weight 600). Rows are divided by hairlines.

### Toast, palette, dialog, tour, skeleton
The toast is an inverted block — ink fill, ground-colour text, 12.8px radius — fixed bottom-right. The command palette and report dialog are white cards with the lift shadow over a 55% ink scrim. The skeleton is a quiet translucent sweep, not a shimmer.

## Do's and Don'ts

### Do:
- **Do** put one idea per card: an 18px title, at most one 13px muted line of context, the figure or table, done.
- **Do** use Action Green only on things the user can act on — a primary button, a link, the active navigation item, focus — and the verdict tints only on values and states.
- **Do** write every figure in tabular numerals at weight 650, with its unit at 13px weight 500 beside it, and put the source and as-of date next to the evidence (13px muted note).
- **Do** separate things inside a card with a hairline rule or spacing, and reach for a tint only when it means a state.
- **Do** draw icons as inline SVG in `currentColor` at 0.9–1.5rem (14.4–24px), or as CSS-drawn marks; put global actions in the top bar and anything page-specific in that page's own head.
- **Do** let every new rule read its colours from the tokens, so dark theme and the text-size control keep working; size everything in rem.
- **Do** use full 1px hairline borders on rounded boxes, and let a tint or a leading mark carry emphasis.

### Don't:
- **Don't** use gradients, glass (backdrop blur) or glows on any surface, button or text.
- **Don't** put a shadow, a border, a second radius or a neutral well tint on something that is already inside a card.
- **Don't** place a kicker or eyebrow above a heading, set text uppercase, or track labels out.
- **Don't** use a one-sided accent bar on a rounded box.
- **Don't** use a typed character (×, ▸, ›) as an icon, or add a second bar between the top bar and the sheet.
- **Don't** use a green other than Action Green for actions, or a red / amber for anything that is not a negative or conditional value.
- **Don't** draw a second box around a table inside a card, or let a chart set its own colour literals.
- **Don't** add entry animations, bounces, or motion beyond the 140ms press and the 200ms disclosure.
- **Don't** show missing data as a zero or invent a figure; leave it blank or say it is unknown.
