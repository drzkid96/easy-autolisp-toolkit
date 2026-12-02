# EASYSELECT

**SELECTION TOOLS**

EASYSELECT builds selections for you. Each command finds a group of objects and leaves them selected (gripped), so the next command you run, such as MOVE, ERASE, CHPROP or the Properties palette, acts on exactly that group. Nothing in the drawing is changed.

35 commands. Type `EASYSELECT` (or `EASYSEL`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYSELECT.lsp](../lisp/EASYSELECT.lsp) or the [EASYSELECT package](../packages/EASYSELECT.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Most commands are pre-selection aware. If you select objects first and then run the command, the search is narrowed to what you selected. If nothing is selected, the command searches the whole drawing.
- Commands ending in A (for example BQSELA or TQSELA) skip every prompt and select all matching objects in the drawing, ignoring any pre-selection.
- Menu-driven commands list what is actually in the drawing, sorted by how often it appears. Type one number, or several separated by commas (1,3,5).
- Wildcard prompts take standard AutoCAD patterns: * for any characters, ? for one character, and commas between alternatives.
- Objects on frozen layers, and objects nested inside blocks or xrefs, are not selected.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### BLOCKS

#### BQSEL  (QSBLOCK, SELECTBYBLOCK)

![BQSEL: Blocks by name](images/BQSEL.gif)

**Blocks by name.** Selects every instance of one or more blocks by name. Select one insert first and BQSEL picks up every insert with that name. With nothing selected, it lists the block names in the drawing, most used first, and you type their numbers. Layer, color and scale do not matter, only the name.

Use it to:

- Pick one tree symbol and select all 300 trees to move them to a landscape layer.
- Select every copy of an old title block or north arrow before using BLOCKREPLACE or deleting them.
- Count how many of a fixture are in the plan: the selection count is the quantity.

#### BQSELA

![BQSELA: Every named block](images/BQSELA.gif)

**Every named block.** Selects every named block insert in the drawing with no prompts.

Use it to:

- Audit a drawing from someone else: see how many blocks it holds and where they are.
- Move every block to a symbols layer in one step.
- Check for blocks left on layer 0 or with hard-coded colors before a submittal.

#### BDQSEL  (SELECTBYBLOCKSTATE)

![BDQSEL: Blocks by name and visibility state](images/BDQSEL.gif)

**Blocks by name and visibility state.** Selects block inserts by name and dynamic visibility state together. Static blocks are listed with the state "--". Pre-select inserts to match their name and state, or pick from a two-column list of names and states.

Use it to:

- Select only the parking signs set to the NO PARKING state, not every sign in that block.
- Count each state of a dynamic block for a quantity table.
- Change the layer of one visibility state, which Quick Select cannot filter on.

#### ARRAYQSELECT  (ARYQS)

![ARRAYQSELECT: Associative arrays](images/ARRAYQSELECT.gif)

**Associative arrays.** Selects associative arrays (rectangular, polar and path) on visible layers. Xrefs are left out.

Use it to:

- Find every array before exploding them for a consultant whose software cannot read them.
- Check whether a row of trees or bollards is one array or separate objects.
- Move all arrays to their own layer for review.

### ANNOTATION

#### TQSEL  (TXTQSEL)

![TQSEL: Text and MText](images/TQSEL.gif)

**Text and MText.** Selects TEXT and MTEXT. Choose model space only, or every space including layouts.

Use it to:

- Set one height and text style on every note in model space before plotting.
- Move all text to a text layer so it can be frozen while you check linework.
- Run a spelling check on just the text you selected.

#### TQSELA

![TQSELA: All text, all spaces](images/TQSELA.gif)

**All text, all spaces.** Selects every TEXT and MTEXT in model space and every layout, with no prompts.

Use it to:

- Change the text style across every sheet in one step.
- Count how much text a drawing carries before cleaning it up.
- Add a mask to every note at once with QUICKMASK.

#### DQSEL  (DIMSEL)

![DQSEL: Dimensions, optional length filter](images/DQSEL.gif)

**Dimensions, optional length filter.** Selects dimensions. An optional filter keeps only linear and aligned dimensions whose measured value matches a number, falls in a range, or is above or below a limit.

Use it to:

- Select every 12-foot lane dimension to check or restyle them.
- Find dimensions shorter than 1 unit that are probably mistakes.
- Move dimensions of one size to a separate layer for a typical-section callout.

#### DQSELA

![DQSELA: All dimensions](images/DQSELA.gif)

**All dimensions.** Selects every dimension in the drawing with no prompts and no filter.

Use it to:

- Move every dimension to a dimension layer.
- Apply a new dimension style to everything at once.
- Freeze dimensions temporarily by selecting them and isolating the rest.

#### ANNOSEL  (ANNOQSEL)

![ANNOSEL: Text, MText, leaders, dimensions](images/ANNOSEL.gif)

**Text, MText, leaders, dimensions.** Selects TEXT, MTEXT, multileaders and dimensions together. Blocks are never included, even if they show text.

Use it to:

- Move all annotation to an annotation layer in one step.
- Confirm nothing written is left on layer 0.
- Delete every note from a copied base plan while keeping the linework.

#### ANNOSELA

![ANNOSELA: All annotation, no blocks](images/ANNOSELA.gif)

**All annotation, no blocks.** Same as ANNOSEL across the whole drawing, ignoring anything you already selected.

Use it to:

- Strip all annotation from a background drawing before using it as an xref.
- Change the color of all annotation for a review plot.
- Count annotation objects drawing-wide.

#### ANNOBSEL  (ABSEL)

![ANNOBSEL: Annotation plus blocks with text](images/ANNOBSEL.gif)

**Annotation plus blocks with text.** Selects all annotation plus every block that shows text, whether through attributes or text inside the block definition. Xrefs are never selected.

Use it to:

- Hide everything that reads as text, including tag blocks, to check the linework alone.
- Move notes and keyed tags together to a new layer.
- Find every label before rescaling a plan to a new plot scale.

### TEXT SEARCH

#### FINDSEL  (SELECTBYTEXT, FSEL)

![FINDSEL: Find text by wildcard](images/FINDSEL.gif)

**Find text by wildcard.** Selects any object whose text matches a wildcard pattern: TEXT, MTEXT, multileaders, dimensions, attribute definitions, and blocks with a matching attribute value. Formatting codes are ignored and line breaks are joined, so a pattern still matches text split across lines.

Use it to:

- Select every note that mentions REMOVE and change their color together.
- Find every tag numbered 4 with *4* and check them.
- Delete every TBD note before issuing a set.

#### FQS  (FINDQSELECT)

![FQS: Find text and zoom](images/FQS.gif)

**Find text and zoom.** Searches text, leaders, dimensions and blocks with text for a pattern, selects every match and zooms to them. Typing a word without an asterisk searches for text that contains it.

Use it to:

- Jump to every place a note number appears on a busy plan.
- Find a street name across the drawing and leave the labels selected for editing.
- Check that a revised value no longer appears anywhere.

### GEOMETRY

#### GEOQSEL  (GQSEL)

![GEOQSEL: Lines, arcs and polylines](images/GEOQSEL.gif)

**Lines, arcs and polylines.** Selects lines, arcs and polylines together, leaving blocks, hatches, text and everything else out.

Use it to:

- Pull the linework out of a busy drawing before running BRKALL or MPJ.
- Copy only the geometry of a base map into a new file.
- Change linework to one layer without touching the symbols on top of it.

#### GEOQSELA

![GEOQSELA: All lines, arcs, polylines](images/GEOQSELA.gif)

**All lines, arcs, polylines.** Same as GEOQSEL across the whole drawing, ignoring any pre-selection.

Use it to:

- Set every line, arc and polyline to ByLayer color.
- Count the linework objects in a converted PDF.
- Isolate all geometry to see what the drawing is really made of.

#### LINQSEL

![LINQSEL: Lines only](images/LINQSEL.gif)

**Lines only.** Selects LINE objects only.

Use it to:

- Find stray lines in a drawing that should be all polylines, then run MPJ on them.
- Delete construction lines drawn as LINE while keeping polylines.
- Check which edges of an outline are separate lines.

#### LINQSELA

![LINQSELA: All lines](images/LINQSELA.gif)

**All lines.** Selects every LINE in the drawing.

Use it to:

- Convert every line to a polyline with MPM.
- Count line objects before and after a cleanup.
- Move all loose lines to a review layer.

#### ARCQSEL

![ARCQSEL: Arcs only](images/ARCQSEL.gif)

**Arcs only.** Selects ARC objects only.

Use it to:

- Collect curb returns to check their radii.
- Select arcs to label with RADTAG.
- Find arcs drawn as separate objects that should be joined into polylines.

#### ARCQSELA

![ARCQSELA: All arcs](images/ARCQSELA.gif)

**All arcs.** Selects every ARC in the drawing.

Use it to:

- Review every curve in a drawing for odd radii.
- Move all arcs to a layer to see the curves at a glance.
- Count how many separate arcs a converted drawing holds.

#### PLQSEL

![PLQSEL: Polylines only](images/PLQSEL.gif)

**Polylines only.** Selects lightweight and older heavy polylines only.

Use it to:

- Select polylines to set a global width.
- Check which edges are already polylines before joining.
- Copy only polyline outlines to another drawing.

#### PLQSELA

![PLQSELA: All polylines](images/PLQSELA.gif)

**All polylines.** Selects every polyline in the drawing.

Use it to:

- Set every polyline width to zero before plotting.
- Run a cleanup command on every polyline at once.
- Count polylines in a drawing.

#### LENGTHQUICKSELECT  (SELECTBYLENGTH, QSLENGTH)

![LENGTHQUICKSELECT: Lines and polylines by length](images/LENGTHQUICKSELECT.gif)

**Lines and polylines by length.** Selects lines and polylines by length. One value matches within 5 percent. Range, Less and Greater modes are also available. Frozen, locked and xref layers are skipped.

Use it to:

- Find tiny slivers with Less and delete them.
- Select every stall line of one length to change their layer.
- Find segments longer than a sheet limit with Greater.

#### WQSEL  (SELECTBYGLOBALWIDTH, THICKLINES)

![WQSEL: Wide polylines by width](images/WQSEL.gif)

**Wide polylines by width.** Selects polylines that have a global width above zero, then can narrow to one exact width or a minimum and maximum.

Use it to:

- Find wide polylines used as thick lines or fills and set them to a standard width.
- Select every 0.5 wide stop bar to restyle them.
- Clean up widths before sending a drawing to software that ignores them.

### LAYERS

#### LQSEL  (SELECTBYLAYER, LAYSEL)

![LQSEL: Everything on picked layers](images/LQSEL.gif)

**Everything on picked layers.** Selects everything on the layers of the objects you pick. With nothing picked, a list of layers opens instead. Afterward, type Z to zoom to the selection.

Use it to:

- Pick one sign and select everything on the signs layer.
- Select everything on two layers to move or copy them together.
- Find where a layer is used by selecting it and zooming.

#### LQSELA

![LQSELA: Everything on all layers](images/LQSELA.gif)

**Everything on all layers.** Selects every object on every layer that can be selected, similar to Ctrl+A but skipping frozen and locked layers.

Use it to:

- Select everything visible and editable in one step.
- Copy the working content of a drawing without locked backgrounds.
- Count editable objects.

#### TYLSEL  (SELECTBYTYPELAYER)

![TYLSEL: Object type plus layer](images/TYLSEL.gif)

**Object type plus layer.** Selects by object type and layer at the same time. Choose a type from a list, then the layers it is on, or pick one object to use its type and layer.

Use it to:

- Select only the text on the striping layer and move it to a text layer.
- Select only polylines on a layer, leaving the hatches there alone.
- Find blocks placed on a linework layer by mistake.

#### LAYCB

![LAYCB: Layers to clipboard](images/LAYCB.gif)

**Layers to clipboard.** Selects everything on the chosen layers and copies it to the clipboard with base point 0,0, ready to paste into another drawing at the same coordinates.

Use it to:

- Copy the proposed layers into a new base file with PASTEORIG.
- Share one discipline's linework with another drawing without a WBLOCK.
- Move a set of layers between drawings that share coordinates.

### PROPERTIES

#### SELECTBYCOLOR  (CLQS)

![SELECTBYCOLOR: By color number](images/SELECTBYCOLOR.gif)

**By color number.** Selects objects by color number (1 to 254), or every object whose color is not ByLayer.

Use it to:

- Find objects with hard-coded colors that should be ByLayer, then fix them.
- Select everything drawn in red during markups.
- Check a drawing against a color standard.

#### SELECTSIMILARBYCOLOR  (SSBC)

![SELECTSIMILARBYCOLOR: Same color as picked](images/SELECTSIMILARBYCOLOR.gif)

**Same color as picked.** Pick one object to select every other object with the same assigned color. Does nothing if the picked object is ByLayer.

Use it to:

- Pick one off-standard colored object and gather every other one like it.
- Select every object a reviewer colored for comment.
- Move all objects of one override color to a matching layer.

#### SELECTBYLINETYPE  (LTQS)

![SELECTBYLINETYPE: By linetype](images/SELECTBYLINETYPE.gif)

**By linetype.** Lists the linetypes in use, resolving ByLayer and ByBlock to the real linetype, and selects the ones you choose. Start the entry with X (for example X1,3) to select everything except those.

Use it to:

- Find every object using a linetype you want to replace or purge.
- Select all dashed lines to check their scale.
- Select everything that is not continuous with X.

### HATCHES

#### HQSEL  (HATCHQSEL)

![HQSEL: Hatches](images/HQSEL.gif)

**Hatches.** Selects hatches. Pre-select to narrow the search, or search the whole drawing.

Use it to:

- Send every hatch to the back so linework shows on top.
- Move all hatches to a hatch layer.
- Change the transparency of every hatch at once.

#### HQSELA

![HQSELA: All hatches](images/HQSELA.gif)

**All hatches.** Selects every hatch in the drawing, ignoring any pre-selection.

Use it to:

- Delete every hatch from a background before reuse.
- Count hatches in a heavy drawing.
- Freeze hatches temporarily by moving them to their own layer.

#### HPQSEL  (SELECTBYHATCHPATTERN, PATQSEL)

![HPQSEL: Hatches by pattern](images/HPQSEL.gif)

**Hatches by pattern.** Lists the hatch patterns in the drawing and selects every hatch that uses the ones you choose.

Use it to:

- Change the scale or angle of every ANSI31 hatch.
- Select all concrete hatches to change their layer.
- Find which areas use an old pattern before replacing it.

#### HSOLQSEL  (SOLHSEL)

![HSOLQSEL: Solid-fill hatches](images/HSOLQSEL.gif)

**Solid-fill hatches.** Selects every solid-fill hatch with no prompts.

Use it to:

- Find solid fills before a black-and-white plot.
- Make all solid fills 50 percent transparent for a review set.
- Delete solid fills from a supplier drawing to reduce file size.

### INSPECT

#### ENTDUMP  (EDMP)

![ENTDUMP: List object data (read-only)](images/ENTDUMP.gif)

**List object data (read-only).** Lists the full data and geometry properties of selected objects at the command line. Nothing is changed.

Use it to:

- Check an object's exact data when Properties does not show it.
- Find the true elevation or normal of an odd object.
- Look up group codes while writing your own routines.

## EXAMPLES

### MOVE EVERY COPY OF A BLOCK TO ANOTHER LAYER

1. Select one instance of the block.
2. Type BQSEL. Every instance with that name is now selected.
3. In the Properties palette, change Layer.

### FIND NOTES THAT MENTION A WORD

1. Type FQS.
2. Type the word, for example NOTE 4. Without an asterisk it is a contains search.
3. The matches are selected and the view zooms to them.

### CLEAR OUT SOLID FILLS

1. Type HSOLQSEL. Every solid-fill hatch is selected.
2. Press Delete, or change the fills with Properties.

## GOOD USES

- Find every instance of a block, or only those in one visibility state, and move them to the right layer in one step.
- Select all text containing a word or note number, then change its height or layer.
- Collect every hatch of one pattern to change its scale or color.
- Select polylines of one width, or lines in a length range, to check or clean up linework.
- Copy everything on a set of layers to the clipboard to paste into another drawing.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
