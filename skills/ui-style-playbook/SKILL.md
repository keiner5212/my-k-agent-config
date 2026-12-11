---
name: ui-style-playbook
description: >-
  Route a UI request to the right visual style, with the tokens, type, spacing, and component
  rules that style needs. Use when the user asks for a specific aesthetic, or when the default
  product style would read as generic. Load this first, then load the style skill it names.
source: >-
  Style index and routing rules adapted from sickn33/agentic-awesome-skills design-it (MIT),
  bergside/awesome-design-skills (MIT), and designforai.dev. Changes: house structure, local
  style skill names, accessibility gates.
---

# UI Style Playbook

## Mental model

A style is a system of decisions, not a skin. "Swiss" is not a gray background, it is a grid, a
flush-left column, one accent, and no ornament. Applying a style halfway produces the thing
the style was invented against.

Two questions, in order:

1. Does the product fit a style at all? A regulated medical tool does not become Swiss because
   the brief said "make it cleaner".
2. Which style fits? Then commit to every rule in that style's skill, including the ones that
   cost you.

If the request names a style, that is the answer to question 2. Use the user's words, even when
they name a style the playbook would not pick.

## Style index

| Style | Load | Fits | Avoid when |
|---|---|---|---|
| Swiss / International Typographic Style | `ui-style-swiss` | Editorial, cultural, institutional, documentation, portfolios | The product needs dense controls or playful tone |
| Brutalism and neo-brutalism | `ui-style-brutalism` | Developer tools, art collectives, indie products, campaign pages | Users expect calm, trust-heavy, or enterprise polish |
| Editorial and magazine | `ui-style-editorial` | Long-form, essays, product stories, reports, culture | The screen is a task surface with tables and forms |
| Glass and translucency | `ui-style-glass` | Media, music, spatial products, marketing moments | Contrast is critical or the device is low powered |
| Neumorphism and clay | `ui-style-neumorphism` | Showcases, sound and toy products, playful onboarding | Data density, accessibility critical paths, dark mode |
| Material 3 | `ui-style-material` | Android surfaces, cross-platform apps, anything needing a mature token system | The brand demands a distinctive look |
| Retro, Y2K, and pixel | `ui-style-retro` | Games, music scenes, nostalgia products, playful landing pages | Trust, finance, health, or enterprise |
| Terminal, TUI, and dense console | `ui-style-terminal` | CLIs, developer tools, trading and ops consoles, log viewers | General audiences need friendly guidance |
| Minimal and flat | `ui-style-minimal` | Product pages, documentation, marketing, quiet tools | The brand needs personality or the data needs color |
| Skeuomorphism | `ui-style-skeuomorphism` | Hardware companions, audio, nostalgia, physical goods | Low-end devices, dense data, accessibility critical paths |

`ui-ux-pro-max` decides the density, layout, and product fit first. This playbook decides the
aesthetic second. Run both: product fit first, then style.

## Color discipline across every style

The 60-30-10 rule:

- 60% ground: backgrounds and quiet surfaces.
- 30% structure: text, borders, secondary fills.
- 10% emphasis: the primary action, the key data, the one accent.

Start from semantic roles, then apply the style. Every style still needs a light and a dark
value for each role, and every text role still needs a checked contrast ratio.

## Applying a style

1. Read the style skill end to end before writing any code.
2. Write the token set first: color roles, type scale, spacing, radius, border, shadow, motion.
3. Build one real surface with those tokens before building the rest.
4. Check the states: default, hover, focus-visible, active, disabled, loading, error, empty.
5. Run the style's quality gates, including its accessibility gates, before shipping.

Style does not lower the accessibility floor. WCAG 2.2 AA, keyboard reachability, visible
focus, and reduced motion apply to brutalism, glass, and neon alike.

## Do not mix styles

Pick one style and commit. Two styles can borrow one token: a brutalist layout with a Swiss
type scale is a design decision you can defend. Three styles, each half applied, is slop.

When the user asks for a hybrid, name which style owns layout, which owns type, and which owns
color, then apply each in its own lane.

## Anti-patterns

- Style as costume: the surface looks like the style, the workflow still looks like a template.
- Applying a style to a product whose task contradicts it.
- Copying a reference product's palette without its density, scale, or spacing.
- Using a style's signature gimmick (glass blur, offset shadow, dot grid) without the
  supporting system that makes it read correctly.
- Trading contrast for the style's mood.
- Declaring a style in the code comment and shipping the default UI.

## Quality gates

- [ ] The style fits the product task, not only the brief wording.
- [ ] One style owns the whole surface.
- [ ] Tokens exist before components, and components consume only semantic tokens.
- [ ] Every style specific signature is present, not only its mood.
- [ ] Text contrast is checked in every state, including over textured or translucent surfaces.
- [ ] Keyboard reachability, visible focus, and reduced motion are respected.
- [ ] The result is not a screenshot of a reference product with the content swapped.

## Refs

- https://github.com/sickn33/agentic-awesome-skills
- https://github.com/bergside/awesome-design-skills
- https://designforai.dev/styles
- https://www.nngroup.com/articles/neobrutalism/
