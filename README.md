# Synth Wiggle

Turn a single photo into an animated wigglegram. Runs entirely in your browser: your photos never leave your computer.

![status](https://img.shields.io/badge/status-active-black) ![license](https://img.shields.io/badge/license-MIT-black)


![Wiggle Rig demo](assets/demo.gif)

https://eyeohdice.github.io/Wigglegram-Synthetic/
---

## What it does

- **Image → depth → parallax.** Upload a photo, get an automatic depth estimate (Depth Anything V2, in-browser), and generate a looping GIF or video with orbit / parallax / warp motion.
- **Image → 3D splat, in one click.** Press **Generate 3D Splat (SHARP)** and Apple's [ml-sharp](https://github.com/apple/ml-sharp) model builds a real 3D Gaussian splat from your photo, running on your own GPU. No separate tool, no `.ply` juggling.
- **Splat → 3D orbit.** Already have a `.ply` Gaussian splat? Upload that instead. Synth Wiggle drives a real 3D camera sweep around it; sharper, more convincing parallax than a 2D depth map can fake.
- **Click-to-set pivot.** Click anywhere on a loaded splat to re-center the orbit on that point.
- **Unlock rotate.** If needed, free-drag around a splat to find your framing, then lock it back in for export.
- **Own depth map.** Supply a custom grayscale depth image instead of the automatic estimate.
- **Export GIF or MP4/WebM**, at whatever resolution you want.

## Using it

1. Open the [live page](https://eyeohdice.github.io/Wigglegram-Synthetic/), or download `index.html` and open it in a browser.
2. Upload a source image.
3. Pick how to get depth:
   - **Automatic depth.** Do nothing; it estimates depth for you.
   - **3D splat from your photo.** Click **Generate 3D Splat (SHARP)** (see the first-time guide below).
   - **Your own files.** Click *Upload Depth Source* and add a grayscale depth map or a `.ply` splat.
4. Tweak motion / depth / splat / output settings on the right.
5. Hit **Generate**, download the result.

## First time with 3D splats? Start here

The SHARP splat feature gives the best-looking results, and it needs a **one-time model download**. Here is the whole thing, step by step.

### What you need

- **Chrome or Edge on a desktop or laptop.** The splat step uses WebGPU, which Firefox, Safari and phones don't reliably support yet. (Automatic depth-map mode works in any modern browser.)
- **A reasonably modern graphics card** and **8 GB+ of RAM**. Close other heavy tabs first.
- **Some patience, once.** The model is about **1.2 GB** on most GPUs, or about **2.5 GB** on older ones. After the first time it is saved in your browser, so later runs start in seconds.

### Step by step

1. **Open the app** at the [live page](https://eyeohdice.github.io/Wigglegram-Synthetic/). You can also open a downloaded `index.html`, but the saved model is more reliable on the hosted page.
2. **Upload a source image.** Click *Upload Source Image* and pick a photo. A clear subject with some depth to it works best.
3. **Click `Generate 3D Splat (SHARP)`.** A splash screen appears and the model starts downloading. It shows progress, speed and time left, and checks that your browser can handle it. **Keep the tab open and in front** until it finishes. This only happens the first time.
4. **Wait for it to build.** When the download finishes, the model starts on your GPU (the first start can take a minute) and then builds the splat, which takes a few seconds. The splash closes by itself and your photo appears as a 3D splat in the **Splat (3D)** panel.
5. **Frame the shot.** Turn on **unlock rotate** and drag to find a good angle. Use **pick pivot** and click the part of the scene you want the wiggle to orbit. **Zoom** and the **X / Y offset** sliders fine-tune it. Turn rotate back off to lock it in.
6. **Set the motion.** On the right, adjust **fov**, **frames**, **speed**, **swing angle** and **sharpness**. Small swing angles look best.
7. **Hit Generate**, then **Download** your GIF or video from the Output panel.

Next time, steps 3 and 4 skip the download and finish in seconds.

### Handy extras

- **[save .ply]** appears under the button after a splat is built. Click it to keep the splat for other viewers.
- **[output info]** shows a short technical report from the last run. Useful if something looks wrong.
- **clear cached model** (in the splash screen) deletes the saved model if you want the space back.

### If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| "WebGPU isn't available" | Your browser or GPU can't run the model | Use Chrome or Edge on a desktop, keep it updated, and check `chrome://gpu`. Automatic depth mode still works without it |
| "Array buffer allocation failed" | Not enough memory for the larger 2.5 GB model | Close other tabs, try a machine with more RAM and a newer GPU, or make a `.ply` elsewhere (see below) and upload it |
| Download stops or fails | Network hiccup | Reload and try again. It starts over, since a partial download isn't kept |
| "The model output looks wrong" | The splat came out invisible or broken | Open **[output info]** and include its text if you report the problem |

## Other ways to make a splat

The built-in button is the easiest route, but you can also make a `.ply` elsewhere and upload it with *Upload Depth Source*:

- **[sharp-onnx-webgpu.vercel.app](https://sharp-onnx-webgpu.vercel.app/)** — the same idea as the built-in button: runs ml-sharp fully client-side via WebGPU. Upload a photo, download the `.ply`.
- **[huggingface.co/spaces/notaneimu/ml-sharp-3d-viewer](https://huggingface.co/spaces/notaneimu/ml-sharp-3d-viewer)** — hosted Space, also lets you preview the splat before exporting.
- **The official [ml-sharp](https://github.com/apple/ml-sharp) command line**, if you're comfortable with Python:
  ```
  git clone https://github.com/apple/ml-sharp
  cd ml-sharp
  pip install -e .
  sharp predict -i your_image.jpg -o output/
  ```

## Good to know

- **Privacy.** Your photos are processed on your own computer and never uploaded. The only download is the model file, which comes from Hugging Face and is stored in your browser's cache.
- **Field of view.** When a photo has no camera information, the splat step assumes a typical 30 mm-equivalent lens. If the 3D look seems a little stretched, try the **fov** slider.
- **Licenses.** Synth Wiggle itself is MIT licensed. The SHARP model weights come from Apple and carry their own license, which is aimed at research use. Check it before using results commercially.

## Stack

Three.js, `@mkkellogg/gaussian-splats-3d`, Tweakpane, `gif.js`, `@huggingface/transformers` (in-browser depth estimation), and `onnxruntime-web` on WebGPU (in-browser SHARP) — no build step, no backend required.

## Credits

- [ml-sharp](https://github.com/apple/ml-sharp) by Apple — single-image → 3D Gaussian splat.
- ONNX / WebGPU export of SHARP from the [sharp-onnx-webgpu](https://huggingface.co/sentiantai/sharp-onnx-webgpu-weights) project, whose public demo made this integration possible.

WIGGLE RESPONSIBLY.
