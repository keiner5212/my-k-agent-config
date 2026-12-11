---
name: ui-style-glass
description: >-
  Translucent, blurred, layered surfaces: glassmorphism, Apple Liquid Glass, and Microsoft
  Acrylic. Use for media, music, spatial and marketing surfaces where depth is the point.
source: >-
  Grounded in Apple Human Interface Guidelines materials and Microsoft Fluent acrylic
  guidance. Changes: house structure.
---

# UI Style: Glass

## Mental model

Translucency buys depth and context: the content behind a panel stays visible, so the
interface feels layered over the product instead of floating on a flat page.

Translucency is a surface treatment, not a layout. The layout underneath still has to work
when the blur is gone, because it will be gone for some users.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Blur | 16-24px | `backdrop-filter: blur(20px)` |
| Saturation | 140-180% | `saturate(160%)` restores color lost to blur |
| Panel tint | rgba(255,255,255,.55) light | A tint keeps text legible over busy backdrops |
| Border | 1px rgba(255,255,255,.5) | The lit edge that reads as glass |
| Inner highlight | inset 0 1px 0 rgba(255,255,255,.35) | The top highlight of a real pane |
| Shadow | 0 8px 32px rgba(0,0,0,.16) | Depth below the pane, never inside it |
| Radius | 16-24px | Large radius reads as a physical pane |
| Noise | 2-3% opacity | Breaks the plastic look, adds realism |
| Scrim | rgba(0,0,0,.35) | Over bright content, before text |

Dark mode is a separate design: rgba(255,255,255,.08) tint, rgba(255,255,255,.14) border,
stronger shadow.

## The two platform models

Apple Liquid Glass: the regular variant blurs and adjusts luminosity of what is behind it.
The clear variant is highly translucent and belongs over media backgrounds. Over bright
content, add a 35% dark dimming layer. Do not put Liquid Glass in the content layer, where it
would compete with the text it holds. Use it sparingly, on navigation and floating controls,
not on every card. Scroll edge effects pick up the content passing under the edge.

Microsoft Acrylic: background acrylic reveals the wallpaper or the windows behind the app.
In-app acrylic adds depth inside the frame. Never layer acrylic panes edge to edge, because
the stacked blur turns to mud. The recipe is background, blur, an exclusion blend, a color or
tint overlay, then noise. Never put accent colored text on acrylic. Provide a solid color
fallback for High Contrast, Battery Saver, and low-end hardware.

## Layout

- Glass marks hierarchy: the thing in focus is glass, everything else is flat.
- Do not stack three translucent layers. One pane over a background, at most one nested pane
  over that.
- Keep the blurred region stable. A pane over a moving video or a scrolling list needs a
  scrim, or the text becomes unreadable mid-scroll.
- Corners and edges do the work, so the content behind must have enough structure to show
  through. Blurring a flat background produces nothing.

## Components

| Component | Rule |
|---|---|
| Navigation | One floating glass bar, inset from the edges, with the lit border |
| Card | Flat, not glass. Reserve glass for overlays and floating controls |
| Modal | Scrim 35% behind, glass panel in front, solid fallback |
| Control | Floating pill for play and pause, glass with a strong shadow |
| Popover | Glass with a heavier shadow, because it must separate from the pane below |
| Button | Solid fill. A glass button has no contrast anchor |

## Motion

- Panels enter with a slight scale, 0.98 to 1, and a 200ms ease-out, plus the blur fading in.
- Refraction and highlight sweeps are decorative; they must not shift the content.
- The blur must not animate on scroll, that is a repaint per frame.
- Under reduced motion, panels appear instantly with no scale change.

## Accessibility

- Contrast must be checked against the worst case behind the pane, not a screenshot of one
  moment. Use a scrim behind text.
- Provide a solid fallback with `@media (prefers-reduced-transparency: reduce)` and for
  forced-colors mode.
- `backdrop-filter` is unsupported or disabled in several browsers and in forced-colors mode.
  The design must survive without it.
- Never use translucency to signal a state that also needs to be readable, such as disabled.
- Keyboard focus on a glass control needs a 2px outline, since the lit border is not focus.

## Performance

`backdrop-filter` forces a readback of the pixels behind the element. Keep the number of
blurred surfaces small, avoid nesting them, and prefer a static tinted panel with a
pre-blurred image on low-end devices.

## Anti-patterns

- Every card is glass, so nothing is in focus.
- Accent colored text on acrylic or a bright blurred background.
- Layered blur producing a muddy, low-contrast surface.
- Glass buttons with no contrast anchor.
- Text over a video with no scrim.
- Assuming the blur exists on every device.

## Checklist

- [ ] Glass marks focus, it is not the default surface.
- [ ] Text over glass has a scrim and passes contrast over the worst case background.
- [ ] No more than two blurred layers, never edge to edge.
- [ ] Solid color fallback for reduced transparency, forced colors, and unsupported browsers.
- [ ] No blur animation on scroll.
- [ ] Fewer than three blurred surfaces per view.

## Refs

- https://developer.apple.com/design/human-interface-guidelines/materials
- https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic
- https://fluent2.microsoft.design/material
