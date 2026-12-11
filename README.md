# Perler Bead Pattern Designer

https://mrmanmatt.github.io/Bead-Pattern-Designer/

A lightweight, browser-based tool for creating Perler bead (fuse bead) patterns using a virtual pegboard.

## Features

- Built-in 25-colour palette and custom colour picker.
- Round, bead-shaped grid with click-to-place and drag-to-draw.
- Eraser, undo/redo, clear-colour and clear-board tools.
- Select, copy, paste, duplicate, delete and move groups of beads.
- Keyboard and on-screen one-bead nudging.
- Multiple standard pegboards arranged in formations.
- Live bead inventory by colour.
- Design names, PNG export, JSON export/import and print layout.
- Template library: load ready-made patterns listed in the repository's `templates/manifest.json`.

## Template library

Templates live in the repository's `templates/` folder. The app reads `templates/manifest.json`. Each manifest entry has an `id`, `name`, `file` and optional `description`.

Each template JSON contains `name`, `boardSize`, `boardCols`, `boardRows`, a `legend` mapping single-character codes to hex colours (`.` represents an empty bead), and `rows` containing one string per grid row.

To add a template, add its JSON file to `templates/` and add an entry to `manifest.json`. The app fetches the manifest and selected template from the same GitHub Pages site. An internet connection is required for the template library; editing and exporting remain client-side.

### Included templates

- **Carl** — a photo-converted character design on 2 × 2 standard pegboards. Bead colours and positions are approximate and can be refined in the editor.

### Previously included template

- **Xmas Tree** — a 58 × 29 design spanning two standard 29 × 29 pegboards side by side. Its editable bead layout was extracted from the supplied pattern image and stored as `templates/xmas-tree.json`.

## Getting Started

1. Open the [GitHub Pages app](https://mrmanmatt.github.io/Bead-Pattern-Designer/).
2. Draw your own pattern or choose a design from **Template library** and select **Load selected template**.
3. Edit the pattern and use the live inventory to check bead quantities.
4. Export the finished design as PNG or JSON, or print it.

## Technical Details

| Component | Implementation |
|---|---|
| Frontend | HTML5, CSS3 and vanilla JavaScript |
| Drawing engine | HTML5 Canvas |
| Pattern storage | JSON and compact template row strings |
| Image export | Canvas PNG export |
| Dependencies | None |

## Data and Privacy

Pattern editing happens locally in the browser. Designs are not uploaded by the editor. The template library makes read-only requests to the repository's public GitHub Pages files to retrieve the manifest and selected template. Imported and edited patterns remain in the browser unless the user explicitly exports them.

---
Created to make designing and recreating Perler bead projects easier.