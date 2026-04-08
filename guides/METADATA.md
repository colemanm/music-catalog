# Metadata Tagging

Reading and fixing audio file tags. Since all FLAC files are converted to 320kbps MP3 during organization, the final library is MP3-only (ID3 tags). FLAC tools are still useful for reading tags *before* conversion.

## Tools

### Reading Tags

**ffprobe** (works with any format):
```bash
ffprobe -v quiet -print_format json -show_format "file.flac"
```

Key fields in the output under `format.tags`:
- `artist` / `ARTIST`
- `album` / `ALBUM`
- `title` / `TITLE`
- `track` / `TRACKNUMBER`
- `date` / `DATE` (year)
- `genre` / `GENRE`
- `disc` / `DISCNUMBER`

**Batch read** — quick scan of all tracks in an album:
```bash
for f in *.flac; do
  echo "=== $f ==="
  ffprobe -v quiet -print_format json -show_format "$f" 2>/dev/null | grep -E '"(artist|album|title|track|date|genre)"'
done
```

### Writing Tags

**FLAC** — use `metaflac`:
```bash
metaflac --set-tag="ARTIST=Pink Floyd" \
         --set-tag="ALBUM=The Wall" \
         --set-tag="TITLE=In the Flesh?" \
         --set-tag="TRACKNUMBER=01" \
         --set-tag="DATE=1979" \
         --set-tag="GENRE=Progressive Rock" \
         "01 - In the Flesh?.flac"
```

Remove a tag:
```bash
metaflac --remove-tag="COMMENT" "file.flac"
```

**MP3** — use `mid3v2` (from the `mutagen` Python package):
```bash
mid3v2 --artist="Pink Floyd" \
       --album="The Wall" \
       --song="In the Flesh?" \
       --track="1/26" \
       --year="1979" \
       --genre="Progressive Rock" \
       "01 - In the Flesh?.mp3"
```

## Standard Fields

Always set these fields when possible:

| Field | FLAC Tag | MP3 (ID3) | Notes |
|-------|----------|-----------|-------|
| Artist | ARTIST | TPE1 | Album artist, not track-specific |
| Album | ALBUM | TALB | |
| Title | TITLE | TIT2 | |
| Track | TRACKNUMBER | TRCK | Format: `01` or `1/12` |
| Year | DATE | TDRC | 4-digit year |
| Genre | GENRE | TCON | |
| Disc | DISCNUMBER | TPOS | Only for multi-disc albums |

## Workflow

### 1. Read Existing Tags
Before changing anything, read and display current tags for all tracks in the album.

### 2. Cross-Reference
Compare embedded tags against:
- Folder name (artist, album, year)
- File names (track number, title)
- Other tracks in the same album (consistency check: same artist? same album name?)

### 3. Identify Mismatches
Flag any inconsistencies:
- Artist name varies across tracks
- Album name doesn't match folder
- Track numbers missing or don't match filenames
- Year missing or conflicts

### 4. Fix
- If the correct value is clear from context: fix it and report what changed
- If ambiguous: ask the user before writing

### 5. Clean Up Junk Tags
Remove tags that add clutter:
- `COMMENT` fields with encoder info or URLs
- `ENCODED_BY`, `ENCODER` tags
- `PUBLISHER` if it's a scene group name rather than actual label

Do NOT remove:
- `ALBUMARTIST` (useful for compilations)
- `COMPOSER` (valuable for classical music)
- `LYRICS` / `UNSYNCEDLYRICS`

## Note on FLAC Conversion

When converting FLAC to MP3 with `ffmpeg -map_metadata 0 -id3v2_version 3`, most tags carry over automatically. After conversion, verify the MP3 tags are correct — some fields (like TRACKNUMBER format) may need adjustment for ID3 compatibility.

## Checking Tool Availability

Before running tag operations, verify the tools are installed:
```bash
command -v ffmpeg && echo "ffmpeg: OK" || echo "ffmpeg: MISSING (install ffmpeg)"
command -v ffprobe && echo "ffprobe: OK" || echo "ffprobe: MISSING (install ffmpeg)"
command -v metaflac && echo "metaflac: OK" || echo "metaflac: MISSING (install flac)"
command -v mid3v2 && echo "mid3v2: OK" || echo "mid3v2: MISSING (pip install mutagen)"
```
