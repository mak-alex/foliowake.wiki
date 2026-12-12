# Backups and terminal

[English](EN-Backup) · [Русский](Резервные-копии-и-терминал) · [Қазақша](KK-Backup) · [Guide home](EN-Home)

A profile holds your catalog, settings, and reading history. Folders and archives connected as sources stay where you put them. Books added through the graphical import are stored in the profile.

## Where data is stored

By default, Foliowake uses a `libreshelf` directory inside your system’s per-user configuration folder. The directory kept its original name after the app was renamed. If you specified a different folder, check `--data-dir` for the desktop app or `--data` for the CLI. The `--config` argument can point to a separate settings file.

| Data | Location inside the profile |
| --- | --- |
| Catalog, positions, bookmarks, notes, and shelves | `catalog.sqlite` |
| Settings | `settings.json` |
| Files copied by the graphical import | `imports/` |
| Installed voice models | `narration/` |
| Cached covers and rendered pages | `cache/` |

For a portable drive, keep the library and a dedicated profile folder next to each other. Close Foliowake before copying the profile. After moving it, reopen the same profile. If paths to sources changed, update those paths under **Manage sources**. [Connecting and editing sources](EN-Library#connect-a-folder-or-a-large-collection)

## Download or restore a backup

In the owner’s graphical interface, open **Settings → Storage & cache → Backup**, then select **Download backup**. The backup contains positions, statuses, ratings, notes, bookmarks, shelves, settings, and manual metadata edits. Back up book files, connected archives, and cache separately if you need them. Keep profile backups private because they can contain notes and source paths.

To restore, select **Restore profile**, upload the backup, and review the preview report. A good first step is to restore to a separate profile, reconnect your sources, and check that books and bookmarks open.

In PowerShell, replace `./foliowake` with `.\foliowake-cli.exe`. In these examples, `./library` is your current profile and `./restored-library` is a new destination.

```sh
./foliowake backup --data ./library --output ./backup.json
./foliowake restore --from ./backup.json --preview
./foliowake restore --from ./backup.json --data ./restored-library
```

On macOS and Linux, use `--mode merge` or `--mode replace` to restore into an existing profile while it is closed. Preview first with `--preview`. When replacing a profile, Foliowake returns the previous profile’s path for rollback. To keep individual notes outside the app, export Markdown or JSON from **Notes**. [Export notes](EN-Collections#bookmarks-quotes-and-notes)

## Get started in the terminal

```sh
./foliowake demo --data ./demo-library
./foliowake tui --data ./demo-library
```

In the terminal UI, use the arrow keys to move, Enter to open a book, and Ctrl+Q to quit. The bottom row shows available actions in Russian. The terminal reader shows text. For scanned pages or visual PDF layout, open the book in the desktop app or browser.

| Command | What it does |
| --- | --- |
| `demo` | Creates a demo library. |
| `serve --data DIR --addr 127.0.0.1:7410` | Starts the local browser interface. |
| `import --data DIR --path BOOK_OR_FOLDER` | Connects a file source. Use `--kind inpx` and `--archive-root` as needed for INPX. |
| `scan --data DIR --id SOURCE_ID` | Updates records for an existing source. |
| `list --data DIR --q QUERY` | Searches the library. Supports `--language`, `--format`, and `--limit`. |
| `inspect --path FILE` | Shows a file’s metadata without importing it. |
| `export-notes --data DIR --output notes.json` | Exports notes and bookmarks to JSON. |
| `verify --data DIR` | Checks SQLite integrity. |
| `doctor --data DIR` | Shows the profile path, version, and PDF tool diagnostics. |

Close any desktop app using the profile before running diagnostics from the terminal. [CLI reference in Russian](https://github.com/mak-alex/foliowake/blob/v0.3.1/docs/USER_GUIDE.md#команды-cli)
