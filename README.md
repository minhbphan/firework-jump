# Firework Jump

A lightweight New Year's arcade game built with HTML5 Canvas, CSS, and the Web Audio API. No dependencies or build step are required.

## Run locally
Open `index.html` in a modern browser. Keep the `assets` folder beside it.

## Controls
- Left / Right arrows or A / D
- On touch devices, use the left/right buttons or tap either side of the playfield.
- Collect floating flames/sparks to refill the fuse.
- Avoid birds, airplanes, and UFOs.

## Game modes
- **Endless / Classic:** climb as high as possible.
- **For Andrew:** reach 2,027 meters to unlock the New Year's message.

## Gameplay
The firework's upward speed is tied to its remaining fuse. Fuel drains continuously; collecting sparks refills it. At zero fuel, the rocket loses lift and falls. There are no platforms.

## Audio
Music and sound effects have separate toggles. Browser autoplay policies prevent sound before a visitor's first interaction; audio starts on the first pointer or keyboard interaction, and the mode buttons also unlock it.

## Publish with GitHub Pages
1. Upload `index.html`, `README.md`, and the entire `assets` folder to the repository root.
2. In **Settings → Pages**, choose **Deploy from a branch**, `main`, and `/ (root)`.
3. Open the published Pages URL. If a previous build is cached, hard-refresh the page.
