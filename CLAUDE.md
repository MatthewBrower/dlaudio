# dlaudio

A single bash script that downloads audio as MP3 via yt-dlp and opens the files in MusicBrainz Picard for tagging.

## Setup for new users

If the user has just cloned this repo and needs to get set up:

1. Install dependencies: `brew install yt-dlp && brew install --cask musicbrainz-picard`
2. Add to PATH: append `export PATH="$HOME/Projects/dlaudio:$PATH"` to `~/.zshrc`
3. Restart terminal or `source ~/.zshrc`

## Dependencies

- yt-dlp (brew install yt-dlp)
- MusicBrainz Picard (brew install --cask musicbrainz-picard)
- macOS (uses `open -a` to launch Picard)
