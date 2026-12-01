---
version: 1
slug: "static-index-html"
primary_target: "static/index.html"
related_targets: []
---

# Surface brief: signed-in app (static/index.html)

Scope: the signed-in single-page app, all 16 sections, light and dark, desktop first with phone support. Visitor mode: Operate.
Audience: Australian property investors analysing their own portfolio; buyer's agents managing client deals (the product is preparing to launch to real agents).
Job: see what needs attention, resume analysis, prepare client proposals, compare outcomes.
Constraints (PRODUCT.md): calculations, workflows, authentication, light/dark and text-size preferences are preserved; the RV monogram mark stays; sources and dates sit beside evidence; missing data is never shown as zero. Owner constraints (2026-11-27): desk and long sessions with several scenarios open; nothing else pinned; must not look AI-generated (no gradients, glass or glows). The client portal and PDF are out of scope.

## Direction contract

THESIS: A finance tool that behaves like a calm, well-made consumer app: one idea per card, plain words, and a single action colour. It refuses the category default of a dense analytics dashboard that shows everything at once in equal weight.

OWN-WORLD: A warm tinted ground under pure-white cards with 16px radii, 24px padding and one soft shadow. Figtree throughout at comfortable sizes (15px body, 26px figures) with tabular numerals. Ink on white; one action green, only on things you can act on; amber for a conditional verdict, red for negative or critical, green for positive.

STORY: The owner opens the dashboard, reads the verdict in one sentence, sees the one thing that needs attention, picks up where they left off, and understands where the scenario stands. Any figure can be asked how it was worked out. They trust the numbers because nothing is decorated and nothing is hidden.

FIRST VIEWPORT (matches .impeccable/mocks/decision/challenger-warm.html): a 64px white top bar (RV mark and name, pill search with Cmd+K, scenario pill, saved state, Compare ghost button, Add property in action green, avatar). A transparent warm rail, 232px, with Dashboard active as a green-tinted pill, Portfolio, then the Analyse, Research and Manage groups. On the sheet: a full-width verdict card (Deal Check, "Conditional" with an amber chip "57 / 100", a progress bar, one plain sentence, Working for it and Working against it). Below at 2:1: a Needs attention card and a Pick up where you left off card; a Where this scenario stands card with the selected cash row tinted and cash-by-year bars with year 6 marked.
Signature interaction: "Plain words on tap". Any figure or flag can be tapped to reveal one sentence on how it is worked out and which assumption moves it.
Motion grammar: a soft spring on press (scale 0.98 to 1 over 140ms), 200ms ease-out disclosures, no entry animation and no bounce; reduced motion honoured.

FORM: catalog challenger digital-design-canon-warm-consumer-app-surface (verdict: competitive), locked by the user over the assigned grounded direction (#4, The Deposited Plan) and IMPECCABLE'S PICK (#1, The Statistical Release). Code-led build. seed:e79c0715f37ec780

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

Unresolved: exact dark-theme tokens; how far the 16 older CSS layers are pruned versus rewritten; whether charts keep Chart.js under a new theme.
