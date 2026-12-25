# Down the Barrel: gun film, test renders

Endless-dive gun film in three.js. No cuts: each world sits, small and live, in an opening of the one before.

Watch: `film-so-far.mp4` (revolver and shotgun, 12.8 s), or the single clips `revolver-test.mp4` and `shotgun-test.mp4`. Test quality, 720x900 at 30 fps, with sound.

The endless-dive format follows the "Zoom" prompt by Florence (https://x.com/flxrnc).

- `src/cylinder.js` opening, `src/western.js` revolver world, `src/arcade.js` shotgun world, `src/alley.js` SMG world (tease), `src/guns.js` gun models
- `src/main.js` camera path, nested worlds, motion blur, grade
- `audio.py` whole soundtrack, synthesised (needs numpy)

```bash
npm install
node render.mjs --w 720 --out frames
mkdir -p out && python3 audio.py out/track.wav
ffmpeg -framerate 30 -i frames/%05d.png -i out/track.wav -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -b:a 256k -shortest film-so-far.mp4
```

Stills at given beats: `node render.mjs --beats 0,7.5,10.15,13.4 --out out/stills`. Playwright must be installed globally.
