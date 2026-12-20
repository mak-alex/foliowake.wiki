# Foliowake user guide

[English](EN-Home) · [Русский](Home) · [Қазақша](KK-Home)

Foliowake organizes the ebooks and comics you already have. Read and listen on one device, or open your home library in a browser or on Android.

[Get Foliowake 0.3.8](https://github.com/mak-alex/foliowake/releases/tag/v0.3.8) · [Installation and checksums](EN-Installation). The screenshot shows the 0.3.5 sample library.

Choose English, Русский, Қазақша, or your system language in [Settings](EN-Installation#interface-language).

## Choose your setup

- **Keep your library on your computer.** Run the desktop app or the local web reader on macOS, Windows, or Linux. Point Foliowake at your existing book folders, ZIP archives, or ZIP + INPX collections. Book files stay in their original locations. [Desktop setup](EN-Installation#desktop) · [Connect a folder or an archive](EN-Library#connect-a-folder-or-a-large-collection)
- **Read offline on Android.** Import files or find books in a phone folder. Open saved books under **On this device**. Bookmarks, notes, and shelves also work offline. If you connect a home library over HTTPS, changes sync to the same profile when the connection returns. [Import books and read offline](EN-Android) · [Set up home sync](EN-Home-Server#start-the-server-and-connect-a-phone)
- **Use a Synology NAS.** For DSM 7 on the v1000 platform, install the published SPK through Package Center and select your existing book folders. You can keep ZIP archives and their INPX index together on the NAS. Enable the HTTP reader for browsing on your home network, or use HTTPS for profiles and sync. [Install on Synology](EN-Home-Server#install-on-synology-dsm) · [Work with ZIP + INPX](EN-Library#book-and-comic-indexes)

## Read, find, and listen

- Open FB2, EPUB, DRM-free MOBI and AZW3/KF8, TXT, and PDF. Read CBR and CBZ comics in either direction or use continuous scrolling. [Reader and formats](EN-Reader)
- Search your library by title, author, or series. Browse OPDS 1.2 feeds and save books when a catalog provides downloads. [Library and search](EN-Library#find-a-book) · [OPDS catalogs](EN-OPDS)
- Use text-to-speech in supported ebook formats. The reader highlights the spoken passage so you can return to the text at the same place. Download a compatible voice in advance to listen offline on supported Android ARM64 builds. [Narration and offline voices](EN-Narration)

![Foliowake on macOS with filters on the left, book covers in the middle, and details for the selected book on the right](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.5/docs/media/desktop-library.webp)

## Where to start

| I want to | Guide |
| --- | --- |
| Install Foliowake and open my first book | [Installation and first launch](EN-Installation) |
| Add books, a folder, a ZIP archive, or an INPX collection | [Library and search](EN-Library) |
| Find a book in an online catalog | [OPDS catalogs](EN-OPDS) |
| Adjust the reader, open a scanned PDF, or add a bookmark | [Reader and formats](EN-Reader) |
| Turn on narration or prepare audio for a trip | [Book narration](EN-Narration) |
| Organize books on shelves and export my notes | [Collections and notes](EN-Collections) |
| Build a study note, mark a PDF, and review with cards | [Study with Foliowake](EN-Study-workflows) |
| Read offline, sync my phone, or update the APK | [Android](EN-Android) |
| Connect a phone or add a family profile | [Home server](EN-Home-Server) |
| Back up a library, move it, or use the terminal | [Backups and terminal](EN-Backup) |
| Troubleshoot a problem or report a bug | [Help and FAQ](EN-Help) |

Your files live on your device or on the home server you choose. An internet connection is required to browse online OPDS catalogs, check GitHub for Android updates, or download a voice model for the first time.

[Download Foliowake](https://github.com/mak-alex/foliowake/releases/latest) · [Release notes in Russian](https://github.com/mak-alex/foliowake/blob/v0.3.8/CHANGELOG.md)

## Contributing

The [roadmap](https://github.com/mak-alex/foliowake/issues/13) links to issues with context and acceptance criteria. If your request is missing, [open an issue](https://github.com/mak-alex/foliowake/issues/new) with your use case, platform, and expected behavior.

For a code contribution, create a branch and open a [pull request](https://github.com/mak-alex/foliowake/pulls). Explain the change, link the issue with a reference such as `Fixes #1`, and list the checks you ran. GitHub Actions runs the project's checks before merge. Version tags trigger release packaging.
