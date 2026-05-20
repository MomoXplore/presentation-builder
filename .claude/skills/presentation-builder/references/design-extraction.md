# Design Extraction

How to turn a reference website into a `design-guideline.md` the deck generator
can style against. Run this only when the user provides a URL.

## Why curl, not WebFetch

`WebFetch` converts a page to markdown and returns text only — it **cannot see
CSS, hex colors, font declarations, or SVG markup**. To extract a design you
need the raw HTML. Use `curl`.

## Step 1 — Fetch the raw HTML

```bash
curl -sL -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)" \
  "<URL>" -o /tmp/ref.html
wc -c /tmp/ref.html   # sanity check it downloaded
```

## Step 2 — Extract colors

Rank hex colors by how often they appear — the most frequent are the brand's
real palette.

```bash
grep -oiE '#[0-9a-f]{6}' /tmp/ref.html | tr 'A-F' 'a-f' \
  | sort | uniq -c | sort -rn | head -30
```

Also check for `rgb()/rgba()` if hex is sparse:

```bash
grep -oiE 'rgba?\([0-9, .]+\)' /tmp/ref.html | sort | uniq -c | sort -rn | head -20
```

Assign roles:
- **Primary** — the dominant brand color (most frequent non-neutral).
- **Secondary** — dark surface / ink, or a second strong hue.
- **Accent** — a warm or contrasting color used for emphasis.
- **Neutrals** — background, surface, text, hairline.

## Step 3 — Extract fonts

```bash
# font-family declarations
grep -oiE 'font-family[^;}"]*' /tmp/ref.html | sort -u | head -20
# Google Fonts / font CDN links
grep -oiE '<link[^>]*(stylesheet|font)[^>]*>' /tmp/ref.html | head -10
```

Identify a **display** font (headings) and a **body** font. If the site uses a
custom or system font not on Google Fonts, pick the closest Google Font and
note the substitution.

## Step 4 — Extract the logo (optional)

Look for an inline SVG wordmark or mark:

```bash
grep -oiE '<svg[^>]*viewBox="[^"]*"' /tmp/ref.html | head -10
```

Logos are often inside a `data:image/svg+xml,...` URI — URL-decode that chunk
with Python:

```python
import re, urllib.parse
t = open('/tmp/ref.html').read()
i = t.find('data:image/svg+xml')
print(urllib.parse.unquote(t[i:i+3000]))
```

**Never redraw a logo.** Use the exact SVG. If the logo is a raster image,
leave a simple geometric placeholder mark and note it for the user.

## Step 5 — Determine the mood

From the colors and layout, classify:
- **Surface direction** — light (white/light bg) or dark (near-black bg).
- **Radius** — sharp (0-4px), soft (8-16px), or pill (round).
- **Density** — minimal/airy or maximalist/dense.
- **Tone** — corporate, playful, editorial, technical, luxury.

## Step 6 — Write design-guideline.md

Write this file into the working directory. Template:

```markdown
# Design Guideline — <Brand>

Extracted from <URL> on <date>.

## Colors
| Role      | Hex      | Usage                          |
|-----------|----------|--------------------------------|
| Primary   | #XXXXXX  | accents, key data, CTAs        |
| Secondary | #XXXXXX  | dark surfaces / ink            |
| Accent    | #XXXXXX  | emphasis, highlights           |
| Background| #XXXXXX  | page background                |
| Surface   | #XXXXXX  | cards, panels                  |
| Text      | #XXXXXX  | primary text                   |
| Muted     | #XXXXXX  | secondary text                 |
| Hairline  | #XXXXXX  | borders                        |

## Fonts
- Display: <Font> (Google Fonts) — headings
- Body: <Font> (Google Fonts) — UI, labels
- Mono: <Font> — code, captions  (optional)

## Style
- Surface direction: light | dark
- Radius: <value> (cards), <value> (pills)
- Mood: <one line>

## Logo
<inline SVG markup, or "raster — placeholder used">
```

## Step 7 — Confirm

Show the user a 4-5 line summary: the palette, the fonts, the mood. Ask only
about genuine gaps (a color or font you could not find). Then build the deck
against this guideline.
