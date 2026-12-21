# Video Upscale Hand Fix for ComfyUI

![ComfyUI Video · Upscale Real-ESRGAN · Code MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@0b25cba9318fe402d1a655c689d7b1114f2b24ea/badges.svg)

Upscale a video with Real-ESRGAN, then sharpen and denoise just the hands that MediaPipe detects. Compare the fingertips as the hand opens.

[Quick start](#quick-start) · [Chinese guide](README.zh-CN.md) · [Join Discord](https://discord.gg/p4U8vnY5ET) · [Report an issue](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/issues)

![The left panel marks a fixed crop. The middle and right panels compare the same moving hand with enhancement off and on.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@0b25cba9318fe402d1a655c689d7b1114f2b24ea/demo.gif)

[Demo · 5.6 s MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/demo.mp4) · [Clip and workflow ZIP](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/archive/0b25cba9318fe402d1a655c689d7b1114f2b24ea.zip) · [Settings and source notes](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/DEMO-NOTES.md)

Both detail views use `realesr-general-x4v3` at **2× output** and show the marked area at 1.6× magnification. Only the right panel has hand enhancement enabled.

Adapted from [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm) by S. Perquin. The cropped, resampled and processed clips, GIF and stills share the original [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.

## Workflow

![Video Upscale Hand Fix processes frames between Get Video Components and Create Video. The example runs at 15 fps.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@0b25cba9318fe402d1a655c689d7b1114f2b24ea/workflow.jpg)

[Native workflow JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/hand-detail.json) · [Hand gesture clip](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/0b25cba9318fe402d1a655c689d7b1114f2b24ea/hand-gesture.mp4) · [Separate VHS example](workflow_upscale_hand_fix.json)

Save `hand-gesture.mp4` in `ComfyUI/input/`, open the native workflow and select the clip. Keep **15 fps** and toggle `hand_enhance` between runs. The sample clip is compressed, so individual pixels may differ from the comparison.

## Quick start

Use the Python environment that runs ComfyUI (Python 3.10 or later). From the ComfyUI directory, run the following commands.

```bash
cd custom_nodes
git clone https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix.git
cd ComfyUI-VideoUpscaleHandFix
python -m pip install -r requirements.txt
```

Restart ComfyUI and search for **Video Upscale Hand Fix** in the **video** category. The node accepts and returns an `IMAGE` batch of RGB frames.

1. Use the native workflow above, or load the [VHS workflow](workflow_upscale_hand_fix.json) with VideoHelperSuite installed.
2. Pick a short clip where the dancer’s hands move across the frame. Match the output frame rate to the source. The VHS example starts at 16 fps and routes audio directly to the video encoder.
3. Run once at 2× with `hand_enhance` off, then turn it on. Compare the fingertips and the edges of the sleeves at normal playback speed.

The first run downloads missing weights as needed. Real-ESRGAN models go in `ComfyUI/models/upscale_models/` and MediaPipe's `hand_landmarker.task` goes in `ComfyUI/models/mediapipe/`.

## Settings

| Control | Default | When to change it |
| --- | --- | --- |
| `model` | `RealESRGAN_x2plus` | Try `realesr-general-x4v3` for live action or `realesr-animevideov3` for a lightweight animation preview. |
| `scale_factor` | `2` | Choose 1–4. At 1× the hand filters can still run at the original resolution. |
| `tile_size` | `256` | Try 128 if GPU memory is tight. Set to 0 for full-frame inference. |
| `hand_enhance` | `True` | Switch off for a plain upscale. |
| `hand_boost_strength` | `0.5` | Lower it if you see halos around fingers. |
| `denoise_strength` | `0.3` | Raise it to smooth noise. Reduce it if skin looks too soft. |
| `hand_padding_ratio` | `0.35` | Try 0.5 for clipped fingertips or 0.2 if nearby fabric gets sharpened. |
| `feather_ratio` | `0.12` | Try 0.2 if the edges of the processed region are visible. |

The [node implementation](nodes/video_upscale_hand_fix.py) lists all five models and their download locations. It selects Apple MPS, CUDA or CPU automatically and retries on CPU if MPS initialization or inference fails.

## What to watch for

MediaPipe detects up to two hands per source frame. The node applies an unsharp mask and a bilateral filter to the corresponding output regions, then blends the edges with a Gaussian mask. Frames with no detections keep the base upscale.

The detector runs independently on each frame. Fast motion or occlusion can cause missed detections and visible flicker. The local filters cannot reconstruct hidden fingers. If the effect cuts in and out, compare with hand enhancement disabled before processing the full clip.

## License

The [package metadata](pyproject.toml) declares MIT for the node code. Check the separate terms for [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN/blob/master/LICENSE) and [MediaPipe](https://github.com/google-ai-edge/mediapipe/blob/master/LICENSE) before redistributing their components.
