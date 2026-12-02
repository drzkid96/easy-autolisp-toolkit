# EASYTEXT

**TEXT TOOLS**

EASYTEXT gathers the text clean-up jobs that usually take many clicks: rotating text to match linework, merging several pieces of text into one, converting TEXT to MTEXT, and fixing MText boxes that are too wide. Most commands accept a pre-selection.

17 commands. Type `EASYTEXT` (or `EASYTXT`) in AutoCAD for a numbered menu of all of them, then enter a number or a command name.

## LOAD IT

1. Download [EASYTEXT.lsp](../lisp/EASYTEXT.lsp) or the [EASYTEXT package](../packages/EASYTEXT.zip).
2. In AutoCAD, type `APPLOAD`, select the file and choose **Load**.
3. To load it in every drawing, add it to the **Startup Suite** in the same dialog.

## HOW IT WORKS

- Select text first, then run a command, or run the command and select when prompted.
- PSFR changes every open drawing. Save first.

## COMMANDS

Each command is also available on its own as COMMAND.lsp, with only the code that command needs. The animation beside each command shows the drawing before and after.

### ROTATE AND FLIP

#### RTA  (ROTALIGN)

![RTA: Rotate text to a picked angle](images/RTA.gif)

**Rotate text to a picked angle.** Rotates TEXT, MTEXT and multileaders to one angle that you set by picking two points. Each object turns about its own insertion point, so labels stay where they are. Native ROTATE turns everything about one point, which moves the labels.

Use it to:

- Rotate dozens of street names to read along a skewed road in one pass.
- Line up notes with a property line or wall.
- Straighten labels that were rotated by mistake: pick two points on a horizontal line.

#### RTAX

![RTAX: Rotate text to match a line](images/RTAX.gif)

**Rotate text to match a line.** Rotates one piece of text in place to the direction of a line or polyline segment you pick.

Use it to:

- Line up one label with a curb or lane line without measuring the angle.
- Match a dimension note to the edge it describes.
- Turn a tag to follow a curved road at one segment.

#### TEXTFLIP

![TEXTFLIP: Flip text upside down](images/TEXTFLIP.gif)

**Flip text upside down.** Turns the upside-down flag on selected TEXT on or off. Position, height and justification stay the same. Run it again to flip back.

Use it to:

- Fix text that reads upside down after a mirror or rotation.
- Flip labels on the far side of a road so they read from the bottom of the sheet.
- Toggle flags on imported text that arrived inverted.

### CONVERT AND MERGE

#### T2M

![T2M: TEXT to masked MTEXT](images/T2M.gif)

**TEXT to masked MTEXT.** Converts TEXT to MTEXT in place, keeping position and justification, and adds a background mask. Objects that are already MTEXT are skipped.

Use it to:

- Make old single-line notes readable over hatching.
- Convert text so it can be wrapped or edited as a paragraph.
- Clean up a converted PDF where every note is single-line text.

#### TXTMRG  (TXTM, TEXTMERGE)

![TXTMRG: Merge text into one MText](images/TXTMRG.gif)

**Merge text into one MText.** Merges TEXT, MTEXT and multileaders into one new masked MText, one source per line, in the order you select them. Type R at the insertion prompt to rotate it by two points first.

Use it to:

- Combine a stack of single-line notes into one editable paragraph.
- Join the lines of a general note that arrived as separate text.
- Gather scattered labels into one note for a legend.

#### TXTMRGROT  (TXTMR)

![TXTMRGROT: Merge text, then rotate](images/TXTMRGROT.gif)

**Merge text, then rotate.** Same as TXTMRG, but always asks for the rotation before placing the merged note.

Use it to:

- Merge notes that must follow a skewed street.
- Build a rotated callout along an angled edge.
- Combine labels on a rotated view in one step.

#### TXTMRGCFG

![TXTMRGCFG: TXTMRG settings](images/TXTMRGCFG.gif)

**TXTMRG settings.** Sets whether TXTMRG and TXTMRGROT keep or delete the original text after merging.

Use it to:

- Keep originals while you test, then switch to delete once you trust the result.
- Set it once to match how you work.
- Delete sources automatically when cleaning up converted drawings.

#### TXT2DIM  (T2D)

![TXT2DIM: Text into a dimension override](images/TXT2DIM.gif)

**Text into a dimension override.** Joins one or more TEXT or MTEXT objects into a dimension's text override, then deletes the text.

Use it to:

- Put a typed note such as 12' TYP into the dimension so the two move together.
- Fold a VARIES note into the dimension it describes.
- Clean up loose dimension notes on a typical section.

#### MTEXT2MLEADER  (MT2ML)

![MTEXT2MLEADER: Leader callout from existing text](images/MTEXT2MLEADER.gif)

**Leader callout from existing text.** Turns up to three pieces of loose text into one multileader callout. Pick the text, then the arrowhead point. The lines are joined with line breaks, the new callout uses the current text size and style with a mask, and the picked text is removed.

Use it to:

- Turn loose notes into a leader callout pointing at the object they describe.
- Join a code and a description into one callout.
- Move text off busy linework onto a leader.

#### UNWRAPTEXT  (UWTX)

![UNWRAPTEXT: MText to a single line](images/UNWRAPTEXT.gif)

**MText to a single line.** Turns multiline MText into one line and fits the box to it. Formatting, layer, mask and rotation are kept.

Use it to:

- Turn a wrapped note into a single line for a table cell or label.
- Fix MText that wrapped after a style change.
- Prepare text for TXTLIST so each note exports as one line.

#### MTFIT  (MTF)

![MTFIT: Fit MText width to contents](images/MTFIT.gif)

**Fit MText width to contents.** Shrinks the MText box width to the text it holds, keeping the current line breaks. Only the box width changes.

Use it to:

- Remove empty margins so masks sit tight to the text.
- Stop oversized MText boxes from covering linework.
- Make grips sit at the true edge of a note for clean alignment.

### COPY AND EDIT

#### CREP

![CREP: Copy text into another object](images/CREP.gif)

**Copy text into another object.** Replaces the text of a target object with the text of a source object. Works across TEXT, MTEXT, multileaders and dimensions.

Use it to:

- Copy the correct wording into a mislabeled tag or leader.
- Make several notes match a corrected one.
- Copy a street name from one label into a leader.

#### CAPP

![CAPP: Append text, delete source](images/CAPP.gif)

**Append text, delete source.** Adds the text of one object to the end of another, then deletes the source.

Use it to:

- Combine two labels into one and remove the leftover.
- Add a size or quantity line to an existing note.
- Merge a stray word back into the note it belongs to.

#### ATT2M

![ATT2M: Attribute values to MText](images/ATT2M.gif)

**Attribute values to MText.** Copies block attribute values into new MText objects. The block itself is not changed. One value can be placed with a preview, and several values are placed at their own positions.

Use it to:

- Pull a code off a tag as plain text without exploding the block.
- Show attribute values as notes for a reviewer who cannot read attributes.
- Copy station or ID values into text for a schedule.

#### QUICKMASK  (QMASK)

![QUICKMASK: Add a background mask](images/QUICKMASK.gif)

**Add a background mask.** Adds a background mask to selected MText and multileaders with text content.

Use it to:

- Make labels readable over hatching or busy linework in one step.
- Mask every callout on a sheet before plotting.
- Mask notes after converting them with T2M.

#### TXTLIST

![TXTLIST: List text and layers](images/TXTLIST.gif)

**List text and layers.** Lists the layer and text of each selected TEXT, MTEXT and multileader at the command line. Nothing is changed.

Use it to:

- Copy a selection's text to paste into a spreadsheet.
- Run a spelling check outside AutoCAD.
- Check which layer each note is on.

#### PSFR

![PSFR: Find and replace in all open drawings](images/PSFR.gif)

**Find and replace in all open drawings.** Finds and replaces TEXT and MTEXT in paper space across every open drawing, then searches again to confirm nothing was missed. A wildcard pattern replaces whole strings, and plain text replaces just the matching part.

Use it to:

- Update a project name or sheet total in every open title block.
- Change a date or revision note across a whole set at once.
- Confirm with the verify line that an old name is gone everywhere.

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
- Update a word or sheet reference in the title blocks of every open drawing at once with PSFR.

## REQUIREMENTS

Full AutoCAD for Windows. The commands use Visual LISP and ActiveX, which AutoCAD LT does not include. Try new commands on a copy of a drawing first.

[Back to all suites](../README.md)
