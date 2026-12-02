# EASYANNO

**LABELS AND DIMENSIONS**

EASYANNO places plan annotation that is tedious by hand: radius labels on every curve, tick marks at curve points, and dimensions with arrows or taper ratios.

9 commands. Type `EASYANNO` (or `EASYAN`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYANNO.lsp](../lisp/EASYANNO.lsp) or the [EASYANNO package](../packages/EASYANNO.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Radius labels work on ARC objects and on the arc segments of polylines.
- RADCFG sets the RADTAG filters (minimum and maximum radius, minimum arc length, radii to skip), placement and text style. Type S at the RADTAG prompt to open it.
- New labels use the current text style unless you set another in the settings.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### RADIUS LABELS

#### RADTAG

![RADTAG: Label radii in a selection](images/RADTAG.gif)

**Label radii in a selection.** Labels the radius of every arc and polyline arc segment in a selection. Filters, placement modes and overlap control come from RADCFG. Type S at the prompt to open the settings.

Use it to:

- Label every curb return radius on an intersection plan in one pass.
- Label curves along a whole corridor.
- Relabel after a design change.

#### RADPICK

![RADPICK: Label one radius](images/RADPICK.gif)

**Label one radius.** Labels one arc or arc segment that you pick. Placement settings apply. Filters do not, so a pick always gets a label.

Use it to:

- Add one missing radius label after RADTAG.
- Label a short curve that RADTAG filtered out.
- Place labels one at a time on a crowded plan.

#### XRADPICK

![XRADPICK: Label one radius inside a block or xref](images/XRADPICK.gif)

**Label one radius inside a block or xref.** Like RADPICK, for an arc inside a block or xref. Also works on arcs in the drawing itself.

Use it to:

- Label a curve that lives in an xref base map without binding it.
- Label arcs inside a block.
- Annotate a consultant's linework from your own drawing.

#### RADLEN

![RADLEN: Report arc lengths](images/RADLEN.gif)

**Report arc lengths.** Reports the arc lengths in a selection without labeling anything.

Use it to:

- Decide the minimum arc length to label before running RADTAG.
- Find tiny arcs left over from fillets.
- Check curve lengths quickly.

#### RADCFG

![RADCFG: Radius label settings](images/RADCFG.gif)

**Radius label settings.** Settings for RADTAG, RADPICK and XRADPICK: minimum and maximum radius, minimum arc length, radii to skip, placement and text style.

Use it to:

- Set your label format and filters once.
- Skip standard radii you do not want labeled.
- Change label placement for a crowded plan.

#### RADTICK

![RADTICK: Ticks at curve endpoints](images/RADTICK.gif)

**Ticks at curve endpoints.** Places a short perpendicular tick at the start and end of every arc segment in a selection, on the current layer. Straight segments are not ticked.

Use it to:

- Mark the start and end of every curve along a polyline.
- Show curve limits on an alignment plan.
- Check where curves begin before labeling.

### DIMENSIONS

#### DCOMBO

![DCOMBO: Aligned dimension with arrows](images/DCOMBO.gif)

**Aligned dimension with arrows.** Places an aligned dimension on the side you pick, repeating until Enter. Type T at the first prompt for a taper dimension labeled with its ratio. If the drawing has a block named DIM-ARROW, it is added at both ends.

Use it to:

- Dimension a distance with arrows in one repeating command.
- Dimension a taper and label its ratio, such as 10:1.
- Dimension lane widths across a section quickly.

#### DTAPER

![DTAPER: Taper dimension](images/DTAPER.gif)

**Taper dimension.** Places one taper dimension, labeled with its ratio, directly.

Use it to:

- Place a single taper dimension.
- Check the ratio of an existing taper.
- Label lane shifts on a striping plan.

#### DCCFG

![DCCFG: Dimension settings](images/DCCFG.gif)

**Dimension settings.** Sets the dimension offset and taper tolerance for DCOMBO and DTAPER.

Use it to:

- Set your offset and taper tolerance once.
- Change the offset for a different plot scale.
- Tighten the tolerance for exact ratios.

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
