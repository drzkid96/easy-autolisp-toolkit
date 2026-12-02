# EASYWORKFLOW

**WORKFLOW TOOLS**

EASYWORKFLOW collects the housekeeping that surrounds drafting: keeping xrefs current, resetting the view, locking viewports, preparing sheets, exporting quantities, and reloading routines while you develop them.

17 commands. Type `EASYWORKFLOW` (or `EASYWF`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYWORKFLOW.lsp](../lisp/EASYWORKFLOW.lsp) or the [EASYWORKFLOW package](../packages/EASYWORKFLOW.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- XRL remembers a saved set of xrefs for each drawing in a small .xrl file beside the drawing. XRLCONFIG edits the set and the save-all option.
- CLEANUP uses the layer tools in EASYLAYER. Load both files.
- LISPY and PSCTB remember their settings per user.
- QTYBASE writes an Excel workbook. Excel is used only to save the final .xlsx; without Excel the workbook is left as an .xml file that Excel opens directly.

## COMMANDS

### XREFS

| Command | Aliases | What it does |
|---|---|---|
| **XRL** | &nbsp; | Reloads xrefs in the mode set in XRLCONFIG: Saved (the default) reloads the saved set, Select lets you pick from a numbered list, Quick reloads all. Open xref drawings with unsaved changes are saved first when save-all is on. If the saved set is empty, XRLCONFIG opens so you can build it. |
| **XRLA** | &nbsp; | Reloads every xref immediately. When save-all is on, every open drawing with unsaved changes is saved first. |
| **XRLCONFIG** | XRLCFG | Sets the XRL mode (Quick, Select or Saved), adds or removes xrefs in the saved set, and turns save-all on or off. The saved set is stored in a .xrl file beside the drawing. |

### VIEW AND UCS

| Command | Aliases | What it does |
|---|---|---|
| **CPLAN** | &nbsp; | Sets a UCS from an origin and X direction picked on screen, switches to plan view and keeps your zoom. |
| **CWORLD** | CWCS | Returns to the World UCS and plan view without zooming far out. |
| **BOXVIEW** | &nbsp; | Pick a rectangular polyline. BOXVIEW aligns a UCS to its bottom edge, zooms to it, saves a named view with that UCS, and returns you to your previous view. Repeats until Enter. Type S for settings. |

### VIEWPORTS AND SHEETS

| Command | Aliases | What it does |
|---|---|---|
| **VPL** | &nbsp; | Locks one selected viewport. |
| **VPU** | &nbsp; | Unlocks one selected viewport. |
| **VPLA** | &nbsp; | Locks every viewport in the drawing and reports the count. |
| **VPUA** | &nbsp; | Unlocks every viewport in the drawing and reports the count. |
| **PSCTB** | &nbsp; | Assigns one plot style table to every layout, including Model. Remembers the last table used. |
| **EXPLAYALL** | ELA | Exports each paper space layout to its own drawing in a Layouts folder beside the current drawing. |
| **DSTTREE** | &nbsp; | Reads a sheet set (.dst) and writes a text tree of its drawings with each sheet number and title. Read-only. |

### DRAWING

| Command | Aliases | What it does |
|---|---|---|
| **CLEANUP** | &nbsp; | One pass: saves open drawings (if save-all is on), reloads every xref, saves, consolidates layers (as LAYCLN), uppercases layer names, applies freeze and no-plot patterns, audits and purges. Reports everything it changed. |
| **QTYBASE** | &nbsp; | Writes an Excel workbook of raw totals by layer and object type: lengths, areas, block counts with attributes and dynamic states, text, multileaders, dimensions, and a content count across types. |

### LISP

| Command | Aliases | What it does |
|---|---|---|
| **LISPY** | RELOADLISP | Loads every .lsp file in your folder saved within the last few hours, newest first, and lists each with its age. |
| **LISPYCFG** | &nbsp; | Sets the LISP folder, look-back hours, subfolder scanning, skipped folders, name filter and save-after-reload. |

## EXAMPLES

### SET UP ONE-COMMAND XREF RELOADS

1. Type XRLCONFIG, choose Set, and pick the xrefs you reload most.
2. From then on, type XRL. Those xrefs reload, after their open drawings are saved.

### START A QUANTITY ESTIMATE

1. Type QTYBASE and press Enter to read all of model space.
2. Choose where to save the workbook.
3. Open it. Filter the SUMMARY tab by layer, or use LINEWORK, HATCHES and BLOCKS for detail.

### RELOAD ROUTINES WHILE YOU EDIT THEM

1. Type LISPYCFG, choose Folder, and pick any file in your LISP folder. Choose Done.
2. Edit and save a routine, then type LISPY. Every file saved in the last 12 hours reloads.

## GOOD USES

- Reload just the xrefs you care about, after saving the drawings they come from.
- Run one command at the end of the day to reload, consolidate layers, audit, purge and save.
- Square the UCS and view to a sheet frame so you can draft along it, then save that as a named view.
- Export a raw quantity workbook of every layer, block, hatch and text string as the start of a cost estimate.
- Reload the routines you just edited without retyping paths in APPLOAD.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
