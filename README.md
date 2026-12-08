# Perler Bead Pattern Designer

https://mrmanmatt.github.io/Bead-Pattern-Designer/

A lightweight, browser-based tool for creating Perler bead (fuse bead) patterns using a virtual pegboard.

The application provides a simple visual editor where users can select colours, draw directly onto a bead-shaped grid, edit their designs and export finished patterns for use when building physical Perler bead projects.

Designed to be easy to use on both desktop and mobile devices, with no installation, account or internet connection required.

## Features

### 🎨 Colour Palette
- Built-in palette containing 25 commonly used colours.
- Select colours with a single click.
- Add custom colours using a colour picker.
- Visual indication of the currently selected colour.

### 🧩 Pattern Editor
- Standard 29 × 29 pegboard layout.
- Individual beads represented as circular shapes rather than square pixels.
- Click individual positions to place beads.
- Click and drag to draw continuously across the board.
- Dedicated eraser tool for removing individual beads.
- Visual bead spacing to make patterns easier to follow when recreating them physically.

### ✏️ Editing Tools
- Undo previous actions.
- Redo undone actions.
- Clear all beads of the currently selected colour.
- Clear the entire board.
- Zoom in and out.
- Reset zoom to the default view.

### 📐 Board Settings
Available board sizes:
- 14 × 14
- 29 × 29 (standard)
- 30 × 30
- 48 × 48

Changing board size resets the current design after confirmation.

### 📤 Export and Import
- **PNG Export:** Generate a high-resolution image of the completed pattern, including bead positions and numbering guides.
- **JSON Export:** Save the complete pattern, including board size, palette and bead placement.
- **JSON Import:** Reload previously saved patterns and continue editing.
- **Print:** Generate a print-friendly version of the finished pattern.

## Getting Started

No installation or build process is required.

1. Download or clone this repository.
2. Open `perler_bead_pattern_designer.html` in a modern web browser.
3. Select a colour from the palette.
4. Click or drag across the board to place beads.
5. Use the editing tools to refine your design.
6. Export your finished pattern as a PNG or save it as JSON.

## Hosting on GitHub Pages

The application is entirely client-side and can be hosted directly using GitHub Pages.

1. Upload `perler_bead_pattern_designer.html` to the repository.
2. Optionally rename the file to `index.html` for easier access.
3. Open repository **Settings → Pages**.
4. Select the deployment branch and root folder.
5. Save the settings.

The application will then be accessible through the repository's GitHub Pages URL.

## Technical Details

| Component | Implementation |
|---|---|
| Frontend | HTML5 |
| Styling | CSS3 |
| Application logic | Vanilla JavaScript |
| Drawing engine | HTML5 Canvas |
| Pattern storage | JSON |
| Image export | Canvas PNG export |
| Dependencies | None |
| Internet connection | Not required |

### Design Principles

- **Local-first:** All pattern creation and editing happens within the browser.
- **No external dependencies:** No frameworks, libraries or third-party services are required.
- **Portable:** The application is contained within a single HTML file.
- **Simple workflow:** Designed around the physical process of recreating a bead pattern.
- **Cross-device:** Responsive layout supports desktop, tablet and mobile browsers.

## Data and Privacy

The application does not require an account or transmit pattern data to an external service.

Patterns remain within the browser session unless explicitly exported by the user.

JSON exports allow designs to be backed up, transferred between devices and reopened for further editing.

## Future Development Ideas

Potential enhancements for future releases:

- Automatic colour inventory showing the number of beads required for each colour.
- Support for different Perler bead colour ranges and manufacturer palettes.
- Custom board dimensions.
- Pattern resizing and cropping.
- Copy, paste and fill tools.
- Grid coordinates and improved row/column references.
- Colour replacement across an entire pattern.
- Export options optimised for printing.
- Improved pattern statistics and bead counts.

## Project Status

**Current version:** Initial release

A functional, lightweight pattern creation tool intended for personal use and further development.

---

Created to make designing and recreating Perler bead projects easier.
