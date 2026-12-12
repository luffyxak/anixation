<div align="center">

# anixation

A 17-second, 13-cut character reveal trailer drawn entirely in code and locked to the beats of its song.

![JavaScript](https://img.shields.io/badge/JavaScript-no%20build-F7DF1E?logo=javascript&logoColor=black)
![WebGL2](https://img.shields.io/badge/WebGL2-GLSL%20post--FX-990000?logo=webgl&logoColor=white)
![Canvas2D](https://img.shields.io/badge/Canvas2D-vector%20art-1f6feb)

</div>

"AK" is a motion-graphics trailer built with Canvas2D, one WebGL2 post-FX pass and plain JavaScript. There are no images, video files or 3D models in it. Every frame is computed from the clock, and every cut, slam and flash lands on a beat that was measured from the audio.

Want to make it yours? Swap the character, write new scenes or drop in your own song. Start with [CUSTOMIZE.md](CUSTOMIZE.md). The creative brief the project started from is in [PROMPT.md](PROMPT.md).

## Run it

No build step and no server.

1. Clone or download this repo.
2. Open `index.html` in Chrome, Safari, Edge or Firefox.
3. Click or press <kbd>Space</kbd> to play.

| Key | Action |
| --- | --- |
| Click / <kbd>Space</kbd> | Play / pause |
| <kbd>R</kbd> | Replay from the start |
| <kbd>M</kbd> | Mute |
| <kbd>←</kbd> / <kbd>→</kbd> | Step one frame (hold <kbd>Shift</kbd> for 0.25 s) |
| Scrub bar | Seek anywhere |

To freeze on a single frame, add `?t=` to the address, for example `index.html?t=13.43`. From the browser console, `window.__setTrailerTime(13.43)` does the same thing.

## Export an MP4

You need [Node.js](https://nodejs.org), [ffmpeg](https://ffmpeg.org) on your `PATH`, and Google Chrome installed.

```bash
npm install        # installs puppeteer-core, which drives your own Chrome
npm run export     # 60 fps
npm run export:30  # 30 fps
```

Both write `trailer.mp4` at 1920×1080 with the song muxed in (H.264 + AAC). The exporter loads the page in headless Chrome, renders each frame at its exact timestamp and pipes it to ffmpeg, so it never drops a frame or drifts off the beat, however slow your machine is.

The script looks for Chrome at the default macOS path. On other systems, or if Chrome lives somewhere else, point it at the binary:

```bash
CHROME="/path/to/chrome" npm run export
```

## Remix it with AI (Claude Code, ChatGPT, Gemini)

You don't need to code. Give the project to an AI assistant and tell it what you want.

**1. Give it the project.** Pick whichever fits your tool:

- Paste the link `https://github.com/luffyxak/anixation` into your AI chat.
- Or click the green **Code** button, then **Download ZIP**, and upload the ZIP (or the unzipped files) to ChatGPT, Gemini or Claude.
- Or use Claude Code, which works best because it can edit and run the files directly:

  ```bash
  git clone https://github.com/luffyxak/anixation.git && cd anixation && claude
  ```

**2. Paste a prompt like this one** and change the part in brackets:

```text
This is a pure-code motion-graphics trailer (Canvas2D + GLSL), synced to a song's beats.
Read README.md and CUSTOMIZE.md first. Every frame must be computed from time t
(no per-frame accumulation, no Math.random), and hits must use AO.b(i) beat times.

I want to: [change the letters to "XY" and the end-card name to "@myname" /
make the character a red-haired girl in a black hoodie / replace cut 5 with my own
scene / use my song my-song.mp3 and re-snap all cuts to its drop].

Put scene and character changes in src/custom.js where possible.
Give me the full updated files.
```

**3. Open `index.html`** to watch the result. Scrub with the arrow keys, and run `npm run export` when you want an MP4.

Ideas to try: your own name or logo, a new character, a different colour palette, another song, extra cuts, or a vertical 9:16 version for Reels and TikTok.

## Why it stays smooth

1. Every frame comes from the clock alone. `AO.renderAt(ctx, fx, t)` draws the whole frame from the time `t`. Nothing accumulates between frames, and there's no `Math.random` (randomness comes from a seeded Mulberry32 generator). Scrubbing is frame-exact, and exports match playback.
2. The song is the clock. Playback reads the audio position, smoothed with `performance.now()`, so the visuals can't drift off the beat.
3. Beats are data. `tools/analyze_beats.py` measured the tempo (about 172 BPM), every beat, the kick, snare and hat hits, and the energy and bass curves, and saved them to `src/beatmap.js`. Scenes refer to beats as `AO.b(i)`, the i-th beat, so hits land exactly.
4. A few small motion primitives do most of the work:
   - `E.outExpo(invLerp(start, end, t))` runs an easing curve over a time window.
   - `impactPulse(t, beat)` is a sharp spike that fades out. It drives shake, RGB split and flashes.
   - `dampedSpring(dt)` gives a rebound that settles.

```mermaid
flowchart LR
    S[ReelAudio-30300.mp3] -->|tools/analyze_beats.py| B[src/beatmap.js<br/>beats, hits, energy]
    S -->|audio position = clock t| P[index.html player]
    B --> C[src/core.js<br/>cut table, easing, pulses]
    C --> R["src/cuts.js<br/>renderAt(t): 13 scenes"]
    R --> F[src/fx.js<br/>WebGL2 post-FX]
    F --> O[screen or MP4 export]
    P --> R
```

## Song to cut map

| Cut | Name | Time (s) | Beats | What syncs |
| :-: | --- | --- | --- | --- |
| 01 | Impact reveal | 0.00-1.43 | b0-b4 | circle slam b0, bars b1, **A** b2, **K** b3 |
| 02 | Optic porthole | 1.43-2.73 | b4-b8 | eye in the porthole, glance up b5, shatter b7 |
| 03 | AO slide | 2.73-3.73 | b8-b11 | giant AK, one run cycle per beat, power-slide, whip-pan |
| 04 | Full speed | 3.73-5.36 | b11-b16 | breakdown triptych, silhouettes freeze on b12, b13, b14 |
| 05 | No brakes | 5.36-6.14 | b16-b18 | slow-mo spin through the NO BRAKES ring, snap-zoom |
| 06 | Jump vault | 6.14-6.83 | b18-b20 | JUMP vault, palm plant on the J at b19 |
| 07 | Ghost flip | 6.83-7.53 | b20-b22 | riser: ghost backflip, FLIP rotates |
| 08 | Type barrage | 7.53-8.92 | b22-b26 | the drop: COOL / FAST / CLEAN / BLUE, one per beat |
| 09 | Target lock | 8.92-9.96 | b26-b29 | grid wall-run, freeze and target lock at b28 |
| 10 | Glass shatter | 9.96-11.00 | b29-b32 | panes shatter on b29, b30, b31, sneaker wipe |
| 11 | Poster montage | 11.00-12.39 | b32-b36 | posters 01-04, one per beat |
| 12 | Hero shockwave | 12.39-15.16 | b36-b44 | landing shockwave b39, freeze b41, whiteout b43 |
| 13 | AO identity | 15.16-17.16 | b44-end | identity card, ice sweep b46, frost-ring stinger b48 |

## Use your own song

`tools/analyze_beats.py` works on any audio file ffmpeg can read. It needs Python 3 with numpy, plus ffmpeg.

```bash
python3 tools/analyze_beats.py my-song.mp3 src/beatmap.js
```

When the output path ends in `.js`, it writes `window.BEATMAP = {...}` ready for the page; any other extension gets plain JSON. Then point the player and `tools/export.mjs` at your file and re-time the cut edges in `src/core.js`. [CUSTOMIZE.md](CUSTOMIZE.md) walks through it.

## Files

```text
index.html             player: song clock, scrub bar, keys, ?t= frame mode
ReelAudio-30300.mp3    the song
src/beatmap.js         generated beats, drum hits and energy (window.BEATMAP)
src/core.js            math, easing, pulses, springs, beat helpers, cut table
src/fx.js              WebGL2 post-FX: RGB split, flash, invert, whiteout, halftone,
                       speed lines, zoom/whip blur, bloom, shake, grain
src/ao.js              the character rig, poses, eye close-up, big sneaker
src/gfx.js             type, barcodes, UI ticks, brackets, halftone, rings,
                       shards, particles, emblem, 2D camera
src/cuts.js            the 13 scenes and renderAt(t)
src/custom.js          your playground: loads last and overrides the defaults
tools/analyze_beats.py beat analysis for any song (needs ffmpeg + numpy)
tools/export.mjs       frame-exact MP4 export (headless Chrome + ffmpeg)
tools/poses.html       pose sheet for the character; open it to preview poses
CUSTOMIZE.md           how to change text, colours, scenes, the character and the song
PROMPT.md              the original creative brief
```

The code's global namespace is `AO`, the character's original name. It's only a name, so you can leave it as is.

## Credits

Inspired by [ChetasLua/ao-bot-reveal-trailer](https://github.com/ChetasLua/ao-bot-reveal-trailer). Built with Claude Code.
