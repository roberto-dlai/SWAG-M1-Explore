# SWAG M1 Explore — Build-A-Pizza

A single-page pizza order form, styled with the DeepLearning.AI brand. It started
as an exercise: build one page where every common HTML element has a real reason
to be there, then make it actually fun to look at. A pizza order turned out to fit
perfectly — size is a radio group, crust a dropdown, toppings are checkboxes,
pickup is a date, and so on.

## Run it

Open `index.html`. Double-click it, or load the `file://` path in any modern
browser. There's no build step, no server, and nothing to install — it works
offline.

## What's on the page

- A header with the logo and nav
- A hero with a hand-drawn (inline SVG) pizza
- A menu of three signature pies
- A short "about" section with a couple of stats
- The order form: name, email, size, crust, toppings, pickup date, and a couple
  of checkboxes, with live validation
- A footer

Submitting runs validation in the browser only. Nothing is sent anywhere, and the
status line tells you what's wrong or confirms the order.

## How it's built

Plain HTML, CSS, and JavaScript in one file. No frameworks, no libraries, no
network requests — the illustrations are inline SVG and the fonts fall back to a
system stack, so the whole thing is about 30 KB and runs from `file://`.

It's also built to be accessible: a skip link, one clean heading order, a label on
every control, the radio and checkbox groups wrapped in `fieldset`/`legend`,
keyboard focus that's always visible, error messages wired up for screen readers,
touch targets that clear 44px, and motion that backs off when you've asked your
system to reduce it. The layout holds together from a 360px phone up to a wide
desktop.

## The brand

The look comes from the DeepLearning.AI brand system: coral and teal lead, Poppins
for headings and Open Sans for body. Coral pulls double duty here as a tomato-warm
food color. The logo is a placeholder mark plus a text wordmark — swap in the
official asset before using this anywhere real.

## Files

- `index.html` — the whole page
- `SPEC.md` — the spec, which is the source of truth for content, brand, and
  accessibility rules
- `README.md` — this file
