---
name: ui-style-swiss
description: >-
  International Typographic Style: strict grid, flush-left rag-right setting, one accent, no
  ornament, typography as the primary element. Use for institutional, cultural, editorial, and
  documentation surfaces that must look objective and precise.
source: >-
  Grounded in Josef Mueller-Brockmann, Grid Systems in Graphic Design, and the Swiss design
  canon. Changes: house structure.
---

# UI Style: Swiss

## Mental model

Objective, systematic, typographic. The grid is the design. Layout, type, and spacing do all
the work; ornament is absent because ornament is decoration.

The style survives because it is legible, fast to scan, and it lets content be the loudest
thing on the page.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Grid | 12 columns | 1440px max width, 24px gutters |
| Baseline | 8px | Every vertical measurement is a multiple |
| Ground | #FFFFFF | Pure white, never tinted |
| Ink | #111111 | Pure near-black text |
| Muted ink | #6B6B6B | Metadata and captions only |
| Accent | one, e.g. #E30613 | The single emphasis color, used sparingly |
| Rule | 1px #111111 | Hairlines, never 2px |
| Radius | 0 | Square corners everywhere |
| Shadow | none | Depth comes from space, not from shadow |
| Measure | 45-75ch | Body text column |

## Typography

- One sans family. Akzidenz-Grotesk, Helvetica, or Neue Haas Grotesk are the canonical
  references; Inter, Söhne, or Suisse Intl are usable substitutes.
- Flush left, ragged right. Never justify body text.
- Headline: 700 weight, tight tracking from -0.03em to -0.02em, line-height 0.95 to 1.05.
- Uppercase is reserved for small labels at 11-13px with 0.06em to 0.1em tracking. Never for
  body copy or long headings.
- Body: 400 weight, 16-18px, line-height 1.45-1.6.
- Tabular numerals for any aligned data.
- Type is a structural element, not a caption under an image.

## Layout

- Asymmetry is the point. A narrow text column plus a wide margin, or a 2/3 plus 1/3 split,
  reads as Swiss. A centered symmetric page reads as a template.
- White space is structural. Increase it rather than adding rules to separate sections.
- Align to the grid, not to optical centering. Optical adjustments are small, at most a few
  pixels, and only for a single element.
- Images are objective: documentary photography, product in use, or nothing. No mood boards,
  no floating illustrations, no gradient blobs.
- Tables and lists are first class. Swiss layouts are built from rows and columns.

## Components

| Component | Rule |
|---|---|
| Navigation | A single horizontal band, one hairline bottom rule, no dropdown shadows |
| Buttons | Square, 1px border, flat fill, no shadow, no radius |
| Cards | Do not use. Use rules and space |
| Tables | Hairline rules, flush-left columns, tabular numerals, no zebra striping |
| Forms | Label above field, 1px border, no inner shadow, error as a red line and text |
| Images | Fixed aspect ratios, no rounded corners, no lazy blur gradient |

## Motion

Motion is almost absent. A 150ms color change on link hover is the canonical move. Anything
that moves an element, fades a block, or animates on scroll belongs to another style. Honor
`prefers-reduced-motion` and make sure it changes nothing visible.

## Accessibility

- Black on white clears every contrast requirement. Check the muted ink, which is where Swiss
  layouts fail.
- Uppercase micro-labels need enough size and tracking to stay readable; 11px at 0.08em is the
  floor.
- Focus must be visible on a 1px-border system: use a 2px outline with an offset, never a
  color-only change.
- Grid layouts must still reflow at 320px and at 200% zoom.

## Anti-patterns

- Centering everything on the page.
- A single centered column with no grid logic.
- Rounded corners, drop shadows, and gradient headers.
- Helvetica with random weights and no scale.
- Illustrative or stock imagery inside a Swiss layout.
- Using the grid for the header and abandoning it in the body.

## Checklist

- [ ] 12 column grid, 24px gutters, 1440px max width.
- [ ] Every vertical measurement is a multiple of the 8px baseline.
- [ ] Text is flush left and ragged right.
- [ ] Exactly one accent color, used once per screen region at most.
- [ ] Zero radius, zero shadow.
- [ ] Layout is asymmetric on purpose.
- [ ] Muted ink passes contrast at its actual size.

## Refs

- https://en.wikipedia.org/wiki/International_Typographic_Style
- https://archive.org/details/GridSystemsInGraphicDesignJosefMullerBrockmann
- https://designforai.dev/styles/swiss-international-typographic-style
