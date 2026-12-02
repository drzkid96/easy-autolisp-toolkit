# EASYCREATE

**GEOMETRY CREATION**

EASYCREATE draws repetitive construction linework from a couple of picks: cross-lines along a baseline, diagonal hatch marks, dashed copies of a line, and reverse curves.

8 commands. Type `EASYCREATE` (or `EASYCR`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYCREATE.lsp](../lisp/EASYCREATE.lsp) or the [EASYCREATE package](../packages/EASYCREATE.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- GDL, GORE and PLDASH each have a settings command. Their settings are also one keystroke away at the first prompt: G for GDL and GORE, S for PLDASH.
- GDL and GORE repeat until you press Enter or Esc.
- RCURVE uses the X axis of the current UCS as the starting tangent. Set the UCS first, for example with CPLAN.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### LINES

#### GDL

![GDL: Cross-lines along a baseline](images/GDL.gif)

**Cross-lines along a baseline.** Places perpendicular cross-lines at set offsets along a two-point baseline, to the front, the back or both, with optional markers at the picked points. Repeats until Enter. Type G for settings.

Use it to:

- Lay out station ticks or stall lines at a fixed spacing along a baseline.
- Draw cross-section cut lines along a corridor.
- Mark fixed offsets from a reference line.

#### GDLCFG

![GDLCFG: GDL settings](images/GDLCFG.gif)

**GDL settings.** Sets GDL direction, count, spacing, cross-line length, colors and markers.

Use it to:

- Set your usual spacing, count and length once.
- Switch between one-sided and two-sided cross-lines.
- Turn markers on for layout and off for final linework.

#### GORE

![GORE: Diagonal hatch marks](images/GORE.gif)

**Diagonal hatch marks.** Places diagonal marks at a set spacing along a two-point baseline, with a live preview. Marks can extend to the nearest edges. Repeats until Enter. Type G for settings.

Use it to:

- Hatch a painted median or gore area with diagonal lines that reach its edges.
- Draw chevrons in a buffer zone.
- Mark a no-parking area with diagonal lines.

#### GORECFG

![GORECFG: GORE settings](images/GORECFG.gif)

**GORE settings.** Sets the mark angle, length, spacing, extension to edges and the minimum extension kept.

Use it to:

- Set your usual angle and spacing once.
- Switch between fixed-length and edge-to-edge marks.
- Match a standard detail's hatch spacing.

#### PLDASH

![PLDASH: Polyline to dashes](images/PLDASH.gif)

**Polyline to dashes.** Cuts a polyline into separate dashes with a set dash and gap, centered on its length. The original is replaced. Type S for settings.

Use it to:

- Turn a line into real dashes when a linetype will not plot right.
- Make dashes that can be edited one by one.
- Draw a lane line pattern as real geometry for a rendering.

#### PLDASHCFG

![PLDASHCFG: PLDASH settings](images/PLDASHCFG.gif)

**PLDASH settings.** Sets the dash and gap lengths for PLDASH.

Use it to:

- Set your dash and gap once.
- Switch between a short skip pattern and a long one.
- Match a standard marking pattern.

#### DWY

![DWY: Connect edge pairs with an X](images/DWY.gif)

**Connect edge pairs with an X.** Matches pairs of parallel edge lines by direction and spacing, and draws an X between the opposite corners of each pair.

Use it to:

- Flag each driveway opening along a curb line for review.
- Mark openings between pairs of wall lines.
- Find gaps in a frontage quickly.

### CURVES

#### RCURVE

![RCURVE: Reverse curve between two points](images/RCURVE.gif)

**Reverse curve between two points.** Draws a symmetrical reverse curve, an S-curve, between two picked points as one polyline. The start direction is the X axis of the current UCS and the radius is calculated.

Use it to:

- Draw a lane shift between two offset tangents.
- Connect two parallel edges with a smooth S-curve.
- Lay out a taper transition with curves.

## EXAMPLES

### PLACE CROSS-LINES AT A FIXED SPACING

1. Type GDLCFG and set the direction, count, spacing and length.
2. Type GDL and pick the start and end of the baseline. Repeat for other baselines, or press Enter to finish.

### DRAW A REVERSE CURVE

1. Set the UCS so its X axis runs along the starting tangent, for example with CPLAN.
2. Type RCURVE and pick the start and end points. The S-curve is drawn as one polyline and its radius is reported.

## GOOD USES

- Lay out perpendicular cross-lines at fixed spacing along a corridor.
- Hatch a painted median or island with diagonal marks that extend to its edges.
- Cut a continuous line into evenly spaced dashes centered on its length.
- Draw an S-curve between two offset tangents.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
