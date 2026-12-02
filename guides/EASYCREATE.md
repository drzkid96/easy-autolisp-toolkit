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

### LINES

| Command | Aliases | What it does |
|---|---|---|
| **GDL** | &nbsp; | Places perpendicular cross-lines at set offsets along a two-point baseline, to the front, back or both, with optional markers at the picked points. |
| **GDLCFG** | &nbsp; | Sets GDL direction, count, spacing, cross-line length, colors and markers. |
| **GORE** | &nbsp; | Places diagonal marks at a set spacing along a two-point baseline, with a live preview. Marks can extend to the nearest edges. |
| **GORECFG** | &nbsp; | Sets mark angle, length, spacing, extension and the minimum extension kept. |
| **PLDASH** | &nbsp; | Cuts a polyline into separate dashes with a set dash and gap, centered on its length. The source is replaced. |
| **PLDASHCFG** | &nbsp; | Sets the dash and gap lengths. |
| **DWY** | &nbsp; | Matches pairs of parallel edge lines by direction and spacing, and draws an X between the opposite corners of each pair. |

### CURVES

| Command | Aliases | What it does |
|---|---|---|
| **RCURVE** | &nbsp; | Draws a symmetrical reverse curve (S-curve) between two picked points as one polyline. The start tangent is the current UCS X axis; the radius is calculated. |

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
- Flag every opening between pairs of edge lines with an X.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
