# Changelog

User-facing changes of [Kovadlo](https://kovadlo.pro), by published version. The history starts with 1.60.9; a version number can skip ahead when several updates go live together.

## [1.76.3] - 2026-12-31

**Sketch**

- Project: a double-click on an edge takes the whole closed loop it belongs to, for example the inner edge of the walls of an open box, ready for a lid. A single click still takes one edge. The hint beside the pointer says so, and long hints there now wrap onto several lines.
- Offset works on projected edges that lie above each other. Before, a second click on the same place also projected the edge of the box's floor under the rim; the two showed as one line, and Offset then took a single line or said the distance did not fit. Project no longer adds an edge that shows as a curve already projected, and Offset copes with sketches that have such doubles.
- Offset starts with the curves you selected before it when they form one outline: only the side is left to click.
- An offset of projected edges stays on its side when the model is resized. Before, when an edge moved further than the offset distance, the copy could jump to the other side of it without a message: a lid drawn 2 mm clear of the walls ended up overlapping one. **Saved models change:** a model that shows such a jump opens with the offset back on its side, unless its sketch was edited after the jump; other models stay as they were.
- An offset of an outline with rounded corners follows a box made much longer, wider or smaller. Before, the sketch failed with a message about too many constraints.
- Offset works on an outline whose side is made of several edges on one straight line, for example the outline of two boxes standing side by side. The copy of such a side is one line. Before, the sketch showed an error. An inward offset is also no longer refused when such a side ends in an edge shorter than the offset distance. An offset saved with that error keeps it: delete the copy and offset the outline again.

## [1.75.53] - 2026-12-30

**Modeling**

- Copies of a "Through all" hole now go on to the far side of the part, also when a circular pattern or a mirror turns them. Before, a turned copy could stop inside the part. This holds for simple, counterbored and countersunk holes. **Saved models change:** a model with copies that stopped inside the part opens with those copies going through; other holes and copies stay as they were.
- A shell that lost one of its open faces and still has others can be repaired with one button: "Forget lost faces" beside the message drops the missing ones and keeps the rest. Nothing changes until you press OK.
- When the face a hole feature was on no longer exists, a click on another flat face moves all its holes there with their positions and sizes. Before, every hole had to be removed from the list first.
- The face an extrude "To object" runs to now has a dashed outline, so it cannot be taken for the face being pulled on a body of any colour.

**Projects and sync**

- A change made just before leaving a project is no longer lost when the project was also changed in another tab or on another device. The project stays open and asks which version to keep. Before, your change disappeared without a message.
- When a project was changed on two devices or in two tabs, the buttons that choose a version now wait while a tool, a sketch or a dialog is open, and say so. Before, "Keep both", "Take theirs" and "Load their version" dropped what you had open.
- A device that was away for more than 90 days can no longer mistake a project that was deleted and made again for the one it knew: it downloads the new version, or asks which one to keep when it has changes of its own.
- Projects that arrive from another device while the Projects page is open no longer push the cards aside. A "Show new" button beside the sorting puts them in.

**Interface**

- Controls stay where they are when data arrives, so a click made at that moment is not lost. In Settings, the account and the error reports are now at the end of the page. In the command menu (Ctrl+K), the actions appear together with the recent projects.
- The message about a project changed in another tab or on another device is now a card over the bottom of the model instead of a bar that pushed the whole workspace down.
- In the export window, a warning about the size or an error takes the place of the hint under the quality, and the window keeps its height.

## [1.75.47] - 2026-12-30

**Modeling**

- A chamfer of an edge that ends where two fillets meet now builds at either end of the edge, and with such fillets at both ends. Before, most distances failed, depending on how the edge had been drawn. When the distance is too large, the largest one that works is usually offered.
- A chamfer between two large fillets now also builds in a body with hundreds of faces, such as a plate with many holes.
- A chamfer beside fillets no longer fails because it is small for the size of the part, or because it runs round the part to the other end of the same fillet.
- Joining a ring (a circle revolved by 360 degrees) to the body extruded from the same circle no longer hangs for minutes with some sizes: it builds in about a second.
- Revolving a sketch with several profiles by 360 degrees as a cut no longer fails because one of the rings does not touch the body at all.
- Joining a sketch to more than a hundred separate bodies at once, such as a pattern of lettering, takes about half a minute instead of more than two.
- A sketch with hundreds of holes, one of them touching the rim or almost touching it, now builds in a few seconds. Before, the calculation ran out of memory.
- Holes of a sketch that cross each other are now cut in seconds. Before, a row of 60 overlapping circles took 40 seconds, and longer ones ran out of time. Patterns of 37 to 60 plain round holes turned by a fraction of a degree each, which were refused, now build in about half a minute or longer.
- The volume shown for a body cut by a ring-shaped wall is now exact where a flat face crosses the ring. Before, it could be a few hundredths of a percent off, although the body itself was right.
- Revolving a circle by 360 degrees through the body extruded from the same circle no longer fails in some rare positions.
- Joining, cutting or intersecting bodies that lie a tiny fraction of a millimetre off each other fails less often.

**Projects and sync**

- A change the browser could not store, for example because its storage was full, is no longer lost when a version from another device arrives. Kovadlo tries to save it again by itself, asks which version to keep if both changed, and the browser warns before you close the page.

**Interface**

- The hint of a toolbar or sidebar button no longer stays on the screen after the pointer has passed quickly over the button.
- In a narrow window a message no longer covers Cancel and OK of the open panel.

## [1.75.39] - 2026-12-29

**Modeling**

- A revolve of the circle a body was extruded from now cuts, joins or intersects that body correctly. Before, the body could stay whole or disappear without an error. In the rare cases that still cannot be built, the revolve says so.
- A ring-shaped cavity inside a body, such as a circle revolved by 360 degrees as a cut, is now in the exported STL and 3MF files and in the view. Before, the part was exported and printed without its cavity, with no warning. Intersecting with such a ring shows the ring instead of nothing, several rings can be cut at once, and a body with such a cavity can be cut, joined and split further.
- Undo and redo while a tool is open, or opening another tool or a sketch over it, put the pick filter (bodies, faces, edges) back to what you had chosen.
- Editing an extrude of a face no longer switches it between Join and Cut by itself when the distance changes sign.
- Editing a fillet, chamfer or shell keeps the edges and faces it has when you add another one after a failed calculation, and takes your clicks again after you reopen it from the tree.
- Deleting the feature you are editing closes its panel. Deleting, moving or suppressing another feature meanwhile leaves the panel open with the edges and faces you picked, and OK no longer undoes a rename or Suppress made in the tree.
- A fillet or chamfer that is too large, or a size you only tried, no longer leaves traces in the body: whatever you build next comes out as if it had never been tried.
- A fillet, chamfer or shell that stops the calculation can be repaired by picking other edges or faces, not only by its size.
- OK of a feature opened again right after an undo waits for the restored model, so it no longer drops edges that are about to come back.
- An extrude of faces keeps the faces it pulls while the feature that has them is suppressed. When a face is really gone, the panel says so.
- An extrude of faces "To object" outlines the face it runs to and no longer mixes it up with the faces it pulls.
- A shell whose open face no longer exists can be repaired by clicking another face. Likewise a combine, move, mirror, pattern or hole whose body, feature or sketch point is gone: tick another one.
- A project changed on another device no longer opens anew over what you are doing: an open sketch with a shape half drawn or an SVG drawing being placed, a name being typed in the tree, a tool's panel or a dialog. The new version waits until you finish.

**Keyboard**

- Closing a tool's panel, finishing a sketch or answering a message by keyboard keeps your place: the focus goes back to the button or row the tool was opened from, or to the 3D view. Before, the focus was lost.

**Accounts and sync**

- A project no longer shows "Conflict" with itself when the page was closed or the connection dropped while it uploaded, for example right after "Keep both". Such conflicts from before clear on the next sync, unless the project was edited since. A project changed on two devices still asks which version to keep.
- A project deleted right after such an interrupted upload stays deleted; before, it could come back.
- Deleting a project that shows "Conflict" brings back the version saved on your other device. Before, the project was gone on this device, stayed in your account, and later changes to it never arrived here.
- Signing in to another account while a project was still uploading for the first one no longer removes that project from the device. It stays there, and only you decide whether to upload it to the second account.
- An upload or a delete made for one account is refused when another account has signed in meanwhile, so it can no longer change that account's projects.
- On the projects page, pointing at a project's sync state now explains it; before, only the project's name appeared.
- One project the server cannot give or take right now no longer stops the sync of all the others. One with a newer version in your account keeps the version on this device, shows "Syncing" with an explanation on hover, and arrives as soon as the server answers for it.
- A project saved by a newer Kovadlo with something this version does not know shows "Needs update" instead of "Synced", or instead of being left out without a word. It opens after the update.
- After such an update, a copy that was only on this device is compared with the one in your account instead of being replaced by it.
- "Take theirs" no longer removes your version when the other one has been deleted meanwhile: the project stays on this device.
- Signing out with "Remove projects from this device" keeps projects with changes that could not be uploaded because they wait for an update or were refused.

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
