# Handspace

A first-person 3D playground you control with your bare hands through your webcam. Runs entirely in the browser: hand tracking (MediaPipe) happens on your device, and the video is never uploaded.

## Play

Open the GitHub Pages link for this repo in Chrome or Edge and click **Start with camera**. You can also download `index.html` and open it directly.

## Moves

| Gesture | What it does |
| --- | --- |
| Pinch toward an object | Pull it to your fingers; swing and let go to throw |
| Pinch empty air | Draw with light |
| Open hand | Sweep the sparks like wind |
| Fist, then open | Gather sparks into a ball, then blow it apart |
| Clap | Shockwave |
| Pump your arms | Walk forward; reach to a screen edge to turn |

**Challenge mode:** 90 seconds to throw things through floating hoops. Gold hoops are worth triple; quick hoops in a row multiply your score.

Mouse and keyboard mode: click and hold to grab or draw, Space for a fist, C to clap, WASD or arrows to move.

## Tech

Single `index.html`. Three.js 0.170 and MediaPipe Tasks Vision 0.10.21 load from jsDelivr; the hand model loads from Google's model storage. No build step.
