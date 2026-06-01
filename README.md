# music-pipeline

Automated music library organisation on Debian/Ubuntu, powered by [beets](https://beets.io/) and inotifywait.

Drop an album into `~/music/inbox/`. The daemon picks it up, queries MusicBrainz, corrects tags, fetches artwork, and moves it into a clean library — no interaction needed for well-tagged music. Files it can't confidently match go to `~/music/needs-review/` for manual review.

## How it works

```
inbox/          ← drop files here
  ↓  (inotifywait detects new files)
  ↓  (beets queries MusicBrainz, writes tags, fetches art)
library/        ← organised output
  or
needs-review/   ← low-confidence matches, run: music-review
```

## Requirements

- Debian 12+ or Ubuntu 22.04+
- Internet connection (MusicBrainz lookups)

## Install

```bash
git clone https://github.com/yourusername/music-pipeline.git
cd music-pipeline
chmod +x setup.sh
./setup.sh
```

`setup.sh` will ask for your music base directory (default: `~/music`), then:

- Install beets via pipx and system dependencies
- Install shntool + cuetools (for FLAC+CUE splitting)
- Write a config to `~/.config/music-pipeline/config.sh`
- Install the beets config to `~/.config/beets/config.yaml`
- Install and start the systemd watcher service
- Add shell aliases

After setup, reload your shell:

```bash
source ~/.zshrc   # or ~/.bashrc
```

## Commands

| Command | Description |
|---------|-------------|
| `music-import` | Trigger an import manually right now |
| `music-review` | Interactive menu to fix unmatched files |
| `music-status` | Check the watcher service is running |
| `music-log` | View recent service logs |
| `music-inbox` | `cd` into the inbox |

## Library layout

```
library/
  nick-drake/
    pink-moon/
      01-pink-moon.flac
      02-place-to-be.flac
  various-artists/
    some-compilation/
      01-track-name.flac
```

## CUE file support

FLAC (or WAV) images shipped with a `.cue` sheet are automatically split into individual tracks before beets imports them. Drop the whole folder into the inbox as-is:

```
inbox/
  Album Name/
    album.flac    ← single-file image
    album.cue     ← split sheet
```

The split tracks are tagged from the CUE file, then passed to beets for MusicBrainz matching. Requires `shntool` and `cuetools` (installed by `setup.sh`).

## Configuration

### Paths

Paths are stored in `~/.config/music-pipeline/config.sh`. To change the music directory, edit that file and re-run `./setup.sh`.

### Beets config

`~/.config/beets/config.yaml` controls beets behaviour. Key settings:

```yaml
match:
  strong_rec_thresh: 0.10   # Lower = stricter auto-accept
  preferred:
    countries: [US, GB, AU, NZ]   # Preferred release regions
    media: [Digital Media, CD]

musicbrainz:
  searchlimit: 5   # Candidates evaluated per album (higher = slower but more thorough)

fetchart:
  sources:
    - filesystem   # Prefers cover.jpg already in the folder
    - coverart
    - itunes
```

## Running on a headless server

`notify-send` fails silently when there's no display — the service keeps running normally. Monitor via the journal:

```bash
journalctl --user -u music-import.service -f
```

If running as a system service (not user), remove the DBUS environment line from the service file and adjust the `ExecStart` path accordingly.

## Troubleshooting

**Service not starting**
```bash
music-status
journalctl --user -u music-import.service -n 50
```

**Files stuck in inbox, nothing happening**
```bash
music-log                   # check for errors
beet version                # confirm beets is installed
beet --config=~/.config/beets/config.yaml config  # check config parses
```

**Files keep going to needs-review**

Run beets interactively to see what's happening with matching:
```bash
beet import --timid ~/music/inbox/
```

**CUE splitting not working**
```bash
shnsplit --version   # should show shntool version
cuetag --version     # or: cuetag.sh --version
```

**Re-run setup after moving music directory**
```bash
./setup.sh   # prompts for new path, regenerates all configs
```
