# EASYEDIT

**GEOMETRY EDITING**

EASYEDIT covers the linework repairs and block chores that come up when drawings arrive messy: polylines that need breaking at corners or joining across gaps, lines to divide, and blocks to build cleanly on layer 0.

34 commands. Type `EASYEDIT` (or `EASYED`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYEDIT.lsp](../lisp/EASYEDIT.lsp) or the [EASYEDIT package](../packages/EASYEDIT.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Break and join commands work on LINE, ARC and LWPOLYLINE objects. Old-style heavy polylines are rejected or skipped; use CONVERTPOLY or EXPLODE first.
- Several commands have an inline settings gate: type S at the first prompt.
- Each command runs as one undo step where practical. Try new commands on a copy of the drawing first.

## COMMANDS

### BREAK

| Command | Aliases | What it does |
|---|---|---|
| **BRKALL** | BRKA, BREAKALL | Breaks lines, arcs and polylines wherever they cross another object in the same selection. |
| **BRKSPINE** | BRKSPN | Like BRKALL, but the longest object is never broken. It still cuts everything that crosses it. |
| **BAC** | &nbsp; | Splits polylines at vertices forming a tight corner (91 degrees or less). Smooth joins stay intact. |
| **BRKATANGLES** | BRKANG, BREAKATANGLES | Like BAC with an adjustable angle cutoff (default 150 degrees). Type S to change it. |
| **CURVEBREAK** | CRVBRK | Splits polylines where a straight run meets a curved run. |
| **SUPERBREAK** | SUPBRK | Runs BRKATANGLES and then BRKALL on the same selection. |
| **PLSPLIT** | &nbsp; | Breaks polylines at every vertex, keeping each piece as a polyline with its curve intact. |
| **PLNSPLIT** | &nbsp; | Breaks polylines only at vertices farther than a set distance from both neighbors (default 40). Type S to change it. |

### JOIN AND RESHAPE

| Command | Aliases | What it does |
|---|---|---|
| **MPJ** | &nbsp; | Joins any number of separate chains in one selection wherever endpoints meet. Single lines and arcs are converted to polylines. |
| **MPJC** | &nbsp; | Like MPJ, but only joins through a junction when the angle is 150 degrees or flatter, so sharp corners stay separate. |
| **JOINRIGHTANGLES** | JRA | Joins open polylines whose ends meet at 90 degrees, within a tolerance (default 5). Type S to change it. |
| **MPM** | &nbsp; | Converts selected lines and arcs to polylines without joining them. |
| **SHARPCORNERS** | SHCRN | Replaces small curved corners between straight runs with a sharp corner. Type S to set the radius limits. |
| **CURVETOSTRAIGHT** | CR2S | Straightens the curved segment of a polyline nearest the point you pick. |
| **NEWLENGTH** | &nbsp; | Changes the length of straight two-point polylines, keeping their midpoint. |
| **PLDIVIDE** | PDIV | Divides a straight two-point polyline into a number of equal pieces. |
| **CHORD** | &nbsp; | Replaces each selected open polyline with a straight polyline from its start to its end. |
| **MIDPOINTCONNECT** | MDPC | Draws one polyline through the midpoints of selected two-point polylines, ordered left to right. |
| **RNDCAP** | CAP | Joins the open ends of two lines or polylines with a tangent half-circle and makes one polyline. |

### OFFSET AND OUTLINE

| Command | Aliases | What it does |
|---|---|---|
| **TWINOFFSET** | TWOFF | Draws lines parallel to a picked baseline, on one or both sides. Pre-selected lines are offset at once. |
| **DELOFFSET** | DOFF | Runs the standard OFFSET command with Erase source set to Yes. |
| **DLOFFCFG** | &nbsp; | Sets whether DELOFFSET results stay on the source layer or go to the current layer. |
| **BOXBOUND** | &nbsp; | Draws a rectangle around a selection, offset outward by a set distance. |
| **BOXBOUNDCFG** | &nbsp; | Sets the box alignment (UCS or World) and default offset. |
| **VP2PL** | &nbsp; | Traces a selected viewport (rectangular or polyline-clipped) as a closed polyline, and can copy it into model space. |
| **COPYINPLACE** | CIP | Copies the selection in place, puts the copies on the current layer and brings them to the front. |

### BLOCKS

| Command | Aliases | What it does |
|---|---|---|
| **BLKZERO** | B0 | Makes a block from the selection on layer 0, with every object inside set to ByBlock color. Pick the base point, or type N to name the block. |
| **EZBLKZERO** | EZBZ | Same as BLKZERO with the base point chosen for you: a dominant circle center, an outer corner, or the center snapped to the geometry. |
| **BN0** | &nbsp; | Like BLKZERO, but objects keep their own layers and colors inside the block. |
| **DYNROTBLOCK** | DRB | Makes a named block with a rotation parameter so every insert has a rotation grip. |
| **COLBBB** | BBB | Sets everything inside a selected block definition to ByBlock color. Every insert updates. |
| **CB** | &nbsp; | Copies a selected block reference under a new block name, so it can be edited without changing the other inserts. |
| **RB** | &nbsp; | Gives a selected block reference its own new definition in place, without copying. |
| **BLKXP** | &nbsp; | Explodes blocks and nested blocks, deletes outline curves, and converts hatches to solid fill. |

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
