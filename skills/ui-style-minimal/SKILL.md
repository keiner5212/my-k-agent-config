---
name: ui-style-minimal
description: >-
  Minimalism and flat design: near-zero decoration, one accent, strict spacing, hairline
  structure, and color used only to carry meaning. Use for product pages, documentation,
  marketing, and quiet tools.
source: >-
  Grounded in minimal and flat design practice, and in the neutral content hierarchy that
  documentation and product pages use. Changes: house structure.
---

# UI Style: Minimal and Flat

## Mental model

Remove everything that is not the content or the action. Structure comes from spacing,
alignment, and type. Color is scarce, so the one accent that exists carries real meaning.

Minimalism is a discipline of subtraction. Flat design is a rendering choice: flat fills with
no gradients, no shadows, no bevels. Most modern interfaces are both.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Ground | #FFFFFF or #FAFAFA | One background per surface |
| Ink | #111111 | Text |
| Muted ink | #6B7280 | Metadata, never body |
| Line | #E5E7EB | Hairline borders and rules |
| Accent | one, e.g. #2563EB | The primary action and nothing else |
| Success / warning / danger | one each | Status only, paired with an icon or text |
| Radius | 6-8px | Small and consistent, or 0 |
| Shadow | none | Depth from a border and a background difference |
| Spacing | 4px base scale | 4, 8, 12, 16, 24, 32, 48, 64 |
| Type | one family | Two at most |

## Typography

- One family, three or four roles: display, body, label, and code.
- Body 16px minimum, 1.5 to 1.6 line height. Documents 17-18px for a longer measure.
- Headings are smaller than the page suggests. A 32px heading with 16px body reads as
  editorial; 24px over 16px reads as software.
- Labels are 13-14px, muted, and never uppercase across a whole interface.
- Tabular numerals for any aligned column.

## Layout

- One column of content, one primary action, one focal point per screen.
- Spacing carries the structure: 64-96px between sections, 24-32px between groups, 8-16px
  inside a group.
- Left align everything. Center only a single short block.
- Max width 640-720px for text, 1200-1280px for application shells.
- Flat means flat fills on a shared ground. A card is a container with a border and a
  slightly different background, not a shadow.

## Components

| Component | Rule |
|---|---|
| Button | Solid fill in the accent, or a bordered secondary, radius 6px |
| Card | Border plus a 4px background shift, no shadow |
| Nav | Text links, one active state, no dropdown chrome |
| Form | Label above, 1px border, 40-44px height, focus as a 2px accent border |
| Table | Hairline rows, no zebra striping, right aligned numbers |
| Modal | Flat panel, 1px border, no shadow, dimmed backdrop |
| Icon | One stroke width, one size set, no filled variants next to outlined ones |

Motion: 120-200ms, opacity and transform only. The minimal interface answers instantly, so
nothing needs a long transition. Under reduced motion, remove the movement and keep the
state change.

## Accessibility

- Minimalism removes the shadows that were carrying focus. The focus ring must be explicit:
  2px solid accent with a 2px offset, on every interactive element.
- Muted ink is where minimal layouts fail. Check every secondary label at its actual size.
- Status color needs an icon or text; a flat colored dot is not a status.
- Do not remove the hover affordance entirely. A minimal link that only changes color needs
  an underline on hover as well.
- Touch targets stay at 44px even when the visual control is 32px.

## Anti-patterns

- Minimal as an excuse to remove the empty, loading, and error states.
- A gray interface with one gray button.
- Vague microcopy on the grounds that the design should speak for itself.
- Tiny 11px labels everywhere.
- Hidden affordances: no hover, no focus, no icon labels.
- Mixing flat fills with soft shadows elsewhere in the same system.
- Using whitespace so aggressively that the task flow breaks.

## Checklist

- [ ] One family, or two with clearly distinct roles.
- [ ] Body is 16px minimum with 1.5 line height.
- [ ] Exactly one accent, used for the primary action and the focus ring.
- [ ] No shadows, no gradients, no glass.
- [ ] Spacing follows the 4px scale and separates groups by distance, not by rules.
- [ ] Empty, loading, error, and success states are designed.
- [ ] Focus is visible on every control.

## Refs

- https://designforai.dev/styles/minimalism
- https://www.nngroup.com/articles/minimalism-ux/
