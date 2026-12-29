# RenameCleanNames

A small Windows Explorer right-click tool that removes tracker and watermark text, such as `Song (somesite.com).mp3` or an audio Title tag that reads `Song - somesite.com`, from file names, folder names and audio metadata.

Right-click a folder, choose **Rename with Clean Names**, review the list of changes, then confirm.

## What it does

- Walks the clicked folder and everything inside it, and removes every `(...)` or `[...]` chunk from file and folder names. The clicked folder itself is renamed too. File extensions are kept.
- Also removes bare domain names that are not in brackets, such as `www.example.com`. It recognises domains ending in `.com`, `.net`, `.org`, `.info`, `.biz`, `.co`, `.io`, `.tv`, `.me`, `.cc` and `.to`.
- For `.mp3`, `.m4a`, `.flac`, `.ogg`, `.wav` and `.wma` files, cleans the Title, Artist and Album tags with the same rules, using [TagLibSharp](https://github.com/mono/taglib-sharp).
- Prints every planned rename and tag change and asks `[y/N]` before changing anything on disk.
- Edits tags first, then renames the deepest items first, so renaming a folder never breaks a path already worked out for something inside it.
- Skips a rename if a file or folder with the new name already exists, and never turns a name into an empty string.

## Things to know

- It removes **every** bracketed chunk, including ones you may want to keep, such as `(Live)`, `(Remix)` or `[feat. X]`. Read the preview before you confirm.
- Only the first artist on a file is read. If a file lists several artists and its tags are changed, it is saved with just the cleaned first artist.
- It does not remove a watermark that is part of the embedded cover art image.
- Other file types get file name cleanup only, with no tag changes.

## Data

None. The tool works only on the folder you point it at.

## How to run

### Build

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```
dotnet publish -c Release
```

This produces a single self-contained `RenameCleanNames.exe` for 64-bit Windows in `bin\Release\net8.0\win-x64\publish\`.

### Run from a terminal

```
RenameCleanNames.exe "D:\Music\Some Album"
```

With no argument it cleans the current folder.

### Add it to the Explorer right-click menu

1. Copy `RenameCleanNames.exe` to a permanent place, for example `C:\Tools\RenameCleanNames\RenameCleanNames.exe`.
2. If you used a different path, edit `install.reg` to match.
3. Right-click `install.reg` and choose **Merge**, or run `reg import install.reg` from an administrator PowerShell.
4. Right-click any folder in Explorer and choose **Rename with Clean Names**.

### Remove it from the menu

From an administrator PowerShell:

```
reg delete "HKEY_CLASSES_ROOT\Directory\shell\RenameWithCleanNames" /f
```

## Example

```
Before:  Song (www.example.com).mp3   [Title: "Song - www.example.com"]
After:   Song.mp3                     [Title: "Song"]
```

## Design notes

- It is a plain `.exe` started by a registry command, not a COM shell extension. That is simpler to build, register and debug for a single menu item.
- The registry key is under `Directory\shell` (not `Folder\shell`), which is what Explorer uses for a normal folder's right-click menu.

## License

MIT. See [LICENSE](LICENSE).

## Author

[George Sichinga](https://georgesichinga.github.io)
