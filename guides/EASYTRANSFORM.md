# EASYTRANSFORM

**TRANSFORM BY REFERENCE**

EASYTRANSFORM works from what you see on screen instead of typed numbers: scale or turn a detail to match what is already drawn, move and align it in one command, or bring an image to true scale from one known length.

5 commands. Type `EASYTRANSFORM` (or `EASYTFM`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYTRANSFORM.lsp](../lisp/EASYTRANSFORM.lsp) or the [EASYTRANSFORM package](../packages/EASYTRANSFORM.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Pick points with object snaps for accuracy.
- IMGSC works on any object, not only images. If no image is selected, it asks whether to accept other objects.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### SCALE AND ROTATE

#### RSCALE  (RSC)

![RSCALE: Scale by picked reference](images/RSCALE.gif)

**Scale by picked reference.** Scales a selection about a base point. Pick the base point, then a reference point to set the current length, then pick or type the new length. It is native SCALE Reference with the picks in a natural order.

Use it to:

- Fit a detail between two fixed points without working out the scale factor.
- Scale a symbol so one edge matches a line already drawn.
- Resize a copied plan so a known dimension is correct.

#### RROT  (RREF, RRT)

![RROT: Rotate by picked reference](images/RROT.gif)

**Rotate by picked reference.** Rotates a selection about a base point. Pick the base point, then a reference point to set the current angle, then pick or type the new angle. It is native ROTATE Reference with the picks in a natural order.

Use it to:

- Turn a detail to match an existing edge without measuring its angle.
- Align a building footprint with a skewed property line.
- Rotate a north arrow to a picked direction.

#### MRROT  (MRR)

![MRROT: Move, then rotate by reference](images/MRROT.gif)

**Move, then rotate by reference.** Moves a selection from one point to another, then rotates it by reference about the new location, in one command.

Use it to:

- Drop a detail onto an angled baseline in one step instead of MOVE then ROTATE.
- Place a typical bus stop layout at each stop along a skewed street.
- Position a parking stall block against a curb at any angle.

### IMAGES

#### IMGSC  (IMGSCALE)

![IMGSC: Scale to real size from a known length](images/IMGSC.gif)

**Scale to real size from a known length.** Scales an image, PDF underlay or any object to real size. Pick two points a known distance apart and type the real distance. If no image is selected, it asks whether to accept other objects.

Use it to:

- Bring an aerial or scanned plan to true scale from one known length.
- Scale a PDF underlay so its dimensions match.
- Resize a sketch block to a measured width.

#### IMGSR

![IMGSR: Scale, then rotate north up](images/IMGSR.gif)

**Scale, then rotate north up.** Runs IMGSC, then asks for a south and a north point and rotates the image so that direction points up.

Use it to:

- Bring a scanned plan to scale and turn it north up in one pass.
- Square an aerial so north is up on the sheet.
- Prepare a photo or sketch for tracing.

## EXAMPLES

### SCALE AN AERIAL IMAGE TO REAL SIZE

1. Type IMGSC and select the image.
2. Pick the two ends of a feature whose real length you know, using Endpoint snap.
3. Type the real length. The image scales so the picked points are that far apart.

### PLACE A DETAIL ON AN ANGLED BASELINE

1. Type MRROT and select the detail.
2. Pick the point to move from and the point to move to.
3. Pick a reference point along the detail, then a point along the baseline. The detail lands in place and turns to match.

## GOOD USES

- Scale a scanned plan or aerial image to true size from a known dimension.
- Move and rotate a detail into place in one command.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
