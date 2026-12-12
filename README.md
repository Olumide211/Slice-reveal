# Slice reveal

A browser tool that turns any picture into a short video: a kitchen knife slices a 3D block of pixels on a cutting board, and the picture sharpens with every cut while a counter shows the cuts and pixels.

## Use it
1. Drop in a picture (or keep the sample).
2. Pick the block shape, final detail, length, caption, handle and backdrop (a colour, or your own image or clip).
3. Export a 1080p, 30 fps MP4 in 9:16 or 16:9.

## How it works
- One static `index.html`, no build step.
- three.js renders the board, the instanced pixel block and the knife.
- Video is encoded frame by frame with WebCodecs (H.264) and muxed with mp4-muxer; chop sounds are rendered offline and added as AAC where the browser supports it. Browsers without WebCodecs fall back to real-time MediaRecorder capture.

Built by Breeze Davies ([@BreezeOg1](https://x.com/BreezeOg1)).
