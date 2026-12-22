# Video Upscale Hand Fix for ComfyUI

[![English](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/lang-en-active.svg)](#video-upscale-hand-fix-for-comfyui "English") [![简体中文](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@38108e9270159194ebcb45e66788330abdef508c/lang-zh.svg)](README.zh-CN.md#comfyui-视频放大与手部增强 "切换到简体中文") &nbsp; ![ComfyUI Video · Upscale Real-ESRGAN · Code MIT](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/badges.svg)

In a full-body dance video, a pose tracker can follow the elbows and still lose the fingers. Run **Video Upscale Hand Fix** before pose extraction to give your motion transfer workflow a clearer view of small hands.

[Quick start](#quick-start) · [Join Discord](https://discord.gg/p4U8vnY5ET) · [Report an issue](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/issues)

![The box follows the dancer’s right hand. The center and right panels compare the same crop before and after processing, with the detected hand skeleton below each one.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/demo.gif)

[Demo · 9.2 s MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/demo.mp4) · [Clips and workflows ZIP](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/archive/fd64b2225973554c371043363a0d0b14f945d4a1.zip) · [Frame data](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/detections.csv)

**Watch the dancer’s outstretched hand.** At frame 36, the detector misses it in the original crop. After processing, it returns 21 landmarks that a motion transfer workflow can use to guide the fingers.

We downsampled and softened the footage to simulate a low-resolution reference. Across 97 frames, the same detector checked both hands 194 times. It found **79 hand poses** in the input, **166** with 2× upscaling alone and **169** with local hand enhancement enabled.

Most of the gain came from upscaling. These counts measure how often a pose was available. Finger accuracy and motion stability still need a visual check. [See the test method and settings](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/DEMO-NOTES.md).

Dance footage adapted from [Bharatanatyam Dance Performance](https://commons.wikimedia.org/wiki/File:Wikimania_2022_-_Bharatanatyam_Dance_Performance.webm) by Wikimania 2022. The cropped, softened and upscaled clips with pose overlays retain the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.

## Workflow

![Load Video sends the dance clip to Get Video Components. Video Upscale Hand Fix enlarges the frames before Create Video and Save Video export the result at 15 fps.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/workflow.jpg)

[Workflow JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-workflow.json) · [Low-resolution input](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-input.mp4) · [ComfyUI output](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/dance-output.mp4)

Save `dance-input.mp4` in `ComfyUI/input/`, open the workflow, select the clip and keep **15 fps**. The example saves the enhanced video. For motion transfer, connect the node’s `IMAGE` output to your pose extractor, then pass the resulting skeleton sequence to your animation workflow.

The node looks for hands on the input frame. If it misses a hand, the full frame still gets upscaled and that hand skips the local filters. A separate MediaPipe detector generated the skeletons shown above.

<details>
<summary>Close-up comparison · local hand filters off and on</summary>

![The softened input on the left and the same magnified detail with local hand enhancement off in the center and on at right.](https://cdn.jsdelivr.net/gh/liaowu-alex/ComfyUI-VideoUpscaleHandFix@fd64b2225973554c371043363a0d0b14f945d4a1/detail.gif)

[Close-up · 5.6 s MP4](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/detail.mp4) · [Hand gesture clip](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/hand-gesture.mp4) · [Close-up workflow JSON](https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix/blob/fd64b2225973554c371043363a0d0b14f945d4a1/hand-detail.json)

Both runs start from the same softened clip. Each detail panel magnifies the marked area by 1.6× after the same 2× upscale. Use this example to compare fingertip texture.

Adapted from [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm) by S. Perquin. The cropped, resampled, softened and processed clips and GIF retain the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.

</details>

## Quick start

Use the Python environment that runs ComfyUI (Python 3.10 or later). From the ComfyUI directory, run the following commands.

```bash
cd custom_nodes
git clone https://github.com/liaowu-alex/ComfyUI-VideoUpscaleHandFix.git
cd ComfyUI-VideoUpscaleHandFix
python -m pip install -r requirements.txt
```

Restart ComfyUI and search for **Video Upscale Hand Fix** in the **video** category. The node accepts and returns an `IMAGE` batch of RGB frames.

1. Use the dance workflow above, or load the [VHS workflow](workflow_upscale_hand_fix.json) with VideoHelperSuite installed.
2. Pick a short clip where the dancer’s hands move across the frame. Match the output frame rate to the source. The VHS example starts at 16 fps and routes audio directly to the video encoder.
3. Run the same pose extractor on the input, a 2× upscale with `hand_enhance` off, and a second pass with it on. Compare the same frames for missing hands, swapped fingers and jitter before transferring the motion.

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
