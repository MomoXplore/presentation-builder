# Project: Presentation Builder

A tool that turns a topic and content into a polished, **animation-rich,
low-text HTML presentation** — optionally styled to match any brand's website.

## What this project does

When the user runs this project, the flow is always the same:

1. **Ask for the topic and content.** What the presentation is about, plus the
   material to cover (outline, notes, script, a file, or a URL to summarize).
2. **Ask for a reference design website.** If the user gives a URL, extract a
   design guideline from it. If not, use a clean default style.
3. **Generate the presentation** — one self-contained `presentation.html`,
   every slide animated, text kept to a minimum.

## What you (Claude) do here

The single skill at
[.claude/skills/presentation-builder/](./.claude/skills/presentation-builder/)
is the entry point. When the user says any of:

- "build a presentation"
- "make a slide deck"
- "create a deck about X"
- "turn this into slides"
- "presentation for my talk / pitch"

invoke the **presentation-builder** skill. Its
[SKILL.md](.claude/skills/presentation-builder/SKILL.md) is the canonical
runbook — read it before improvising.

## Non-negotiable rules

These override default behavior:

- **Low word count.** Every slide is a short headline plus a graphic. Never
  paragraphs. Headline <= 8 words, labels <= 4 words. If a slide needs a
  sentence to make sense, the graphic is wrong — fix the graphic, cut the text.
- **Every slide is animated.** Entry stagger + at least one content-driven or
  looping animation per slide. A static slide is a failed slide.
- **Use components, not prose.** Pull from the animated component library in
  [references/components.md](.claude/skills/presentation-builder/references/components.md).
  Counters, flow diagrams, hubs, comparison cards, browser mockups, timelines,
  loops — pick the one that fits the idea.
- **One self-contained HTML file.** Inline CSS + JS. Google Fonts CDN only. No
  build step. Each slide locked to one viewport (`100vh`), never scrolls.
- **Brand from the reference, never invented.** If the user gives a website,
  every color and font comes from that site (see
  [references/design-extraction.md](.claude/skills/presentation-builder/references/design-extraction.md)).
  No reference -> use the default style. Never guess brand details.
- **Verify before delivering.** Open the file and confirm it works.

## Run order, at a glance

1. Ask topic + content -> distill into a one-idea-per-slide outline.
2. Ask for a reference website.
   - URL given -> `curl` it, extract colors/fonts/logo, write
     `design-guideline.md`.
   - No URL -> use the default style tokens.
3. Build `presentation.html` from
   [references/deck-template.md](.claude/skills/presentation-builder/references/deck-template.md)
   (skeleton, viewport CSS, controller JS) +
   [references/components.md](.claude/skills/presentation-builder/references/components.md)
   (animated components).
4. `open presentation.html`, confirm, offer tweaks or a PDF export.

## Output files

| File                  | Contents                                            |
|-----------------------|-----------------------------------------------------|
| `design-guideline.md` | Extracted brand spec — only when a URL is provided  |
| `presentation.html`   | The finished deck — always                          |

Generated output files are gitignored; only the skill and docs are committed.

## Project layout

```
presentation-builder/
├── CLAUDE.md                                  # this file — entrypoint
├── README.md
├── LICENSE
├── .gitignore
├── .claude/
│   └── skills/
│       └── presentation-builder/
│           ├── SKILL.md                       # the runbook
│           └── references/
│               ├── deck-template.md           # skeleton + viewport CSS + JS
│               ├── components.md              # animated component library
│               └── design-extraction.md       # website -> design guideline
└── examples/
    └── README.md                              # what a finished deck looks like
```
