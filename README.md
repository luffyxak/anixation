<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/hero-night.svg"><img src="docs/readme/hero-day.svg" width="100%" alt="Anixation. An animator's light table with a boy running across it at 172 beats a minute, blue onion-skin frames behind him."></picture>

<h1 align="center">A 17 second anime trailer with no video in it</h1>

<p align="center">
  Plain JavaScript draws every frame while the page plays.<br>
  Each cut lands on a beat of the song.
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/fact-code-night.svg"><img src="docs/readme/fact-code-day.svg" height="26" alt="Drawn with Canvas2D and GLSL"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/fact-len-night.svg"><img src="docs/readme/fact-len-day.svg" height="26" alt="13 cuts in 17 seconds"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/fact-none-night.svg"><img src="docs/readme/fact-none-day.svg" height="26" alt="No build step"></picture>
</p>

<img src="docs/readme/trailer.webp" width="100%" alt="The whole trailer playing: a blue-haired runner in a white jacket moves through thirteen fast cuts in blue, ice, black and white">

<p align="center"><sub>All 17 seconds, captured from the page at 15 frames a second. The page itself plays at your screen's speed, with the song.</sub></p>

## Press play

```sh
git clone https://github.com/luffyxak/anixation.git
```

Open `index.html` in Chrome, Safari, Edge or Firefox and press <kbd>Space</kbd>. There is no server and nothing to install.

| Key | What it does |
| --- | --- |
| <kbd>Space</kbd> or click | Play or pause |
| <kbd>←</kbd> <kbd>→</kbd> | Step one frame. Hold <kbd>Shift</kbd> to step a quarter of a second. |
| <kbd>R</kbd> | Start again |
| <kbd>M</kbd> | Mute |

The bar at the bottom seeks anywhere. Add `?t=13.43` to the address and the page opens frozen on that moment.

## The storyboard

<p align="center"><img src="docs/readme/cut-01.webp" width="33%" alt="Cut 1. A and K over a blue disc."><img src="docs/readme/cut-02.webp" width="33%" alt="Cut 2. A close-up of the eye through a round window."><img src="docs/readme/cut-03.webp" width="33%" alt="Cut 3. A slide under a giant AK."><img src="docs/readme/cut-04.webp" width="33%" alt="Cut 4. Three panels with frozen silhouettes."><img src="docs/readme/cut-05.webp" width="33%" alt="Cut 5. A spin inside a ring of words."><img src="docs/readme/cut-06.webp" width="33%" alt="Cut 6. A vault over the word JUMP."><img src="docs/readme/cut-07.webp" width="33%" alt="Cut 7. A backflip with ghost frames."><img src="docs/readme/cut-08.webp" width="33%" alt="Cut 8. The word FAST on the drop."><img src="docs/readme/cut-09.webp" width="33%" alt="Cut 9. Running up a grid wall with color split."><img src="docs/readme/cut-10.webp" width="33%" alt="Cut 10. White panes breaking around the runner."><img src="docs/readme/cut-11.webp" width="33%" alt="Cut 11. A poster numbered 02."><img src="docs/readme/cut-12.webp" width="33%" alt="Cut 12. A crouched landing in front of an outlined AK."><img src="docs/readme/cut-13.webp" width="33%" alt="Cut 13. The name card."><a href="src/custom.js"><img src="docs/readme/cut-14.webp" width="66%" alt="An empty card for your own cut"></a></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/score-night.svg"><img src="docs/readme/score-day.svg" width="100%" alt="The 13 cuts laid over the song's energy and its 50 beats. A playhead takes 17.16 seconds to cross."></picture>

<p align="center"><sub>Drawn from <a href="src/beatmap.js">src/beatmap.js</a>. The song goes quiet at cut 04 and comes back at cut 08, where the drop is.</sub></p>

<details>
<summary><b>What hits on which beat</b></summary>
<br>

| Cut | Seconds | Beats | What lands |
| :-: | --- | --- | --- |
| 01 | 0.00 to 1.43 | 0 to 4 | Circle on 0, bars on 1, A on 2, K on 3 |
| 02 | 1.43 to 2.73 | 4 to 8 | The eye looks up on 5 and shatters on 7 |
| 03 | 2.73 to 3.73 | 8 to 11 | One run cycle per beat, then a slide |
| 04 | 3.73 to 5.36 | 11 to 16 | Three silhouettes freeze on 12, 13 and 14 |
| 05 | 5.36 to 6.14 | 16 to 18 | Slow spin through the ring of words |
| 06 | 6.14 to 6.83 | 18 to 20 | Vault, with a palm on the J on 19 |
| 07 | 6.83 to 7.54 | 20 to 22 | Backflip while FLIP turns |
| 08 | 7.54 to 8.92 | 22 to 26 | The drop: COOL, FAST, CLEAN, BLUE, one word a beat |
| 09 | 8.92 to 9.96 | 26 to 29 | Wall run, frozen on 28 |
| 10 | 9.96 to 11.00 | 29 to 32 | Panes break on 29, 30 and 31 |
| 11 | 11.00 to 12.39 | 32 to 36 | Four posters, one a beat |
| 12 | 12.39 to 15.16 | 36 to 44 | Landing on 39, freeze on 41, white on 43 |
| 13 | 15.16 to 17.16 | 44 to the end | Name card, with a last hit on 48 |

</details>

## Why it never slips

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/chain-night.svg"><img src="docs/readme/chain-day.svg" width="100%" alt="The song clock gives a time. The time picks a cut, poses the character, runs the shader and gives one finished frame."></picture>

The playing song is the clock. The page reads its position and draws that exact moment from nothing, so no frame depends on the one before it.

That one rule buys three things:

- You can drag the bar anywhere and get the right frame.
- A slow computer drops frames but stays on the beat.
- An export matches what you saw, because it asks for the same times.

Scenes never use `Math.random`. Where they need noise they use a fixed seed, so the same time always gives the same picture.

## Make it yours

Start in [`src/custom.js`](src/custom.js). It loads last, so whatever you write there wins and the original stays intact. Two lines change the whole look:

```js
Object.assign(AO.COL, { cobalt: '#FF3D00', ice: '#FFD166' });
Object.assign(AO.PAL, { hair: '#FF3D7F', jacket: '#111111' });
```

A scene is one function from a time to a picture:

```js
AO.scenes[5] = (ctx, t, S) => {
  AO.fill(ctx, AO.COL.black);
  AO.camera(ctx, { zoom: 1 });
  const pop = AO.E.outExpo(AO.invLerp(S.cut.start, S.cut.start + 0.15, t));
  AO.text(ctx, 'HELLO', 0, 0, { size: 400, fill: AO.COL.ice, base: 'middle', sx: 2 - pop, sy: 2 - pop });
  S.shake = AO.beatPulse(t) * 0.01;
};
```

[CUSTOMIZE.md](CUSTOMIZE.md) covers new text, scenes, characters and songs. To match another song, `tools/analyze_beats.py` finds its beats (it needs ffmpeg and numpy) and you move the cuts onto them.

<details>
<summary><b>Let an AI assistant do it</b></summary>
<br>

Give the assistant this repository, then paste this with your own words in the brackets:

```text
This is a trailer drawn in code (Canvas2D and GLSL) and synced to a song's beats.
Read README.md and CUSTOMIZE.md first. Compute every frame from the time t: carry
nothing over between frames, never call Math.random, and place hits with AO.b(i).

I want to: [change the letters to "XY" and the end card name to "@myname"].

Put scene and character changes in src/custom.js where you can.
```

The brief this trailer started from is in [PROMPT.md](PROMPT.md).

</details>

## Save it as a video

You need [Node.js](https://nodejs.org), [ffmpeg](https://ffmpeg.org) and Google Chrome.

```sh
npm install
npm run export
```

That writes `trailer.mp4` at 1920 by 1080 and 60 frames a second, with the song. `npm run export:30` makes a 30 frame version. The script looks for Chrome where macOS keeps it. On other systems, point to it:

```sh
CHROME="/path/to/chrome" npm run export
```

## Where things are

| File | What it holds |
| --- | --- |
| [`index.html`](index.html) | The player: song clock, seek bar and keys |
| [`src/cuts.js`](src/cuts.js) | The 13 scenes |
| [`src/ao.js`](src/ao.js) | The character, the poses and the eye close-up |
| [`src/fx.js`](src/fx.js) | The WebGL2 shader: color split, flash, speed lines, blur, grain |
| [`src/gfx.js`](src/gfx.js) | Type, barcodes, shards, rings and the camera |
| [`src/core.js`](src/core.js) | Easing, springs, beat helpers and the cut times |
| [`src/beatmap.js`](src/beatmap.js) | Every beat, drum hit and energy value |
| [`tools/`](tools) | Beat finder, video export and a pose sheet |

The code calls the character `AO`, an earlier name. On screen it is AK.

## Credits

Inspired by [ChetasLua/ao-bot-reveal-trailer](https://github.com/ChetasLua/ao-bot-reveal-trailer).

<a href="https://github.com/luffyxak"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/cels-night.svg"><img src="docs/readme/cels-day.svg" width="100%" alt="Four cels hung up to dry beside a kite sign that reads Floor 6, The stepwell"></picture></a>
