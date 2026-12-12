# OPDS catalogs

[English](EN-OPDS) · [Русский](Каталоги-OPDS) · [Қазақша](KK-OPDS) · [Guide home](EN-Home)

OPDS is a format for online book catalogs. A catalog publishes book descriptions and links to available editions. In Foliowake you can browse sections, search, and save books from open OPDS 1.2 feeds.

## Open or connect a catalog

1. In **Library**, open the sidebar and find **Sources**.
2. Choose an OPDS source and select **Browse catalog**. The default configuration includes Flibusta OPDS. Catalog availability depends on the provider and your network connection.
3. To connect another catalog on desktop, open **Manage sources → Add source → OPDS catalog**. Enter the direct feed address, select **Preview source**, then choose **Connect**.

If the provider offers a search function, use it in the catalog view. Library search also looks in connected catalogs when your added books yield no matches. The **New in OPDS** shelf shows recent arrivals.

## Download and open a book

Choose an edition and select the download action next to the format you want. If you already have a matching book, Foliowake offers to open it or save a new copy. Available formats and search coverage depend on the feed. Foliowake opens DRM-free catalog files.

On Android, you can use OPDS through the internet when your home server is unavailable. The book is stored on your phone under **On this device**. If sync is configured, the app tries to upload the import when the connection returns. If the server is already available, the downloaded book goes into the active server profile. For a trip, check that your phone has a local copy. [Downloads and sync on Android](EN-Android)

![Browsing an OPDS catalog, finding an edition, and importing an EPUB](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/web-opds.gif)

## If the catalog will not open

Check the direct feed address and network access from the device making the request. A connected home server handles some catalog requests. If you can see the description but the download fails, try another format from the same catalog or try again later. Books already saved stay in your library. [Network troubleshooting](EN-Help)

## Publish your library

In a build with OPDS publishing, sign in as the owner over HTTPS and open **Settings → OPDS catalog**. In the desktop application, open **Settings → Server**. Choose the local sources to share and select **Enable and issue password**.

Add the copied catalog URL, the username `foliowake`, and the issued password to KOReader, Librera, or another OPDS reader. On another device, use an HTTPS address with a certificate that the reader trusts. Access is scoped to the selected sources in the shared library. Use **Revoke access** to disable the catalog.
