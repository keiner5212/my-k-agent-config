---
name: ui-style-brutalism
description: >-
  Brutalism and neo-brutalism: raw or raw-plus-refined anti-design, hard borders, offset
  shadows, loud color, visible structure. Use for developer tools, indie products, collectives,
  and campaign pages that want to refuse the polished template.
source: >-
  Grounded in Nielsen Norman Group on brutalism, antidesign, and neobrutalism. Changes: house
  structure, combined classic and neo variants.
---

# UI Style: Brutalism

## Mental model

Deliberately raw. The interface looks unpolished on purpose, so it does not read as a
generated template. Two variants exist and they are not the same thing:

- Classic brutalism: early-1990s naked HTML. Monochrome, monospace, blue links, cramped,
  unstyled. Historically a reaction to over-designed pages.
- Neo-brutalism: brutalist bones with modern craft. Heavy borders, offset shadow, bold color,
  clean typography.

NN/g separates brutalism from antidesign. Antidesign is ugliness and disorientation as the end
goal, for art and protest. Never build antidesign into a product: keep the raw visual
treatment, never break hierarchy, navigation, or interaction.

## Variant A: classic

| Token | Value | Rule |
|---|---|---|
| Page | #FFFFFF | Unstyled white |
| Text | #000000 | Black on white, default browser ink |
| Link | #0000EE | Browser blue, underline on hover |
| Visited | #551A8B | Browser purple |
| Accent | #FF0000 | One red, for the single most important action |
| Body type | Times New Roman 16px | The default serif, or a mono for labels |
| Labels | Courier New 12px | Uppercase mono for field labels |
| Width | 720px max | Centered, unstyled container |
| Border | 1px solid #000000 | Around every block |
| Radius, shadow | none | Never |

Rules: no CSS reset tricks, no rounded corners, no gradients, no shadows, no color beyond
black, white, and one accent. Lists are plain. Links are blue. The craft is in the hierarchy,
not in the styling.

## Variant B: neo-brutalism

| Token | Value | Rule |
|---|---|---|
| Border | 2-4px solid #000000 | Every surface and every control |
| Shadow | 4px 4px 0 #000000 | Solid offset, never blurred |
| Colors | 2-3, high contrast | e.g. #FFFFFF, #000000, #FFD400, plus one accent |
| Headline | 700-800, chunky sans | Roughly 2x the body size |
| Body | Neutral sans, 16-18px | Roboto, Inter, or Space Grotesk |
| Radius | 0 to 6px | Slightly rounded is allowed, sharp is cleaner |
| Margin | 24-32px | Generous outer margin against loud blocks |
| Background | One flat color | No gradient, no texture |

Rules: the offset shadow is the signature, and it must be hard, single color, and consistent
in direction across the whole surface. Avoid yellow on cyan, which vibrates and fails
contrast. Keep the palette to 2 or 3 colors so the borders and shadows stay the voice.

## Layout

Brutalism exposes structure. Let the borders do the dividing: visible boxes, explicit columns,
a grid that reads as a grid. Alignment stays strict, because the style is about order, not
chaos. Asymmetry works when the boxes are clearly aligned to each other.

## Components

| Component | Rule |
|---|---|
| Button | Hard border, solid offset shadow, no radius, uppercase label |
| Card | A bordered box. Use sparingly, one border weight per surface |
| Nav | A row of bordered blocks, no hamburger gimmick |
| Form | Label in mono uppercase, field with a 2-4px border, focus as a thicker border |
| Table | Visible cell borders, tabular numerals |
| Badge | Square, high contrast, never a soft pill |

Motion: instant or 100ms. A brutalist surface that eases around reads as a different style.
Press state: translate the block onto its own shadow, 0ms to 80ms.

## Accessibility

- The loud palette fails easily. Check every text and border pair; a 4px black border on
  #FFD400 passes, a 2px yellow border does not.
- Never rely on the accent color alone for state; add an icon, a border change, or text.
- Focus must be a visible outline with an offset, because a shadow is not a focus signal.
- Keep hit targets at 44px even when the visual border is thin. The border is not the target.
- Motion is minimal, so reduced motion costs nothing.

## Anti-patterns

- Soft pastel colors with hard borders, which reads as playful, not brutal.
- Blurred shadows. The offset shadow must be hard.
- Mixed border widths across one surface.
- Random rotation of boxes. Every rotation breaks the grid and reads as a glitch.
- Making the layout actually confusing. Raw look, clear hierarchy.
- Emoji as icons, or a rasterized screenshot of a design pasted into the page.

## Checklist

- [ ] Exactly one border weight per surface.
- [ ] Every offset shadow is the same color and the same direction.
- [ ] Palette is 2 to 3 colors plus black and white.
- [ ] Text contrast passes on every colored surface.
- [ ] Focus ring is visible against every background.
- [ ] Hierarchy is obvious even with the styling removed.
- [ ] Hit targets are at least 44px.

## Refs

- https://www.nngroup.com/articles/neobrutalism/
- https://www.nngroup.com/articles/brutalism-antidesign/
- https://github.com/sickn33/agentic-awesome-skills
