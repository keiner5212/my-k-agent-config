---
name: ui-style-skeuomorphism
description: >-
  Skeuomorphism: realistic materials, consistent light source, bevels, textures, and physical
  metaphors. Use for hardware companions, audio products, and nostalgia work where the object
  metaphor carries meaning.
source: >-
  Grounded in skeuomorphic design practice and the material metaphor it relies on. Changes:
  house structure.
---

# UI Style: Skeuomorphism

## Mental model

The interface looks like a physical object: a switch, a dial, a leather notebook, a metal
panel. Depth is simulated with highlights and shadows that follow one light source, and
textures give the surface a material identity.

Skeuomorphism earned its name by copying the real world. It works when the metaphor is the
product, and it fails when it becomes a texture with no function.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Light source | top left | One direction, everywhere |
| Highlight | 1px inset rgba(255,255,255,.5) | The lit edge of a raised surface |
| Shadow | 1px inset rgba(0,0,0,.3) plus a drop shadow | The dark edge and the cast shadow |
| Surface | material color | Wood, leather, brushed metal, paper |
| Radius | material dependent | 2-4px for metal, 8-12px for plastic |
| Text | near-black or material ink | Never a color that fights the texture |
| Bevel | 1px light top, 1px dark bottom | The classic pressed edge |

## Material recipes

| Material | Recipe |
|---|---|
| Brushed metal | Repeating linear gradient at 1-2% opacity over a mid gray, plus a vertical highlight |
| Leather | A dark base, a soft radial vignette, and a fine noise overlay at 3-5% |
| Paper | Warm white with a fiber noise texture, a soft shadow, no bevel |
| Plastic | A single gradient from a light top to a darker bottom, with a 1px specular edge |
| Glass | A translucent panel with a bright specular edge and a blurred background |

## Layout

- A physical object has a front face and a set of controls arranged on it. Group controls by
  the metaphor: the switch with the label beside it, the dial under its value.
- Keep the object framed: a panel that reads as an object, with an inner surface for content.
- Depth order must be readable. The raised element is the interactive one.
- Do not fake three dimensions in a flat data table. Skeuomorphism applies to the chrome, not
  to every row.

## Components

| Component | Rule |
|---|---|
| Toggle switch | A physical slider with a specular knob and a track shadow |
| Slider | A groove with a metal thumb that casts a shadow |
| Button | A molded key with a bevel and a press state that moves 1px |
| Panel | A recessed well with an inner shadow, containing the content |
| Icon | Detailed, shaded, consistent light direction |
| Window | A title bar with modeled controls |

Motion: the physical metaphor moves. A toggle slides 120ms, a button depresses 1px with a
60ms shadow change, a drawer slides from its edge. Nothing bounces, nothing overshoots. Under
reduced motion, the state changes without the travel.

## Accessibility

- Textured surfaces destroy contrast. Every text and control pair needs a measured ratio
  against the texture, not against the base color. A dark scrim behind text is the usual fix.
- Never rely on the texture to convey state. Use the same text and icon patterns as any
  other style.
- Focus on a beveled control is invisible, so add a high contrast outline.
- Do not use a texture under a form field: the caret and the text both fight it.
- Keep hit targets at 44px even when the drawn control is smaller.

## Performance

Large textures and per-pixel inner shadows are expensive on low-end devices. Use a small
tiled texture, or a gradient that reads the same, and cap the number of shadow layers.

## Anti-patterns

- Texture on everything, so nothing stands out.
- Two light sources in one interface.
- Skeuomorphism as a skin on a modern flat layout.
- Small, low-contrast text on a busy texture.
- Animated textures, which read as noise and cost frames.
- Realistic metaphors for actions that have no real-world equivalent.

## Checklist

- [ ] One light source, applied to every raised and recessed surface.
- [ ] Text contrast is measured over the actual texture.
- [ ] The metaphor matches the product.
- [ ] Focus is a high contrast outline, not a bevel.
- [ ] Textures are small and tiled, and the shadow count is bounded.
- [ ] Reduced motion keeps the state change and drops the travel.

## Refs

- https://en.wikipedia.org/wiki/Skeuomorph
- https://github.com/sickn33/agentic-awesome-skills
