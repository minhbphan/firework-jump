# Firework Jump

A lightweight New Year's arcade game built with HTML5 Canvas, CSS, and the Web Audio API. No dependencies or build step are required.

## Run locally
Open `index.html` in a modern browser. Keep the `assets` folder beside it.

## Controls
- Left / Right arrows or A / D
- On touch devices, use the left/right buttons or tap either side of the playfield.
- Collect the fewer, floating flames/sparks to refill the fuse.
- Avoid birds, airplanes, and UFOs.

## Burst-and-fall gameplay
Fuel drains quickly. While fuel remains, the rocket accelerates upward in a powerful burst. When the fuse empties, gravity takes over and the rocket falls. Collecting a spark restores fuel and starts another upward burst. The rocket is kept lower on the screen during ascent so more of the route ahead remains visible.

## Game modes
- **Endless / Classic:** climb as high as possible.
- **For Andrew:** reach 2,027 meters to unlock the New Year's message.

## Audio
Music and sound effects have separate toggles. Browser autoplay policies prevent sound before a visitor's first interaction; audio starts on the first pointer or keyboard interaction, and the mode buttons also unlock it.

## Publish with GitHub Pages
1. Upload `index.html`, `README.md`, and the entire `assets` folder to the repository root.
2. In **Settings → Pages**, choose **Deploy from a branch**, `main`, and `/ (root)`.
3. Open the published Pages URL. If a previous build is cached, hard-refresh the page.
