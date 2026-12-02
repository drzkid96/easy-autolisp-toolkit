# EASYWORKFLOW

**WORKFLOW TOOLS**

EASYWORKFLOW collects the housekeeping that surrounds drafting: keeping xrefs current, resetting the view, locking viewports, preparing sheets, exporting quantities, and reloading routines while you develop them.

22 commands. Type `EASYWORKFLOW` (or `EASYWF`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYWORKFLOW.lsp](../lisp/EASYWORKFLOW.lsp) or the [EASYWORKFLOW package](../packages/EASYWORKFLOW.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- XRL remembers a saved set of xrefs for each drawing in a small .xrl file beside the drawing. XRLCONFIG edits the set and the save-all option.
- LISPY and PSCTB remember their settings per user.
- QTYBASE writes an Excel workbook. Excel is used only to save the final .xlsx; without Excel the workbook is left as an .xml file that Excel opens directly.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### XREFS

#### XRL

![XRL: Reload xrefs](images/XRL.gif)

**Reload xrefs.** Reloads xrefs in the mode set in XRLCONFIG: Saved reloads the saved set (the default), Select lets you pick from a numbered list, Quick reloads all. Open xref drawings with unsaved changes are saved first when save-all is on. If the saved set is empty, XRLCONFIG opens so you can build it.

Use it to:

- Reload the xrefs you care about without opening the External References palette.
- Save and reload a base map you are editing in another tab.
- Keep heavy xrefs out of routine reloads.

#### XRLA

![XRLA: Reload all xrefs, no prompt](images/XRLA.gif)

**Reload all xrefs, no prompt.** Reloads every xref immediately. When save-all is on, every open drawing with unsaved changes is saved first.

Use it to:

- Reload everything before plotting.
- Refresh all backgrounds after a team update.
- Reload in one command after editing several xrefs.

#### XRLCONFIG  (XRLCFG)

![XRLCONFIG: Xref reload settings](images/XRLCONFIG.gif)

**Xref reload settings.** Sets the XRL mode (Quick, Select or Saved), adds or removes xrefs in the saved set, and turns save-all on or off. The saved set is kept in a .xrl file beside the drawing.

Use it to:

- Build the saved set once per drawing.
- Switch to Select mode for occasional picks.
- Turn save-all off when other people have the xrefs open.

#### XRESETLAYERS  (XREFRESET)

![XRESETLAYERS: Reload xrefs with their own layer settings](images/XRESETLAYERS.gif)

**Reload xrefs with their own layer settings.** Reloads every attached xref with VISRETAIN off, so the xref layers take their color, linetype, lineweight, freeze and plot settings from the xref drawing again. Image references and unused xrefs are skipped, and open xref drawings with unsaved changes are saved first. VISRETAIN is put back afterward.

Use it to:

- Undo stray layer overrides on xrefs and match the source drawings again.
- Pick up layer changes a teammate made inside an xref.
- Reset xref layers before plotting a set.

### VIEW AND UCS

#### CPLAN

![CPLAN: UCS by two points, plan view](images/CPLAN.gif)

**UCS by two points, plan view.** Sets a UCS from an origin and X direction picked on screen, switches to plan view and keeps your zoom.

Use it to:

- Square the view to a skewed street to draft along it.
- Set the start direction for RCURVE.
- Line up ortho and the crosshairs with a rotated building.

#### CWORLD  (CWCS)

![CWORLD: World UCS, plan view](images/CWORLD.gif)

**World UCS, plan view.** Returns to the World UCS and plan view without zooming far out.

Use it to:

- Get back to World quickly without losing your place.
- Reset after CPLAN.
- Fix a view left in a rotated UCS.

#### BOXVIEW

![BOXVIEW: Named view from a rectangle](images/BOXVIEW.gif)

**Named view from a rectangle.** Pick a rectangular polyline. BOXVIEW lines a UCS up with its bottom edge, zooms to it, saves a named view with that UCS, and returns you to your previous view. Repeats until Enter. Type S for settings.

Use it to:

- Make named views of a long corridor, one per sheet frame.
- Set up viewports quickly from saved views.
- Save views of rotated areas with their UCS.

### VIEWPORTS AND SHEETS

#### VPL

![VPL: Lock a viewport](images/VPL.gif)

**Lock a viewport.** Locks one selected viewport.

Use it to:

- Lock a viewport after setting its scale.
- Protect a carefully framed view from accidental zooms.
- Lock one viewport while you edit another.

#### VPU

![VPU: Unlock a viewport](images/VPU.gif)

**Unlock a viewport.** Unlocks one selected viewport.

Use it to:

- Unlock one viewport to adjust it.
- Reframe a single view.
- Change the scale of one viewport.

#### VPLA

![VPLA: Lock all viewports](images/VPLA.gif)

**Lock all viewports.** Locks every viewport in the drawing and reports how many.

Use it to:

- Lock every viewport before a set goes out.
- Protect all sheets at once.
- Check how many viewports a drawing has.

#### VPUA

![VPUA: Unlock all viewports](images/VPUA.gif)

**Unlock all viewports.** Unlocks every viewport in the drawing and reports how many.

Use it to:

- Unlock every viewport to revise a set.
- Rescale sheets after a plot scale change.
- Reframe views after a design shift.

#### VP2NV

![VP2NV: Viewports to named views](images/VP2NV.gif)

**Viewports to named views.** Visits every viewport on every layout and saves a named view of what it shows, together with a matching UCS, so rotated views keep their twist. Views are named after the layout, numbered top to bottom and left to right when a layout has more than one. Locked viewports are unlocked for the step and locked again.

Use it to:

- Save every sheet's view as a named view for later reuse or a new layout.
- Rebuild sheets in another drawing from the same views.
- Keep a record of each viewport's view and rotation.

#### PSCTB

![PSCTB: Assign a plot style to every layout](images/PSCTB.gif)

**Assign a plot style to every layout.** Assigns one plot style table to every layout, including Model, and remembers the last table used.

Use it to:

- Make every layout plot with the same plot style in one step.
- Switch a set from color to monochrome plotting.
- Fix layouts that came in with different plot styles.

#### EXPLAYALL  (ELA)

![EXPLAYALL: Export every layout to its own DWG](images/EXPLAYALL.gif)

**Export every layout to its own DWG.** Exports each paper space layout to its own drawing in a Layouts folder beside the current drawing.

Use it to:

- Split a multi-layout drawing into one file per sheet for submittal.
- Share single sheets with a team that works sheet by sheet.
- Archive each sheet on its own.

#### DSTTREE

![DSTTREE: Sheet set file tree](images/DSTTREE.gif)

**Sheet set file tree.** Reads a sheet set (.dst) file and writes a text tree of its drawings with each sheet number and title. Nothing is changed.

Use it to:

- See which drawings a sheet set uses and where they live.
- Check sheet numbers and titles without the Sheet Set Manager.
- Document a set for a transmittal.

### DRAW ORDER

#### D2B

![D2B: Send to back by type](images/D2B.gif)

**Send to back by type.** Sends objects to the back, but only the object types and xrefs set in D2BCFG. With nothing set, everything selected goes. Objects can be pre-selected, or type A to act on the whole drawing.

Use it to:

- Send every hatch to the back so linework draws on top.
- Push xref backgrounds behind your own drawing.
- Clean up draw order after pasting from another drawing.

#### D2F

![D2F: Bring to front by type](images/D2F.gif)

**Bring to front by type.** Brings objects to the front, filtered the same way as D2B.

Use it to:

- Bring text and dimensions above everything else.
- Put new linework above a background.
- Fix labels hidden under hatches.

#### D2BCFG

![D2BCFG: D2B and D2F filter](images/D2BCFG.gif)

**D2B and D2F filter.** Sets the filter used by D2B, D2F and IMGD2B: a list of object types such as HATCH,IMAGE, whether xrefs are included, and wildcard names for the xrefs. Settings last for the AutoCAD session.

Use it to:

- Limit D2B to hatches and solids.
- Include only aerial or survey xrefs by name.
- Reset the filter so D2B acts on everything.

#### IMGD2B

![IMGD2B: Images and underlays to back](images/IMGD2B.gif)

**Images and underlays to back.** Sends every raster image, PDF, DWF and DGN underlay and OLE object in the drawing to the back in one step, with no selection. Xrefs are included too when D2BCFG has them turned on.

Use it to:

- Put aerials and scanned plans behind the drawing.
- Push PDF underlays back after attaching them.
- Fix draw order in drawings that collect images over time.

### QUANTITIES

#### QTYBASE

![QTYBASE: Quantity workbook from the drawing](images/QTYBASE.gif)

**Quantity workbook from the drawing.** Writes an Excel workbook of raw totals by layer and object type: lengths, areas, block counts with attributes and dynamic states, text, multileaders, dimensions, and a count of repeated content. Without Excel, it leaves an .xml file that Excel opens directly.

Use it to:

- Start a quantity estimate from every length, area and block by layer.
- Compare two versions of a plan by their totals.
- Count signs by type and state for a schedule.

### LISP

#### LISPY  (RELOADLISP)

![LISPY: Reload recently saved .lsp files](images/LISPY.gif)

**Reload recently saved .lsp files.** Loads every .lsp file in your folder that was saved within the last few hours, newest first, and lists each with its age.

Use it to:

- Edit a routine, save it and test it straight away without APPLOAD.
- Reload a set of routines after a change in one command.
- See which files you changed today.

#### LISPYCFG

![LISPYCFG: LISPY settings](images/LISPYCFG.gif)

**LISPY settings.** Sets the LISP folder, look-back hours, subfolder scanning, folders to skip, a name filter and whether to save after reloading.

Use it to:

- Set your LISP folder once.
- Widen the look-back window after a long session.
- Skip archive folders.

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
- Square the UCS and view to a sheet frame so you can draft along it, then save that as a named view.
- Export a raw quantity workbook of every layer, block, hatch and text string as the start of a cost estimate.
- Reload the routines you just edited without retyping paths in APPLOAD.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
