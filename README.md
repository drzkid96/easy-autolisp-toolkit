# EASY AUTOLISP TOOLKIT

8 AutoLISP suites with 153 commands for everyday AutoCAD drafting. Each suite is one `.lsp` file. Load it, type the suite name, and pick from the menu, or type any command directly.

**Website:** the `index.html` in this repository, published with GitHub Pages.

## THE SUITES

| Suite | What it covers | Commands | Guide |
|---|---|---|---|
| **EASYSELECT** | Build selection sets by block, dynamic block state, layer, object type, text content, length, width, color, linetype and hatch. These commands only select. They never change the drawing. | 41 | [Guide](guides/EASYSELECT.md) |
| **EASYTEXT** | Rotate, flip, merge, convert and copy text, place REMOVE and INSTALL callouts, add masks, find and replace across drawings, and fit MText to its contents. | 24 | [Guide](guides/EASYTEXT.md) |
| **EASYLAYER** | Rename, freeze and thaw layers by wildcard or selection, freeze and thaw in viewports, isolate layers, uppercase names, and clean up duplicate and working layers. | 12 | [Guide](guides/EASYLAYER.md) |
| **EASYTRANSFORM** | Scale, rotate and move by picked reference points, and scale images or underlays to real-world size. | 5 | [Guide](guides/EASYTRANSFORM.md) |
| **EASYEDIT** | Break, join, split, divide and resize polylines, build offset helpers, and create, copy and manage blocks. | 34 | [Guide](guides/EASYEDIT.md) |
| **EASYCREATE** | Draw guidelines and cross-lines, diagonal hatch marks, edge-pair connectors, dashed pieces and reverse curves as real linework. | 8 | [Guide](guides/EASYCREATE.md) |
| **EASYANNO** | Label arc radii, report arc lengths, tick curve endpoints, and place aligned dimensions with arrows and taper callouts. | 12 | [Guide](guides/EASYANNO.md) |
| **EASYWORKFLOW** | Reload xrefs, clean up and save a drawing in one step, reset the UCS and view, lock viewports, set plot styles, export layouts, list a sheet set, export quantities and reload your LISP files. | 17 | [Guide](guides/EASYWORKFLOW.md) |

## INSTALL

1. Download a suite from `lisp/`, a single-suite zip from `packages/`, or everything in `packages/EASY-AUTOLISP-TOOLKIT.zip`.
2. In AutoCAD, type `APPLOAD`, select the `.lsp` file and choose **Load**.
3. To load it in every drawing, add the file to the **Startup Suite** in the same dialog.
4. Type the suite name (for example `EASYSELECT`) for a numbered menu, or type a command name.

## NOTES

- Full AutoCAD for Windows is required. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include.
- Every command name and alias is unique across the toolkit, so all suites can be loaded together.
- CLEANUP in EASYWORKFLOW uses the layer engine in EASYLAYER. Load both to use it.
- Settings (LAYCFG, LISPYCFG, PSCTB and others) are saved per Windows user.
- Try new commands on a copy of a drawing first, and save before anything that edits in bulk.

## LICENSE

Public domain under the [Unlicense](LICENSE). Use, change and share freely. No warranty.
