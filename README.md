# Kovadlo

**CAD for 3D printing. Free in your browser.**

**English** · [Українська](README.uk.md) · [Русский](README.ru.md)

[**Open Kovadlo**](https://kovadlo.pro/app/) · [Website](https://kovadlo.pro) · [Changelog](CHANGELOG.md) · version 1.60.9

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/hero-dark.jpg">
  <img alt="Kovadlo workspace with a Raspberry Pi 5 case and its vented lid" src="screenshots/hero-light.jpg">
</picture>

Kovadlo is a free parametric 3D CAD for hobbyists and makers, beginners included, who design their own parts: enclosures, brackets, holders, knobs, name plates. Sketch with live dimensions, extrude, drill holes, fillet and export STL or 3MF. No install, no account needed.

## From sketch to print

| | |
| --- | --- |
| **1. Sketch.** Sizes show as you draw: type a value and it becomes a dimension. | **2. Extrude.** By a distance, on two sides, through all or up to a face. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-sketch-dark.jpg"><img alt="A constrained sketch with dimensions" src="screenshots/step-sketch-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-extrude-dark.jpg"><img alt="The Extrude panel with the distance field" src="screenshots/step-extrude-light.jpg"></picture> |
| **3. Fillet.** Round or chamfer edges with a live preview. | **4. Shell.** Hollow the solid to the wall thickness you set. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-fillet-dark.jpg"><img alt="The Fillet panel with selected edges" src="screenshots/step-fillet-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-shell-dark.jpg"><img alt="A hollow case with 2 mm walls" src="screenshots/step-shell-light.jpg"></picture> |
| **5. Standoffs and holes.** Red shows what a cut will remove. | **6. Port cutouts.** Sketch the openings and cut through the wall. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-standoffs-dark.jpg"><img alt="Screw holes previewed in red over the standoffs" src="screenshots/step-standoffs-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-dark.jpg"><img alt="The case with cutouts for ports" src="screenshots/step-ports-light.jpg"></picture> |
| **7. Lid.** A second body with vent slots and an engraved label. | **8. Export.** STL or 3MF in millimetres, ready for the slicer. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-lid-dark.jpg"><img alt="The finished case with its lid laid beside it" src="screenshots/step-lid-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-export-dark.jpg"><img alt="The Export dialog with format and quality" src="screenshots/step-export-light.jpg"></picture> |

## Features

- **Sketch tools**: lines, arcs, circles, rectangles, polygons, slots, points; dimensions as you draw.
- **Constraints and projection**: parallel, tangent, equal, concentric, symmetric and more; body edges projected into a sketch.
- **Sketch editing**: trim, extend, 2D fillet, offset, mirror, rectangular and circular patterns.
- **Text and SVG**: emboss or engrave Latin and Cyrillic text; insert an SVG logo or outline.
- **Extrude and revolve**: new body, join, cut or intersect; drag an arrow or type a distance.
- **Holes**: simple, counterbore and countersink, blind or through all.
- **Fillet, chamfer, shell** with live preview.
- **Mirror and patterns** of bodies and features.
- **Bodies**: join, cut, intersect, split, move, rotate and copy.
- **Construction geometry**: offset, angled and middle planes, axes.
- **Measure and section**: distances, angles, areas, volume and mass; section view.
- **Parametric history**: edit, rename, suppress and reorder features, named parameters, undo and redo.

## Getting started

1. Open [kovadlo.pro/app](https://kovadlo.pro/app/) in Chrome or Edge 130+, Firefox 133+ or Safari 18+ (WebGL2). There is nothing to install.
2. Create a project and start a sketch on one of the origin planes.
3. Draw a closed profile, type its sizes and finish the sketch.
4. Extrude the profile into a body, then add holes, fillets or a shell.
5. Export STL or 3MF and open it in your slicer.

Projects are stored in your browser. Save a `.kvd` file to keep a copy, or sign in to sync projects between devices. The interface is available in English, Ukrainian and Russian.

## Model with Claude (MCP)

Kovadlo has an MCP server: Claude Code and other MCP clients build models with the same commands as the interface.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ai-plate-dark.jpg">
  <img alt="A plate with a hole and filleted edges, built by Claude Code" src="screenshots/ai-plate-light.jpg">
</picture>

1. Install Node.js 20 or newer.
2. In the folder where your models should live, run:

   ```bash
   claude mcp add kovadlo -- npx -y "https://kovadlo.pro/mcp/kovadlo-mcp-1.60.9.tgz"
   ```

3. Start Claude Code in that folder, check the server with `/mcp` and ask for a part, for example: *Make a 40 × 20 × 10 mm plate with an 8 mm hole in the middle, fillet the top edges by 1 mm and export it as STL.*

The server reads and writes files only in that folder.

## Terms

Kovadlo is free to use for personal and commercial purposes. Your models and the parts you print from them are yours. It is proprietary software: see [LICENSE](LICENSE). The source code is not public; this repository holds the description and the changelog. Sources of the bundled LGPL libraries are on [kovadlo.pro](https://kovadlo.pro/source/README.txt).

## Feedback

Found a bug or miss a feature? [Open an issue](https://github.com/andrewchuev/kovadlo/issues) or write from the Feedback button on [kovadlo.pro](https://kovadlo.pro).

---

Made by [reslab](https://reslab.pro).
