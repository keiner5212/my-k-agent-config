---
name: ui-style-retro
description: >-
  Retro, Y2K, Frutiger Aero, pixel and dithered styles: sky gradients, chrome, glossy panels,
  bitmap type, ordered dithering. Use for games, music, nostalgia products, and playful
  campaign pages.
source: >-
  Grounded in the Frutiger Aero era, the Y2K design canon, and pixel and dithering practice.
  Changes: house structure, three variants with tokens.
---

# UI Style: Retro

## Mental model

Three related variants. Pick one and commit to its period, because mixing a Y2K gradient with
a pixel font produces a costume rather than a style.

- Frutiger Aero: 2004-2013 optimism. Sky gradients, glass, gloss, water, a humanist sans.
- Y2K chrome: 1998-2003. Metallic gradients, blobs, circuitry, wide display faces.
- Pixel and dither: 1980s-1990s consoles. A fixed grid, a tiny palette, hard edges.

## Variant A: Frutiger Aero

| Token | Value | Rule |
|---|---|---|
| Sky | #CBE8FF to #FFFFFF | Vertical gradient background |
| Aero blue | #1A8CFF | Primary action, links, highlights |
| Lime | #6FDC3C | Secondary accent, sparingly |
| Panel | rgba(240,248,255,.75) | Translucent white-blue |
| Panel border | 1px rgba(255,255,255,.9) | The lit edge |
| Panel inset | inset 0 1px 0 #FFFFFF | Top highlight of the pane |
| Radius | 18px | Softly rounded panels |
| Button | radius 999px | Two-stop gradient, top-half gloss rgba(255,255,255,.55) |
| Type | Nunito Sans | 600 for headings at 32-44px, 400 for body at 16px |
| Mode | daylight only | No dark variant; the style is a daytime sky |

Rules: keep the gradient subtle, keep the gloss on the top half only, and let the sky do the
work so the content stays flat and legible.

## Variant B: Y2K chrome

| Token | Value | Rule |
|---|---|---|
| Metal | #C0C4CC to #8A8F98 | Two-stop metallic gradient |
| Blob | radial gradient blobs | Background shapes, low opacity, blurred |
| Circuit | repeating linear gradient traces | Thin decorative lines at 5-10% opacity |
| Display face | wide, e.g. Syncopate | Headings only |
| Body face | geometric sans | Everything else |
| Chrome | #D6DCE8 with a white top edge | Buttons and panels |

Rules: metal needs a highlight edge or it reads flat. Blobs stay behind content, never over
it. Chrome is a material, so it needs an inset and a shadow.

## Variant C: pixel and dither

| Token | Value | Rule |
|---|---|---|
| Grid | 8px or 16px | Every element snaps to it |
| Scaling | 2x or 3x integer | Never scale a pixel asset by 1.5 |
| Palette | 2-4 colors | Limited palette, hard edges, no antialiasing |
| Font | bitmap or pixel face | Press Start 2P, or a pixel face with a real baseline |
| Shape | square | No radius, no soft shadow |
| Dither | ordered, 4x4 Bayer | For gradients between two palette colors |

Rules: `image-rendering: pixelated` on scaled assets. Text needs to stay pixel aligned, so use
a pixel font rather than an antialiased one at a small size. Dithering replaces gradients;
never antialias a pixel edge.

## Layout

- Retro layouts love panels: rounded, translucent, glossy, stacked with visible depth.
- Center the composition, use a wide symmetric hero, and let a decorative background sit
  behind.
- Pixel layouts use a strict grid of equal cells, a fixed viewport, and no fluid reflow.
- Keep the era consistent: no skeuomorphic knobs in a Y2K page, no frosted glass in a pixel
  game.

## Components

| Component | Rule |
|---|---|
| Button | Pill with a gradient and a gloss cap, dark text at 600 |
| Panel | Translucent white with a 1px white border and a top inset highlight |
| Navigation | Floating pill bar over the scene, or a glossy band |
| Hero | A large gradient field with a wide display headline |
| Icon | Rounded, glossy, or chunky pixel, depending on the variant |

Motion: glossy highlights sweep across a button on hover at 300ms, blobs drift slowly, and a
pixel variant animates on a frame grid of 8-12fps. Never mix smooth easing with pixel
sprites. Under reduced motion, freeze the drift and drop the sweep.

## Accessibility

- Gloss and gradient destroy contrast. Every text and button pair must be measured, and the
  gloss cap must never sit under text.
- The Aero palette is light: check the blue button against the sky, not against white.
- Pixel fonts are usually unreadable below 12px and often fail contrast. Keep them for short
  headings only, and provide an accessible body font.
- Keyboard focus needs a solid outline; a glowing edge is not visible to everyone.
- Never encode state with color alone in a low palette.

## Anti-patterns

- Vintage filters over a modern layout. The style is structural, not a filter.
- A gradient on every element.
- Glass panels with 20% white text.
- Pixel assets scaled by a non-integer factor, which produces mush.
- Nostalgia used for a product that needs trust, such as finance or health.
- Chrome and pixel styles in the same surface.

## Checklist

- [ ] One period is chosen and applied consistently.
- [ ] The palette matches the era and the body text passes contrast.
- [ ] Pixel assets use integer scaling and `image-rendering: pixelated`.
- [ ] The panel recipe is complete: fill, border, inset highlight.
- [ ] Motion matches the era, or is absent.
- [ ] Focus is visible on every interactive element.

## Refs

- https://designforai.dev/styles/y2k-frutiger-aero
- https://designforai.dev/styles/retro-pixel-8bit
- https://github.com/sickn33/agentic-awesome-skills
