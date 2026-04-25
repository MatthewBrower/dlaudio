# dlaudio

Download audio from YouTube, SoundCloud, etc. as high-quality MP3 and open in [MusicBrainz Picard](https://picard.musicbrainz.org/) for tagging.

## Setup

Requires macOS with [Homebrew](https://brew.sh/) installed.

```sh
# 1. Install dependencies
brew install yt-dlp
brew install --cask musicbrainz-picard

# 2. Clone and install
git clone https://github.com/MatthewBrower/dlaudio.git ~/Projects/dlaudio
```

Then add it to your PATH by putting this in your `~/.zshrc`:

```sh
export PATH="$HOME/Projects/dlaudio:$PATH"
```

Restart your terminal (or run `source ~/.zshrc`) to pick up the change.

## Usage

```sh
dlaudio <url1> [url2] ...
```

Downloads each URL as a max-quality MP3 into the current directory, then opens all downloaded files in MusicBrainz Picard for metadata tagging.

## Examples

```sh
# Single track
dlaudio "https://www.youtube.com/watch?v=dQw4w9WgXcQ"

# Multiple tracks
dlaudio "https://youtu.be/abc123" "https://soundcloud.com/artist/track"
```
