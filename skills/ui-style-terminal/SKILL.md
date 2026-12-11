---
name: ui-style-terminal
description: >-
  Command line, TUI, and dense expert console: monospace grids, three region layouts, key
  strips, stable flags, and Bloomberg-grade data density. Use for CLIs, developer tools,
  trading and operations consoles, and log viewers.
source: >-
  Grounded in the Command Line Interface Guidelines (clig.dev), the monospace TUI design
  standard, and Bloomberg Terminal UX practice. Changes: house structure.
---

# UI Style: Terminal

## Mental model

A terminal interface is a machine surface, not a page. It is dense, monospaced, keyboard
first, and it must stay stable while the data under it changes. Every pixel is a cell, so
layout is arithmetic.

Two variants: a command line program, and a full screen console for experts.

## Foundations

| Token | Value | Rule |
|---|---|---|
| Page | #0C0C0C | Ground |
| Text | #33FF33 | Default foreground |
| Dim | #1F7A1F | Secondary and inactive |
| Error | #FF5555 | Failures only |
| Warn | #FFD75F | Warnings only |
| Accent | #00FFFF | Selection and focus |
| Surface | #1A1A1A | Panel ground |
| Border | 1px #333333 | Cell and panel rules |
| Type | JetBrains Mono or similar | 15px, line-height 1.2 |
| Measure | 88ch | Wrapping width |
| Selection | #094771 | Row selection |

## Command line rules

From the CLI guidelines:

- Exit 0 on success, and a mapped non-zero code per failure class.
- Data goes to stdout, messages go to stderr.
- Help is concise by default, with `-h`/`--help` and `help <subcommand>`.
- Examples come before flags in the help output.
- Standard flag names: `-a/--all`, `-d/--debug`, `-f/--force`, `--json`, `-n/--dry-run`,
  `-o/--output`, `-q/--quiet`, `-v/--version`.
- Honor `--no-color`, the `NO_COLOR` environment variable, and `TERM=dumb`.
- Prompt only when stdin is a TTY. Provide `--no-input` so scripts fail instead of hanging.
- Read secrets from files, never from flags or environment variables that leak into process
  lists.
- Config precedence: flags, then environment, then project, then user, then system. Use XDG
  base directories.
- Ctrl-C exits immediately, with a short cleanup timeout.
- No catch-all subcommand, no ambiguous abbreviations, no silent defaults that surprise.
- Provide `--plain` or `--json` so scripts get stable output.

## TUI layout

- The character cell is the atomic unit. Spacing uses 0, 1, 2, 3, 4, 6, or 8 cells only.
- Three regions: A navigation, 8 to 20 columns, collapsible; B content, always visible; C
  context, optional.
- A footer key strip of 1 to 2 rows shows every key valid in the current context.
- Minimum size 80x24, target 120x40. Breakpoints at 40-79, 80-119, 120-159, and 160+.
- Function keys need non-function equivalents. Single letter bindings are case insensitive,
  except `g` and `G` for top and bottom.
- Re-render within 100ms of a resize.

## Dense console

| Rule | Value | Why |
|---|---|---|
| Padding | 2-4px | Maximum data per screen |
| Base text | 12px | Legible at density |
| Numerals | Tabular or mono | Columns align vertically |
| Cell border | 1px #333333 light, #E0E0E0 dark | Structure without chrome |
| Hover | #094771 on #1E1E1E | Selection is visible |
| Chrome | None | No decorative frames, no gradients |

Command center variant: canvas #030A16, panels rgba(13,27,42,.8) with a 1px #1C355E border,
a 300px / 1fr / 300px grid, 90% calm blue-grey, and amber or red reserved for alerts.

Bloomberg practice, from their own account: the Terminal hides complexity behind thousands of
functions; the font was redrawn as TrueType by Matthew Carter with finance specific fraction
glyphs; the legacy four panel maximum layout gave way to resizable, tabbed panels; changes
ship incrementally over weeks, because even a font change once produced thousands of
complaints. Take the lesson: dense consoles change carefully, never in one release.

## Components

| Component | Rule |
|---|---|
| Panel | Header row with a key hint, then a body, then a key strip |
| Table | Fixed columns, right aligned numbers, tabular figures |
| Sparkline | One row, monospace characters, no axes |
| Status line | One line, bottom left, always visible |
| Command bar | One line prompt with a visible cursor |
| Alert | Amber or red, with a count, never color alone |

Motion: 1s block cursor blink, 40ms per typed character, 2px scanline overlay at 0.06 opacity.
All of it is optional. The default for a production tool is no scanlines and no typing
animation.

## Accessibility

- The default green on black is a high contrast pair, but a dim green on black is not. Check
  the dim token against the page.
- Never encode state with color alone. Use the glyph, the text, or the position as well.
- Provide a no-color mode, and detect `TERM=dumb`.
- Provide a light variant for bright rooms, with the same cell structure.
- Respect `NO_COLOR` and `TERM=dumb` in every colored tool.
- Cursor and focus must be visible. A blinking cursor that never stops is a failure, so make
  the blink optional.

## Anti-patterns

- A full screen TUI that only works at one terminal size.
- Box drawing characters mixed with proportional fonts.
- Clearing the screen on every redraw, which loses scrollback.
- Colors used to separate categories without a text label.
- Emoji in a mono grid, where the width is unpredictable.
- Animations in a tool that must run over ssh.

## Checklist

- [ ] Every width is a cell count, and the layout has a defined minimum size.
- [ ] The three regions are present or explicitly dropped.
- [ ] The key strip lists the keys valid right now.
- [ ] Exit codes are mapped and stdout carries data only.
- [ ] `--no-color`, `NO_COLOR`, and `TERM=dumb` are honored.
- [ ] Numbers are tabular and right aligned.
- [ ] The layout survives 80x24 and 200% zoom equivalent.

## Refs

- https://clig.dev/
- https://github.com/coreyt/monospace-design-tui
- https://www.bloomberg.com/company/stories/how-bloomberg-terminal-ux-designers-conceal-complexity/
