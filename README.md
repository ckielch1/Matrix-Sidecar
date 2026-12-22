# Matrix-Sidecar

## Windows

[Matrix-Sidecar-0.4.8-win-x64.zip](Matrix-Sidecar-0.4.8-win-x64.zip)

Windows 11 (x64). The only thing it may need installed is the .NET 10 Desktop Runtime; if it's missing,
Windows offers the download when the app starts.

1. Extract the zip.
2. Run **MatrixSidecar.exe**. If SmartScreen warns, choose **More info > Run anyway**.
3. Follow the **Setup guide** in the app.

## Linux

[Matrix-Sidecar-0.4.8-linux-x64.tar.gz](Matrix-Sidecar-0.4.8-linux-x64.tar.gz) (not yet tested)

1. `tar -xzf Matrix-Sidecar-0.4.8-linux-x64.tar.gz`
2. `sh install.sh` in the unpacked folder.
3. Start **Matrix-Sidecar** from the Applications menu and follow the **Setup guide**.

## macOS

[Matrix-Sidecar-0.4.8-macos-arm64.zip](Matrix-Sidecar-0.4.8-macos-arm64.zip)

macOS 26 or later, Apple silicon.

1. Unzip it and drag **Matrix-Sidecar** into **Applications**.
2. Open it. The app isn't signed with an Apple Developer ID, so the first time macOS says it can't check it: click
   **Done**, then go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. macOS asks
   again after each update.
3. Follow the **Setup guide** in the app. To forward notifications it needs **Full Disk Access** (System Settings >
   Privacy & Security > Full Disk Access). macOS has no public way for an app to read other apps' notifications, so
   Matrix-Sidecar reads Notification Center's own database, and Full Disk Access is the only permission that opens it.
   The app opens that file and macOS's two Focus files (to hold notifications while Do Not Disturb is on), read-only,
   once a second, and never writes to them or logs them, but macOS can't narrow the permission to those files. Without it everything else works; only forwarding stops. Turn it off and on again after each
   update.
