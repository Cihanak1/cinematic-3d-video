# Several scenes, audio, other formats

- **Multi-scene videos:** render each scene to its own MP4 with identical size, fps and encoder settings, then join
  without re-encoding: write a `list.txt` with `file 'a.mp4'` lines and run
  `ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4`. Put crossfades inside a scene's own timeline (the last second
  of one scene and first second of the next both fade through black/colour) rather than blending finished files,
  which would encode everything twice.
- **Audio:** `--audio track.mp3` muxes it in and trims to the video (aligned with `--start` too). To change only the sound later:
  `ffmpeg -i video.mp4 -i new.mp3 -map 0:v -map 1:a -c:v copy -shortest out.mp4`.
- **Music-reactive scenes:** with `--audio`, the loudness is analysed up front and exposed to the page, so a scene can
  stay a pure function of `t`: `import { audio } from './lib/stage.js'; const { low, mid, high, rms } = audio(t);`
  (each 0..1; `low` is the bass). Use it for scale pulses, light intensity, bloom strength. Without `--audio` it returns zeros.
- **Transparent video:** `--alpha --out clip.webm` (or `.mov`, ProRes 4444). The scene must have a transparent background
  (no `scene.background`, a transparent clear colour, `body { background: transparent }`); check one still first.
  The page can read `--query alpha` from `location.search` to switch its background off.
- **GIF / WebM / smaller copy:** re-encode the finished MP4 with ffmpeg; never re-render for a format change.
- **Changing one scene** means re-rendering that scene's file (and the next one only if a crossfade lives in it).
