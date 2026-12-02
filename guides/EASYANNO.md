# EASYANNO

**LABELS AND DIMENSIONS**

EASYANNO places plan annotation that is tedious by hand: radius labels on every curve, tick marks at curve points, and dimensions with arrows or taper ratios.

12 commands. Type `EASYANNO` (or `EASYAN`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYANNO.lsp](../lisp/EASYANNO.lsp) or the [EASYANNO package](../packages/EASYANNO.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Radius labels work on ARC objects and on the arc segments of polylines.
- RADCFG sets the RADTAG filters (minimum and maximum radius, minimum arc length, radii to skip), placement and text style. Type S at the RADTAG prompt to open it.
- RTLA and FREERTLA are a second labeling engine with fixed defaults and their own options menu.
- RADTICK places ticks on a layer whose name contains -RAD if one exists; otherwise on the current layer.
- New labels use the current text style unless you set another in the settings.

## COMMANDS

### RADIUS LABELS

| Command | Aliases | What it does |
|---|---|---|
| **RADTAG** | &nbsp; | Labels the radius of every arc and polyline arc segment in a selection, with filters, placement modes and overlap control from RADCFG. |
| **RADPICK** | &nbsp; | Labels one picked arc or arc segment. Placement settings apply; filters do not, so a pick always gets a label. |
| **XRADPICK** | &nbsp; | Like RADPICK, for an arc nested in a block or xref. Also works on top-level arcs. |
| **RADLEN** | &nbsp; | Reports arc lengths in a selection without labeling, to help choose a minimum length for RADTAG. |
| **RADCFG** | &nbsp; | Settings for RADTAG, RADPICK and XRADPICK. |
| **RTLA** | &nbsp; | A second radius labeler with built-in defaults and an options menu. Skips labels that would overlap within the same run. |
| **FREERTLA** | FRTLA | Same as RTLA with overlap suppression turned off: every qualifying arc is labeled. |
| **RADTICK** | &nbsp; | Places a perpendicular tick at the start and end of every arc segment in a selection. Straight segments are not ticked. |

### DIMENSIONS

| Command | Aliases | What it does |
|---|---|---|
| **DCOMBO** | &nbsp; | Places an aligned dimension with end arrows, repeating until Enter. Type T at the first prompt for a taper dimension tagged with its ratio. |
| **DARROW** | &nbsp; | Same as DCOMBO without the taper option. |
| **DTAPER** | &nbsp; | Places one taper dimension directly. |
| **DCCFG** | &nbsp; | Sets the offset and taper tolerance for DCOMBO and DTAPER. |

## EXAMPLES

### LABEL EVERY CURVE RADIUS ON A PLAN

1. Type RADLEN and select the linework to see the arc lengths.
2. Type RADCFG and set a minimum length so short arcs are skipped.
3. Type RADTAG and select the linework. Each qualifying arc is labeled.

### DIMENSION A TAPER

1. Type DCOMBO, then T at the first prompt.
2. Pick the two points. The dimension is placed and tagged with its ratio.

## GOOD USES

- Label every curb return radius on an intersection plan.
- Find which arcs are long enough to label before running RADTAG, using RADLEN.
- Mark the PC and PT of every curve along a polyline.
- Dimension a taper and label it with its ratio.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
