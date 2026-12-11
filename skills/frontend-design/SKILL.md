---
name: frontend-design
description: >-
  Distinctive visual design for a new UI or a reshape of an existing one: subject matter,
  art direction, typography, composition, motion, UI writing, and the generic defaults to
  avoid. Use for product pages, app surfaces, dashboards, redesigns, brand expression,
  visual critique, and any UI where appearance changes task comprehension.
source: >-
  Adapted from anthropics/skills frontend-design (Apache-2.0) and the local craft guide.
  Changes: merged the local craft tables with the upstream calibration, process, and writing
  rules, and reformatted to the house structure.
---

# Frontend Design

## Mental model

Design is ordered attention, not decoration. A good interface tells a user what this is, what
matters now, what can be done, and what changed after the action, before they need to think.

Start with product truth: audience expertise, task urgency, content volume, trust level, and
brand voice. Then make a design commitment. "A dense, sober operations console with quiet
color, compact type, and one high-signal status rail" is actionable. "Modern" is not.

Judge every choice on five axes:

| Axis | Low end | High end | Wrong choice cost |
|---|---|---|---|
| Density | spacious | compressed | Scan failure or wasted space |
| Contrast | restrained | emphatic | Weak hierarchy or visual fatigue |
| Ornament | plain | expressive | Generic product or task distraction |
| Motion | still | choreographed | Dead feedback or attention theft |
| Voice | neutral | opinionated | Unmemorable UI or brand mismatch |

Commit to a point on every axis. Mixing unrelated answers creates AI slop: gradient text,
glass cards, bento grids, floating blobs, pill badges, and shadows without product reason.

## Ground the design in the subject matter

If the brief does not identify the product or subject matter, identify it yourself before
designing, and confirm it with the user. The subject's industry, materials, and vernacular are
where distinctive choices come from. A design for a toy for girls aged 8 to 11 is visually
different from a dashboard for financial analysts. Build with the brief's real content, not
placeholder text that has to be replaced later.

The hero is the first thing a viewer sees. Open with the most characteristic thing in the
subject's world, in the form that fits it: a headline, an image, an animation, a live demo, or
an interactive moment. A big number with a small label, supporting stats, and a gradient
accent is the default treatment, so use it only when it is truly the best option.

## Decision frameworks

Choose layout from task shape, not screenshot fashion.

| Task | Best default | Why | Tradeoff |
|---|---|---|---|
| Read and decide | editorial column | Creates reading rhythm | Lower information density |
| Compare records | table or list-detail | Preserves scanning columns | Needs responsive plan |
| Monitor changing state | dashboard with drill-down | Supports overview then evidence | Easy to make decorative |
| Complete a process | single focused flow | Reduces context switching | Less parallel visibility |
| Explore complex objects | sidebar plus workspace | Stable navigation and context | Consumes width |

Use a card when it is a movable, independently actionable unit. Use a section when content
shares a page rhythm. A card around every paragraph hides hierarchy and adds visual noise.

Reserve one primary visual action per task area. A second colored button is valid only when
it advances an equally common, mutually exclusive task. Otherwise use a quiet secondary action.

## Typography craft

Typography creates hierarchy before color does. Define roles, not arbitrary sizes: display,
page title, section heading, body, label, metadata, code, and numeric data.

- Reading measure: 45-75ch for body copy, 35-55ch for dense documentation.
- Body text: 16-18px desktop, 16px minimum mobile, line-height 1.45-1.7.
- Tight display: line-height 0.95-1.1. Headings: 1.1-1.25. Labels: 1.2-1.4.
- Track display type from -0.03em to -0.01em at 32px and above. Track all-caps labels
  from 0.06em to 0.12em. Do not letter-space normal body copy.
- Use 400 or 450 for body, 500 or 600 for interface emphasis, 650-750 for display.
- Use tabular figures for financial, temporal, or column-aligned numbers.

Use one family, or two that are clearly distinct in purpose. A display serif with a neutral
sans body works for editorial products. A grotesk display with a humanist sans body works for
software. One family with optical sizes is usually safer for dense products. Do not use
monospace for body prose; use it for code, identifiers, and values that need alignment.

Default to lines under 80 characters. A serif can run slightly longer and needs slightly more
line-height than a sans. When type is the headline, treat the type as an active part of the
design, not a neutral delivery vehicle.

Avoid these treatments, they are the commonest tells of a generated page:

- Accenting a single word or phrase inside a headline with italic, bold, or a second color.
- All caps for labels.
- Typographic labels stacked above content that does not need them.

## Composition craft

Alignment is a promise. Establish a page grid before styling: typically 4 columns at 320px,
8 at tablet, and 12 at desktop. Use a 16-24px mobile gutter and 32-64px desktop gutter.

Use Gestalt intentionally:

- Proximity groups related controls. Give unrelated groups a larger gap.
- Similarity signals shared behavior. Do not style links, tags, and filters identically.
- Common region lets a background or border establish one conceptual unit.
- Figure-ground gives active content stronger contrast than surrounding chrome.
- Continuity makes alignment guide eye movement through a task.

Negative space is structure. Increase space between sections before adding dividers. A divider
is useful when proximity alone cannot separate dense, adjacent concepts.

Balance visual weight, not symmetrical pixels. Dark, saturated, large, high-contrast, or moving
elements weigh more. Put weight near the intended next action, then remove competitors.

Structural devices like outlines, borders, numbering, eyebrows, dividers, and labels encode
information about the content. Numbered markers (01 / 02 / 03) are only right when the content
really is a sequence, such as a stepped process or a timeline.

## Pattern catalog

Linear-style product UI uses compact hierarchy, restrained surfaces, and strong typography. It
works for expert users because repeated layout lets data, state, and keyboard speed lead. Do
not copy its dark palette; borrow its discipline: visible state, low chrome, clear density.

Stripe-style documentation and checkout surfaces use generous space, explicit sequencing, and
highly legible type. This works when trust and comprehension outrank data density. Do not add
large empty regions to operational screens where users need scan speed.

Apple HIG favors direct manipulation, stable navigation, and clear material hierarchy. Borrow
the principle that controls should feel predictable and content should own the screen. Do not
blindly import platform patterns into a web app with different navigation expectations.

Bloomberg terminal density works because every compact region has a stable purpose, strong
alignment, and trained users. Dense UI without information architecture is merely cramped.

## Signature detail

Every significant surface needs one product-specific detail: a distinctive data treatment,
editorial crop rule, status rail, spatial transition, tactile control, or meaningful texture.
It must clarify product meaning or brand voice. It cannot be a generic gradient, glow, glass
blur, animated mesh, random illustration, fake metric, or decorative floating object.

Example: a logistics app can use route-line motifs to bind dispatch status to map geography.
Example: an archive can use typographic index markers to make chronology legible.

## Motion choreography

Motion explains cause and effect. Use `transform` and `opacity`; avoid animating layout,
filter, large blur, box-shadow, and paint-heavy properties.

- Entrances: 180-280ms, ease-out, 8-16px travel maximum.
- Exits: 120-200ms, ease-in, usually less travel than entry.
- Press feedback: 80-140ms. Hover feedback: 120-180ms.
- Stagger sibling entrances by 20-50ms, cap the total sequence at 300ms.
- Use shared-element thinking: an item opens from its source position, preserving identity.
- Honor `prefers-reduced-motion`; remove travel, retain essential opacity feedback.

Use non-user-triggered motion sparingly. One orchestrated moment, a single page-load sequence
or reveal, lands better than scattered effects. Fade-and-slide-up entrances on every section
plus hover on every card is the generic default and reads as AI-generated. Motion that answers
an action (opening, expanding, confirming) is welcome when it shows what changed.

Motion is wrong when it delays reading, changes layout under the pointer, repeats on scroll, or
exists only to prove the interface is animated.

## The generic-AI tells

Five traits cluster in AI-generated design right now:

1. A warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta
   or warm-clay accent (often near #D97757).
2. A near-black background with a single bright acid-green or vermilion accent.
3. A broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper
   columns.
4. The SaaS card kit: content chopped into identical rounded cards, one border-radius on
   everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each,
   and gradient washes as decoration.
5. Template chrome: a tracked-out all-caps eyebrow label above every heading, meta strings
   joined with middle dots ("A . B . C"), labels built as "WORD - fragment", tinted near-black
   (#0B0B0B or #111) standing in for black, a monospace face for small data labels, and an
   arrow appended to link and button text.

All five are legitimate for some briefs. They are defaults rather than choices, and they show
up regardless of subject. Where the brief pins a visual direction, follow it exactly. Where it
leaves an axis free, do not spend that freedom on one of these defaults.

## Process: plan, review, build, critique

Work in two passes.

Pass 1, plan. Brainstorm a compact design plan from the brief:

- Color: the core base palette as 4 to 6 named hex values.
- Type: the typefaces and their roles.
- Layout: a layout concept in one-sentence prose plus ASCII wireframes, with alignment
  guidance (left, center, justified).
- Principles: the high-level guidance that makes this page unique.

Pass 2, review against the brief. If any part of the plan reads like the default you would
produce for any similar brief, revise it, and say what you changed and why. Only after the
plan is confirmed as specific to this brief do you write the code.

When writing the code, watch selector specificity. It is easy to generate CSS classes that
cancel each other out, especially a type-based selector like `.section` against an
element-based one like `.cta`, which silently drops padding or margin between sections.

## Restraint and self-critique

Spend your boldness in one place. Let one element be the memorable thing, keep everything
around it quiet and disciplined, and cut decoration that does not serve the brief.

Build to a quality floor without announcing it: responsive down to mobile, visible keyboard
focus, reduced motion respected, visually accessible, harmonious color palette. Critique your
own work as you build, taking screenshots when the environment supports it. Before leaving the
house, remove one accessory. Humans have memory and always try something new, so a short note
of what you tried helps later passes.

## UI writing

Words appear in a design for one reason: to make it easier to understand and use. They are
design content, not decoration.

- Write from the end user's perspective. A user manages notifications, not webhook config.
- Use the active voice. A CTA says exactly what happens: "Save changes", not "Submit".
- Keep the same verb through the flow. A button that says "Publish" produces "Published".
- Errors explain what went wrong and how to fix it. They never apologize and never go vague.
- An empty screen is an invitation to act, not a shrug.
- Keep the tone conversational: plain verbs, sentence case, no filler, tone matched to the
  brand and the audience. Let each written element do exactly one job.

## Implementation recipes

Use design tokens. Components consume semantic roles, never one-off values.

```css
:root {
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --text-body: clamp(1rem, 0.95rem + 0.2vw, 1.125rem);
}

.prose {
  max-inline-size: 68ch;
  font-size: var(--text-body);
  line-height: 1.6;
}
```

```tsx
<main className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
  <header className="max-w-3xl space-y-4 py-12">
    <p className="text-sm font-medium tracking-[0.08em] uppercase">Operations</p>
    <h1 className="text-balance text-4xl font-semibold tracking-[-0.02em] sm:text-6xl">
      Dispatch without losing context
    </h1>
  </header>
</main>
```

Use `text-wrap: balance` only for short headings and `text-wrap: pretty` for longer text. Set
`min-width: 0` on grid and flex children that contain long text.

## Failure modes experts catch

- A hero promises a benefit but the product screenshot cannot prove it.
- Every section has equal contrast, so no reading order exists.
- A heading wraps and leaves an orphan word because width and type scale were not tuned together.
- Icons differ in stroke, optical size, or metaphor, making controls feel improvised.
- A hover-only affordance disappears for touch, keyboard, and coarse pointers.
- An empty state is visually polished but fails to explain the first useful action.
- A skeleton shape differs from the loaded content, causing layout shift and false expectation.
- The desktop composition is shrunk rather than reprioritized for small screens.
- "Premium" means low-contrast text and oversized whitespace instead of precise material choices.

## Critique rubric

Reject work when any answer is no:

1. Can a first-time user name the page purpose and the primary action in five seconds?
2. Does every section have a reason for its spacing, contrast, and surface treatment?
3. Does typography alone establish title, task, body, metadata, and control hierarchy?
4. Does one signature detail express this specific product rather than a generic AI aesthetic?
5. Does motion explain state or spatial continuity and respect reduced motion?
6. Does the layout preserve task completion at 320px, 200% zoom, and long translations?
7. Would removing half the shadows, radii, gradients, and pills improve clarity? If yes, remove them.
8. Could this page belong to any generated startup screenshot? If yes, the design is not specific yet.

## Refs

- https://github.com/anthropics/skills/tree/main/skills/frontend-design
- https://www.w3.org/WAI/WCAG22/quickref/
- https://developer.apple.com/design/human-interface-guidelines/
- https://m3.material.io/
- https://www.w3.org/TR/css-text-4/
