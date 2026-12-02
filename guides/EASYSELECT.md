# EASYSELECT

**SELECTION TOOLS**

EASYSELECT builds selections for you. Each command finds a group of objects and leaves them selected (gripped), so the next command you run, such as MOVE, ERASE, CHPROP or the Properties palette, acts on exactly that group. Nothing in the drawing is changed.

41 commands. Type `EASYSELECT` (or `EASYSEL`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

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

### BLOCKS

| Command | Aliases | What it does |
|---|---|---|
| **BQSEL** | QSBLOCK, SELECTBYBLOCK | Selects every instance of one or more block names. Pre-select an instance to select all of its name at once, or pick names from a numbered, frequency-sorted list. |
| **BQSELA** | &nbsp; | Selects every named block instance in the drawing with no prompts. |
| **BDQSEL** | SELECTBYBLOCKSTATE | Selects block instances by name and dynamic visibility state. Static blocks appear with the state "--". Pre-select instances to match their name and state, or choose from a two-column list. |
| **BDQSELA** | &nbsp; | Selects every named block instance regardless of name or state, with no prompts. |
| **ARRAYQSELECT** | ARYQS | Selects associative arrays (rectangular, polar and path) on visible layers. Xrefs are excluded. |

### ANNOTATION

| Command | Aliases | What it does |
|---|---|---|
| **TQSEL** | TXTQSEL | Selects TEXT and MTEXT. Choose model space only or all spaces. |
| **TQSELA** | &nbsp; | Selects every TEXT and MTEXT in every space, with no prompts. |
| **MQSEL** | MLQSEL | Selects every multileader. |
| **MQSELA** | &nbsp; | Selects every multileader, ignoring any pre-selection. |
| **DQSEL** | DIMSEL | Selects dimensions. An optional filter keeps only linear and aligned dimensions whose measurement matches a value, a range, or a less-than or greater-than limit. |
| **DQSELA** | &nbsp; | Selects every dimension with no prompts and no filter. |
| **ANNOSEL** | ANNOQSEL | Selects TEXT, MTEXT, multileaders and dimensions. Blocks are never included. |
| **ANNOSELA** | &nbsp; | Same as ANNOSEL across the whole drawing, ignoring any pre-selection. |
| **ANNOBSEL** | ABSEL | Selects all annotation plus any block that shows text, through attributes or text inside its definition. Xrefs are never selected. |

### TEXT SEARCH

| Command | Aliases | What it does |
|---|---|---|
| **FINDSEL** | SELECTBYTEXT, FSEL | Selects any object whose text matches a wildcard pattern: TEXT, MTEXT, multileaders, dimensions, attribute definitions, and blocks whose attribute values match. Formatting codes are ignored and line breaks are joined, so a pattern can match text split over lines. |
| **FQS** | FINDQSELECT | Searches all annotation and blocks with text for a wildcard pattern, selects the matches and zooms to them. Text without an asterisk is treated as a contains search. |

### GEOMETRY

| Command | Aliases | What it does |
|---|---|---|
| **GEOQSEL** | GQSEL | Selects LINE, ARC and polyline objects together. |
| **GEOQSELA** | &nbsp; | Same as GEOQSEL, ignoring any pre-selection. |
| **LINQSEL** | &nbsp; | Selects LINE objects only. |
| **LINQSELA** | &nbsp; | Selects every LINE in the drawing. |
| **ARCQSEL** | &nbsp; | Selects ARC objects only. |
| **ARCQSELA** | &nbsp; | Selects every ARC in the drawing. |
| **PLQSEL** | &nbsp; | Selects LWPOLYLINE and POLYLINE objects only. |
| **PLQSELA** | &nbsp; | Selects every polyline in the drawing. |
| **LENGTHQUICKSELECT** | SELECTBYLENGTH, QSLENGTH | Selects lines and polylines by length. A single value matches within 5 percent. Range, Less and Greater modes are also available. Frozen, locked and xref layers are skipped. |
| **WQSEL** | SELECTBYGLOBALWIDTH, THICKLINES | Selects polylines with a global width above zero, then optionally narrows to one exact width or a minimum and maximum. |
| **THICKLINES1** | TL1 | Selects polylines whose global width is exactly 1. |
| **THICKLINES2** | TL2 | Selects polylines whose global width is exactly 2. |

### LAYERS

| Command | Aliases | What it does |
|---|---|---|
| **LQSEL** | SELECTBYLAYER, LAYSEL | Selects everything on the layers of the objects you pick. With nothing pre-selected, a layer list opens instead. Afterward, Z zooms to the selection. |
| **LQSELA** | &nbsp; | Selects every object on every selectable layer. |
| **TYLSEL** | SELECTBYTYPELAYER | Selects by object type and layer together. Choose the type from a list and then the layers that type is on, or pick one object to use its type and layer. |
| **LAYCB** | &nbsp; | Selects everything on chosen layers and copies it to the clipboard with base point 0,0, ready to paste into another drawing. |

### PROPERTIES

| Command | Aliases | What it does |
|---|---|---|
| **SELECTBYCOLOR** | CLQS | Selects objects by color number (1 to 254), or every object whose color is not ByLayer. |
| **SELECTSIMILARBYCOLOR** | SSBC | Pick one object to select every other object with the same assigned color. Does nothing if the picked object is ByLayer. |
| **SELECTBYLINETYPE** | LTQS | Lists the linetypes in use, resolving ByLayer and ByBlock to the real linetype, and selects the ones you choose. Start the entry with X (for example X1,3) to select everything except those. |

### HATCHES

| Command | Aliases | What it does |
|---|---|---|
| **HQSEL** | HATCHQSEL | Selects every hatch. |
| **HQSELA** | &nbsp; | Selects every hatch, ignoring any pre-selection. |
| **HPQSEL** | SELECTBYHATCHPATTERN, PATQSEL | Lists the hatch patterns in the drawing and selects every hatch using the ones you choose. |
| **HSOLQSEL** | SOLHSEL | Selects every solid-fill hatch, with no prompts. |
| **SELECTBYHATCHFILL** | &nbsp; | Lists the hatch patterns in the drawing. Choose some by number, or press Enter to select solid fills. |

### INSPECT

| Command | Aliases | What it does |
|---|---|---|
| **ENTDUMP** | EDMP | Lists the full data and geometry properties of selected objects at the command line. Changes nothing. |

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
