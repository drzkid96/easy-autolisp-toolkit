# EASYEDIT

**GEOMETRY EDITING**

EASYEDIT covers the linework repairs and block chores that come up when drawings arrive messy: polylines that need breaking at corners or joining across gaps, lines to divide, and blocks to build cleanly on layer 0.

36 commands. Type `EASYEDIT` (or `EASYED`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYEDIT.lsp](../lisp/EASYEDIT.lsp) or the [EASYEDIT package](../packages/EASYEDIT.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Break and join commands work on LINE, ARC and LWPOLYLINE objects. Old-style heavy polylines are rejected or skipped; use CONVERTPOLY or EXPLODE first.
- Several commands have an inline settings gate: type S at the first prompt.
- Each command runs as one undo step where practical. Try new commands on a copy of the drawing first.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### BREAK

#### BRKALL  (BRKA, BREAKALL)

![BRKALL: Break at intersections](images/BRKALL.gif)

**Break at intersections.** Breaks lines, arcs and polylines wherever they cross another object in the same selection, in one pass.

Use it to:

- Split crossing linework so each piece can be trimmed or deleted on its own.
- Prepare a street network so every block edge is its own piece.
- Cut gridlines at every crossing for a quick takeoff.

#### BRKSPINE  (BRKSPN)

![BRKSPINE: Break at intersections, keep longest](images/BRKSPINE.gif)

**Break at intersections, keep longest.** Like BRKALL, but the longest object in the selection is never broken. It still cuts everything that crosses it.

Use it to:

- Cut every cross street at a main baseline while the baseline stays whole.
- Trim branches to a centerline without breaking the centerline.
- Break hatch boundaries at a property line that must stay one piece.

#### BAC

![BAC: Break polylines at tight corners](images/BAC.gif)

**Break polylines at tight corners.** Splits polylines at vertices that form a tight corner of 91 degrees or less. Smooth joins stay intact.

Use it to:

- Split an outline into its separate straight edges to dimension or offset each side.
- Separate the sides of a building footprint.
- Break a curb line at its sharp corners only.

#### BRKATANGLES  (BRKANG, BREAKATANGLES)

![BRKATANGLES: Break at corners, set angle](images/BRKATANGLES.gif)

**Break at corners, set angle.** Like BAC with an adjustable cutoff angle, 150 degrees by default. Type S to change it.

Use it to:

- Break at gentler bends than BAC catches.
- Split a road edge where it changes direction noticeably.
- Tune the cutoff to the drawing at hand.

#### CURVEBREAK  (CRVBRK)

![CURVEBREAK: Break at straight-curve changes](images/CURVEBREAK.gif)

**Break at straight-curve changes.** Splits polylines where a straight run meets a curved run.

Use it to:

- Separate the tangents from the curves on an alignment-like polyline.
- Measure straight and curved lengths separately.
- Label curves alone after splitting them off.

#### SUPERBREAK  (SUPBRK)

![SUPERBREAK: Corner break, then intersection break](images/SUPERBREAK.gif)

**Corner break, then intersection break.** Runs BRKATANGLES and then BRKALL on the same selection.

Use it to:

- Clean up a dense tangle in one pass.
- Prepare converted PDF linework for selection by length.
- Split a network at both corners and crossings.

#### PLSPLIT

![PLSPLIT: Split polyline at every vertex](images/PLSPLIT.gif)

**Split polyline at every vertex.** Breaks polylines at every vertex, keeping each piece as a polyline with its arc intact.

Use it to:

- Break a polyline into its segments without losing arcs. EXPLODE turns them into lines and arcs.
- Measure each segment of a run.
- Delete one segment from the middle of a polyline.

#### PLNSPLIT

![PLNSPLIT: Split at isolated vertices](images/PLNSPLIT.gif)

**Split at isolated vertices.** Breaks polylines only at vertices that are farther than a set distance from both neighbors, 40 by default. Type S to change it.

Use it to:

- Split a long polyline into separate runs wherever its vertices are far apart.
- Separate tightly drawn curves from long straight jumps.
- Break traced linework at its long gaps.

### JOIN AND RESHAPE

#### MPJ

![MPJ: Join by touching endpoints](images/MPJ.gif)

**Join by touching endpoints.** Joins any number of separate chains in one selection wherever endpoints touch. Single lines and arcs are converted to polylines.

Use it to:

- Join hundreds of short pieces from a converted PDF into clean polylines in one pick.
- Rebuild curb lines that arrived as separate lines and arcs.
- Make closed outlines for hatching from loose edges.

#### MPJC

![MPJC: Join, keep sharp corners](images/MPJC.gif)

**Join, keep sharp corners.** Like MPJ, but only joins through a junction when the angle is 150 degrees or flatter, so sharp corners stay separate.

Use it to:

- Join smooth runs while keeping each side of an outline separate.
- Rebuild a road edge but keep the corners at driveways.
- Join curves and tangents without wrapping around corners.

#### JOINRIGHTANGLES  (JRA)

![JOINRIGHTANGLES: Join at right-angle corners](images/JOINRIGHTANGLES.gif)

**Join at right-angle corners.** Joins open polylines whose ends meet at 90 degrees, within a tolerance of 5 degrees by default. Type S to change it.

Use it to:

- Rebuild rectangular outlines drawn as separate pieces.
- Join the sides of stalls or building edges.
- Close frames for BOXVIEW.

#### MPM

![MPM: Lines and arcs to polylines](images/MPM.gif)

**Lines and arcs to polylines.** Converts selected lines and arcs to polylines without joining them.

Use it to:

- Convert lines and arcs so they can take a width.
- Prepare loose linework for polyline-only commands.
- Standardize a drawing to polylines.

#### SHARPCORNERS  (SHCRN)

![SHARPCORNERS: Remove small fillets](images/SHARPCORNERS.gif)

**Remove small fillets.** Replaces small curved corners between straight runs with a sharp corner. Type S to set the radius limits.

Use it to:

- Remove small fillets from building outlines or parcel lines.
- Square corners before dimensioning.
- Clean traced outlines with tiny rounded corners.

#### CURVETOSTRAIGHT  (CR2S)

![CURVETOSTRAIGHT: Straighten one curved segment](images/CURVETOSTRAIGHT.gif)

**Straighten one curved segment.** Straightens the curved segment of a polyline nearest the point you pick.

Use it to:

- Remove an accidental arc from a polyline.
- Flatten one bulge without redrawing the line.
- Fix a segment that was filleted by mistake.

#### NEWLENGTH

![NEWLENGTH: Resize straight polylines](images/NEWLENGTH.gif)

**Resize straight polylines.** Changes the length of straight two-point polylines, keeping each one's midpoint in place.

Use it to:

- Set many short lines to one standard length at once.
- Make every stall line the same length.
- Shorten crossing ticks evenly from both ends.

#### PLDIVIDE  (PDIV)

![PLDIVIDE: Divide a polyline into equal parts](images/PLDIVIDE.gif)

**Divide a polyline into equal parts.** Divides a straight two-point polyline into a number of equal pieces as real geometry.

Use it to:

- Divide a run into equal pieces. Native DIVIDE only places points.
- Split a crosswalk width into equal bars.
- Divide a frontage into equal lots.

#### CHORD

![CHORD: Replace polylines with chords](images/CHORD.gif)

**Replace polylines with chords.** Replaces each selected open polyline with a straight polyline from its start to its end.

Use it to:

- Replace wandering traced lines with straight chords.
- Measure the straight distance between two ends.
- Simplify sketch lines into clean straight edges.

#### MIDPOINTCONNECT  (MDPC)

![MIDPOINTCONNECT: Polyline through midpoints](images/MIDPOINTCONNECT.gif)

**Polyline through midpoints.** Draws one polyline through the midpoints of selected two-point polylines, ordered left to right.

Use it to:

- Draw a centerline through a row of stall lines.
- Connect the middles of crossing ticks.
- Find the centerline between paired segments.

#### RNDCAP  (CAP)

![RNDCAP: Round cap between two ends](images/RNDCAP.gif)

**Round cap between two ends.** Joins the open ends of two lines or polylines with a tangent half-circle and makes one polyline.

Use it to:

- Close the end of an island or median nose with a round cap.
- Round the end of a path or slot.
- Join two parallel edges into a closed shape.

### OFFSET AND OUTLINE

#### TWINOFFSET  (TWOFF)

![TWINOFFSET: Parallel lines along a baseline](images/TWINOFFSET.gif)

**Parallel lines along a baseline.** Draws lines parallel to a picked baseline, on one or both sides. Pre-selected lines are offset at once.

Use it to:

- Draw both edges of a path or median from its centerline.
- Offset many lines to both sides in one step.
- Lay out a buffer on each side of a line.

#### BOXBOUND

![BOXBOUND: Offset box around a selection](images/BOXBOUND.gif)

**Offset box around a selection.** Draws a rectangle around a selection, offset outward by a set distance.

Use it to:

- Draw a frame or clip boundary around a group with a set clearance.
- Make a viewport outline around a detail.
- Box an area for a callout cloud or match line.

#### BOXBOUNDCFG

![BOXBOUNDCFG: BOXBOUND settings](images/BOXBOUNDCFG.gif)

**BOXBOUND settings.** Sets the box alignment (current UCS or World) and the default offset for BOXBOUND.

Use it to:

- Set your usual clearance once.
- Align boxes to a rotated UCS.
- Switch back to World alignment.

#### VP2PL

![VP2PL: Viewport boundary to polyline](images/VP2PL.gif)

**Viewport boundary to polyline.** Traces a selected viewport, rectangular or clipped, as a closed polyline, and can copy it into model space.

Use it to:

- See exactly what a sheet covers in model space.
- Draw match lines from viewport edges.
- Make a key map of every sheet.

#### COPYINPLACE  (CIP)

![COPYINPLACE: Copy in place to current layer](images/COPYINPLACE.gif)

**Copy in place to current layer.** Copies the selection in place, puts the copies on the current layer and brings them to the front.

Use it to:

- Start a proposed layer from existing linework.
- Trace an xref's geometry onto your own layer after binding a copy.
- Make a working copy before editing the original.

#### PLOUTLINE  (PLO)

![PLOUTLINE: Outline wide polylines](images/PLOUTLINE.gif)

**Outline wide polylines.** Turns wide polylines into closed outlines at their full width. Arcs stay arcs. An open polyline gets one closed outline with square end caps, and a closed one gets an outer and an inner outline. The width used is the widest on the polyline, and the outlines go on the original's layer. Objects can be pre-selected.

Use it to:

- Turn wide stop bars, crosswalk bars or thick lane lines into outlines you can hatch or color.
- Prepare wide polylines for software that ignores polyline width.
- Get the true edges of a wide path to dimension or offset from.

#### PLOUTLINECFG

![PLOUTLINECFG: PLOUTLINE settings](images/PLOUTLINECFG.gif)

**PLOUTLINE settings.** Sets whether PLOUTLINE keeps the original wide polylines or erases them after outlining. Keep is the default.

Use it to:

- Keep the originals while you check the outlines.
- Switch to Erase once you trust the result.
- Set it once per session to match how you work.

### BLOCKS

#### BLKZERO  (B0)

![BLKZERO: Block on layer 0, ByBlock color](images/BLKZERO.gif)

**Block on layer 0, ByBlock color.** Makes a block from the selection on layer 0, with every object inside set to ByBlock color. Pick the base point, or type N to name the block first.

Use it to:

- Make symbol blocks that take the color of the layer they are inserted on.
- Turn a drawn sign or tree into a clean reusable block.
- Build a library of office symbols that follow layer standards.

#### EZBLKZERO  (EZBZ)

![EZBLKZERO: BLKZERO with an automatic base point](images/EZBLKZERO.gif)

**BLKZERO with an automatic base point.** Same as BLKZERO with the base point chosen for you: a main circle's center, an outer corner, or the center snapped to the geometry.

Use it to:

- Create many symbol blocks quickly when an automatic base point is good enough.
- Block round symbols with their center as the base point.
- Speed through a sheet of symbols.

#### BN0

![BN0: Block on layer 0, keep colors](images/BN0.gif)

**Block on layer 0, keep colors.** Like BLKZERO, but the objects keep their own layers and colors inside the block.

Use it to:

- Make a block that keeps its colors, such as a logo or a detail.
- Group a multi-layer detail as one block.
- Block a legend item that must look the same everywhere.

#### DYNROTBLOCK  (DRB)

![DYNROTBLOCK: Block with a rotation grip](images/DYNROTBLOCK.gif)

**Block with a rotation grip.** Makes a named block with a rotation parameter, so every insert has a rotation grip.

Use it to:

- Make arrows or signs that can be turned with a grip after insertion.
- Build rotatable symbols without the Block Editor.
- Let others turn your symbols without the ROTATE command.

#### COLBBB  (BBB)

![COLBBB: Block contents to ByBlock color](images/COLBBB.gif)

**Block contents to ByBlock color.** Sets everything inside a selected block's definition to ByBlock color. Every insert updates.

Use it to:

- Fix a block whose colors ignore the layer it sits on.
- Clean up supplier blocks to follow your layers.
- Make old symbols plot by layer.

#### CB

![CB: Copy a block as a new definition](images/CB.gif)

**Copy a block as a new definition.** Copies a selected block insert under a new block name, so the copy can be edited without changing the other inserts.

Use it to:

- Make one insert different without changing the others.
- Start a variant of a detail from an existing block.
- Edit a copy safely while the original stays put.

#### RB

![RB: Rename one block reference](images/RB.gif)

**Rename one block reference.** Gives a selected block insert its own new definition in place, without copying.

Use it to:

- Give one insert its own definition without copying or moving it.
- Separate one insert from the rest before editing it.
- Rename an insert to a project-specific name.

#### BLKXP

![BLKXP: Explode blocks to fills and lines](images/BLKXP.gif)

**Explode blocks to fills and lines.** Explodes blocks and nested blocks, deletes outline curves, and converts hatches to solid fill.

Use it to:

- Turn a supplier block into plain solid fills.
- Prepare symbols for a graphic or rendering export.
- Flatten nested blocks that other software cannot read.

#### BLKMRG  (BMRG)

![BLKMRG: Merge block references into one block](images/BLKMRG.gif)

**Merge block references into one block.** Combines two or more block references into one new block without moving anything. The new block's base point is the insertion point of the leftmost reference, and it is inserted on the current layer. Copy mode keeps the original references and Replace mode uses them up. Type C or R at the first prompt to switch.

Use it to:

- Combine a sign and its post, or a bench and its pad, into one block.
- Group a furniture or fixture layout so it can be copied as one object.
- Turn a set of symbols into a single legend block.

#### BLOCKCAPS  (BCAPS)

![BLOCKCAPS: Block names in capitals](images/BLOCKCAPS.gif)

**Block names in capitals.** Changes every block name in the drawing to capitals in one step, with no selection. Xrefs, layouts and unnamed blocks are skipped, and a name that would clash with an existing block is left as it was.

Use it to:

- Make block names consistent before sharing a library.
- Match an office standard that uses capital names.
- Clean up names after inserting blocks from many sources.

## EXAMPLES

### BREAK CROSSING LINEWORK INTO PIECES

1. Type BRKALL.
2. Select the lines and polylines that cross each other, then press Enter.
3. Each object is now split at every crossing, ready to trim or delete.

### MAKE A CLEAN SYMBOL BLOCK

1. Draw the symbol.
2. Type BLKZERO and select it.
3. Pick the base point, or type N to name the block first. The block is on layer 0 with ByBlock color, so it takes the color of the layer you insert it on.

### JOIN MANY SHORT SEGMENTS

1. Type MPJ.
2. Select everything. Chains whose ends touch become one polyline each.

## GOOD USES

- Break crossing linework at every intersection so each piece can be trimmed or deleted.
- Split an outline at its corners into separate edges.
- Join hundreds of short segments into clean polylines in one pick.
- Build a symbol as a block on layer 0 with ByBlock color in two clicks.
- Explode a supplier block down to solid fills and lines only.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
