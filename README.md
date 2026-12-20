# Field Book / Three Python Motion Studies

Three original evaluation pairs for Other Engineering Formats batch 008. The native projects are editable Python files, bundled fonts, and per-pair shot manifests. Each image is calculated at an exact integer-frame time from the source, not read from a stock clip or from a prerecorded frame bank.

![Decoded contact sheet](Field-Book-Contact-Sheet.jpg)

[Download the complete evaluation ZIP](https://github.com/SoftGhostGU/field-book-motion-samples/releases/tag/demo-v1)

| ID | Title | Design mechanism | Duration | Frames |
| --- | --- | --- | ---: | ---: |
| sample_049551 | Field of Magnets | Animated scalar contours link and separate around three attractor points | 15 s | 360 |
| sample_049552 | Matte House | Moving polygon mattes reveal a two-line typographic composition | 33 s | 792 |
| sample_049553 | Phase Orchard | Six radial instruments evolve from seed strokes into staggered phase patterns | 62 s | 1488 |

**Open and render:** Install Python 3.12 or later and FFmpeg. Run `python -m pip install -r requirements.txt` in the extracted bundle. To view a specific source frame, open the resulting PNG after running `python data/sample_049551/project/fieldbook.py field frame.png --frame 157`. To reproduce the MP4, run the same command with an MP4 destination and omit `--frame`. Presets are `field`, `matte`, and `phase`; the scene name, frame count, and duration are also in each pair's `shot.json`. Scenes are silent 1920 × 1080 H.264 at exactly 24 fps. From the dataset root, `python validate.py` checks source structure, exact frame counts, relative paths, and full decode.

**Rights and scope:** The art, shapes, palettes and motion code are self-produced. Included unchanged DejaVu fonts retain their copyright and redistribution notices. The raster/array runtime uses Pillow and NumPy, and external FFmpeg is not bundled. No paid plug-ins, live data, or footage were used. This package is for evaluation, not the production batch. Original artwork and AI-training use will be confirmed in the production agreement.
