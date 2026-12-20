# Book narration

[English](EN-Narration) · [Русский](Озвучка-книг) · [Қазақша](KK-Narration) · [Guide home](EN-Home)

Open an FB2, EPUB, MOBI, AZW3, or TXT book and select **Listen**. Foliowake scrolls the text and highlights the phrase being spoken. Choose **Pause** to continue reading from the same place. Use the narration menu to choose a voice, model, and playback speed.

![Narration in the browser highlights each phrase as the book plays, then the reader adds a bookmark](https://raw.githubusercontent.com/mak-alex/foliowake/v0.3.1/docs/media/web-reader.gif)

## Set up a voice on your computer

Voice models are installed separately. If you need to set one up, download the source archive for your Foliowake version and install Python 3.12. Close Foliowake, open a terminal in the source folder, and pass the `narration` directory inside your profile to the installer.

```sh
python3.12 scripts/install-narration.py "/path/to/your/profile/narration"
```

Replace the quoted path with your own. On Windows, use `py -3.12` if you have Python Launcher installed. The initial download requires internet access. After installation, launch Foliowake, open a book, and check the voice list. The computer can synthesize speech for its browser interface and for connected Android devices. Available models depend on the installed components and their licenses. [Voice models and licenses](https://github.com/mak-alex/foliowake/blob/v0.3.8/docs/THIRD_PARTY.md) · [Find your profile folder](EN-Backup#where-data-is-stored)

## Prepare audio for Android

1. **Save narration for a chapter.** Connect to a home server with a voice installed and open the book. Use the bell icon to open **Background tasks**, select **Save chapter narration**, and wait for it to finish. With the book and its audio saved, that chapter plays offline.
2. **Download a voice to your phone.** In a Phonon-enabled ARM64 build, open **Background tasks → Offline voices**. Download **Shtorm Slow Q8** or **Shtorm Fast Q8**. The app can use the installed model for a book under **On this device** when your home server is unavailable. Starting in 0.3.7, this also works while connected to a server with no compatible voice.

Before a trip, open the saved book and try listening to the chapter you want. Voice models use storage space, and preparing the first passage can take time.

## Russian pronunciation and word stress

Starting in Foliowake 0.3.8, Russian narration uses surrounding words to resolve some ambiguous spellings and stress patterns, both on the server and with an installed Shtorm voice on Android. For example, «Все готово» is spoken as «Всё готово», «обо всем» as «обо всём», and «мы все устали» keeps its plural meaning. Explicit ё and stress marks are respected. Ambiguous contexts may still require a reader's correction.

Select a single Russian word in the reader and choose **Word stress**. Pick the desired pronunciation under **In this book** or **In all books** in the current profile. The book-specific preference takes priority. Choose **No correction** to remove the corresponding entry. If your selected voice supports preview, you can select **After saving, narrate from the selection**. The original text, highlighting and reading position are preserved.

On Android, save the book and select an installed Shtorm voice to hear a correction locally. Previously downloaded chapter audio remains playable and may contain the earlier pronunciation. Update the home server as well as the app to use the new pronunciation for fresh server-generated audio. When an older prepared fragment is the only available audio offline, it can still play.

## If the button is unavailable or the audio stops

- Open a supported text format. This narration mode requires text from an ebook, so it excludes PDF pages and scans.
- Open **Background tasks** to see whether a model is downloading or a chapter is being prepared. You can check for voices again or cancel preparation.
- If your home server generates the audio, check its connection. To listen offline, save the book and either save chapter audio or install a compatible voice model.
- While listening in the background on Android, use the system playback controls when available. Foliowake carries your position back to the reader.
