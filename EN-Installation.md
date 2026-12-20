# Installation and first launch

[English](EN-Installation) · [Русский](Установка-и-первый-запуск) · [Қазақша](KK-Installation) · [Guide home](EN-Home)

Open the [latest release](https://github.com/mak-alex/foliowake/releases/latest) and expand **Assets**. Choose the package for your device from the table. The **Source code** archives are for building Foliowake yourself.

| Device | File name ends in | How to install or launch |
| --- | --- | --- |
| Mac with Apple Silicon | `darwin-arm64.zip` | `Foliowake.app` |
| 64-bit Windows on Intel or AMD | `windows-amd64.zip` | `Foliowake.exe` |
| Windows on ARM64 | `windows-arm64.zip` | `Foliowake.exe` |
| 32-bit Windows on x86 | `windows-386.zip` | `Foliowake.cmd`, which opens your browser |
| 64-bit Linux on Intel or AMD | `linux-amd64.zip` | `foliowake-desktop` |
| Linux on ARM64 | `linux-arm64.zip` | `foliowake-desktop` |
| 32-bit Linux on x86 or ARMv7 | `linux-386.zip` or `linux-armv7.zip` | `start-foliowake`, which opens your browser |
| Android 8.0 or later on ARM64, ARMv7, or x86-64 | `android.apk` | The downloaded APK |
| Synology DSM 7 on v1000 | `dsm7-v1000.spk` | Package Center → Manual Install |

The Mac package requires Apple Silicon. On Windows, check **Settings → System → About → System type**. On Linux, `uname -m` typically returns `x86_64` for amd64, `aarch64` for ARM64, and `armv7l` for ARMv7.

## Interface language

In Settings, search for **Interface language**. Select English, Русский, Қазақша, or System language. The choice persists in your profile and works offline. The original book text and metadata are preserved. Use the library language filter separately.

## Desktop

1. Extract the entire ZIP archive into a folder.
2. Launch the file from the table. On a 32-bit system, leave the terminal window open while you read. It keeps the local web server running.
3. In an empty library, select **Try demo library**. When the books appear, select one and choose **Start reading**.
4. To add your own files, open the library actions and select **Import files**. To index a larger collection, connect your existing book folder or INPX index. [Importing books and connecting sources](EN-Library)

**Windows.** The desktop window requires Microsoft Edge WebView2 Runtime for your architecture. [Download WebView2](https://developer.microsoft.com/microsoft-edge/webview2/#download)

**macOS.** Launch `Foliowake.app` from the extracted folder. The app uses an ad hoc signature and lacks Apple notarization. If macOS shows a warning, verify the download source and checksum. [Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445)

**Linux.** `foliowake-desktop` requires a graphical session, GTK 3, and WebKitGTK 4.1. On Ubuntu 24.04 the packages are `libgtk-3-0t64` and `libwebkit2gtk-4.1-0`. The CLI and local browser launcher can run without the desktop window. [WebKitGTK for Ubuntu 24.04](https://packages.ubuntu.com/noble/libwebkit2gtk-4.1-0)

![Desktop demonstration showing a library search, opening a book, and adding a bookmark](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/desktop-catalog.gif)

## Browser on the same computer

The package includes a web interface. To try it with a separate demo profile, open a terminal in the extracted folder and run these commands.

```sh
./foliowake demo --data ./demo-library
./foliowake serve --data ./demo-library --addr 127.0.0.1:7410
```

In PowerShell, replace `./foliowake` with `.\foliowake-cli.exe`. Open [the local library](http://127.0.0.1:7410) and leave the terminal running. If the port is in use, set the address to `127.0.0.1:0` and open the address printed by Foliowake.

The address `127.0.0.1` always refers to the device you are using. On a phone it points to the phone itself. To connect another device, use the home-server address shown in Foliowake. Run one Foliowake process per data folder. [Connecting other devices](EN-Home-Server)

## Android

1. Download the APK from **Assets**, then open it from your phone’s Downloads list.
2. If Android asks for permission, allow the app you opened the APK with to install it. Confirm installation.
3. Launch Foliowake, open **Library**, and choose a file to import. You can open books from your phone as soon as they have been imported.
4. Connect to your computer or download voice models whenever you need them. [Using Foliowake on Android](EN-Android)

## Synology DSM 7

Open **Package Center → Manual Install** and select the SPK. Use the same steps to update with a newer SPK. The home-server guide covers connecting your existing book folder and opening the reader in a browser. [Home server on Synology](EN-Home-Server)

The 0.3.7 SPK also includes the manual Shtorm voice installer. [Server voice setup](EN-Home-Server#install-server-voices)

## Verify a download and update

Download `SHA256SUMS` from the same release. From the download folder, run `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux. If you downloaded only one archive, compare its SHA-256 checksum against the matching line. In PowerShell, use `Get-FileHash -Algorithm SHA256 .\archive-name.zip` to calculate it.

To update the desktop app, close the old version, extract the new package, and open the same profile. If you used Foliowake under its former name LibreShelf, use your existing data folder. [Profile locations and backups](EN-Backup)

### Update from the desktop app

If your portable build offers **Prepare package** under **Settings → Updates**, use it to download and verify an available release. Provenance verification requires GitHub CLI 2.102.0 or later with an active sign-in on github.com.

Choose **Install and restart** when ready. Foliowake saves the profile and starts the new release. If the profile is inside the old installation, the new release is placed beside it and uses the same profile path. Use the launcher in the new folder for future starts.

### Refresh the browser after a server update

When an open tab detects a new server version, choose **Refresh interface**. The reader saves your place before the page reloads. Finish editing or close any open dialog first. The server owner can check for a release under **Settings → Updates** and use the method shown for their installation.

### Update a portable build from the terminal

In TUI builds that offer **Ctrl+K → Проверить обновления Foliowake**, choose it to check for a stable release. On a supported portable installation, **Обновить** asks for confirmation, saves your reading position, and closes the TUI before installation.

On macOS and Linux builds with `--install`, you can run an update from the parent folder of the installation. Close Foliowake and specify your separate profile folder. To verify the build’s provenance, use GitHub CLI 2.102.0 or later with an active github.com sign-in.

```bash
./Foliowake/foliowake check-update --install --data "$HOME/FoliowakeData"
```

Replace `Foliowake` and `FoliowakeData` with your folder names. After verification, the updater switches the installation and prints the locations of the previous build and the profile snapshot. Keep your books, certificates, and scripts in folders outside the installation. [Update and verification details](https://github.com/mak-alex/foliowake/blob/main/docs/INSTALL.md)

#### On Windows

For builds that support installation, close Foliowake and run the PowerShell command from the installation’s parent folder on a local NTFS drive. Choose a separate profile folder. Provenance verification also requires GitHub CLI 2.102.0 or later with an active sign-in.

```powershell
& ".\Foliowake\foliowake-cli.exe" check-update --install --data "$env:USERPROFILE\FoliowakeData"
```

The verified release appears beside the previous one. Start it with the same profile. To roll back, close the new release, move the current profile to a sibling folder, and copy the snapshot to the original profile path before launching the previous release. [Windows instructions](https://github.com/mak-alex/foliowake/blob/main/docs/INSTALL.md)
