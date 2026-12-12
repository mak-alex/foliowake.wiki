# Help and FAQ

[English](EN-Help) · [Русский](Помощь-и-частые-вопросы) · [Қазақша](KK-Help) · [Guide home](EN-Home)

## The app will not open

- Extract the entire archive and check that it matches your processor. On 32-bit systems, use the browser launcher included in the archive.
- On Windows, check for Microsoft Edge WebView2 Runtime. On Linux, check for GTK 3 and WebKitGTK 4.1. On Mac, verify the processor type and the source of the archive.
- If Foliowake says the profile is in use, close the other app or server using that data folder. To test independently, start the demo in a separate profile. [Installation and first launch](EN-Installation)

## The library is empty or a book is missing from search

Clear the filters, choose **All books**, and search by author or title. If you connected a folder or INPX, check that the drive is available and update the source. If the files moved, change the path of the existing source. A missing-file label means the catalog entry is still present while the original file or ZIP entry is unavailable. [Library and sources](EN-Library)

## A PDF opens, but search finds no text

A scanned PDF may contain page images only. Try selecting a word in a different PDF with a text layer. On desktop, use `foliowake doctor` to check `pdfinfo`, `pdftoppm`, and `pdftotext`. In 0.3.1, you can view and bookmark scanned pages by page number. Search requires a text layer created outside Foliowake. [PDFs in the reader](EN-Reader#pdf-and-scanned-pages)

## Android reports that the server is unavailable

Open **Settings → Server** on the computer and phone. Check that the server is running, both devices are on the same network, and the addresses match. The network must allow devices to connect to each other. For HTTPS, use your server’s secure address and fingerprint. Books saved locally remain available under **On this device**. [Connect your phone](EN-Home-Server)

## Android does not offer an update

Open **Settings → Server → Check for updates**. Foliowake offers a build when its version is newer. Checking GitHub requires internet access and a published stable release. If your version predates GitHub update checks, use the home server or install the official 0.3.1 APK manually first. [Update the Android app](EN-Android#update-the-app)

## Android refuses to install an APK

Check that the download completed from an official release and Android allows your file-opening app to install it. To update in place, the two builds must have matching signatures. If the signatures differ, verify where each APK came from and make sure important data is safe before changing the installation. [Official Foliowake releases](https://github.com/mak-alex/foliowake/releases)

## Narration is silent or stops when I go offline

Open a book in a supported text format. In **Background tasks**, check whether a model or chapter audio is ready. For offline listening, save the book and either install a compatible voice on the phone or download audio for the chapter ahead of time. [Book narration](EN-Narration)

## Report a bug

Include your Foliowake version, operating system and architecture, where the issue occurs, steps to reproduce it, and the exact error message. For a problem opening a book, include its format and how you imported it. Share only files you can make public. Remove access tokens, invitations, private server addresses, and local paths from screenshots and logs. [Foliowake issues](https://github.com/mak-alex/foliowake/issues)
