---
name: presentation-builder
description: Build animation-rich, low-text HTML presentation decks from a topic and content. Optionally extract a design guideline from any reference website first, then style the deck to match it. Use whenever the user wants to create a presentation, slide deck, pitch deck, talk, or convert content into slides. Triggers on "build a presentation", "make slides", "create a deck", "presentation about X".
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, WebFetch, AskUserQuestion
---

# presentation-builder

Turn a topic + content into a **single self-contained HTML presentation** — zero
dependencies, animation-rich, and deliberately low on text. Optionally match the
deck to any brand by extracting a design guideline from a reference website.

The whole flow is three questions and three artifacts:

```
ASK topic + content   ->  ASK reference website  ->  GENERATE
                              |                          |
                              v                          v
                       design-guideline.md         presentation.html
                       (only if a site is given)   (always)
```

## Core principles

1. **Low word count.** Every slide is a headline + a graphic. Never paragraphs.
   If a slide needs a sentence to explain it, the graphic is wrong. Cut text,
   add a component.
2. **Animate everything.** Every slide has motion: staggered reveals on entry,
   plus at least one looping or content-driven animation (a counter, a flowing
   diagram, a pulsing node). A static slide is a failed slide.
3. **One viewport per slide.** Each slide is exactly `100vh`. Never scroll
   inside a slide. Content overflows -> split into two slides.
4. **Zero dependencies.** One HTML file. Inline CSS + JS. Google Fonts CDN is
   the only external resource. No build step, no npm.
5. **Match the brand, do not invent it.** If the user gives a reference site,
   every color and font comes from that site. No source -> ask, do not guess.

## Workflow

### Step 1 — Get the topic and content

Use `AskUserQuestion` (or just ask in chat) for:

- **Topic** — what the presentation is about, in one line.
- **Content** — the material to cover. Accept any of: a rough outline, bullet
  notes, a full script, a document path, or a URL to summarize. If the user
  only gives a topic, ask for the key points you must hit.
- **Length** — short (6-10 slides), medium (10-16), long (16+). Default medium.
- **Angle** — tutorial / pitch / showcase / story. Default: infer from content.

Distill the content into a slide outline BEFORE building. One idea per slide.
Confirm the outline with the user if the content was vague.

### Step 2 — Ask for a reference design website

Ask one question:

> "Do you have a website whose design I should match? Paste the URL, or say
> 'no' and I'll pick a clean style."

- **User gives a URL** -> go to Step 3 (extract design guideline).
- **User says no** -> pick a cohesive style yourself (see
  `references/deck-template.md` for the default style tokens) and skip to Step 4.

### Step 3 — Extract the design guideline (only if a URL was given)

Follow `references/design-extraction.md` exactly. In short:

1. `curl` the page HTML (WebFetch returns text only — it cannot see CSS or
   SVG, so use `curl` for the raw markup).
2. Pull out: hex colors (ranked by frequency), font families (from
   `font-family` declarations and `<link>` tags), the tagline, the logo SVG if
   present, and the light/dark surface direction.
3. Write `design-guideline.md` into the working directory — colors with roles,
   fonts, radii, mood, and any logo markup. This is a real, reusable artifact.
4. Show the user a short summary of what you extracted. Ask only about gaps.

Never invent brand details. If the site yields no usable color or font, ask
the user for it.

### Step 4 — Generate the presentation

Read `references/deck-template.md` (HTML skeleton, mandatory viewport CSS, the
slide controller JS) and `references/components.md` (the animated component
library). Then build `presentation.html`:

- One `<section class="slide">` per outline item.
- Headline + at least one component per slide. Pull components from
  `references/components.md` — counters, flow diagrams, orbit, pipelines,
  comparison cards, browser mockups, timelines, etc.
- Apply the design tokens: if Step 3 ran, use `design-guideline.md`; otherwise
  use the default style.
- Every slide animated. Entry stagger + a content-driven motion.
- Keep text minimal: headline <= 8 words, labels <= 4 words, no paragraphs.

### Step 5 — Verify and deliver

1. Open the file: `open presentation.html`.
2. Tell the user: file path, slide count, and that Arrow keys / Space / scroll
   navigate.
3. Offer to export a PDF or tweak any slide.

## Hard rules

- **Low text, always.** Headline + visual. If you wrote a paragraph, delete it
  and draw it instead.
- **Every slide moves.** No exceptions. Entry animation + content animation.
- **One HTML file**, self-contained, viewport-locked slides.
- **Brand from the reference**, never invented. No reference -> default style.
- **Verify it opens** before handing it over.

## Files

- `references/deck-template.md` — HTML skeleton, mandatory viewport CSS, slide
  controller JS, default style tokens.
- `references/components.md` — the animated component library: markup + CSS for
  counters, pipelines, orbit/flow diagrams, comparison cards, browser mockups,
  timelines, stat rings, icon pods.
- `references/design-extraction.md` — how to pull colors, fonts, and the logo
  from a reference site and write `design-guideline.md`.
