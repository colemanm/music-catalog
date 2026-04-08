# Duplicate Detection

Finding and resolving duplicate albums or tracks in the drop zone.

## When to Check

- After organizing new downloads (before copying to the main library)
- When the user explicitly asks for a duplicate scan
- When a discography dump may overlap with individually downloaded albums

## Detection

### Step 1: Find Candidate Duplicates

Group albums by artist and fuzzy-match album names:

```bash
# List all album folders
find . -mindepth 2 -maxdepth 2 -type d | sort
```

Look for albums that match after normalization:
- Case-insensitive comparison
- Ignore parenthetical year differences: `Album (1979)` vs `Album (2011 Remaster)`
- Ignore format tags: `Album [FLAC]` vs `Album [MP3]`
- Ignore minor spelling variations: `Grey` vs `Gray`, `&` vs `and`

### Step 2: Compare Duplicates

For each pair of potential duplicates, gather:

| Property | Album A | Album B |
|----------|---------|---------|
| Path | | |
| Format | FLAC / MP3 | FLAC / MP3 |
| Bitrate/depth | e.g. 16/44.1 | e.g. 24/96 |
| Track count | | |
| Total size | | |
| Has cover art | Yes / No | Yes / No |
| Year tag | | |

```bash
# Count tracks
find "path/to/album" -type f \( -name "*.flac" -o -name "*.mp3" \) | wc -l

# Total size
du -sh "path/to/album"

# Check format details
ffprobe -v quiet -print_format json -show_streams "path/to/album/01 - Track.flac" | grep -E "sample_rate|bits_per_raw_sample|codec_name|bit_rate"
```

### Step 3: Present Findings

Show the user a comparison table and recommend which to keep:

```
Duplicate found: Pink Floyd - The Wall

  A) Pink Floyd/The Wall (1979)/        — 26 FLAC (16/44.1), 834 MB, has cover
  B) Pink Floyd/The Wall (1979) [MP3]/  — 26 MP3 (320kbps), 215 MB, no cover

  Recommendation: Keep B (already 320k MP3), convert A's cover art over, discard A
```

## Resolution Priority

When recommending which copy to keep (all files end up as 320kbps MP3):

1. **More tracks > fewer** — more complete version wins
2. **FLAC source > MP3 source** — converting FLAC to 320k MP3 is better than an MP3 of unknown origin
3. **Higher bitrate MP3 > lower** — 320kbps > 192kbps (don't keep anything below 320)
4. **Has cover art > no cover art** — if all else is equal
5. **Remaster > original** — if the user prefers remasters (ask if unclear)

## Rules

- **Never auto-delete duplicates.** Always present findings and let the user decide.
- If the "duplicate" turns out to be a different version (e.g., original vs. remaster, studio vs. live), point this out — the user may want both.
- When keeping one and discarding the other, salvage cover art from the discarded copy if the kept copy lacks it.
