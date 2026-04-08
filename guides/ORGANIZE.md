# Organize Workflow

Step-by-step process for organizing new downloads in the drop zone.

## Step 1: Scan

List everything in the drop zone that isn't already organized (i.e., not matching the `Artist/Album (Year)/` structure).

```bash
# List top-level contents
ls -la

# Recursively list to understand the structure
find . -maxdepth 3 -type f \( -name "*.flac" -o -name "*.mp3" -o -name "*.ape" -o -name "*.wav" -o -name "*.m4a" \) | head -50
```

Present a summary to the user: how many items, what they appear to be (single album, discography, loose files, etc.).

## Step 2: Identify

For each download, determine:
- **Artist** — from folder name, file tags, or file names
- **Album** — from folder name or file tags
- **Year** — from folder name or file tags
- **Format** — FLAC, MP3, or mixed
- **Track count** — how many audio files

Use `ffprobe` to read tags when folder/file names are unclear:
```bash
ffprobe -v quiet -print_format json -show_format "path/to/file.flac" | grep -E "artist|album|title|track|date"
```

## Step 3: Plan

Before moving anything, present the plan:
```
Found: "Pink.Floyd-The.Wall-1979-FLAC-GROUP"
  → Pink Floyd/The Wall (1979)/
  → 26 FLAC tracks → will convert to 320kbps MP3 (existing MP3s kept as-is)
  → Will discard: album.nfo, proof.jpg (scene proof, not cover art)
  → Will keep: cover.jpg
```

Wait for user confirmation on anything ambiguous.

## Step 4: Restructure

1. Create the target directory: `Artist/Album (Year)/`
2. Rename and move each track: `## - Title.ext`
3. Move cover art into the album folder
4. For multi-disc albums, create `Disc 1/`, `Disc 2/` subfolders

```bash
mkdir -p "Artist/Album (Year)"
mv "old-path/01-track_name.flac" "Artist/Album (Year)/01 - Track Name.flac"
```

## Step 5: Convert Lossless to MP3

Convert all lossless files (FLAC, APE, WAV, ALAC) to 320kbps CBR MP3, preserving metadata. Existing MP3s are left as-is.

```bash
for f in *.flac *.ape *.wav *.m4a; do
  [ -f "$f" ] || continue
  ffmpeg -i "$f" -ab 320k -map_metadata 0 -id3v2_version 3 "${f%.*}.mp3"
done
```

After confirming the MP3s were created successfully, delete the original lossless files.

## Step 6: Clean Up

1. Delete junk files (`.nfo`, `.cue`, `.log`, `.sfv`, `.m3u`, `.txt`, `.url`, `.html`)
2. Remove empty directories left behind

```bash
# Remove empty dirs
find . -type d -empty -delete
```

## Edge Cases

### Discography Dumps
A single folder containing multiple albums (often named by year or album):
1. Identify each album within the dump
2. Split into separate `Artist/Album (Year)/` folders
3. Each album gets its own cover art if available

### Various Artists / Compilations
- Artist folder: Use the compilation name or "Various Artists"
- Track filenames may include the artist: `## - Artist - Title.ext` — this is acceptable for compilations

### Loose Files
Audio files sitting directly in the drop zone with no folder:
1. Read tags to determine artist/album
2. If tags are missing, ask the user
3. Group into proper album folders

### Incomplete Albums
If an album appears to have missing tracks (gaps in numbering):
- Flag it to the user rather than silently organizing it
- The user may want to re-download or accept it as-is
