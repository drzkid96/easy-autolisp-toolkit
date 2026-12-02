# EASYTEXT

**TEXT AND CALLOUT TOOLS**

EASYTEXT gathers the text clean-up jobs that usually take many clicks: rotating text to match linework, merging several pieces of text into one, converting TEXT to MTEXT, placing construction callouts, and fixing MText boxes that are too wide. Most commands accept a pre-selection.

24 commands. Type `EASYTEXT` (or `EASYTXT`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYTEXT.lsp](../lisp/EASYTEXT.lsp) or the [EASYTEXT package](../packages/EASYTEXT.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Select text first, then run a command, or run the command and select when prompted.
- RCR, RCI, MTEXT2MLEADER, CAPP, CREP, CIREP, PREREM and RCQTO share one settings command, RCCFG: output type (MText or multileader), colors, text height and style, mask, justification and whether sources are deleted.
- The default text style for new callouts is the current text style when the settings are first used.
- PSFR changes every open drawing. Save first.

## COMMANDS

### ROTATE AND FLIP

| Command | Aliases | What it does |
|---|---|---|
| **RTA** | ROTALIGN | Rotates selected TEXT, MTEXT and multileaders to one angle defined by two picked points. Each object turns about its own insertion point. |
| **RTAX** | &nbsp; | Rotates one piece of text in place to the direction of a picked line or polyline segment. |
| **TEXTFLIP** | &nbsp; | Toggles the upside-down flag on selected TEXT. Position, height and justification stay the same. Run it again to flip back. |

### CONVERT AND MERGE

| Command | Aliases | What it does |
|---|---|---|
| **T2M** | &nbsp; | Converts TEXT to MTEXT in place, keeping position and justification, and adds a background mask. Objects that are already MTEXT are skipped. |
| **TXTMRG** | TXTM, TEXTMERGE | Merges TEXT, MTEXT and multileaders into one new masked MText, one source per line. Type R at the insertion prompt to rotate by two points first. |
| **TXTMRGROT** | TXTMR | Same as TXTMRG, but always asks for the rotation first. |
| **TXTMRGCFG** | &nbsp; | Sets whether TXTMRG keeps or deletes the source text after merging. |
| **TXT2DIM** | T2D | Joins one or more TEXT or MTEXT objects into a dimension text override, then deletes the sources. |
| **UNWRAPTEXT** | UWTX | Turns multiline MText into one line and fits the box to it. Formatting, layer, mask and rotation are kept. |
| **MTFIT** | MTF | Shrinks the MText box width to the text it holds, keeping the current line breaks. Only the box width changes. |

### CALLOUTS

| Command | Aliases | What it does |
|---|---|---|
| **RCR** | &nbsp; | Places a REMOVE callout as MText or a multileader, carrying the text of picked objects. |
| **RCI** | &nbsp; | Places an INSTALL callout as MText or a multileader, carrying the text of picked objects. |
| **MTEXT2MLEADER** | MT2ML | Places a callout carrying only the text of up to three picked objects, joined with line breaks. |
| **PREREM** | &nbsp; | Adds a REMOVE line to the start of selected text without moving it. |
| **RCGREEN** | &nbsp; | Colors only the words REMOVE and INSTALL green inside MText, multileaders and dimensions, and leaves the rest of the text as it was. Objects already green are skipped. |
| **RCQTO** | &nbsp; | Tallies REMOVE and INSTALL callouts in a selection and places a summary table as MText. |
| **RCCFG** | &nbsp; | Settings for the callout commands: output type, colors, text height and style, mask, justification, rotation prompt, preview and source deletion. |

### COPY AND EDIT

| Command | Aliases | What it does |
|---|---|---|
| **CREP** | &nbsp; | Replaces the text of a target object with the text of a source object. |
| **CIREP** | &nbsp; | Like CREP, with an INSTALL line added above the copied text. |
| **CAPP** | &nbsp; | Appends the text of one object onto another, then deletes the source. |
| **ATT2M** | &nbsp; | Copies block attribute values into new MText objects. The block is not changed. One value lets you place it with a preview; several are placed at their own positions. |
| **QUICKMASK** | QMASK | Adds a background mask to selected MText and text-content multileaders. |
| **TXTLIST** | &nbsp; | Lists the layer and text of each selected TEXT, MTEXT and multileader at the command line. Changes nothing. |
| **PSFR** | &nbsp; | Finds and replaces TEXT and MTEXT in paper space across every open drawing, then rescans to confirm nothing was missed. A wildcard pattern replaces whole strings; plain text replaces just the matching part. |

## EXAMPLES

### ROTATE LABELS TO MATCH A LINE

1. Select the labels.
2. Type RTA.
3. Pick two points along the line. Each label turns to that angle about its own insertion point.

### MERGE SEVERAL NOTES INTO ONE

1. Type TXTMRG and select the notes.
2. Press Enter, then pick where the merged MText goes. Type R first to rotate it by two points.

### REPLACE A WORD IN EVERY OPEN DRAWING

1. Open the drawings and save them.
2. Type PSFR. Enter the text to find, then the replacement.
3. Read the VERIFY RESULT line at the end. PASSED means no matches remain.

## GOOD USES

- Rotate street names or labels so they read along a curved or angled line.
- Merge several single-line notes into one masked MText note.
- Convert old TEXT to MTEXT with a mask so it stays legible over hatching.
- Place REMOVE and INSTALL callouts on a demolition or improvement plan, then tally them with RCQTO.
- Update a word or sheet reference in the title blocks of every open drawing at once with PSFR.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
