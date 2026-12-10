# Upload and Download

## Upload

**EasyPDM → Upload** (first toolbar button, or the Upload button in the document panel) sends
the active document to EasyPDM:

1. FreeCAD saves the document (a new one asks where first).
2. It checks that the document and its components are not older than their files in
   EasyPDM — see below.
3. A document that is not an EasyPDM item yet opens a form in your browser: a new item, or
   attach to an existing one. An item it already belongs to is uploaded straight away, as
   its next version (a released item asks whether to start a new revision).
4. The document is saved under its EasyPDM name in your download folder and uploaded, with a
   preview and, when chosen, a STEP and a drawing's PDF; mass and material go into the item; the EasyPDM
   drawing sheet is filled in. With the STEP goes a light 3D model that EasyPDM 26.12.1 and later
   turn in the browser ([Turning the model in 3D](https://github.com/pawelcel/EasyPDM/wiki/Using-EasyPDM#turning-the-model-in-3d)).

For an assembly, new components are created the same way first, one browser form after
another, and the assembly's BOM is set from its links. The progress shows in the EasyPDM tab
in the browser.

### When Upload refuses

If the document or one of its components is **older than its file in EasyPDM** — someone
uploaded a newer one while you worked — Upload sends nothing and says which:

![Upload refusing because a component has a newer file in EasyPDM](images/upload-blocked.png)

Download the newest files (below), check your assembly with them, then upload again. This
keeps an assembly built on outdated parts out of EasyPDM, and keeps your upload from
overwriting someone else's newer file. The [document panel](Document-panel) shows the same
before you even try.

## Download

**EasyPDM → Download** (second toolbar button): EasyPDM opens in the browser, you pick the
part or assembly there, and FreeCAD downloads its current revision — for an assembly with all
its components — into your download folder and opens it. A file already there at the same
revision is not downloaded again; when the folder holds an older revision of an item, it asks
before downloading the newer one. A summary at the end says what was downloaded and what was
skipped.

## The download folder

Upload and Download work in one folder and do not ask for it each time. **EasyPDM → Folder**
(third toolbar button) chooses it with the system's folder dialog; a message confirms the new
folder, and the next Upload and Download use it. It is the same setting as **Download folder**
in Edit → Preferences → EasyPDM. While no folder is set, the first Upload or Download asks
once and keeps the answer.

![The Folder button on the EasyPDM toolbar](images/folder-button.png)

## Drawing sheets

The EasyPDM A3, A2 and A1 sheets come with the add-on: `freecad/EasyPDM/templates/` in its
folder inside FreeCAD's `Mod` folder (also
[in the repository](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/tree/main/freecad/EasyPDM/templates)).
Start a drawing with **TechDraw → Insert page using template** and one of them; Upload fills its
title block in, and **Refresh drawing sheet** does it without uploading. A document with an
ordinary TechDraw page is offered the EasyPDM sheet on upload. What the title block shows, and
the SolidWorks sheets: [Drawing sheets](https://github.com/pawelcel/EasyPDM/wiki/CAD-Integrations#drawing-sheets)
on the EasyPDM wiki.

On an **assembly's** drawing, the first sheet also gets a **parts list** above the processes
table — number, drawing number, manufacturer / standard, order numbers and quantity of each
component, numbered as the assembly's
structure in EasyPDM — and every **balloon** is set to the number of the component its arrow
points at, so you can place balloons with any text and Upload or Refresh drawing sheet numbers
them. A long list continues in a column to the left; text too long for a title block field is
set smaller until it fits. Needs EasyPDM 0.9.4 or later.

![An assembly drawing: the balloons numbered from the parts list above the processes table](images/drawing-parts-list.png)

![The parts list, the processes table and the title block](images/drawing-parts-list-detail.png)
