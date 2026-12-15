# Geo Kit

Map-explainer Shorts, made by Claude.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

Geo Kit recreates the Geo All Day style as a pipeline. The style uses chibi characters on an animated map, one never-stopping camera, and word-synced captions. The pipeline runs: **topic → script → ElevenLabs voice → beat list → video with sound → QA against the reference**.

Creator and MVP: Caesar ([@caesarscales](https://x.com/caesarscales)). The credit is locked; see `CREDITS.md` and `LICENSE`.

What's inside:

- `engine/`: map engine, beat interpreter and every effect (docs/BEATS.md)
- `chibi/`: the chibi character and prop renderer (approved style) and a library of ready characters
- `audio_lib/`: sound effects (synthesized and Openverse) and music beds
- `tools/`: voice, captions, regions, mixing, QA and study tools
- `reference/`, `studies/`: frame-by-frame study of 9 reference videos, plus the camera and colour numbers every render is checked against
- `STUDY.md`, `RULEBOOK.md`, `CLAUDE.md`: the style bible, rules and workflow
- `projects/test_colombia/`: a worked example, the first 25 s of the Colombia video as a beat list (supply your own voice file)
- `examples/colombia_recreation/`: the full hand-built frame-by-frame recreation

## Installation

Run setup once:

- Windows: install Python 3.10+, Node 18+ and ffmpeg (`winget install ffmpeg`), then double-click `setup.bat`.
- macOS/Linux: `./setup.sh`

Setup downloads NASA Blue Marble and Natural Earth (about 400 MB) and builds the world map.

Optional but recommended: `python tools/collect_audio.py` pulls real sound effects and Creative Commons music from Openverse. Credits are logged in `audio_lib/CREDITS.json`. Finished videos require real sound effects and music, so either run that script or drop your own files into `audio_lib/sfx/` and `audio_lib/music/`. The synthesized kit is for silent test renders only.

## Usage

### With Claude

Open this folder in Claude and say "make a video about <topic>". Claude follows `CLAUDE.md`:

1. Comes up with an idea.
2. Writes a script for your approval.
3. Asks for your ElevenLabs key and voice, or your own recording.
4. Writes the beat list.
5. Renders, mixes and checks the video.

### By hand

```
python tools/make_video.py new myvideo
# put the approved script in projects/myvideo/script.txt
python tools/make_video.py voice myvideo --key YOUR_KEY --voice VOICE_ID
# write projects/myvideo/beats.json (docs/BEATS.md)
python tools/make_video.py all myvideo        # -> projects/myvideo/out/final.mp4
```

## License

MIT. See [LICENSE](LICENSE). Created by Caesar ([@caesarscales](https://x.com/caesarscales)); keep `CREDITS.md` and `LICENSE` in every copy.
