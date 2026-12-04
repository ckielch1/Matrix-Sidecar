# Matrix-Sidecar

An app for a Matrix-Scroller LED panel (Pimoroni Interstate 75 W): it sends desktop notifications,
messages, emoji, gallery images and timers to the panel through your own free Cloudflare Worker.
For Windows, and for Ubuntu and Debian Linux.

This repository holds only the downloads. No source code, no keys.

Both need Matrix-Scroller firmware 0.4.1 and relay 3.0.1, which the app deploys with **Update the Worker**.

## Windows

[Matrix-Sidecar-0.4.1-win-x64.zip](Matrix-Sidecar-0.4.1-win-x64.zip) (version 0.4.1, about 10 MB)

Needs Windows 11 (x64), the .NET 10 Desktop Runtime and the Windows App Runtime 1.8. If one is missing, the app
offers its download when it starts.

1. Download the zip, right-click it and choose **Extract All**.
2. Open the folder and run **MatrixSidecar.exe**. No admin rights are needed.
3. Follow the app's **Setup guide**: make a Cloudflare API token, then **Deploy the Worker**.

The app isn't code-signed, so Windows SmartScreen may warn the first time: **More info > Run anyway**.

## Linux (Ubuntu and Debian, x64)

[Matrix-Sidecar-0.4.1-linux-x64.tar.gz](Matrix-Sidecar-0.4.1-linux-x64.tar.gz) (version 0.4.1, about 44 MB)

> **Not tested on a Linux PC yet.** It builds for Linux and its pages were checked, but reading notifications,
> Do Not Disturb, the keyring, the tray icon and start at sign-in have not been tried on a real Linux desktop.

Needs a GNOME or KDE Plasma desktop and a keyring (GNOME Keyring or KWallet; without one the app won't save keys
or tokens). Nothing else to install: .NET comes inside the download. Debian's plain GNOME needs the
"AppIndicator and KStatusNotifierItem Support" extension for the tray icon.

1. Unpack it: `tar -xzf Matrix-Sidecar-0.4.1-linux-x64.tar.gz`
2. In that folder, run `sh install.sh`. It copies the app to `~/.local/share/matrix-sidecar/` and adds
   **Matrix-Sidecar** to the Applications menu. No `sudo`.
3. Start **Matrix-Sidecar** from the Applications menu and follow its **Setup guide**.

To remove it, run `sh uninstall.sh`.

**Never paste a key or token into a chat, an email or a file you share.**
