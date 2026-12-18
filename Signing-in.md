# Signing in

**EasyPDM → Log in…** (or the last toolbar button). FreeCAD never sees your password: you
approve the sign-in in the browser where you are already logged in to EasyPDM.

1. Enter your server's address the first time (for example `http://192.168.1.10:5000`; later it
   is filled in) and click **Log in in the browser**.
2. FreeCAD shows a code and EasyPDM opens in your browser:

   ![FreeCAD's sign-in window showing the code](images/login-dialog.png)

3. Check that the browser shows **the same code** and click **Allow**:

   ![EasyPDM in the browser asking whether to let FreeCAD sign in](https://raw.githubusercontent.com/wiki/pawelcel/EasyPDM/images/device-login.png)

   EasyPDM also shows the address of the computer that asked — in red when it is not the
   computer you are approving it on. Deny a request you did not start.

FreeCAD then stays signed in, also after a restart, until you log out. The login is a token
of its own, listed under **Settings → Users** in EasyPDM, where it can be revoked; it is kept
in your system's secret storage, not in FreeCAD's settings file.

The same button then reads **Log out**. The top line of the EasyPDM menu shows who is signed
in, and to which server.

**Log in with password…** is there for servers older than EasyPDM 0.9, which cannot approve a
sign-in in the browser.

If you run Upload or Download while signed out, or after your login was revoked, they start
this sign-in first.
