# Christmas Memories

**A little universe of starlight, memories, and music.**

[Open the interactive experience](https://fanghui2026.github.io/christmas-memories/)

[Hand gesture guide](#hand-gesture-guide) | [Customize photos and music](#make-it-your-own)

## Four color themes

| Evergreen | Rose Quartz |
| :---: | :---: |
| [![Evergreen particle Christmas tree](https://github.com/user-attachments/assets/149a53a0-4d5c-4766-9f18-66ee70caa1cf)](https://fanghui2026.github.io/christmas-memories/) | [![Rose Quartz particle Christmas tree](https://github.com/user-attachments/assets/25996b37-8562-43d3-bf89-0e235f62a03f)](https://fanghui2026.github.io/christmas-memories/) |
| **Northern Lights** | **Champagne** |
| [![Northern Lights particle Christmas tree](https://github.com/user-attachments/assets/268a55d5-53c1-481f-9faa-d09b6badbeb1)](https://fanghui2026.github.io/christmas-memories/) | [![Champagne particle Christmas tree](https://github.com/user-attachments/assets/45e2d059-f17b-4523-84c1-4b7b5d4975d7)](https://fanghui2026.github.io/christmas-memories/) |

## Memory galaxy

[![Rose Quartz memory galaxy with floating watercolor photographs](https://github.com/user-attachments/assets/857fe202-ff54-4244-86a9-690a9c70fbf4)](https://fanghui2026.github.io/christmas-memories/)

*Click any image to open the interactive experience.*











Christmas Memories is an interactive 3D digital artwork built with Three.js and GLSL. Thousands of luminous particles gather into a Christmas tree, drift into a three-dimensional galaxy, and reveal pictures from a collection of memories. The experience combines responsive visuals with optional camera-based hand gestures and a gentle Christmas soundtrack.

## Features

- A sparkling, layered particle tree with a star crown, expanding ground ripples, and animated glow.
- A rotating 3D memory galaxy with drifting photo cards and linked particles.
- Four color themes: Evergreen, Rose Quartz, Northern Lights, and Champagne.
- A gallery of 54 original watercolor-style demo illustrations.
- Local photo and audio file selection to personalize the experience.
- Optional hand tracking, keyboard shortcuts, mouse and touch controls.

## Try it

Open the [live website](https://fanghui2026.github.io/christmas-memories/) in a modern browser with WebGL support. Chrome is recommended. No installation, GitHub account, or Python server is required to view this public edition.

### Hand gesture guide

**Control the Christmas tree with your hands!**

1. Click **Enable camera** in the Hand gestures panel.
2. Allow camera access when your browser asks for permission.
3. Hold one hand clearly in view of the camera and try the gestures below.

| Hand gesture | What happens | Keyboard alternative |
| --- | --- | :---: |
| Closed fist | Gather the stars into the Christmas tree | `T` |
| Open palm | Transform the tree into a galaxy | `G` or `S` |
| Move your open palm | Rotate the galaxy in 3D | Drag with the mouse |
| Pinch your thumb and index finger | Reveal a memory photo | `P` |

For best results, keep your hand visible and use good lighting. Click **Disable camera** whenever you want to stop hand tracking. The first use requires an internet connection to download the MediaPipe model and runtime resources. Camera access is optional; keyboard and pointer controls remain available.

### Make it your own

**You can use your own photos and music!**

- **Add your photos:** Click **Add your photos** on the main screen, or open **Album** and choose **Add photos**. Select images from your device and use **My photos** in the album to view your personal collection. Click a star or a floating photo card to reveal a linked image.
- **Add your music:** Click **Add music** to choose an audio file from your device. Use **Music** to play or pause it, or press `Shift+M` to choose a track.
- **Choose your colors:** Use the four theme swatches to change the tree and galaxy palette.

Your selected photos and music stay in your browser session; they are not uploaded to the repository. The included watercolor album and Christmas soundtrack are available if you prefer to explore without adding files.

### Other controls

| Control | Action |
| --- | --- |
| Drag | Rotate the view |
| Scroll or pinch | Zoom |
| Click a star or photo card | Reveal a linked picture |
| `M` | Play or pause music |
| `Shift+M` | Select your own audio file |
| `R` | Toggle auto-rotation |
| `H` | Hide or restore the interface |
| `Escape` | Close a dialog or restore the interface |

## Demo artwork

All 54 example illustrations were generated specifically for Christmas Memories, in a consistent soft watercolor style. They are embedded in the public HTML as individual 418 x 418 WebP images, with descriptive English names.

| Collection | Illustrations |
| --- | ---: |
| Fruits | 9 |
| Chibi Portraits | 9 |
| Enchanted Forest | 9 |
| Landscapes | 9 |
| Magical Objects | 9 |
| Celestial Oracle Cards | 9 |
| **Total** | **54** |

Choose **Album** on the live website to browse them. The artwork uses original subjects and designs rather than existing characters, brands, or copied tarot decks. The public version contains these demo images, not personal photos.

## Soundtrack

**Jingle Bells - Starlight** is an original, approximately 87-second synthesized instrumental arrangement of the historical carol Jingle Bells by James Lord Pierpont (1857). It combines music-box bells, piano, strings, and sleigh bells. No commercial recordings or external audio samples were used.

The MP3 playback version is embedded in the HTML. Click **Music** to listen, or **Add music** to select your own track. Playback begins only after a user interaction.

Historical sheet music: [Library of Congress](https://www.loc.gov/item/2023812429/).

## Privacy and photo mapping

Photos and audio selected by visitors are handled locally in the browser; the application does not upload those files. Camera processing also takes place in the browser. The optional hand-tracking library downloads model resources, not camera recordings. Personal media is session-only in this standalone edition.

The number of photo-linked particles shown in the interface is a particle-to-photo mapping limit for the current device, not a verified maximum number of image uploads. Multiple particles can point to the same picture.

## Repository structure

- `index.html`: The self-contained public web edition, including HTML, CSS, JavaScript, shaders, Three.js, the demo album, and the soundtrack.
- `README.md`: Project overview, controls, demo asset provenance, and dependency notices.

## Technology and credits

- [Three.js r160](https://github.com/mrdoob/three.js/tree/r160): 3D rendering (MIT license).
- [GLSL](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language): Particle shaders and glow effects.
- [MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe): Optional hand tracking (Apache 2.0; loaded at runtime).
- Python: Used during local development and to prepare the self-contained build. Not required to run this public edition.
- Demo artwork: Project-specific generated watercolor illustrations.
- Soundtrack: Project-specific synthesized arrangement of the historical carol.

## Licensing and third-party notices

This repository is publicly accessible. No general reuse license has been selected for the original project code, artwork, or soundtrack. Third-party software retains its respective licenses.

<details>
<summary>Three.js MIT license</summary>

The MIT License

Copyright (c) 2010-2023 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

</details>
