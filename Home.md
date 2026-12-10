# EasyPDM for FreeCAD

An **EasyPDM workbench** for FreeCAD: send the document you work on to an
[EasyPDM](https://github.com/pawelcel/EasyPDM) server, fetch parts and assemblies from it,
and see at a glance which item you have open, who holds its lock and whether the components
of your assembly are the newest files.

![The EasyPDM workbench: its menu, its toolbar and the document panel](images/workbench.png)

Everything EasyPDM adds sits in three places:

| Where | What is there |
|---|---|
| **EasyPDM menu** | Upload, Download, the document panel, the lock, the drawing sheet, Log in / Log out, and at the top who is signed in |
| **EasyPDM toolbar** | Upload, Download, Folder, the document panel, the lock, Log in / Log out |
| **Document panel** (beside the model tree) | the active document's item, its buttons, and for an assembly the state of every component |

## Pages

1. [Installation](Installation) — add the repository to the Addon Manager, install, set the server
2. [Signing in](Signing-in) — approve FreeCAD in the browser, once
3. [Document panel](Document-panel) — the item, the lock, outdated components
4. [Upload and Download](Upload-and-Download) — sending and fetching, and when Upload refuses; where the drawing sheets are

Works with FreeCAD 1.1 and later. Most of it works with any EasyPDM server; signing in through
the browser, opening the item itself in the browser and the outdated-component check need
EasyPDM 0.9 or later.
