---
name: ui-style-neumorphism
description: >-
  Neumorphism and claymorphism: soft extruded shadows on a single mid-tone surface, no hard
  edges, tactile controls. Use for playful onboarding, audio and toy products, and showcases.
source: >-
  Grounded in neumorphism.io and the wider neo-skeuomorphic discussion. Changes: house
  structure, accessibility gates, clay variant.
---

# UI Style: Neumorphism

## Mental model

One surface, lit from one direction. Controls are extruded from the background with a paired
light and dark shadow instead of being drawn on top of it. Nothing has an outline, so the
whole interface is soft, physical, and monochrome.

Neumorphism is neo-skeuomorphism: it copies the way real plastic is lit. It was coined in 2019
and largely displaced by glassmorphism, because its main weakness is legibility.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Base | #E0E0E0 | Background and element share the exact same base |
| Light shadow | -20px -20px 60px #FFFFFF | Away from the light |
| Dark shadow | 20px 20px 60px #BEBEBE | Toward the light |
| Pressed | inset versions of both | The element sinks into the surface |
| Radius | 50px on 40-60px controls | Pill or very round. Sharp corners break the illusion |
| Text | #3A3A3A | Mid-tone, never pure black |
| Muted | #8A8A8A | Secondary text and icons |
| Accent | one hue | Used on a single control, not on the whole surface |
| Dark mode base | #2A2A2A | Shadows become #232323 and #333333 |

The light source is fixed: top left for raised, bottom right for pressed, consistently across
the entire product. A second light source destroys the illusion.

Clay variant: the same paired shadow, but with a tighter radius, a stronger dark shadow, and a
slight color shift between base and shadow, which reads as molded clay rather than machined
plastic.

## Layout

- Depth is the hierarchy, so spacing does less work. Keep generous spacing anyway, because
  soft surfaces merge visually when they touch.
- Controls sit on the surface, never on a card. A neumorphic card inside a neumorphic page
  produces mush.
- One elevation level per surface. Raised, flat, and pressed are enough.
- Dense layouts do not work. Neumorphism needs space between elements so the shadows read.

## Components

| Component | Rule |
|---|---|
| Button | Fully round, raised by default, inset when pressed, no border |
| Toggle | Round track and knob, both the same base color |
| Slider | Round track, larger round thumb, fill uses the accent |
| Input | Inset from the start, so it reads as a well |
| Card | Avoid. Use a flat region with an inset well |
| Icon | Same base color, no stroke change, no outline |

Motion: 150-250ms ease for the shadow swap on press. Shadows are expensive to animate: use
`box-shadow` on a dedicated layer, or animate a pseudo element, and keep the transition under
250ms. Under reduced motion, swap the shadow instantly with no transform.

## Accessibility

Neumorphism fails WCAG by default. The shadow pair gives roughly 2:1 to 3:1 between the
control and its background, far below the 4.5:1 that body text needs.

Required compensations:

- Add a visible border or a text change on every interactive element. A border that is
  barely visible in light mode can still be a 2px darker outline that carries the requirement.
- Never use the neumorphic surface for text. Text needs a contrast ratio against the base,
  so use #3A3A3A on #E0E0E0, which passes at about 8:1.
- Focus must be an unmistakable outline, 2px, with an offset. The shadow pair is not a focus
  signal.
- Disabled state needs an opacity drop plus a label change, because shadows do not change.
- Disabled and enabled states must differ in more than depth.

Where the control carries meaning, such as a primary action, use a flat or glass control
instead, and keep neumorphism for decorative surfaces.

## Anti-patterns

- Neumorphic text on a neumorphic background.
- Two light sources.
- Neumorphism on a dense data table.
- Colored shadows, which break the single light source.
- Pure white and pure black in the palette.
- Sharp corners with soft shadows.
- Neumorphism used for every control including the primary action, leaving no anchor.

## Checklist

- [ ] Background and control share the exact same base color.
- [ ] One light source, one direction, across the whole product.
- [ ] Every interactive element has a border or another non-shadow differentiator.
- [ ] Text contrast is measured against the base, not against the shadow.
- [ ] Focus is a visible outline.
- [ ] Disabled and enabled states differ in more than depth.
- [ ] The layout has enough space for the shadows to read.

## Refs

- https://neumorphism.io/
- https://en.wikipedia.org/wiki/Neumorphism
- https://github.com/sickn33/agentic-awesome-skills
