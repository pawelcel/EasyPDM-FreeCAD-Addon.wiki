# Installation

EasyPDM for FreeCAD comes from its own repository through FreeCAD's **Addon Manager**.

## 1. Add the repository

**Edit → Preferences → Addon Manager**, under **Custom repositories**:

1. click **+** to add a row,
2. paste `https://github.com/pawelcel/EasyPDM-FreeCAD-Addon` as the repository URL and `release` as
   the branch (it holds published releases only; `main` is where work goes on between them),
3. **OK**.

![Edit → Preferences → Addon Manager, the EasyPDM repository added under Custom repositories](images/addon-manager-repository.png)

## 2. Install

**Tools → Addon Manager**, find **EasyPDM**, **Install**, then restart FreeCAD.
Updates arrive the same way: the Addon Manager offers them when the repository has a newer
version. **After an update, restart FreeCAD** — until then the previous version keeps running.

Added before 26.12.10 with the branch `main`? Change it to `release`: `main` still works, but
the Addon Manager then also offers work in progress between releases.

Without the Addon Manager: unpack the zip from the
[latest release](https://github.com/pawelcel/EasyPDM-FreeCAD-Addon/releases) into the `Mod` folder of
FreeCAD's user data — for FreeCAD 1.1 `%APPDATA%\FreeCAD\v1-1\Mod` on Windows,
`~/.local/share/FreeCAD/v1-1/Mod` on Linux, `~/Library/Application Support/FreeCAD/v1-1/Mod` on
macOS — and restart FreeCAD.

## 3. Choose EasyPDM and set the server

Pick **EasyPDM** in the workbench list. Then **Edit → Preferences → EasyPDM**:

![Edit → Preferences → EasyPDM](images/preferences.png)

- **Server address** — your EasyPDM server, e.g. `http://192.168.1.10:5000`.
- **Download folder** — where downloads go and where uploaded documents are saved under
  their EasyPDM name. The **Folder** button on the EasyPDM toolbar sets the same thing; left
  empty, FreeCAD asks once, the first time it needs it, and keeps the answer.
- **EasyPDM menu in every workbench** — the EasyPDM menu also in Part Design, Assembly and
  the rest, not only in the EasyPDM workbench. Off by default.
- **Login kept in** — where your login is stored (Windows: the user's protected storage;
  macOS: the keychain; Linux: KWallet / GNOME Keyring through `secret-tool`), and **Log out**.

Next: [Signing in](Signing-in).
