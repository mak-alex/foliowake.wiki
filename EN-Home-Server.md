# Home server

[English](EN-Home-Server) · [Русский](Домашний-сервер) · [Қазақша](KK-Home-Server) · [Guide home](EN-Home)

The desktop app can share your home library with a phone or other device on the same local network. It serves books from the profile you opened. When the computer is off, you can still read books saved on your phone or listen with saved audio or an installed voice.

## Start the server and connect a phone

1. On your computer, launch Foliowake with the profile you want to share. Open the Foliowake menu and go to **Settings → Server → Phone access**.
2. Check that the server is running. If it is stopped, start it there. Note the **Address for phone**. A typical setup uses your computer’s local network address on port 7410.
3. Join the same network on your phone. In Foliowake for Android, open **Settings → Server → Connect a server**.
4. Choose **As a device** (**Как устройство**), enter the computer’s address or select the discovered server, and choose **Connect device** (**Подключить устройство**). If the owner sent an invitation, open the invitation link or scan its QR code.

The Android connection dialog in 0.3.1 uses the Russian labels shown in parentheses. The server determines which files and reading data the selected profile can access. Use the public Foliowake release page to download the APK and your home-server address to open your own library.

## Choose a connection mode

| Mode | When to use it |
| --- | --- |
| **As a device** (**Как устройство**) | For a profile linked to one phone. Connect on your home network by address or invitation. |
| **Account** (**Учётная запись**) | For a personal profile you open with a nickname or email address and password. Use the secure address from the owner. |
| **By token** (**По токену**) | For the library owner on a trusted network. Use the access token in **Phone access** or the owner’s QR code. |

Family accounts use HTTPS on the next port, typically 7411. In the desktop app, expand **Secure family sign-in**. Use **Invite a reader** for a personal account or **Invite a device** for a device profile. You can share the invitation as a link or QR code. To revoke a device’s access, open **Connected devices**.

After signing in to a personal account, open **Settings → Account** to enable two-factor authentication. Add the provided key to your authenticator app, then confirm with a six-digit code. When prompted in the future, use the current code from that app.

Before using HTTPS, confirm the address and server fingerprint with the owner. Keep access tokens, invitations, and authenticator setup keys out of public links and screenshots.

## Open the library in a browser

On the computer running Foliowake, use the local address that the app shows. On another computer on your home network, use the network address from the owner. If asked to sign in, choose the appropriate mode. The local browser port and phone access port depend on how Foliowake was started.

The `foliowake serve` command opens one profile and listens locally by default. To listen on an external address, enable remote access and configure an access token. Use **Phone access** in the desktop app for family invitations, QR codes, and device management. [Open the local browser interface](EN-Installation#browser-on-the-same-computer)

Use home-server access on a trusted local network. To restrict the desktop app to the current computer, stop the phone-access server in settings or launch with `--mobile-listen=`.

## Install on Synology DSM

Download the stable package ending in `dsm7-v1000.spk` for DSM 7 on supported models such as the DS1621+. Open **Package Center → Manual Install** and select the SPK. Enter the NAS's private IPv4 address and select the book folders. For a nested folder, enter its NAS path, for example `/volume3/Library/Books`. Grant the Foliowake system user read access to the selected folders and restart the package. The profile and incoming Android files use the package's persistent storage. [Download the release](https://github.com/mak-alex/foliowake/releases/latest) · [Synology package instructions](https://github.com/mak-alex/foliowake/blob/main/packaging/synology/README.md)

Enable **HTTP web reader** in the wizard to let devices on your home subnet browse and read without signing in. Choose **Open** in Package Center or visit `http://NAS_IP:17410` with your NAS address. The browser saves its own reading position. For a device profile and sync, connect Android using **Settings → Server → Connect as a device** and `https://NAS_IP:17411`. [DSM browser verification](https://github.com/mak-alex/foliowake/issues/108)

When upgrading through Package Center, leave the folder fields empty to keep existing sources and choose **Сохранить настройку** (Keep current settings) to retain the HTTP-reader setting.

### Install server voices

The 0.3.7 SPK includes a manual installer for Shtorm Slow Q8 and Fast Q8. Prepare a supported Python 3.9 or later with `venv` on the NAS. Downloading the models and Phonon runtime requires internet access. From a DSM administrative session, run the installer as the internal Foliowake package user. It verifies model checksums and trial synthesis before publishing each voice to clients over HTTPS. Check dependency compatibility and synthesis speed on your particular NAS. Back up the model directory together with the profile separately from the SPK upgrade archive. [Manual installation command](https://github.com/mak-alex/foliowake/blob/v0.3.7/packaging/synology/README.md#озвучка-на-сервере)

**Disable or remove a model.** Finish active narration tasks and stop Foliowake in DSM Package Center. In the persistent profile at `/var/packages/Foliowake/var/profile/narration/`, move `providers/shtorm-slow-q8.json` or `providers/shtorm-fast-q8.json` to a private backup folder outside `providers`. Restart the package and check the voice list. To reclaim space after that check, remove the selected model directory `assets/shtorm-slow-q8` or `assets/shtorm-fast-q8` together with its saved manifest. Keep the shared `assets/ruaccent` dictionary, Python runtime and synthesis scripts for the other installed voice. To re-enable a voice whose files are still present, stop the package, restore its manifest and restart. After removing model files, run the standard installer again.

Include the entire `profile/narration` directory in a separate private backup, including manifests, models, dictionaries and Python environments. Moving to another system may require reinstalling the runtime. Builds including [#270](https://github.com/mak-alex/foliowake/pull/270) pin four Python dependencies and create a separate environment when the existing one is incompatible. [Current Synology instructions](https://github.com/mak-alex/foliowake/blob/main/packaging/synology/README.md#озвучка-на-сервере).

## Maintain separate INPX indexes

Foliowake 0.3.5 can maintain `books.inpx` for ebooks and `comics.inpx` for CBR and CBZ. In the desktop app, select a folder under **Sources** and enable automatic INPX updates. On a server, set `maintain_inpx` for the file source. Foliowake writes both indexes under `indices` in its profile. The original folder only needs read access. [INPX setup and export](https://github.com/mak-alex/foliowake/blob/main/docs/USER_GUIDE.md#экспорт-индексов-книг-и-комиксов)

Edit a book's details to correct its title, author, or issue number. Automatic updates pick up catalog changes. For a separate export, use `--format books` or `--format comics`. Keep any original INPX separate from generated files. [Separate INPX indexes](https://github.com/mak-alex/foliowake/issues/114)

In the web app, open the HTTPS address, sign in as the owner, and choose **INPX indexes** for the file source. Enable automatic updates for the first publication. The same dialog shows the status and lets you download the last published copy of each index.

INPX contains metadata, including annotation text when available, and paths to original files. Covers and book contents stay in those files. In testing, INPX-Web 1.5.8 indexed all records and downloaded FB2, CBR and CBZ from ZIP archives, plus loose CBR and CBZ in a subfolder. Root-level comics appeared in search. Downloads for those records failed. The external catalog showed issue `2.5` as `2`. For an export that supports loose comics at the source root, see [Book and comic indexes](EN-Library#book-and-comic-indexes). Foliowake preserved the issue number and paths on reimport. [INPX-Web 1.5.8](https://github.com/bookpauk/inpx-web/releases/tag/1.5.8)

## If the phone cannot connect

Check that Foliowake is running, both devices are on the same network, and the server address is current. Guest Wi-Fi can block connections between devices. If the computer has several network interfaces, choose the address on the network your phone is using. Offline books remain available under **On this device**. [Help and FAQ](EN-Help#android-reports-that-the-server-is-unavailable)
