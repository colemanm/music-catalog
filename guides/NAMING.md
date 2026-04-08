# Naming Conventions

Rules for cleaning up and standardizing file and folder names.

## Folder Names

### Artist
- Title case: `Pink Floyd`, `The War on Drugs`
- Keep "The": `The Beatles`, not `Beatles, The`
- Use the most common/canonical spelling of the artist name
- No trailing periods or spaces

### Album
- Format: `Album Name (Year)`
- Title case: `The Dark Side of the Moon (1973)`
- Strip all scene/release tags:
  - Format tags: `[FLAC]`, `[MP3]`, `[320]`, `[16-44]`, `[24-96]`, `(WEB)`, `(CD)`, `(Vinyl)`
  - Group tags: `-GROUP`, `[GROUP]`
  - Source tags: `(Remastered)` — keep only if it distinguishes from the original release
  - Quality tags: `[CBR]`, `[VBR]`, `[V0]`, `[Lossless]`
- Remove trailing dots, underscores, hyphens left over from stripping

### Multi-Disc
```
Album Name (Year)/
  Disc 1/
    01 - Track.flac
  Disc 2/
    01 - Track.flac
```

## File Names

### Track Format
```
## - Title.ext
```

- `##`: Zero-padded track number (01, 02, ... 10, 11)
- ` - `: Space, hyphen, space as separator
- `Title`: Title case, matching the track title from tags or track listing
- No artist name in the filename (it's already in the folder path)

### Cleaning Rules

**Replace separators with spaces:**
- `01-track_name.flac` → `01 - Track Name.flac`
- `01.Track.Name.flac` → `01 - Track Name.flac`
- `01_-_Track_Name.flac` → `01 - Track Name.flac`

**Strip junk from track names:**
- Artist prefixes: `Artist - 01 - Track.flac` → `01 - Track.flac`
- Bitrate/format suffixes: `Track [320].mp3` → `Track.mp3`
- Duplicate numbering: `01 01 - Track.flac` → `01 - Track.flac`

**Preserve meaningful content:**
- Featured artists: `Track (feat. Artist).flac` — keep as-is
- Subtitles: `Track (Part 2).flac` — keep as-is
- Live/remix/version tags: `Track (Live).flac`, `Track (Acoustic).flac` — keep as-is

## Special Characters

- Colons in titles: Replace with ` -` (e.g., `Disc 1: The Beginning` → `Disc 1 - The Beginning`) since colons are invalid in some filesystems
- Slashes: Replace with `-`
- Question marks, quotes: Keep them (valid on macOS/HFS+)
- Leading/trailing whitespace: Trim
- Multiple consecutive spaces: Collapse to single space

## Title Case Rules

Capitalize the first letter of each word except:
- Articles: a, an, the (unless first word)
- Conjunctions: and, but, or, nor, for, yet, so (unless first word)
- Prepositions under 4 letters: in, on, at, to, by, of, up (unless first word)

Always capitalize the first and last word regardless.

Examples:
- `the dark side of the moon` → `The Dark Side of the Moon`
- `wish you were here` → `Wish You Were Here`
- `in the court of the crimson king` → `In the Court of the Crimson King`
