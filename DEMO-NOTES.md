# Hand pose extraction on a dance reference

The dancer’s right hand is enlarged in both panels. The skeletons come from a separate MediaPipe Hand Landmarker run. Each skeleton is centered and scaled to fit its panel. Blank results stay blank. The animation opens on frame 36 and pauses near the end at frame 94. Frame numbers start at zero.

## What the counts measure

| Input to the detector | Left hand | Right hand | Total |
| --- | ---: | ---: | ---: |
| Low-resolution input | 48 | 31 | 79 |
| 2× upscale only | 86 | 80 | 166 |
| 2× upscale and local hand filters | 89 | 80 | 169 |

Each of the 97 frames contributes two opportunities, one per hand. A hit means the detector returned a set of 21 landmarks near the expected wrist. A miss leaves no hand skeleton for that frame. The [per-frame CSV](detections.csv) records both hands, including misses.

These are two selected excerpts with simulated blur. The counts describe detection coverage on this sample. They do not measure finger accuracy, temporal stability or the quality of a transferred animation. A plausible-looking skeleton can still be wrong. Upscaling accounted for most of the gain. The local filters helped on some frames and hurt on others.

## How to repeat the comparison

1. Save [dance-input.mp4](dance-input.mp4) under `ComfyUI/input/` and open [dance-workflow.json](dance-workflow.json). Select the video. This workflow stops at the enhanced video. [dance-output.mp4](dance-output.mp4) is the encoded output from a ComfyUI run.
2. Run once with `hand_enhance` off and once with it on. Both passes use `realesr-general-x4v3` at 2×, tile size 0, boost 1.35, denoise 0.10, hand padding 0.20 and feather 0.12. The node finds hand regions on the original frame with both detection and presence thresholds at 0.3. The local filters changed pixels in 65 frames.
3. For the measurements, decode the source with PyAV 14.4.0 to RGB. Use the node's image batches before video encoding. The test used Apple M4 MPS, PyTorch and MediaPipe 0.10.33. Encoding the results again can change detections.
4. Run [Pose Landmarker Full](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) on each low-resolution frame in IMAGE mode. Use the first pose. For each hand, center a 54 × 54 crop on the weighted mean of the wrist (0.36), index (0.32) and pinky (0.32). Round the top-left position and clamp it inside the image. Double all crop coordinates for both enhanced outputs. Use the same regions for every pass. Frame 15 had no body pose and counts as two misses in each pass.
5. Run [Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) on each crop independently in IMAGE mode. Allow two hands and set both detection and presence thresholds to 0.5. Keep the nearest candidate if its wrist is within 35% of the crop width of the body model's wrist. Count at most one hit per side. Do not interpolate missing landmarks.

The display zooms into the central 34 × 34 pixels of each 54 × 54 crop and the corresponding 68 × 68 pixels after upscaling. On frame 15 a fixed crop shows the footage only. No body or finger points were filled in. The two summary counts beneath the video cover **both** hands across the full clip.

## Media credits

- The dance clips and demonstration adapt [Wikimania 2022 – Bharatanatyam Dance Performance](https://commons.wikimedia.org/wiki/File:Wikimania_2022_-_Bharatanatyam_Dance_Performance.webm) by Wikimania 2022. Two silent excerpts begin at approximately 07:54 and 07:07 in the source, in that order. They are cropped to squares, resampled at 15 fps, reduced to 216 × 216 and softened with a Gaussian filter (sigma 0.90, three steps). The comparison adds upscaling, local filtering, magnified crops and landmark overlays.
- The separate hand close-up adapts [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm) by S. Perquin. The excerpt starts at 1.05 seconds. It is cropped, resampled to 240 × 240 at 15 fps, softened with a Gaussian filter (sigma 1.15, three steps) and encoded. Both comparison passes start from the same decoded [input](hand-gesture.mp4) with the [same workflow](hand-detail.json). The middle and right panels show the same 300 × 300 output crop at 1.6× display magnification. This clip illustrates image detail only.

Both sources and the adapted clips, animated previews and footage shown in the workflow screenshot are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The code has its own license.
