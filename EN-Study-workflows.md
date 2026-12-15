# Study with Foliowake

[Русский](Работа-и-учёба) · [Қазақша](KK-Study-workflows) · [Collections and notes](EN-Collections) · [Reader and formats](EN-Reader)

Open the demo library to follow these examples. Use **Океан подо льдом** and **Архитектура тишины** for study notes and cards, and **The Geometry of Quiet** for PDF annotations.

## Build a study note with links back to the books

1. Open **Океан подо льдом**, select a short passage, and choose **Note**. Add a comment and save it. In **Notes**, find the entry and choose **Copy annotation link**.
2. Open **Collections** and create a **Regular shelf** named “History course”, or use the **Collection actions** menu on an existing regular shelf. Choose **Study notes → New study note**.
3. Enter a title and your notes. Paste the copied link into **Link to quote** and select **Save**. To attach a quote from another book, reopen the saved study note and add the next link.
4. Select **Open source** next to a quote to return to its place in the book. **Export Markdown** saves the text, quotes, and links. To follow an exported link, use the same library and profile with access to the book.

On Android, connect to a server that supports study notes and open the note you want to use on a saved regular shelf before going offline. You can create and edit study notes on that shelf and attach links to quotes from notes saved on the device. Drafts sync when you reconnect to the same profile. If you see **Review conflict**, compare the two versions and confirm the merge.

![Study note with quotes from two books and source links](./images/study-note-0.3.6.png)

## Mark a PDF and download a copy

1. Open **The Geometry of Quiet** in **Page** mode. Choose **Mark PDF area** and drag a rectangle over a part of the page. On a narrow screen, find the action under **Reading tools**.
2. Enter a comment and choose **Save**. Open the entry from **Bookmarks & notes → Notes** to return to the marked physical page and area.
3. In the browser or desktop app, choose **Export annotated PDF** in the same panel. Select the entries and choose **Download PDF**. The copy preserves the selected text notes, highlights, and area comments along with annotations already embedded in the PDF. The original file stays intact.

Export supports unencrypted PDF 1.4 and later. Text highlights need coordinates for every selected word. You can comment on a rectangle in an image-only scan. If a mark refers to a different version of the file, mark the area again before exporting.

On Android, area comments work offline on a saved PDF. If the device supports pen input, choose **Reading tools → Draw with pen** and use a stylus. Scroll the page with your finger. **Undo stroke** removes the last line, and **Erase stroke** lets you pick a line with the stylus. Annotations sync with a server that supports them. Pen strokes stay in Foliowake and are excluded from PDF export, which runs in the browser or desktop app.

![Marked PDF region with a comment](./images/pdf-region-0.3.6.png)

![Selecting an annotation before downloading the PDF copy](./images/pdf-export-0.3.6.png)

## Review your notes with cards

1. In **Notes**, find the entry from the first example and choose **Make card**. Enter a question and an answer, then save. Each entry has one card, which uses its tags and links to the original passage.
2. Choose **Review cards → Show answer**. Choose **Remembered** to schedule the next review or **Review later** to bring the card back in ten minutes. **Open source** returns to the passage in the book.
3. To use Anki, choose **Export Anki TSV**. The export respects the Notes filters and includes cards that are due later. In Anki, choose the Basic note type and map the Front, Back, and Tags fields.

On Android, cards from notes saved on the device work offline. Edits and the review schedule sync when you reconnect to the same profile on a server with card support. Separate export buttons let you choose cards from the device or the server.

![Review card with its answer and rating buttons](./images/review-card-0.3.6.png)
