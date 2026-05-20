# Examples

Generated decks are not committed (they are gitignored — every run produces a
fresh `presentation.html`). This folder describes what a finished deck looks
like.

## A typical generated deck

A 10-14 slide `presentation.html`, self-contained, opened in any browser:

- **Title slide** — animated mark, big gradient headline, floating code tokens
  drifting in the background.
- **Problem slide** — three count-up numbers that animate from zero, each with
  a progress bar that fills.
- **How-it-works slide** — a horizontal pipeline with a dashed flow animation
  traveling the arrows and steps glowing in sequence.
- **Core-concept slide** — a glowing hub with a beam carrying pulses into four
  capability cards that fly in one by one.
- **Comparison slide** — before/after cards, the "after" card pulsing.
- **Product slide** — a fake browser window with field rows checking off.
- **Result slide** — a segmented timeline filling phase by phase.
- **Closing slide** — repeated call to action, cycling card stack.

Every slide:

- fits exactly one viewport (no scrolling inside a slide),
- has a short headline (<= 8 words) and one animated component,
- reveals its content with a staggered entry animation,
- runs at least one looping or content-driven animation while in view.

## Navigation

- **Arrow keys / Space / Page Up-Down** — move between slides
- **Scroll / swipe** — move between slides
- **Side dots** — jump to any slide
- **Home / End** — first / last slide

## Try it yourself

From the repo root:

```bash
claude
```

Then: `Build a presentation about <your topic>.`

Answer the content and reference-website questions, and a `presentation.html`
lands in the working directory.
