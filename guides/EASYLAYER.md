# EASYLAYER

**LAYER TOOLS**

EASYLAYER handles the layer chores that the Layer Properties Manager makes slow: renaming many layers with a pattern, freezing a set in every viewport, isolating what you are working on, and consolidating near-duplicate layers.

12 commands. Type `EASYLAYER` (or `EASYLYR`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYLAYER.lsp](../lisp/EASYLAYER.lsp) or the [EASYLAYER package](../packages/EASYLAYER.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Wildcard prompts take standard patterns. Text with no asterisk is treated as a contains match, so SIGN finds every layer with SIGN anywhere in its name.
- FLAYFREEZE, FLAYTHAW, VPLAYFRZ and VPLAYTHW ask for Wildcard or Select. Wildcard takes typed patterns; Select uses the layers of picked objects.
- Viewport commands act on every viewport of the current layout and need a layout tab to be active.
- LAYCFG holds the pattern lists used by NOPLOTLAYFRZ and LAYCLN. Settings are saved per user.
- LAYCLN changes layers across the whole drawing. Save first. Undo reverses it.

## COMMANDS

### RENAME

| Command | Aliases | What it does |
|---|---|---|
| **FLAYRENAME** | FLRN, LAYRN | Renames layers by find and replace. Scope is the layers of a pre-selection, or layers you pick in a dialog. Shows a preview before renaming. |
| **LCAPS** | LAYCAP | Changes every layer name (except xref layers) to capitals. |

### FREEZE AND THAW

| Command | Aliases | What it does |
|---|---|---|
| **FLAYFREEZE** | FLFRZ | Freezes layers by wildcard or by picking objects. The current layer is skipped. |
| **FLAYTHAW** | FLTHW | Thaws layers by wildcard or by picking objects. |
| **VPLAYFRZ** | VPLAYFREEZE | Freezes layers in every viewport of the current layout. |
| **VPLAYTHW** | VPLAYTHAW | Thaws layers in every viewport of the current layout. |
| **VPLAYTHAWALL** | VPLTA | Thaws every layer in every viewport of the current layout. No prompts. |
| **NOPLOTLAYFRZ** | NPLF | Freezes and sets to no-plot every layer matching the freeze patterns in LAYCFG (by default names containing NOPLOT, NPLT, NOPLT, WORKING or FRZ). Layers matching the no-plot-only patterns (by default LAYOUT) are set to no-plot but never frozen. |

### ISOLATE

| Command | Aliases | What it does |
|---|---|---|
| **ISOSEL** | &nbsp; | Freezes or locks every layer except those of the objects you select. Choose Freeze, Unfreeze, Lock or Unlock. |
| **UNISOSEL** | &nbsp; | Restores exactly the layers the last ISOSEL changed. |

### CLEAN UP

| Command | Aliases | What it does |
|---|---|---|
| **LAYCLN** | LAYCLEAN | Purges empty layers, merges working layers and standard-prefix pairs (when set in LAYCFG), merges layers whose names differ only by numbers or punctuation, uppercases names, applies the freeze and no-plot patterns in model space and every viewport, and purges again. |
| **LAYCFG** | &nbsp; | Sets the freeze patterns, no-plot-only patterns, working-layer pattern and preferred keeper, and the standard prefix used by NOPLOTLAYFRZ and LAYCLN. |

## EXAMPLES

### WORK ON ONE THING WITHOUT THE CLUTTER

1. Type ISOSEL and choose Freeze.
2. Select the objects you are working on. Every other layer freezes.
3. When you are done, type UNISOSEL to put the layers back exactly as they were.

### FREEZE YOUR WORKING LAYERS BEFORE PLOTTING

1. Type LAYCFG, choose Freeze, and enter your patterns, for example *NOPLOT*,*REF*. Choose Done.
2. Type NOPLOTLAYFRZ. Matching layers are frozen and set not to plot.

### RENAME LAYERS TO A NEW STANDARD

1. Type FLAYRENAME. Pick the layers, or select objects first to use their layers.
2. Enter the text to find and its replacement.
3. Check the preview, then confirm.

## GOOD USES

- Rename every layer from one naming standard to another in one pass.
- Freeze construction or reference layers in every viewport before plotting.
- Isolate the layers of one object to work on it, then restore the exact previous state.
- Clean up a drawing received from others that has many near-duplicate layer names.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
