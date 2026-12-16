# Changelog

User-facing changes of [Kovadlo](https://kovadlo.pro), by published version. The history starts with 1.60.9; a version number can skip ahead when several updates go live together.

## [1.62.0] - 2026-12-16

- Sketches: the first point of a shape can be placed at typed X and Y coordinates.
- Sketches: pressing D with a line, circle or arc selected opens its dimension, and picking the points of an existing dimension in reverse order edits that dimension.
- Sketches: a constraint that is unavailable says in its tooltip what to select first.
- Sketches: when you change the plane of a sketch, a face created by a later step is refused.
- Letter shortcuts work on Cyrillic keyboard layouts.
- Millimetre units on the canvas follow the interface language.
- A decimal comma is read correctly anywhere in an expression field.
- Extrude shows the area each profile adds, without its holes, and suggests flipping a through-all extrude that reaches no body.
- Editing a shell keeps its open faces when you click another face.
- Construction plane: a clicked face is applied at once.
- History marks the steps that were skipped because an earlier step failed.
- A new default export format in Settings replaces the previously remembered one.
- Clearer wording in modeling panels and hints; hole rows are numbered.

## [1.60.10] - 2026-12-16

- The walkthrough on the website and in this repository now shows how the port cutouts of the case are made: the sketches on the walls and the cuts through them, in twelve steps.
- The MCP example is now a smartphone stand built by Claude Code.
- All screenshots are retaken.

## [1.60.9] - 2026-12-16

First version in the public changelog. Kovadlo today:

- Parametric modeling in the browser: constrained sketches, extrude and revolve, holes, fillets, chamfers, shells, mirrors and patterns, boolean operations on bodies.
- Text and SVG in sketches, for embossed or engraved labels and logos.
- Measurements and section analysis.
- Export to STL and 3MF in millimetres; projects saved as `.kvd` files.
- Projects stored in the browser, with optional free cloud sync between devices.
- An MCP server, so Claude Code and other MCP clients can build models.
- Interface in English, Ukrainian and Russian.
