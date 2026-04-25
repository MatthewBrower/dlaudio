# dlaudio

Download audio from YouTube, SoundCloud, etc. as high-quality MP3 and open in [MusicBrainz Picard](https://picard.musicbrainz.org/) for tagging.

## Dependencies

- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [MusicBrainz Picard](https://picard.musicbrainz.org/)

Install on macOS:

```sh
brew install yt-dlp
brew install --cask musicbrainz-picard
```

## Install

Clone the repo and add it to your PATH:

```sh
git clone https://github.com/MatthewBrower/dlaudio.git
chmod +x dlaudio/dlaudio
export PATH="$PATH:$(pwd)/dlaudio"
```

Or copy the script somewhere already on your PATH:

```sh
cp dlaudio/dlaudio ~/.local/bin/
```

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
