---
name: ui-style-editorial
description: >-
  Magazine and long-form layout: serif display, structured columns, drop caps, pull quotes,
  hairline rules, paper ground. Use for essays, product stories, reports, and culture pages
  where reading is the task.
source: >-
  Grounded in editorial practice and Material 3 editorial treatments. Changes: house structure.
---

# UI Style: Editorial

## Mental model

The page is a spread. Type carries the hierarchy, rules carry the structure, and the layout
creates a reading rhythm: a lede, a column, a pull quote, a figure, a caption.

Editorial does not mean serif everywhere. It means the page has an argument, and the design
makes reading that argument easy.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Paper | #F9F9F9 | Warm off-white, or pure white for a colder voice |
| Ink | #121212 | Near-black body text |
| Muted ink | #555555 | Captions and metadata |
| Rule | 1px #E0E0E0 | Hairlines between sections |
| Accent | one, e.g. #D44A3A | Links, marks, one pull quote |
| Measure | 45-75ch | Single column 640-720px |
| Columns | 24rem, 40px gap | `column-width` with a real gap |
| Vertical rhythm | 96px between sections | Space before rules, not after |

## Typography

- Display: a high-contrast serif. Fraunces, Playfair Display, Bodoni, or Source Serif.
- Body: a readable serif for long reads (Source Serif, Merriweather), or a neutral sans when
  the content is data-heavy (Lato, Inter).
- Pair on contrast of role, not on novelty. A bold display with a frail body sans looks
  accidental.
- Body: 19-21px, line-height 1.6 to 1.8.
- Headline: 88px desktop, 44px mobile, weight 800, tracking -0.03em, line-height 0.98.
- Section heading: 32-40px, weight 700.
- Caption: 13px, sans, muted ink, sometimes uppercase at 0.08em tracking.
- Drop cap: about 5.4em with 0.82 line-height, aligned to the cap height of the first line.
- Pull quote: 32px, centered, between 2px rules, and it may bleed 80px outside the column.

## Layout

- One main column, or two to three columns for lists and short items. Columns hold equal
  content, never long-form prose next to long-form prose.
- Set the reading column first, then place the pull quote, figure, and sidebar around it.
- Figures bleed outside the column when they carry weight. Captions sit under the figure,
  flush with its left edge.
- A deck (standfirst) under the headline states what the piece argues, in one or two lines.
- Bylines and dates sit under the deck, in the muted ink, small.
- Ragged bottom is fine. Ragged right is mandatory for body text.

## Components

| Component | Rule |
|---|---|
| Headline block | Headline, deck, byline, then a hairline |
| Pull quote | Larger than body, indented, between rules, attributed |
| Figure | Full column or bleeding, with a caption |
| Aside | A narrow column of margin notes, not a floating card |
| Footer | Rule, then metadata columns, small and muted |
| Link | Underlined or accent colored, never color alone |

## Motion

Motion is editorial pacing, not interface animation. A slow fade of 600ms as a figure
resolves, or a gentle rise of 12px for a section that enters the viewport. Nothing loops.
Nothing moves on hover except a link underline 120ms. Honor reduced motion by removing
travel and keeping the fade.

## Accessibility

- Serif at 19px on a 24rem column is comfortable. Serif at 14px is not; do not drop body size
  to fit a layout.
- Muted ink must clear 4.5:1. Editorial captions are usually the first thing to fail.
- Pull quotes in a large light weight on paper can fall under 4.5:1: darken the weight.
- Reading order must match the visual order: a multi column layout needs the DOM to follow
  it.
- Keep the drop cap decorative: mark it so a screen reader does not read a stray letter.

## Anti-patterns

- Serif display with a body serif at 16px and 1.4 line height. Too tight, unreadable.
- Two-column body text. Nobody reads a newspaper column on a screen.
- A pull quote that is just the headline repeated.
- Centered body text.
- Drop caps on the first paragraph of every section.
- Faux letterpress textures and gradient paper.
- A justified column with rivers of white space.

## Checklist

- [ ] One reading column of 45-75ch.
- [ ] Body 19-21px at 1.6-1.8 line height.
- [ ] Display serif paired with a body that has enough weight.
- [ ] Headline, deck, byline in that order, separated by a hairline.
- [ ] Captions and muted ink pass contrast.
- [ ] Pull quote is unique content, not a repeated headline.
- [ ] Section spacing is 96px, with rules used sparingly.

## Refs

- https://m3.material.io/styles/typography/editorial-treatments
- https://designforai.dev/styles/editorial-magazine
- https://www.w3.org/WAI/WCAG22/quickref/
