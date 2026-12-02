# EASYLAYER

**LAYER TOOLS**

EASYLAYER handles the layer chores that the Layer Properties Manager makes slow: renaming many layers with a pattern, freezing a set in every viewport, and keeping working layers off the plot.

9 commands. Type `EASYLAYER` (or `EASYLYR`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYLAYER.lsp](../lisp/EASYLAYER.lsp) or the [EASYLAYER package](../packages/EASYLAYER.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Wildcard prompts take standard patterns. Text with no asterisk is treated as a contains match, so SIGN finds every layer with SIGN anywhere in its name.
- FLAYFREEZE, FLAYTHAW, VPLAYFRZ and VPLAYTHW ask for Wildcard or Select. Wildcard takes typed patterns; Select uses the layers of picked objects.
- Viewport commands act on every viewport of the current layout and need a layout tab to be active.
- LAYCFG holds the pattern lists used by NOPLOTLAYFRZ. Settings are saved per user.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### RENAME

#### FLAYRENAME  (FLRN, LAYRN)

![FLAYRENAME: Rename layers by find and replace](images/FLAYRENAME.gif)

**Rename layers by find and replace.** Renames layers by find and replace. The layers are those of a pre-selection, or ones you pick in a dialog. A preview lists every new name before anything changes.

Use it to:

- Swap a layer prefix to move a drawing to a new standard.
- Fix a misspelled word across every layer that uses it.
- Rename a consultant's layers to match yours before merging.

#### LCAPS  (LAYCAP)

![LCAPS: Uppercase every layer name](images/LCAPS.gif)

**Uppercase every layer name.** Changes every layer name, except xref layers, to capitals.

Use it to:

- Make layer names consistent before merging drawings.
- Meet a standard that requires uppercase names.
- Clean up mixed-case names from different sources.

### FREEZE AND THAW

#### FLAYFREEZE  (FLFRZ)

![FLAYFREEZE: Freeze layers](images/FLAYFREEZE.gif)

**Freeze layers.** Freezes layers by wildcard or by picking objects. The current layer is skipped.

Use it to:

- Freeze every *TEXT* layer in one step to check linework.
- Freeze the layers of a few picked objects to clear the view.
- Freeze all reference layers with a pattern such as *REF*.

#### FLAYTHAW  (FLTHW)

![FLAYTHAW: Thaw layers](images/FLAYTHAW.gif)

**Thaw layers.** Thaws layers by wildcard or by picking objects.

Use it to:

- Thaw the same set back by pattern.
- Bring back one group of layers without opening the Layer manager.
- Thaw layers by picking objects in an xref.

#### VPLAYFRZ  (VPLAYFREEZE)

![VPLAYFRZ: Freeze in all viewports](images/VPLAYFRZ.gif)

**Freeze in all viewports.** Freezes layers in every viewport of the current layout, by wildcard or by picking objects.

Use it to:

- Hide reference layers in every viewport of a sheet at once.
- Freeze annotation from another sheet scale in all viewports.
- Clean up a layout without visiting each viewport.

#### VPLAYTHW  (VPLAYTHAW)

![VPLAYTHW: Thaw in all viewports](images/VPLAYTHW.gif)

**Thaw in all viewports.** Thaws layers in every viewport of the current layout.

Use it to:

- Show those layers again across the sheet.
- Undo a viewport freeze without opening each viewport.
- Bring back a layer that was frozen in some viewports only.

#### VPLAYTHAWALL  (VPLTA)

![VPLAYTHAWALL: Thaw every layer in all viewports](images/VPLAYTHAWALL.gif)

**Thaw every layer in all viewports.** Thaws every layer in every viewport of the current layout, with no prompts.

Use it to:

- Reset a layout whose viewports have collected freezes over time.
- Start a sheet over before setting new viewport freezes.
- Find a missing object that was hidden in one viewport.

#### NOPLOTLAYFRZ  (NPLF)

![NOPLOTLAYFRZ: Freeze and no-plot working layers](images/NOPLOTLAYFRZ.gif)

**Freeze and no-plot working layers.** Freezes and sets to no-plot every layer matching the freeze patterns in LAYCFG, by default names containing NOPLOT, NPLT, NOPLT, WORKING or FRZ. Layers matching the no-plot-only patterns, by default LAYOUT, are set to no-plot but never frozen.

Use it to:

- Make sure working layers never plot, run before every submittal.
- Hide construction layers in one step.
- Apply the office plot rule to drawings from other people.

### SETTINGS

#### LAYCFG

![LAYCFG: Layer pattern settings](images/LAYCFG.gif)

**Layer pattern settings.** Sets the freeze patterns and no-plot-only patterns used by NOPLOTLAYFRZ. Settings are saved for your Windows user.

Use it to:

- Set your office layer patterns once.
- Add a project-specific working layer pattern.
- Reset to the defaults when patterns get muddled.

## EXAMPLES

### HIDE REFERENCE LAYERS ON A SHEET

1. Open the layout tab.
2. Type VPLAYFRZ, choose Wildcard and enter a pattern such as *REF*.
3. Those layers freeze in every viewport on the sheet. VPLAYTHW brings them back.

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
- Freeze working and reference layers before every plot.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
