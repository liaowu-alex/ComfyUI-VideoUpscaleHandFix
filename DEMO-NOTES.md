## Video Upscale Hand Fix

The left view shows a 240 × 240 input frame. The white outline marks the area enlarged in the other two views. Both runs use the same `realesr-general-x4v3` model with 2× output. Only the run on the right enables hand enhancement. The 1.6× label refers to the display magnification of each 300 × 300 detail within the 480 × 480 result.

### Source and license

Adapted from [Finger-counting in Dutch](https://commons.wikimedia.org/wiki/File:Finger-counting_in_Dutch.webm) by S. Perquin, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The cropped input clip, processed video, GIF and stills are also licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

### How this comparison was made

- Start the silent excerpt at 1.05 seconds and sample at 15 fps for 84 frames. Crop the leftmost 1000 × 1000 pixels at y = 40 and resize to 240 × 240 with Lanczos.
- Call the repository’s VideoUpscaleHandFix.upscale on batches of four RGB frames. Set model to realesr-general-x4v3, scale_factor to 2, tile_size to 0, hand_boost_strength to 1.35, denoise_strength to 0.10, hand_padding_ratio to 0.20 and feather_ratio to 0.12.
- For each processed view, take the same detail at x = 154, y = 72, width = 300, height = 300. Enlarge it to 480 × 480. The thin frame in the first panel shows this crop. It stays fixed regardless of the hand detector.
- The original node used Apple M4 MPS for the upscaler and MediaPipe Hand Landmarker for detection. All 84 source frames yielded one hand box each. Across both passes every frame differed within the padded bounding box and no pixels differed outside it before encoding. This check applies to the excerpt only.
- The MP4 is 1536 × 644 at 15 fps. The animated GIF is 768 × 322 at 10 fps. Both are 5.6 seconds long.

### Reproducibility

The bundled `hand-detail.json` uses the settings above. Its companion `hand-gesture.mp4` is a compressed preview of the input frames, so individual pixels can vary. The comparison used the cropped RGB frames before MP4 encoding. The separate VideoHelperSuite example uses its own defaults. On other footage, keep the output frame rate aligned with the source.
