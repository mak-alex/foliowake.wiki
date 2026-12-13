# Reader and formats

[English](EN-Reader) · [Русский](Читалка-и-форматы) · [Қазақша](KK-Reader) · [Guide home](EN-Home)

Select a book in **Library**, then choose **Start reading** or **Continue reading**. Foliowake saves your place automatically. In text books, the saved position follows the text when you change fonts or resize the window.

![The browser reader showing the current passage alongside the book tools](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/reader-web.webp)

## Reader controls

- Open **Contents** to jump to a chapter. If the book has no table of contents, use the available section controls.
- Use the magnifying glass to find a phrase in the current book. Use the library search box to search by title instead.
- Open the reading settings to adjust the font, size, spacing, text width, and page or scrolling layout. The high-contrast E-Ink theme reduces visual effects.
- Use **Book only** on mobile or **Focus mode** on desktop to hide the reading controls. Use the exit control to bring them back. On Android, you can also press system **Back**.
- Add a bookmark at your current position, or select text to save a quote or make a note. [Collections and notes](EN-Collections)

![Reading an EPUB offline on Android, jumping through the contents, and opening the full-screen reader](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/android-reader.gif)

## Formats in 0.3.5

| Format | What you can use |
| --- | --- |
| FB2 and FB2.ZIP | Text, chapters, illustrations, footnotes, and the available table of contents. Connect a ZIP with many books as a source. |
| EPUB 2 and 3 | Reflowable text, chapters, navigation, and embedded images. Set fonts and margins in the reader. |
| MOBI, PRC, and AZW | Read DRM-free Mobipocket books. In a hybrid edition, the reader uses the KF8 section. |
| AZW3 and KF8 | Read DRM-free Kindle books with reflowable text, chapters, illustrations, and internal links. |
| TXT and TEXT | UTF-8, UTF-16 LE/BE, and Windows-1251. If characters look wrong, try another encoding in the reader or book details. |
| PDF | Physical pages, zoom, rotation, and two-page view. Searching and selecting words require a text layer and the appropriate PDF tools. |
| CBR and CBZ | Read comic pages with bookmarks, zoom, and saved progress. Choose either reading direction or continuous scrolling. |

**ZIP and INPX** let you import books and connect collections. The reader opens supported books from those sources.

## PDF and scanned pages

On desktop, install Poppler so Foliowake can run `pdfinfo`, `pdftoppm`, and `pdftotext`. On Ubuntu, install `poppler-utils`. With Homebrew, install `poppler`. If the commands are installed but Foliowake cannot find them, set the paths in **Settings → PDF tools** or run `foliowake doctor`.

A scanned PDF opens as page images. You can turn pages, zoom in, and bookmark physical pages. Search and selection use an embedded or recognized text layer.

In builds with OCR, install Tesseract on the computer or home server. Make `tesseract` available to the Foliowake process and install `rus` and `eng` for the languages you want. Open search in the reader and choose **Recognize scanned pages**. The panel shows progress. If you cancel, select the same languages to resume from the completed pages. [Project change](https://github.com/mak-alex/foliowake/pull/163)

Search opens the original physical page and highlights the matching word. Foliowake stores recognized text separately from the PDF. Connected Android clients use the server’s layer for the same file version. Offline search uses embedded PDF text.

## Listen to a book

For an FB2, EPUB, MOBI, AZW3, or TXT book, choose **Listen** in the reader. The screen follows the narration and highlights the current phrase. Pause to pick up the text from the same spot. [Set up narration and offline listening](EN-Narration)
