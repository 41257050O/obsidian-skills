---
name: yt-dlp
description: Download videos and audio from YouTube and thousands of other sites using yt-dlp. Use when the user wants to download a video, extract audio, download playlists, select specific quality/format, or save metadata from any video URL.
---

# yt-dlp

Use `yt-dlp` to download video and audio from YouTube and thousands of other sites.

If not installed: `pip install yt-dlp`

## Basic usage

```bash
yt-dlp <URL>
```

## Common patterns

**Download audio only (mp3):**
```bash
yt-dlp -x --audio-format mp3 <URL>
```

**Best video + audio merged:**
```bash
yt-dlp -f "bestvideo+bestaudio/best" <URL>
```

**Specific resolution:**
```bash
yt-dlp -f "bestvideo[height<=1080]+bestaudio/best[height<=1080]" <URL>
```

**Custom output filename:**
```bash
yt-dlp -o "%(title)s.%(ext)s" <URL>
yt-dlp -o "%(uploader)s/%(playlist)s/%(title)s.%(ext)s" <URL>
```

**Download to a specific directory:**
```bash
yt-dlp -P ~/Downloads <URL>
```

**Download entire playlist:**
```bash
yt-dlp -o "%(playlist_index)s - %(title)s.%(ext)s" <PLAYLIST_URL>
```

**Specific playlist items:**
```bash
yt-dlp -I 1:5 <PLAYLIST_URL>       # items 1 to 5
yt-dlp --no-playlist <URL>          # single video from playlist URL
```

**Save thumbnail and metadata:**
```bash
yt-dlp --write-thumbnail --write-info-json <URL>
```

**Embed thumbnail into file:**
```bash
yt-dlp --embed-thumbnail -x --audio-format mp3 <URL>
```

**List available formats:**
```bash
yt-dlp -F <URL>
```

**Preview without downloading:**
```bash
yt-dlp -s <URL>
```

**Print metadata as JSON:**
```bash
yt-dlp -j <URL>
```

**Limit download speed:**
```bash
yt-dlp -r 1M <URL>
```

**Use browser cookies for authentication:**
```bash
yt-dlp --cookies-from-browser chrome <URL>
yt-dlp --cookies cookies.txt <URL>
```

## Format selection syntax

| Selector | Meaning |
|----------|---------|
| `best` | Best single file |
| `bestvideo+bestaudio` | Best video merged with best audio |
| `bestvideo[height<=720]+bestaudio` | Best video up to 720p |
| `worst` | Smallest file |
| `-f mp4` | Prefer mp4 container |

## Output template fields

Common fields for `-o` templates:

| Field | Value |
|-------|-------|
| `%(title)s` | Video title |
| `%(id)s` | Video ID |
| `%(ext)s` | File extension |
| `%(uploader)s` | Channel/uploader name |
| `%(upload_date)s` | Upload date (YYYYMMDD) |
| `%(playlist)s` | Playlist name |
| `%(playlist_index)s` | Index in playlist |
