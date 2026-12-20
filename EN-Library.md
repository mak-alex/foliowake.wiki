# Library and search

[English](EN-Library) · [Русский](Библиотека-и-поиск) · [Қазақша](KK-Library) · [Guide home](EN-Home)

The top bar opens the main sections. The Foliowake icon opens **Navigation and filters**. Use **Home** to continue where you left off. In **Library**, you can browse **All books**, **Reading**, **To read**, **Finished**, and **Favorites**.

![The browser library with its filter panel, search field, and book details](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/library-web.webp)

## Customize widgets

Starting in Foliowake 0.3.8, open **Customize widgets** on Home or in the library toolbar. On narrow screens, choose it from **Catalog actions**. Select the Home sections and library recommendations that you want to see, then choose **Save**. You can hide all widgets and enable them again later using the same dialog. Preferences are stored per profile, including separate connected Android profiles. When first opening a separate Android profile, the existing app preferences are used as its initial settings.

Uncheck **New in OPDS** to stop automatically fetching external catalog releases. You can still open the catalog from Sources. An expired external catalog certificate displays an explanation and a retry action. Local reading and the home server remain available.

## Add a few books

1. Open the **Library** actions and select **Import files**.
2. Choose files, or drag them into the desktop window. You can add individual books and ZIP archives that contain books.
3. Select an imported book. On desktop, a click shows the details and a double-click opens the reader. On mobile, open the book details and choose **Start reading** or **Continue reading**.

The file picker and drag-and-drop import copy books into your profile. [Choosing files on Android](EN-Android#add-your-own-books)

## Connect a folder or a large collection

From the sidebar, follow **Sources → Manage sources → Add source**. This area is available to the owner of the desktop or browser library.

| What you have | What to enter |
| --- | --- |
| A folder of books | Select **Book folder** and enter its path. Leave **Include subfolders** checked to scan them as well. |
| A ZIP archive with multiple books | Select **Book folder** and enter the path to the archive or its containing folder. |
| An INPX index and ZIP archives | Select **ZIP + INPX**, enter the path to the INPX file, and specify the ZIP archive folder if needed. |
| An online catalog | Select **OPDS catalog** and enter the feed URL. [OPDS catalogs](EN-OPDS) |

Select **Preview source**, review the result, then choose **Connect**. If you are using the web interface from another computer, use a path on the machine running Foliowake.

An INPX index lists books and the archives containing them. The catalog becomes available during indexing. Foliowake extracts the book from the ZIP when you open it. Use the bell icon to check **Background tasks**.

In **Manage sources**, select a source and choose **Scan** to pick up changes. If you move a folder or a drive, use **Edit source**, enter the new path, and preview it before saving. Editing the existing source preserves its identifier and associated catalog records.

## Book and comic indexes

When the folder menu offers **INPX indexes**, open it and select **Enable automatic updates**. Foliowake keeps `books.inpx` for books and `comics.inpx` for CBR and CBZ. The indexes update after imports, sync, and metadata edits. The same panel shows the status and publication time. You can download the last completed files while a rebuild runs.

Foliowake stores the indexes in its profile. The source folder needs read access. When importing into Foliowake, choose the original file root and preserve the paths relative to it. A description may be stored in the `ANNOTATION` field. Cover images are stored separately from INPX.

For a one-time export, specify the profile, library root, and output file. If two sources refer to the same files, select one with `--id SOURCE_ID`.

```sh
foliowake export-inpx --data PROFILE --archive-root LIBRARY --format books --output INDEX_DIR/books.inpx
foliowake export-inpx --data PROFILE --archive-root LIBRARY --format comics --output INDEX_DIR/comics.inpx
```

Tested with FB2, CBZ, and CBR exports. Polka 0.1.22 and `flib-py` imported titles, authors, and formats. Polka resolved an issue at the top level of a ZIP. Standalone files at the root and nested paths inside a ZIP failed to open in Polka. Its reader cannot display CBR or CBZ. Both importers skip `ANNOTATION`, and `flib-py` reads basic index fields. [Polka 0.1.22](https://github.com/vestigiumincaligne/polka/releases/tag/v0.1.22) · [flib-py](https://github.com/dok2d/flib-py/blob/573ed3d7629086bf06b97fa35540c43fd5948142/inpx2sql.py#L58-L87)

In a separate compatibility test, inpx-web indexed FB2, CBZ, and CBR. Its OPDS server returned the original comic files from a subfolder and from the top level of a ZIP. Standalone comics at the library root appeared in search, but their download returned HTTP 500. OPDS showed the embedded FB2 description and omitted descriptions from the comic index. The test covered search and file delivery. [inpx-web 1.5.8](https://github.com/bookpauk/inpx-web/releases/tag/1.5.8)

To make standalone files at the source root downloadable in inpx-web or Polka, export with `--archive-root` set to the parent of that source folder and set `--id` to the source ID. Set the library root to that same parent when importing. Both programs returned the original CBZ and CBR from the source root, a subfolder, and the top level of a ZIP with this layout.

## Find a book

Starting with Foliowake 0.3.5 for Android, search shows **On this device** results first, followed by **On the server** and **OPDS**. Exact matches rank above approximate matches within a group. You can search with the start of a word, and on-device results stay visible if the connection drops. [Search improvements](https://github.com/mak-alex/foliowake/issues/53)

- Enter a title, author, or series in the library search box.
- Narrow results by genre, language, format, or source. Check active filters if you get fewer results than expected.
- Open **Authors & series** to browse more books by an author or volumes in a series.
- Choose list or cover view. On narrow screens, find additional actions in the `⋯` menu.
- Book details show its description, file information, and **Show excerpt** when text is available.

![Searching for a book and opening its details in the web library](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/web-catalog.gif)

## Series order, reading status, and metadata

Open a book’s details and select **Series reading order**. Numbered volumes appear in reading order. Unnumbered editions are listed separately. Use the star to mark a favorite, or set a reading status or rating. Removing a book from **Reading** keeps your position and bookmarks.

To find a comic issue, search for `#2` or include its series name, such as `Star Guard #2`. Builds with PR #136 support aliases for each book folder. Enter a pair like `Звёздная стража => Star Guard` with the catalog name on the right. On Synology, sign in as the owner over HTTPS and open **Manage sources**. Save the aliases, then select **Apply to filenames** to fill missing metadata for issues already in the catalog. [Comics and manga in the user guide](https://github.com/mak-alex/foliowake/blob/main/docs/USER_GUIDE.md#комиксы-и-манга)

Foliowake generates a title-and-author cover for a book without artwork. The library owner can edit book details and extract metadata from the original files. To use suggestions from external catalogs, enable them in **Settings → Network & metadata**. Check the author, title, and edition before applying a suggestion. [Profile settings and data](EN-Backup)
