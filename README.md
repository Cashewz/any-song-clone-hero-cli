# 🎸 Any Song Clone Hero CLI

Generate Clone Hero charts from **any Spotify link** — with AI-powered note generation, automatic difficulty scaling, and music video support.

```
songhero https://open.spotify.com/track/0VjIjW4GlUZAMYd2vXMi3b --gemini --video
```

## How It Works

1. **Resolve** — Extracts song metadata from Spotify (no API key needed)
2. **Download** — Fetches audio + music video from YouTube via yt-dlp
3. **Analyze** — AI-powered audio analysis using librosa + Gemini
   - Beat & onset detection
   - Pitch-to-fret mapping
   - Section detection (verse, chorus, bridge)
4. **Generate** — Creates `.chart` files with 4 difficulty levels
5. **Package** — Outputs a complete Clone Hero song folder

## Difficulty Levels

| Difficulty | Note Density | Orange Fret | Chords | Description |
|-----------|-------------|-------------|--------|-------------|
| **Easy** | 25% | No | No | Simple patterns on strong beats |
| **Medium** | 50% | No | No | Faster, more notes, no orange |
| **Hard** | 70% | Yes | Yes | Orange notes, some chords |
| **Expert** | 90% | Yes | Yes | Dense, all notes, complex patterns |

## Installation

SongHero has three separate sets of dependencies: **system tools** (yt-dlp,
ffmpeg), **Node packages**, and **Python packages**. Missing any one of them
causes the pipeline to fail at a different step, so install all three.

### 1. System tools

`yt-dlp` downloads the audio/video from YouTube; `ffmpeg` converts it. Neither
is an npm or pip package — install them with your system package manager.

```bash
# macOS
brew install yt-dlp ffmpeg

# Debian/Ubuntu
sudo apt install yt-dlp ffmpeg
```

Verify: `yt-dlp --version` and `ffmpeg -version` should both print a version.

### 2. Clone + Node dependencies

```bash
git clone https://github.com/jackwallner/any-song-clone-hero-cli.git
cd any-song-clone-hero-cli
npm install          # installs dotenv and other Node deps
chmod +x index.js
```

### 3. Python dependencies

The audio analysis runs in Python (librosa, numpy, scipy). Install them into a
project virtualenv so they don't collide with your system Python:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

`index.js` automatically uses `.venv/bin/python3` when the `.venv/` folder
exists, so you don't need to activate the virtualenv each session. If there is
no `.venv/`, it falls back to the system `python3` (whose packages must then
satisfy `requirements.txt`).

### 4. Optional: Gemini AI Enhancement

The `--gemini` flag needs a Google Gemini API key. Put it in a `.env` file in
the project root:

```bash
cp .env.example .env        # then edit .env and set your key
# .env should contain:
# GEMINI_API_KEY=your-key-here
```

Check what's configured with `./index.js -- keys`.

### Notes

- **Browser cookies:** yt-dlp is invoked with `--cookies-from-browser` to make
  YouTube downloads more reliable. On macOS this triggers a keychain prompt to
  read "Chrome Safe Storage" — that's expected. Close Chrome first if the
  cookie database is locked.

## Usage

```bash
# Basic usage
./index.js <spotify_url>

# With AI enhancement + music video
./index.js <spotify_url> --gemini --video

# Full options
./index.js <spotify_url> [options]

Options:
  --gemini          Use Gemini AI for enhanced note generation
  --video           Force download music video
  --no-video        Skip music video download
  --output <dir>    Output directory (default: ~/Desktop/Clone Hero)
  --keep-temp       Keep temporary files
```

### Examples

```bash
# Quick chart (no AI, no video)
./index.js https://open.spotify.com/track/3DrNvXNKo4cr8YAjxvjgnp

# Full experience
./index.js spotify:track:0VjIjW4GlUZAMYd2vXMi3b --gemini --video

# Custom output
./index.js "https://open.spotify.com/track/..." --output ~/Documents/Charts
```

## Output

Each song is saved as a Clone Hero-ready folder:

```
~/Desktop/Clone Hero/
└── Artist - Song Name (SongHero AI)/
    ├── notes.chart    # All 4 difficulties
    ├── song.ini       # Song metadata
    ├── song.opus      # High-quality audio
    ├── album.jpg      # Album artwork
    └── video.mp4      # Music video (if available)
```

Clone Hero picks the background video up automatically from the `video.mp4`
filename. There is no `video = ` key in `song.ini`; the only video setting is
the optional `video_start_time`.

### Background video codec

Clone Hero only decodes **H.264** video. YouTube now serves most 1080p mp4
streams as AV1, which Clone Hero loads as a black screen. SongHero prefers an
H.264 stream and re-encodes with ffmpeg when only AV1/VP9 is available.

Charts made with an older SongHero build can be repaired in place:

```bash
node scripts/fix-videos.js --dry-run     # list videos that need re-encoding
node scripts/fix-videos.js               # re-encode them to H.264
node scripts/fix-videos.js "/path/to/Clone Hero"
```

## Tech Stack

- **CLI**: Node.js
- **Audio Analysis**: Python (librosa, numpy, scipy)
- **AI Enhancement**: Google Gemini 2.0 Flash
- **Downloads**: yt-dlp + ffmpeg
- **Chart Format**: Clone Hero `.chart` (MIDI-compatible)

## License

MIT
