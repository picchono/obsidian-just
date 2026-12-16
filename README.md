# just

A quiet, calm Obsidian theme, written from scratch on Obsidian's own variables, with about 230 options through the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin.

![just, light and dark](screenshot.png)

## What it looks like

- Warm off-white page in light mode, soft grey in dark mode; muted interface, the text in front.
- Title bar (the breadcrumb above the note) shown only on hover.
- Tags as small outlined pills; done tasks are ticked, not struck through.
- Tables with light lines and no outer border.
- In dark mode, images are slightly dimmed (full brightness on hover) and PDFs are inverted.
- Light and dark modes are both supported.

The look and the range of options are inspired by [Minimal](https://github.com/kepano/obsidian-minimal) by Stephan Ango. No code is taken from it.

## Install

In Obsidian: **Settings → Appearance → Themes → Manage**, search for **just**, then **Install and use**.

By hand: copy `manifest.json` and `theme.css` into `<your vault>/.obsidian/themes/just/`, then pick **just** in **Settings → Appearance**.

## Options

The theme needs no plugin: what you see without one is the default look. To change it, install **Style Settings**, then open **Settings → Style Settings → just**. Sections:

- **Colours**: interface, text, accent, the eight-colour extended palette — each with a light and a dark value.
- **Text and headings**: fonts, sizes, weights; for each heading level, colour, small caps, italics, and an optional line underneath; margin labels H1–H6.
- **Titles**: title bar on hover, always or never; inline title.
- **Window and frame**: rounded frame, frame colours, transparent panels.
- **Side panels, ribbon and status bar**: auto-hiding panels and status bar, six panel-tab styles, vault name on top.
- **Note tabs**: four tab styles, stacked-tab spines.
- **Lists and tasks, links, tags, blockquotes, callouts.**
- **Code**: size, scrolling, ten syntax colours.
- **Tables**: lines, stripes, row numbers, aligned digits, centring, no wrapping, row highlight, full width.
- **Embeds, images** (grid, dimming in dark mode), **properties, Bases** (card view), **graph, Canvas, PDFs, progress bars**.
- **Editor margin and active line, icons, advanced** (animation speed, hidden Markdown syntax…).

Every on/off option is also a command, so it can be given a hotkey.

### New in 1.1

All off by default; switch them on in Style Settings, or per note with `cssclasses`.

- **Task states** (`just-task-states`): own marks for `[-]` cancelled, `[>]` rescheduled, `[<]` scheduled, `[/]` in progress, `[!]` important, `[?]` question, `[*]` star.
- **Prose**: balanced lines with no single word left on the last line (`just-text-pretty`), hyphenation (`just-hyphens`, following the language Obsidian declares), quiet footnotes (`just-footnotes`).
- **Image captions** from the alt text (`just-captions`): `![A caption](image.png)` or `![[image.png|A caption]]`.
- **A quieter screen**: tab bar hidden when only one tab is open, a Focus switch that hides sidebars, ribbon, title bar and status bar, Markdown symbols faded rather than hidden.
- **Colour schemes**: Paper (default), Sumi and washi, Grey, and Flexoki (the palette by Steph Ango).
- **Highlight styles**: filled, marker, underline or coloured text, for plain and coloured highlights (`==🔴text==`).
- **Presets**: ready-made settings in [`presets/`](presets/).

### Per-note classes

Every class starting with `just-` also works in a note's `cssclasses` property, to apply it to that note only. For example:

```yaml
---
cssclasses:
  - just-row-lines
  - img-grid
---
```

`img-grid` places consecutive images side by side.

Minimal's class names work too: `wide`, `max`, `table-lines`, `row-lines`, `col-lines`, `row-alt`, `col-alt`, `row-hover`, `table-numbers`, `table-tabular`, `table-center`, `table-nowrap`, `table-wrap`, `table-small`, `table-tiny`, `embed-strict`, `embed-hide-title`, `img-grid`.

### Image filters

Add at the end of an image link, e.g. `![[image.png#invert]]`:

| Filter | Effect |
|---|---|
| `#invert` | Inverted in dark mode (charts, handwriting on white) |
| `#invertW` | Inverted in light mode |
| `#blend` | The image's white background melts into the page |
| `#circle` | Cropped to a circle |
| `#outline` | Thin border |
| `#interface` | Soft shadow, for screenshots |

## Licence

[MIT](LICENSE) © 2026 Pierre Lévy
