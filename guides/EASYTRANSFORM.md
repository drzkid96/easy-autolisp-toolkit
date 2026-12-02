# EASYTRANSFORM

**TRANSFORM BY REFERENCE**

EASYTRANSFORM lets you scale and rotate by what you see on screen instead of by typed numbers: pick a base point and a reference, then pick or type the target.

5 commands. Type `EASYTRANSFORM` (or `EASYTFM`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYTRANSFORM.lsp](../lisp/EASYTRANSFORM.lsp) or the [EASYTRANSFORM package](../packages/EASYTRANSFORM.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Pick points with object snaps for accuracy.
- At the final prompt of RSCALE and RROT you can pick a point or type a value.
- IMGSC works on any object, not only images. If no image is selected, it asks whether to accept other objects.

## COMMANDS

### SCALE AND ROTATE

| Command | Aliases | What it does |
|---|---|---|
| **RSCALE** | RSC | Pick a base point and a reference point that defines the current length, then pick or type the new length. |
| **RROT** | RRT, RREF | Pick a base point and a reference point that defines the current angle, then pick or type the new angle. |
| **MRROT** | MRR | Moves a selection from one point to another, then rotates it by reference about the new location. |

### IMAGES

| Command | Aliases | What it does |
|---|---|---|
| **IMGSC** | IMGSCALE | Select an image, PDF underlay or any object, pick two points a known distance apart, and type the real distance. |
| **IMGSR** | &nbsp; | Runs IMGSC, then asks for a south and a north point and rotates so that direction points up. |

## EXAMPLES

### SCALE AN AERIAL IMAGE TO REAL SIZE

1. Type IMGSC and select the image.
2. Pick the two ends of a feature whose real length you know, using Endpoint snap.
3. Type the real length. The image scales so the picked points are that far apart.

### ROTATE A BLOCK TO MATCH AN EDGE

1. Type RROT and select the block.
2. Pick the base point, then a reference point along the block edge.
3. Pick a point along the existing edge. The block turns to match.

## GOOD USES

- Scale a scanned plan or aerial image to true size from a known dimension.
- Rotate a block so it lines up with an existing edge.
- Move and rotate a detail into place in one command.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
