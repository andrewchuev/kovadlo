# Changelog

User-facing changes of [Kovadlo](https://kovadlo.pro), by published version. The history starts with 1.60.9; a version number can skip ahead when several updates go live together.

## [1.75.24] - 2026-12-27

**Documentation**

- [User documentation](https://kovadlo.pro/docs/) in English, Ukrainian and Russian: what every tool does and when to choose it, advice on designing for 3D printing, and six step-by-step lessons, from a name tag to an enclosure with a lid.
- The "?" in a tool's panel opens that tool's page. The help menu, the command menu and an empty project link to the documentation too.

**Sketches**

- Drag points, lines, circles, arcs and rectangle sides with Select: the sketch follows its constraints and dimensions. It works with a finger as well.
- A circular pattern is one item: change its count and angle later, or delete it as a whole.
- The sizes of a rectangle keep the names Width and Height after its corners are rounded.
- Dimension labels no longer cover each other when a script or an MCP client sizes a rectangle by its sides: the width is always above it and the height on its right, and several dimensions of one side, or a radius and a diameter of one circle, stand one above another.
- Labels of different dimensions no longer run into each other, however long the number or the parameter name in them: a label in the way moves just far enough. Where a zoomed-out sketch has no room for all of them, the rest are hidden, and a note says how many; zoom in to see them.
- No cut-off ruler numbers beside dimension labels, constraint marks and pattern labels: a number one of them would cover is left out until there is room for it.

**Modeling**

- A mirror or pattern can repeat another mirror or pattern, for example a row of pegs into a grid.
- Split body cuts at an offset from the chosen plane, without a construction plane.
- Revolve: pick profiles by clicking them in the view, with the revolved shape previewed over the model.
- Every modeling tool and Section analysis has a keyboard shortcut, and Shift+R draws a rectangle from its center.
- A tool opened right after another one was cancelled starts on the right bodies.
- Circular patterns of many holes that overlap almost completely, such as 16 holes over 8 degrees or 30 over 8, build in many cases that failed with an error. Where such a pattern still cannot be built, the message says what to change.
- Fillets, chamfers and projected edges stay on an edge that an earlier change, such as another slot, left in place while dividing the faces beside it differently; before, they could move to a neighbouring edge or lose it.
- One mirror or pattern makes up to 1000 copies in all, counting every body or feature it repeats, for example 500 instances of two plain holes. More than that now gives an error at once; before, a pattern of a pattern could run out of memory. A saved project with a larger pattern shows the error until its count is lowered.
- The copies of one mirror or pattern may also have up to 10,000 faces together, or 4,000 when they are joined to the part or cut from it. Before, a pattern of a large body, such as a plate with 500 pegs, or of joined text could run for many minutes or out of memory; now it gives an error at once that says what to change. A saved project over the limit shows this error until the pattern is made smaller.
- A cut or intersect whose shape runs along the walls of a hole, for example a pressed wall of a letter cut out of a plate, no longer fails in some cases saying that the bodies do not touch.
- A cut, join or intersect whose shape runs along a wall of the part, such as a slot drawn along the side of a window, no longer leaves out a piece of the shape without a word. This also holds for several shapes at once and for patterns. Where the right result cannot be built, you now get an error instead of a wrong part.
- A circular pattern of holes turned by small angles, for example 7 holes over 1 degree, no longer leaves thin pieces of the holes behind as extra bodies, and no longer changes the volume of the part a little. Several such patterns that ended in an error now build. Where one cannot be built right, you get an error instead of a wrong part.
- Many patterns of copies a fraction of a degree or a hair apart that ended in an error now build: countersunk holes, large and very small holes, holes far from the axis or in deep plates, extruded circles and joined pegs. Several that took a minute or more to end in an error now build in 10 to 20 seconds.
- A long pattern of nearly coinciding copies that the program works through step by step, such as 28 holes over 14 degrees, is no longer stopped after 90 seconds on a slower computer. You can go on changing the model meanwhile: the program then starts over with the change.
- A chamfer of an edge that runs into two fillets no longer gives a damaged part without a word: its tip is now closed properly, so the volume is right and the exported mesh has no holes there. A chamfer, fillet, shell or taper whose corners cannot be closed now ends in an error instead.
- Rebuilding and measuring a model no longer leaves a little memory behind each time, so a long session does not slowly use more of it.

**Bodies and export**

- Give each body its own color, in its panel or from its row in the model browser.
- Parts with very narrow faces, such as a circular pattern of holes turned by small angles, export to STL and 3MF without holes in the mesh, so a slicer has nothing to repair. The model view no longer misses such faces either, and they can be picked.
- 3MF export keeps the body colors; OrcaSlicer and Bambu Studio give each color its own filament.
- Measure: a button copies a distance, angle, length, radius, diameter, area, volume or mass.

**Projects and settings**

- New project and Open file stay at the top of the projects page while the list loads and when it is empty, so a click made while the page is still loading is not lost. The buttons of the dialog that offers to upload your projects no longer move while the list is read.

**Keyboard**

- Closing a dialog, the command menu or a side panel on a phone returns the keyboard focus to the button or row it was opened from, or to the model view, so Tab continues from there instead of losing its place.
- After you delete a project or a feature, the keyboard focus moves to the one that takes its place, or to New project when the list is empty, so you can go on without the mouse.
- Removing a dimension, a constraint, a circular pattern, a hole or a parameter with the keyboard moves the focus to the next one in the list, or to the previous one after the last, so you can remove several in a row. With none left, or after Remove section, it goes to the model view or the sketch, or to Add parameter. A held Enter removes only one.
- While a dialog, a menu or a list is open, the keys work only in it: Escape closes it and keeps your drawing tool and selection, and a typed letter no longer starts a tool behind it.
- Ctrl+Z pressed right after picking a body's color, Custom… included, always takes the color back; before, it could be ignored while the picker was closing. On a narrow screen undo and redo also work while the side panel of a body or a sketch is open, and the Close button of the model's panel closes it.
- On a phone one Escape closes the sidebar; before, the first one could seem to do nothing. The same on a wide screen: with the focus in the open sidebar, one Escape is enough to close a tool's panel.

**MCP server**

- Body colors, split with an offset, and patterns of patterns are available to Claude Code and other MCP clients.

**Website**

- On narrow phones the pages of the site no longer scroll sideways: the header fits the screen in all three languages.

## [1.62.8] - 2026-12-16

- Sketches: Vertical and Horizontal turn a line onto the axis, keeping its length, instead of collapsing it to a point; a fixed line stays in place.
- Sketches: Fix pins only what the other constraints still leave free.
- Sketches: an angle dimension turns a leaning strip and keeps the lengths of its lines.
- Extrude from a sketch keeps Join when the arrow is turned into the body.
- Mirror and both patterns start on the last join, cut or hole, and skip steps that failed.
- Revolve starts as Join when the project already has a body.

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
