# Multiverse

**VOID 3D** is a browser-based 3D gravity sandbox. Create planets, stars, and
black holes, then watch their orbits and collisions evolve with Newtonian
N-body physics.

## Live demo

[Open Multiverse on Vercel](https://multiverse-fc6v.vercel.app).

## Features

- Create, fork, switch between, and compare up to six independent universes.
- Start with presets such as a solar system, binary stars, a spiral galaxy, or
  cosmic chaos.
- Trigger doomsday events, including impacts, star collisions, black hole
  arrivals, and supernovas.
- Adjust simulation speed and spawn height; toggle trails, the grid, camera
  following, and auto-rotation.

## Run

Open `index.html` in a modern browser. The page loads Three.js from a CDN, so
an internet connection is required.

## Deploy with GitHub Pages

The root `index.html` is the site entry point. To publish it:

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/(root)` folder, then save.

GitHub Pages will provide the published URL in the Pages settings. The
simulation uses Three.js from a CDN, so visitors need an internet connection.

## Controls

| Input | Action |
| --- | --- |
| Click | Place the selected object |
| Click and drag | Launch an object with velocity |
| Right-drag or Shift-drag | Rotate the camera |
| Scroll | Zoom |
| Space | Pause or resume |
| 1 / 2 / 3 | Select planet / star / black hole |
| M | Toggle place and camera modes |
| [ / ] | Switch universes |
| O | Toggle overview |
| F | Toggle full screen |
