# Using Foliowake on Android

[English](EN-Android) · [Русский](Чтение-на-Android) · [Қазақша](KK-Android) · [Guide home](EN-Home)

The Android app works as a standalone library. Internet access is required for online OPDS catalogs, the initial download of some voices, and update checks on GitHub. Connecting to your home library is optional.

![Foliowake's Android library with the book list, filter controls, and search](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/android-library.webp)

## Add your own books

1. Open **Library**, then open its actions menu.
2. Select **Choose files**, **Import from Downloads**, or **Find books in a folder**. The import screen also offers a scan of shared internal storage.
3. Confirm your selection and wait for import to finish. Open **On this device** to find books you can read offline.

The phone scanner looks for FB2, EPUB, MOBI, CBR, CBZ, and ZIP. Foliowake skips duplicate files on a repeated import. Use the system file picker to select individual files. On newer Android versions, scanning **Downloads** or shared storage may require all-files access. You can revoke it in Android settings.

In 0.3.3 or later, choose **On this device** to filter downloaded books by genre, language, and format, even when the server is unavailable. An imported CBR appears in the device’s format filter right away. Applying a filter closes the panel and shows the results.

![Selecting EPUB and ZIP files on Android, then opening an imported book](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/android-import.gif)

## Connect to a different home library

Connect your phone to the same Wi-Fi network. Open **Settings → Server → Manage connection** or **Connect a server**. Choose device mode, enter the full HTTPS address, and select **Connect device**. The Synology package uses HTTPS port `17411` by default.

Use **Change server address** when moving the same library together with its key and profiles. When you connect to another library, the previous profile’s saved files, progress, and sync queue remain available when you reconnect to that profile. Keep the previous connection details before switching.

## Take books on a trip

Connect to your home server and open the books you want on your phone ahead of time. Foliowake saves supported books when you open them and may preload some titles from **Reading**. Check **On this device** and try opening the book in airplane mode. Use that check to confirm the file has been saved.

Bookmarks, notes, shelves, and reading progress work offline. When the server becomes reachable, the app syncs pending changes and uploads supported imports. If the same item changed on two devices, go to **Settings → Server → Compare changes**, then choose which version to keep. Device profiles and personal accounts can have different shelves and progress. [Home-server profiles](EN-Home-Server)

For offline listening, save chapter audio or download a compatible voice before you leave. Starting in 0.3.7, a Phonon-enabled ARM64 build can use an installed Shtorm voice for a saved book even when connected to a home server that has no compatible voice. [Offline narration](EN-Narration#prepare-audio-for-android)

## Share a book without a home server

1. In **On this device**, open the book’s **⋯** menu and choose **Share book**.
2. Choose a messaging app or another available option in the Android share menu. Telegram and WhatsApp need internet access to deliver the file.
3. If Bluetooth is missing for the book’s format, choose **Share as ZIP** instead. The ZIP contains the original book.
4. On the receiving phone, tap the attachment and choose Foliowake under **Open with**. If the other app has a **Share** action instead, select Foliowake there. A single book opens after import, and an existing copy opens at its saved position.

These actions are available from 0.3.4. If the book is stored only on the home server, download or open it while connected so you have a local copy to share later.

For uploads to your home library, open the bell icon. It shows queued books, bytes sent and confirmation from the server. After a connection drop, the file stays on your phone and the upload can be retried.

<img src="https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.4/docs/media/android-book-sync.png" alt="Android background tasks showing a book upload at 85%" width="360">

### Send a book directly to Foliowake nearby

Connect both devices to the same Wi-Fi network or a hotspot that allows its devices to communicate. Internet access and a home server are unnecessary. You can send one saved book of up to 128 MiB at a time.

1. On the sender, open the book menu and choose **Send to nearby Foliowake**. On the receiver, open the bell menu and choose **Receive nearby**.
2. Show the QR code on either device and scan it on the other. Starting in 0.3.8, a system QR scanner can open the invitation in Foliowake if it passes the `foliowake://transfer` link to Android as an `ACTION_VIEW` intent. If the scanner opens a web search or does not offer Foliowake, use **Scan QR code** in **Receive nearby** or **Send to nearby Foliowake** instead. If your BOOX has no camera, show the code on BOOX and scan it with your phone. You can also copy the invitation and paste it in the other app.
3. The receiver checks the book and selects **Accept**. Both devices show transfer progress. The reader opens automatically after the file is verified. Create a new invitation to retry an interrupted transfer.

## Update the app

1. Open **Settings → Server → Check for updates**. If an update is already available, the update button may appear in its place.
2. Read the release notes, select **Update**, and wait for the download.
3. Confirm installation in Android’s installer. If Android asks for permission, allow Foliowake to install the downloaded APK and retry.

Starting with version 0.3.1, Foliowake checks your home server first, then looks for the latest public stable GitHub release if the server has no suitable build. GitHub update checks work without a GitHub account. The app offers a build newer than the installed version. An in-place update requires the same application ID and signing certificate. To move to 0.3.1 from a version without GitHub updates, use your home server or install the official APK manually. [Foliowake releases](https://github.com/mak-alex/foliowake/releases/latest) · [Android app signing](https://developer.android.com/studio/publish/app-signing)

Version 0.3.4 may miss a published update when GitHub rate-limits requests. Connect to a home server that serves the new APK, or download the official APK and install it over your existing app. Starting with 0.3.5, the app checks the GitHub Releases page when the API rate limit is reached. [Official releases](https://github.com/mak-alex/foliowake/releases/latest)

If a download stops, check for updates again. If Android reports a signing problem, compare where the installed and downloaded APKs came from. Before uninstalling, make sure your important records have synced or been exported. [Update troubleshooting](EN-Help#android-does-not-offer-an-update)
