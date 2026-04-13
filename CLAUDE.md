# Music Library Drop Zone

Unprocessed music downloads go in `inbox/`. After processing (renaming, converting, organizing), the cleaned-up files are written to `processed/`. **Originals in `inbox/` are never modified or deleted** — the user cleans out `inbox/` manually after moving processed files into the main library.

## Directory Layout

- **`inbox/`** — Raw, unprocessed downloads. Drop files/folders here.
- **`processed/`** — Output of processing. Organized and ready to move to the main library.

## Target Folder Structure (inside `processed/`)

```
processed/Artist/Album (Year)/## - Track.ext
```

- **Artist**: Title case, cleaned of junk. Keep "The" as-is ("The Beatles", not "Beatles, The").
- **Album**: Title case, year in parentheses. Strip scene tags like `[FLAC]`, `(WEB)`, `[320]`, `-GROUP`.
- **Tracks**: Zero-padded 2-digit track number, then ` - `, then track title. No artist name in filename.
- **Multi-disc**: Use `Disc 1/`, `Disc 2/` subfolders inside the album folder.

Example:
```
processed/Pink Floyd/The Wall (1979)/01 - In the Flesh?.mp3
processed/Pink Floyd/The Wall (1979)/02 - The Thin Ice.mp3
```

## Rules

### Format Preference
**Convert all lossless files (FLAC, APE, WAV, ALAC/M4A) to 320kbps CBR MP3.** Converted MP3s are written to `processed/`; originals in `inbox/` are left untouched. The final library should contain only MP3s. Existing MP3 files are copied as-is.

Convert using ffmpeg:
```bash
ffmpeg -i "input.flac" -ab 320k -map_metadata 0 -id3v2_version 3 "output.mp3"
```

When both lossless and MP3 versions of the same album exist in `inbox/`, use the existing MP3 (if it's 320kbps) and copy it to `processed/`. If the existing MP3 is lower quality, convert the lossless to 320k MP3 instead.

### Album Types
Live albums, EPs, compilations, and singles get no special treatment. Organize them the same as studio albums.

### Extra Files
- **Keep**: Cover art (`cover.jpg`, `cover.png`, `folder.jpg`, `front.jpg`, or similar)
- **Discard**: `.nfo`, `.cue`, `.log`, `.txt`, `.sfv`, `.m3u`, `.url`, `.html`, sample folders

### Discography Dumps
When a download contains an entire discography, split it into individual album folders under the artist directory.

## Workflows

Detailed step-by-step guides live in `guides/`:

- **[ORGANIZE.md](guides/ORGANIZE.md)** — Scanning, identifying, and restructuring downloads
- **[NAMING.md](guides/NAMING.md)** — Naming conventions and cleanup rules
- **[METADATA.md](guides/METADATA.md)** — Reading and fixing audio file tags
- **[DUPLICATES.md](guides/DUPLICATES.md)** — Finding and resolving duplicate albums/tracks

## General Approach

1. Always scan and assess before making changes. Present a summary of what you found and what you plan to do.
2. Ask before deleting anything ambiguous. Only auto-discard obvious junk files (.nfo, .sfv, etc.).
3. Use embedded metadata (ID3/Vorbis tags) as a source of truth for artist, album, title, track number, and year when folder/file names are messy or incomplete.
4. When information is conflicting or missing, ask rather than guess.
