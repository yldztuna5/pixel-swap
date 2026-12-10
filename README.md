# Pixel Swap Machine

A single-file, zero-dependency web app that morphs a source image into a target image by rearranging its exact pixels.

**Live Demo:** https://yldztuna5.github.io/piksel-takas/

## Features

- **Pixel Matching & Fluid Physics:** Matches every pixel from the source image to its best position in the target image, then animates them flowing smoothly into place with particle repulsion and velocity alignment.
- **Gapless Voronoi Rendering (WebGL2 JFA):** Uses the Jump Flooding Algorithm (JFA) on the GPU to render moving pixels as gapless Voronoi cells (with automatic fallback to point sprites / Canvas 2D).
- **100% Client-Side & Private:** All image processing, simulation, and export happen locally in your browser — images never leave your device.
- **Drag & Drop + Controls:**
  - Click or drag and drop images onto the **Source** and **Target** cards.
  - Adjust **Resolution** (`64 × 64` to `192 × 192`) and **Proximity weight**.
- **Playback & Export:**
  - Watch the transformation forward (**Replay**) or backward (**Play reverse**).
  - Export the final image as **PNG** or the full animation as **GIF**.

## Usage

No build step or dependencies required:

1. Clone or download the repository:
   ```bash
   git clone https://github.com/yldztuna5/piksel-takas.git
   ```
2. Open `index.html` in any modern browser (or use the live demo link above).
3. Drop two images onto the **Source** and **Target** cards and click **Transform**.

## Technical Overview

- **Single-File Architecture:** All HTML, CSS, WebGL2 shaders, physics simulation, and GIF encoding live inside `index.html`.
- **Web Worker:** Color/distance swap optimization and particle physics run off the main thread in an inline Web Worker.
- **WebGL2 + JFA:** Computes real-time Voronoi diagrams on the GPU via Jump Flooding passes.
- **Built-in GIF89a Encoder:** Generates animated GIFs directly in the browser using median-cut palette quantization and LZW compression.

## License

This project is licensed under the [MIT License](LICENSE).
