# Spec — Build-A-Pizza order page (DeepLearning.AI brand)

A single, self-contained **Build-A-Pizza order page** styled with the
DeepLearning.AI brand system. It is a fun pizza-ordering theme — hero, a signature
menu, an "about" section, and a working order-builder form — chosen because a
pizza order makes **every common HTML element naturally belong** somewhere on the
page (see the element-coverage map in §4): size is a radio group, crust a select,
toppings checkboxes, pickup a date, and so on. All copy is final and on-brand;
this is a complete example, not a skeleton.

> **Brand vs. content:** the DeepLearning.AI brand is applied as the *visual
> system* (color, type, logo, voice); the *content* is a fun pizza theme. Coral
> doubles as a tomato-warm food color. The header/footer logo still reads
> "DeepLearning.AI" as the brand being demonstrated — swap it for a placeholder
> wordmark if a fully white-label template is wanted.

> **Revision history**
> - _r1–r4_ — earlier drafts described an interactive "web concepts playground"
>   with live controls and a preview. _Superseded._
> - _r5_ — applied the DeepLearning.AI brand to the page chrome.
> - _r6_ — **repurposed into a simple landing page.** The deliverable is now a
>   generic DeepLearning.AI landing page with all content included. The element
>   catalog and form-with-validation from r4 are preserved, but as **real,
>   in-context page sections** (content sections + a signup form) rather than
>   teaching widgets. The r5 brand rules carry over and now define the whole
>   page, not just chrome.
> - _r7_ — **four-reviewer pass** (brand, technical/offline,
>   accessibility, completeness). Fixed: dropped the nonexistent "courses"
>   section (nav/CTA now point to Features); defined explicit anchor IDs;
>   corrected the coral-on-white contrast rule; added post-submit focus
>   management, `lang`, skip-link, and other WCAG baselines; made the font-budget
>   guidance realistic; reconciled the email-format rule with native validity;
>   and squared the element checklists. Changes marked _(r7)_.
> - _r8_ — **genericized the content.** The page keeps the DeepLearning.AI brand
>   system (color, type, logo, voice) as its visual theme, but the topical copy is
>   now a **generic product/service landing page** — no courses, no AI-education
>   pitch — so it reads as a reusable branded template. Only copy and form options
>   changed; structure, brand rules, a11y, and the element coverage are unchanged.
>   Changes marked _(r8)_.
> - _r9_ — **rewrote the copy to sound human.** Stripped the AI-tell patterns (the
>   "Everything you need, in one place" headline, "no X, no Y" parallels,
>   rule-of-three lists, stray em dashes, promotional filler) and gave the copy a
>   plainer voice with a little dry wit. Meaning and structure are unchanged.
>   Changes marked _(r9)_.
> - _r10 (current)_ — **re-themed into a fun Build-A-Pizza order page**, keeping
>   the DeepLearning.AI brand system. Reviewed by three subagents first. **All
>   section/form IDs are unchanged** (only labels and copy change), so the
>   nav/anchor JS and the validation logic are reused verbatim. Pizza art is
>   coral-led (yellow only as small cheese specks). The brand, a11y, offline, and
>   element-coverage rules from r5–r9 all carry forward. Changes marked _(r10)_.

---

## 1. Goal & Audience

- **Goal:** Present a clean, credible pizza-ordering page in the DeepLearning.AI
  brand style. A visitor lands, sees the pies, and can build and place an order
  via a working, validated form — all on-brand. _(r10)_
- **Audience:** First-time visitors arriving cold. No prior context required; the
  page explains itself and ends with one clear action (place an order).
- **Why "all the components":** a pizza order gives every form control a *genuine*
  reason to appear — size (radio), crust (select), toppings (checkboxes), pickup
  (date), name/email + submit — and the surrounding content sections home the
  structural elements. Nothing is bolted on; §4 maps each element to where it
  naturally lives.

## 2. Hard Constraints

- **Single `index.html`** with inline `<style>` and `<script>` — opens by
  double-clicking, no server, no build step. A three-file split
  (`index.html` / `styles.css` / `script.js`) is acceptable but must still open
  from `file://` offline.
- **Vanilla only.** No frameworks, libraries, CDNs, bundlers, or network
  requests. Everything works offline from a `file://` URL.
- **Total page weight is small** (target well under 200 KB); all assets are
  inline (SVG / `data:` URIs) or generated in code. See §5.2 for how this
  constrains brand fonts.
- Runs in any modern browser (see §6.1 support matrix), verified from `file://`.
- The document declares **`<html lang="en">`** (WCAG 3.1.1) and a `<title>`. _(r7)_

## 3. Page Structure

Top-to-bottom, the page is built from semantic landmarks — `<header>`, `<main>`,
`<footer>` — and reads as a normal order page _(r10: labels are pizza-themed; the
underlying section IDs are unchanged)_:

```
┌──────────────────────────────────────────────────────────┐
│ SKIP-LINK  "Skip to main content" (visible on focus)      │
├──────────────────────────────────────────────────────────┤
│ HEADER  logo · nav links · "Sign in" / "Order now" (CTA)  │
├──────────────────────────────────────────────────────────┤
│ HERO    headline · subhead · primary + secondary CTA ·    │  #hero  (in <main>)
│         pizza illustration (inline SVG)                    │
├──────────────────────────────────────────────────────────┤
│ MENU    three signature-pizza cards (pie · title · text)  │  #features
├──────────────────────────────────────────────────────────┤
│ ABOUT   "Why people keep coming back" · paragraphs ·      │  #about
│         stat row · inline link that jumps to the order form│
├──────────────────────────────────────────────────────────┤
│ ORDER   the pizza-builder form + live status readout      │  #signup
├──────────────────────────────────────────────────────────┤
│ FOOTER  wordmark · link column · fine print · ©           │  #footer
└──────────────────────────────────────────────────────────┘
```

The page is one column on mobile and a centered, max-width column (~1100px) on
desktop; sections are full-bleed bands with constrained inner content.

**Landmarks & IDs:** `<body>` is the document root; a visible-on-focus
**skip-link** (WCAG 2.4.1) precedes the `<header>`; `<main>` wraps Hero → Order
and is the skip-link target (`id="main"`). The in-page section IDs are unchanged
from prior revisions: `#hero`, `#features` (now holds the Menu), `#about`,
`#signup` (now holds the Order form), plus `#footer`. _(r10: keeping the IDs lets
the nav/anchor JS and the validation script be reused verbatim.)_ The nav (§4.1)
maps: **Menu → `#features`**, **Why us → `#about`**, **Order → `#signup`**; the
header "Order now" button and the §4.4 inline link also target `#signup`.

**Smooth scroll + focus _(r7)_:** in-page anchors move focus to the target
section heading (`tabindex="-1"`, `.focus({preventScroll:true})` so the focus
jump doesn't defeat the smooth scroll). `scroll-behavior: smooth` is gated behind
`@media (prefers-reduced-motion: no-preference)` (§6).

## 4. Content (final copy) & element-coverage map

This section is the source of truth for **what text and elements appear**. The
right-hand notes show which required HTML element each part supplies, so the full
set is demonstrably present.

### 4.1 Header  *(elements: `header`, `nav`, `anchor`/link, logo, `button`)*
- **Logo:** DeepLearning.AI horizontal lockup, coral on white (§5.1).
- **Nav links** (in-page anchors, per the §3 map): "Menu" → `#features`,
  "Why us" → `#about`, "Order" → `#signup`. _(r10: pizza-themed labels; targets
  unchanged.)_
- **Actions:** a text link "Sign in" (placeholder `href="#"`, see §4.6) and a
  primary **"Order now"** button that anchors to the order form (`#signup`, §4.5).

### 4.2 Hero  *(elements: `div`, heading, `paragraph`, two `button`s, `image`)*  _(r10)_
- **Headline (Poppins):** "Build your pizza. We'll have it ready in 30 minutes."
- **Subhead (Open Sans):** "Choose your size, pile on whatever toppings you want,
  and tell us when you'll swing by. We'll take it from there."
- **Primary CTA (coral):** "Start your order" → `#signup`.
- **Secondary CTA (teal):** "See the menu" → `#features`.
- **Hero image:** an inline **SVG** pizza illustration — **coral-led** (coral
  sauce + warm-neutral crust; yellow only as small cheese specks, §5.4),
  non-focusable (no `tabindex`), `role="img"` with an `aria-label`; offline-safe,
  no network URL.

### 4.3 Menu — three signature pies  *(elements: `div` grid, `image`, heading, `paragraph`; section `id="features"`)*  _(r10)_
Each card = an inline-SVG pizza (coral-led, §5.4), a Poppins title, and an Open
Sans paragraph. **No em-dash glue** (the `<h3>` carries the name); ingredient
counts vary so the three blurbs aren't all rule-of-threes:
1. **"The Classic"** — "Tomato, mozzarella, basil. The one we'd order if we could
   only have one."
2. **"Smoky Pepperoni"** — "Double pepperoni, charred a little at the edges, the
   way it's meant to be."
3. **"Garden Heap"** — "Six vegetables, give or take. It almost counts as a
   salad. Almost."

### 4.4 About — "Why people keep coming back"  *(elements: heading, `paragraph` ×2, `br`, inline `anchor`, stat `div`s)*  _(r10)_
- **Heading:** "Why people keep coming back"
- **Paragraph 1:** "We're a small kitchen that cares too much about dough. Ours
  rests for two days before it ever sees the oven, which is the boring secret
  behind a good crust."
- **Paragraph 2** (contains a deliberate `<br>` for a two-line construct,
  demonstrating the line break in real use): "Order ahead and it's ready when you
  walk in.<br>Show up early and you'll catch us still folding boxes."
- An **inline anchor** in the prose — "Hungry already? [Start building](#signup)
  and we'll get the oven hot." — jumps to the order form.
- **Stat row** (three `div`s): "2-day rested dough" · "30-min pickup" · "4.9★ from
  regulars". (Illustrative figures; swap for real numbers before publishing.)

### 4.5 Order form — "Build your order"  *(elements: `form`, `label`, `fieldset`/`legend`, text/email/select/radio/checkbox/date inputs, submit `button`, live readout; section `id="signup"`, `id="signup-form"`)*  _(r10)_
A real, working order builder. Heading: **"Build your order"**; subhead: "Tell us
what you want and where to send the receipt."

Fields — one of each requested control, each with a `<label>`. **Required fields
carry both `required`/`aria-required="true"` and a visible "*" marker**, with a
note explaining "* = required" _(r7, WCAG 3.3.2)_. Each checkbox/radio `<label>`
wraps the control so the **clickable target extends to the label text** _(r7)_.
- **Name** — `<input type="text">`, **required**.
- **Email** — `<input type="email">`, **required**, with format validation (§7) —
  for the order receipt.
- **Pick a size** — radio group in a `<fieldset>`/`<legend>`: Personal (8") /
  Medium (12", default) / Sharing (16").
- **Crust** — `<select>`: Classic hand-tossed / Thin & crispy / Stuffed /
  Gluten-free.
- **Toppings** — `<checkbox>`es in a `<fieldset>`/`<legend>`: Pepperoni,
  Mushrooms, Peppers, Red onion, Olives, "Extra cheese (yes, even more)".
- **Pickup date** — `<input type="date">`, with a **visible format hint tied via
  `aria-describedby`** ("Format: YYYY-MM-DD") since native date-picker UX varies
  across browsers (§6.1) _(r7)_.
- **Checkboxes** — "Email me the occasional deal" (optional) and the **required**
  "I'll grab it within the hour of my pickup time" (the validated/agree control;
  keeps `id="terms"` so the validation JS is reused unchanged).
- **Submit** — coral CTA **button**: "Place order".

**Live status readout** (below the form, `id="status"`): before submit it reads
"Build your pizza and your order shows up here." On submit it shows either
**"✓ Order in. We'll have it boxed and waiting. See you in 30."** or a plain-
language list of what needs fixing. Uses **text + icon**, never color alone.
(Literal glyphs like "✓" read fine to AT.) _(r7)_

### 4.6 Footer  *(elements: `footer`, a link column of `anchor`s, `paragraph`, wordmark)*
- **Wordmark:** "DeepLearning.AI" (coral or black, §5.1) — the brand wordmark
  (swap for a placeholder for a white-label template, see § intro).
- **Link column:** a single *Menu* column (Our pies → `#features`). _(r10:
  pizza-themed; the Company and Connect columns and the Deals/Locations links were
  removed.)_ The only remaining placeholder link is "Sign in" (`href="#"` with a
  `TODO` comment) — the "noted links" exception in §10.2.
- **Fine print paragraph:** "Made by a small kitchen that eats here too." _(r10)_
- **©** line: "© 2026 DeepLearning.AI."

### 4.7 Required-element checklist
The page must contain, all in real context above:
- **Structure/landmarks:** `body`, `header`, `main`, `footer`, `nav`, `section`.
- **Content:** `div`, `paragraph`, `image` (inline/`data:`), `anchor` (on-page
  link), line `break`.
- **Form:** `form`, `label`, `fieldset`/`legend`, and the controls — `text`,
  `email`, `select` (dropdown), `radio` group, `checkbox`, `date` (datepicker),
  and `button` (submit). _(r7: `body`/`main`, `nav`, `form`, `label`,
  `fieldset`/`legend` now listed explicitly — they were placed in §4 but missing
  from this checklist.)_

## 5. Brand & Visual Identity (DeepLearning.AI)

The whole page follows DeepLearning.AI's official brand.

### 5.1 Color, logo
- **Coral `#F65B66`** (primary): logo lockup, primary CTAs (**coral fill + white
  text** — "Start your order", "Place order"), and small accents (rules, tags,
  icon detail). **Do not use coral as text on white at any size** _(r7)_: coral
  on white is ≈ 2.5:1, which fails AA large-text (3:1) and the 1.4.11 non-text
  bar this spec invokes (§8). Headings are near-black (or white on a coral/teal
  fill); coral provides emphasis via fills and accents, not colored text. The
  logo is the only coral-on-white mark (logo contrast exemption).
- **Teal `#237B94`** (secondary): the secondary CTA ("See the menu" → Menu), one
  featured band if used (white text on teal), and section accents. Teal text on
  white (≈ 4.7:1) passes AA and may be used for body-size links/labels.
- **White** page background; body text is brand near-black **`#111111`** (the
  `--dl-text` token), not pure `#000`. _(r7)_
- **Blue `#1C74EB`** links (default/unvisited); **teal `#237B94`** for visited
  links. Links stay **underlined** so color is never the sole signal (and so the
  visited-teal doesn't read as a teal CTA). _(r7)_
- Tertiary accents (yellow `#FAB901`, purple `#A12F9D`, magenta `#DD3C66`) stay
  accent-sized — icon detail, a tag, a thin rule — never large fills competing
  with coral/teal.
- **CTA semantics:** coral = primary/conversion (the signup actions); teal =
  navigate elsewhere (browse). Don't make every button coral.
- **Logo:** primary horizontal lockup, **coral on white**, in the header; coral
  or black wordmark in the footer. Always reads "DeepLearning.AI" (D, L, AI
  capitalized); one color only; no shadow/glow/rotation/stretch/recolor; full
  lockup never cropped. **Use the official asset from the brand kit** — don't
  hand-recreate it. If none is provided, render the wordmark as styled text + a
  placeholder icon and flag that the real file must be swapped in.
- Drive all of the above from **CSS custom properties**, not hardcoded hex.

### 5.2 Typography (and the offline reconciliation)
Brand hierarchy is **Poppins** (headings, sub-headings, CTAs) over **Open Sans**
(body), headline ≈ 2× body, with slightly tightened optical kerning on large
Poppins headings (`letter-spacing: -0.01em`).
- **Offline reconciliation (important):** §2 forbids network requests and the
  page must stay small, so **Google Fonts is not an option**. _(r7: realistic
  budget math.)_ A full latin-subset of all four faces (Poppins 500/600, Open
  Sans 400/600) is ≈ 120–150 KB raw, and base64-inlining for the single-file
  build adds ~33% (≈ 160–200 KB encoded) — that **alone blows the "well under
  200 KB" target**. So:
  1. **Default to the brand-aligned system stacks** below — this is the expected
     shipping path and needs zero bytes: headings/CTAs → `"Poppins", "Segoe UI",
     system-ui, -apple-system, sans-serif`; body → `"Open Sans", system-ui,
     -apple-system, "Helvetica Neue", Arial, sans-serif`. Named brand fonts lead
     each stack so they're used wherever already installed, degrading gracefully.
  2. **Optionally self-host real fonts** only if they fit the budget. Because the
     §4 copy is **fixed**, the realistic way to fit is to **glyph-subset to just
     the characters that copy uses** (can drop each face to < 10 KB), and prefer
     the **three-file build** (local WOFF2 files, no base64 penalty). Even then,
     prefer 2 weights over 4 if needed.
- The **logo** and all imagery must be **inline** (inline `<svg>` or `data:`
  URI) — no external `src=` to a sibling file — so the single-file build stays
  truly self-contained offline. _(r7)_

### 5.3 Voice
All copy reads in the brand voice — **friendly, encouraging, expert, succinct**,
with at most a light, witty wink. Warm and motivating; confident through
precision, not hype; never goofy, never at the reader's expense. _(r10: the pizza
copy keeps this dry-wit tone — "Almost.", the 2-day-dough line — with **one wink
per surface** so humor stays seasoning, not the meal.)_ (The copy in §4 already
follows this.)

### 5.4 Iconography & illustration
Pizza art is flat inline-SVG primitives, **coral-led**: a coral sauce face and a
warm-neutral/coral-derived crust dominate; **yellow `#FAB901` appears only as
small cheese specks/wedges inside the SVG**, never the pie body, never as text or
a rule (it fails AA at text/UI sizes). Toppings are small dots (pepperoni, basil,
veg). No photographic or `data:`-URI pizza imagery — primitives only, so accents
stay accent-sized and the page stays offline and light. _(r10)_

## 6. Visual, UX & Platform Requirements

- Clean, modern, optimistic layout with generous whitespace; brand-led but
  uncluttered.
- **Responsive:** single column on narrow screens, centered max-width column on
  wide screens; the features render as a stacked list on mobile and a 3-up grid
  on desktop; the form is comfortably usable at 360 px wide.
- Respects **`prefers-reduced-motion`**: any attention transition (e.g. CTA
  hover, smooth-scroll) is reduced or removed; no information is motion-only.

### 6.1 Browser support matrix
Last 2 stable versions of Chrome, Firefox, Safari, Edge — desktop and mobile.
Verified loading from `file://` in each.

### 6.2 `file://` & offline
The page makes **zero network requests** and must function fully offline,
including from a `file://` URL. The hero/feature imagery is inline SVG or `data:`
URIs; fonts follow §5.2; no analytics, no embeds.

## 7. Form behavior & validation (explicit, testable)

- **Email** must be a plausible format (non-empty local part, an `@`, and a
  domain containing a dot). Note native `type="email"` accepts `name@example`
  (no dot required), so the **dot-in-domain check is enforced in custom JS**
  (e.g. `setCustomValidity`), running even when native validity passes. _(r7)_
  Custom message: *"Enter a valid email like name@example.com."*
- **Required** fields — name, email, and the pickup-confirmation checkbox ("I'll
  grab it within the hour…", `id="terms"`) — are flagged if empty/unchecked on
  submit (and carry `required`/`aria-required`, §4.5). _(r10)_
- **Submit handling _(r7)_:** the handler calls `preventDefault()` (so no GET
  navigation fires on `file://`) and runs validation.
  - **On failure:** focus moves to the first invalid field (or an error summary)
    so keyboard/SR users land on the problem (WCAG 3.3.1, 2.4.3). Each error is
    **inline next to its field**, tied via `aria-describedby`, and surfaced in an
    **assertive** announcement (`role="alert"` / `aria-live="assertive"`) so it
    isn't swallowed when focus moves.
  - **On success:** the readout shows the confirmation (§4.5) via the **polite**
    status region; focus moves to that confirmation.
- **Error recovery:** every field's error clears when corrected (not just
  email), and the live status updates as the user fixes fields. _(r7)_
- The **live status readout** reflects the overall valid/invalid state. **Text +
  icon, never color alone.**
- No backend: "submit" runs validation and updates the readout/UI only; nothing
  is sent anywhere (consistent with the offline constraint).

## 8. Accessibility (must-haves)

- **`<html lang="en">`** (WCAG 3.1.1) and a visible-on-focus **"Skip to main
  content"** link as the first focusable element (WCAG 2.4.1). _(r7)_
- Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
  **Heading order _(r7)_:** exactly one `<h1>` (the hero headline), section
  titles as `<h2>`, feature-card titles as `<h3>`; no skipped levels.
- A `<label>` tied to every control; radio group in `<fieldset>`/`<legend>`;
  required state conveyed visually ("*") and programmatically (`aria-required`).
- **Live regions _(r7)_:** the success/status readout is `aria-live="polite"`;
  validation errors are `role="alert"` / `aria-live="assertive"`. Submit moves
  focus per §7.
- Color is never the only signal (status uses text + icon; links stay
  underlined).
- **Touch & focus:** interactive targets ≥ 44×44 CSS px with adequate spacing;
  for checkboxes/radios the **`<label>` extends the hit-area** (§4.5). Inline
  prose links (e.g. §4.4) are exempt from the 44px minimum per WCAG 2.5.8.
  Visible `:focus-visible` states throughout, including header/footer chrome
  (WCAG 2.4.7). _(r7)_
- **AA contrast everywhere**, including brand chrome and non-text/focus contrast
  (WCAG 1.4.11). **Coral is used only as a fill with white text (and as the
  logo) — never as colored text on white** (§5.1, ≈ 2.5:1 fails AA); body text is
  near-black `#111111` on white. _(r7: corrected — the prior "coral fine for
  large headings" allowance was wrong.)_
- In-page anchors move focus to the target heading (`tabindex="-1"`,
  `preventScroll`, §3); `scroll-behavior: smooth` is gated behind
  `prefers-reduced-motion: no-preference` (§6). _(r7)_

## 9. Non-Goals

- No backend, accounts, real submission, saving, or persistence.
- No frameworks, web fonts fetched over the network, or any networked asset.
- No multi-page site, routing, or CMS — one page only.
- No interactive "playground"/code-editing widgets (the earlier r1–r4 concept is
  retired).

## 10. Acceptance Criteria

The page is done when:

1. It opens correctly from a `file://` URL with no server and no internet, in
   every browser in §6.1, with **no console errors** on load or interaction.
2. All sections in §3/§4 are present with the **final copy** from §4 (no lorem
   ipsum). The only placeholders are the noted illustrative stats (§4.4) and the
   inert `href="#"` links flagged in §4.6; every in-page anchor resolves.
3. **All required HTML elements (§4.7) are present in real context:** `body`,
   `header`, `main`, `footer`, `nav`, `section`, `div`, `paragraph`, `image`
   (inline/`data:`), `anchor` (on-page), line `break`, `form`, `label`,
   `fieldset`/`legend`, `text`, `email`, `select`, `radio` group, `checkbox`,
   `date` input, and `button`.
4. **Brand is applied (§5):** coral/teal lead with accents kept small; the
   DeepLearning.AI logo is the only coral-on-white mark and is undistorted;
   **coral appears only as fills with white text, never as colored text**;
   Poppins-tier headings over Open Sans-tier body (system stack by default, or a
   budget-fitting self-hosted subset — **no network font fetch**); coral primary
   CTAs vs. teal secondary; links are blue and underlined. All text/UI contrast
   passes AA (incl. 1.4.11).
5. **Form validation works (§7):** an invalid email (incl. `name@example` with no
   dot) shows a clear inline error tied to the field and an assertive
   announcement; a valid email clears it; empty required fields (incl. the pickup-
   confirmation checkbox) are flagged on submit; on failure **focus moves to the
   first invalid field**; the live status readout reflects valid/invalid state and
   shows the success message. `preventDefault()` fires and nothing is sent over the
   network.
6. Layout is usable and readable on a 360 px-wide phone and a wide desktop; the
   features section reflows from stacked to 3-up.
7. **`prefers-reduced-motion`** is honored: attention transitions and smooth
   scroll are reduced/removed and no essential information is motion-only.
8. In-page nav/anchor links (`#features`, `#about`, `#signup`, etc.) work and move
   focus to the target heading (`preventScroll`).
9. **A11y baseline (§8):** `<html lang>` is set; a working **skip-link** is the
   first focusable element; heading order is one `h1` → `h2` → `h3` with no skips;
   every control has a visible label and visible focus state; required state is
   conveyed visually and programmatically; checkbox/radio hit-areas extend to
   their labels. _(r7)_

## 11. Stretch Ideas (optional)

- A teal "featured" band (e.g. a testimonial or social-proof strip).
- Light/dark mode for the page chrome.
- An extra content section (e.g. a "How it works" 3-step strip or a logo/trust
  row), still inline/offline.
