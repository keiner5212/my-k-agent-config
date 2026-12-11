---
name: ui-style-material
description: >-
  Material 3: tonal color roles, type roles and scale, elevation and state layers, shape
  scale, motion easing. Use for Android surfaces, cross-platform apps, and any product that
  wants a mature token system with predictable component behavior.
source: >-
  Grounded in Material Design 3 documentation (m3.material.io). Changes: house structure.
---

# UI Style: Material

## Mental model

Material 3 is a role system. Every surface, state, and emphasis is a named role with a value
in light and dark, so a component can be restyled without a single hardcoded color. The
palette is generated from a source color, and elevation is expressed with tone, not only
shadow.

## Foundations

| System | Values |
|---|---|
| Type roles | display, headline, title, body, label |
| Type scale | 30 styles: 15 baseline plus 15 emphasized |
| Scale ratio | Major Second, 1.125, base size 14 |
| Font pairing | Brand typeface for display and headline, plain typeface for body and label |
| Color roles | 26+ roles, including primary, secondary, tertiary, surface, surface variant, outline, inverse, and state layers |
| Contrast levels | standard, medium, high |
| Shape scale | 0: 4px, 1: 8px, 2: 12px, 3: 16px, 4: 28px, 5: full |
| Elevation | tiers 0-5, expressed as surface tone plus shadow |
| Breakpoints | compact, medium, expanded, large, extra-large |
| Layout | scaffold, pane, rail, bar, fold, margin, gap vocabulary |

## Typography

| Role | Size | Line height | Tracking |
|---|---|---|---|
| Display large | 57px | 64px | -0.25px |
| Headline large | 32px | 40px | 0 |
| Title large | 22px | 28px | 0 |
| Body large | 16px | 24px | 0.5px |
| Label large | 14px | 20px | 0.1px |

Line height adapts to the language's font height, so a script with tall ascenders needs more
room than the Latin baseline. Never hardcode line height without checking the rendered
script. Use `sp` units on Android, which map to 0.0625rem on the web.

## Color

- Start from one source color and derive the tonal palettes. Dynamic color from the wallpaper
  or the user is optional, never the only source.
- Surface roles replace elevation tiers: a raised surface is a darker or lighter tone, plus a
  shadow for the strongest levels.
- State layers are overlays, not new colors: hover 8%, focus 10%, pressed 10%, dragged 16%.
- Text roles: on-surface, on-surface-variant, on-primary, on-primary-container, and the
  inverse pair for extreme contrast surfaces.
- Dark mode is a separate tonal derivation, not an inversion of light.

## Layout

- Use the scaffold: app bar, navigation rail or bar, content, and a supporting area.
- The navigation rail replaces the navigation drawer from the medium breakpoint up. The
  bottom bar is for compact widths only.
- Panes split wide layouts into list, detail, and supporting regions with a max width of
  about 840px per pane.
- Gutters follow the spacing scale: 4, 8, 12, 16, 24, 32, 48.

## Components

| Component | Rule |
|---|---|
| Button | Filled for primary, tonal for secondary, outlined for tertiary, text for lowest |
| Icon button | Standard, toggled, and filled variants |
| Card | Filled, outlined, or elevated, never two at once |
| Text field | Filled or outlined, with a supporting label and error text below |
| Navigation | Bar for compact, rail for medium and up, drawer only for wide or modal cases |
| FAB | Primary action only, one per screen |
| Dialog | For a decision, bottom sheet for a task on the current context |
| Snackbar | Transient, with an action, never for critical information |

## Motion

- Easing: emphasized `cubic-bezier(0.2, 0, 0, 1)`, standard `cubic-bezier(0.2, 0, 0, 1)` for
  most transitions, with a faster exit curve.
- Duration: 200-300ms for most transitions, up to 500ms for large surfaces.
- Use the shared element transition when a surface becomes a detail screen.
- Under reduced motion, replace movement with a cross fade and shorten durations.

## Accessibility

- Every state layer is an overlay on the base color. Check the final composited contrast, not
  the base palette value.
- Touch targets are 48dp minimum, with 8dp between adjacent targets.
- Color alone never carries state: use the icon, the label, or the position as well.
- Focus is a 3dp ring in the primary color, visible on every surface tone.
- The type scale already meets size requirements; do not shrink body below 16px on the web.

## Anti-patterns

- Hand mixed hex colors instead of role tokens.
- Elevation by shadow alone, without the tone change.
- Using a navigation drawer on a tablet that fits a rail.
- Two FABs, or a FAB for a secondary action.
- A snackbar for an error the user must act on.
- Copying the color scheme but not the state layers, shape scale, or motion curves.

## Checklist

- [ ] Every color is a role token, with a light and a dark value.
- [ ] The type scale uses the five roles and the 30 styles.
- [ ] Shape, spacing, and elevation follow the system scales.
- [ ] State layers are applied on hover, focus, pressed, and dragged.
- [ ] Navigation matches the breakpoint.
- [ ] Touch targets are at least 48dp.
- [ ] Motion uses the emphasized and standard curves and respects reduced motion.

## Refs

- https://m3.material.io/
- https://m3.material.io/styles/typography/type-scale-tokens
- https://m3.material.io/styles/color/overview
- https://m3.material.io/foundations/layout
