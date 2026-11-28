# Changelog

All notable changes to this project are listed here. Versions follow [Semantic Versioning](https://semver.org).

## [0.1.0] - 2026-11-28

First tagged release.

### Added
- `scripts/render.mjs`: deterministic frame-by-frame renderer (headless Chrome/Edge over DevTools + ffmpeg, no npm
  dependencies) with stills, contact sheets (`--sheet`), live preview (`--serve`), supersampling (`--scale`),
  motion blur (`--blur`, `--shutter`), transparent WebM/ProRes (`--alpha`), parallel workers (`--workers`),
  soundtrack muxing with a loudness envelope for music-reactive scenes (`--audio`), an on-disk cache for remote files
  and a toolchain check (`--doctor`).
- `templates/starter/`: Three.js starter scene (glossy hero, rings, particles, bloom, camera path, HTML title) and
  `lib/` helpers (stage, easing, keyframes, seeded random, audio).
- Three.js r170 vendored in `templates/starter/vendor/three`, so scenes render without internet.
- `examples/`: logo and title reveal, product turntable and camera fly-through, with preview GIFs in the READMEs.
- `templates/blender/render_blender.py`: headless Blender/Cycles template (GPU through OptiX/CUDA/HIP/Metal/oneAPI when
  available), tested on Blender 5.3.
- `scripts/selftest.mjs` end-to-end tests (including an offline render of the starter and the examples) and a GitHub
  Actions workflow that runs them and renders the starter's stills.
- `SKILL.md`, `references/` (page contract, cinematography, troubleshooting, Blender) and English/Turkish READMEs.

### Changed
- The starter's look was tuned by eye on real renders: lower exposure and reflections, a higher bloom threshold, a
  satin floor, round particles, a camera that stays outside the rings, and an HDR clamp before the bloom that stops
  single-pixel highlights from blooming into squares.

### Fixed
- A missing ffmpeg made a video render hang; it now stops with a clear message.
- `--audio` hung with ffmpeg 9.1 on some mono tracks (its AAC encoder never finished); the soundtrack is now muxed as stereo.
- `--serve` keeps the preview server running instead of exiting.
- The Blender template no longer uses `use_nodes` on Blender 5 (deprecated, removed in 6.0) and enables only the
  devices of the chosen GPU backend.

[0.1.0]: https://github.com/cumalibilgic/cinematic-3d-video/releases/tag/v0.1.0
