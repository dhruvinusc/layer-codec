# Lifeline: the project on one page per topic

Open this when cross-questioned. Each answer: what to say (2 sentences), the number, where it lives in the code.
All numbers measured on the MacBook Air. Code paths are under `src/main/java/codec/`.

---

## If you freeze
- "Let me show you rather than describe it." Then open the code file or run the demo item.
- "Good question; the measured answer is in my results." Then find it below.
- It is fine to say "I tested that, and here is what I found, including where it fails."

---

## A. The brief, quick facts
| Question | Answer |
|---|---|
| What does n1 / n2 mean? | Quantization exponent: step 2^n1 for foreground, 2^n2 for background. n range 0 to 10. |
| Which channel for motion? | Brightness (Y) only, as the brief allows. DCT runs on R, G, B. |
| Block sizes? | 16x16 for motion and labels; 8x8 for the DCT. Each 8x8 takes its 16x16 label. |
| File order? | Scan line order, left to right, top to bottom. |
| Frame 0? | No previous frame, so it reuses frame 1's labels. |
| Sizes not divisible by 16? | 1080 padded to 1088 by repeating the edge; cropped on decode. |
| Language? | Java 21. myencoder / mydecoder launchers take exactly the brief's arguments. FFmpeg only reads mp4 frames. |

## B. Motion vectors
- **Say:** "For each 16x16 block I find where it was in the previous frame, by the smallest sum of absolute differences. MAD is the same divided by 256, so it picks the same vector."
- **Speed:** full search +/-16 costs 1.24 s per HD frame. Coarse-to-fine search (quarter, half, full size) covers about 32 px in 190 ms.
- **Accuracy:** agrees with full search within 1 px on 89.9% (SAL) to 95.9% (video2) of textured blocks. Most SAL disagreements are equally good matches on repeating bricks.
- **Code:** `encoder/MotionEstimator.java` (`sad`, hierarchical search).
- **If asked "why a smoothness penalty?":** bricks repeat, so a wrong "one brick over" vector can match almost as well; a small penalty for disagreeing with neighbours picks the right one.

## C. Camera motion
- **Say:** "All four clips have a moving camera, so I estimate the camera's motion per frame and treat whatever it explains as background."
- **Model:** homography (models pan, tilt, zoom, perspective of a flat scene). Falls back to affine, then a single shift.
- **Fit:** RANSAC: 500 tries, 4 random blocks each, agreement within 2.5 px, fixed seed so results repeat exactly.
- **Numbers:** Stairs: shift explains 56 to 76% of blocks, homography 89 to 95%. Accepted on 1679 of 1680 frame pairs.
- **Code:** `encoder/GlobalMotion.java`.
- **If asked "where does it fail?":** deep scenes, where near and far objects move differently (parallax, video2).

## D. Choosing foreground
- **Say:** "Leftover motion is a block's vector minus the camera's. Blocks with more than 2.5 px left over, that touch each other and move the same way, form an object."
- **Steps:** trusted blocks only (texture and good match) → leftover motion > 2.5 px → grow regions only through neighbours that agree → drop specks, fill holes → foreground in 2 of 3 frames.
- **Numbers:** final foreground share: SAL 1.07%, video2 7.25%, video1 2.66%, Stairs 1.57%. Naive rule on the same vectors: SAL 8.68%, video2 16.56%.
- **Code:** `encoder/Segmenter.java` (region growing is a BFS over the block grid).
- **If asked "why lean toward foreground?":** a missed person gets blurred, which viewers notice; extra foreground only costs bits.
- **If asked "did you tune per clip?":** no, one set of thresholds for all four clips.

## E. DCT and quantization
- **Say:** "The DCT turns 64 pixels into 64 pattern weights and loses nothing. Dividing by 2^n and rounding is the only lossy step."
- **Worked example:** flat block of 200: subtract 128 → 72; DC = 64 x 72 / 8 = 576; the other 63 are 0.
- **Rounding:** half away from zero; rounding halves the average error compared with cutting off.
- **At n = 0:** only rounding is lost, 59 dB.
- **Code:** `common/Dct.java`, `common/Quant.java`.

## F. The .cmp file
- **Say:** "Same content and order as the brief's text layout, but binary, with a 48-byte header so the decoder needs nothing else."
- **Per block:** 1 type byte + 64 R + 64 G + 64 B values as 16-bit numbers = 385 bytes. Each frame zipped losslessly. A table at the end allows stepping back.
- **Why binary:** the text layout has no size or frame rate; SAL as text would exceed 15 GB.
- **Why bigger than the mp4:** no prediction between frames and no entropy coding in the baseline (the brief says not expected). Mode 2 adds prediction.
- **Show it:** CmpDump prints any frame in the brief's text layout (demo menu 8).
- **Sizes:** SAL 424.7 MB at (2,5), 1142.8 MB at (5,2). Background is about 99% of blocks, so it decides the size.

## G. Decoder and player
- **Say:** "Four threads decode whole frames in parallel into numbered slots, and a clock shows frame i at start plus i over fps."
- **Numbers:** one HD frame on one core: 54 ms (budget 33.3 ms). 4 workers: 77 to 82 fps. 0 dropped frames, duration within 0.10% of the clip.
- **Late frames:** dropped to hold the original rate and counted on screen.
- **Step back:** last 30 frames cached, older ones re-decoded using the frame table.
- **Overlay:** reads the type byte in the file; the decoder has no segmentation code.
- **Code:** `decoder/DecodePipeline.java`, `decoder/Player.java`.

## H. Results
| Clip | Foreground | Background | .cmp | Encode | Dropped |
|---|---|---|---|---|---|
| video1 | 48.0 dB | 37.6 dB | 65 MB | 25 s | 0 |
| video2 | 47.8 dB | 34.0 dB | 85 MB | 19 s | 0 |
| Stairs | 48.1 dB | 35.2 dB | 291 MB | 85 s | 0 |
| SAL | 47.5 dB | 34.3 dB | 425 MB | 115 s | 0 |
- Swap on SAL: (2,5) 47.5 / 34.3 dB → (5,2) 34.4 / 47.7 dB.
- Worst case for the 10-minute limit: SAL (5,2), 130 s encode + real-time play.
- PSNR: closeness to the original in dB; above 40 looks near perfect; about 6 dB means half the error.
- 234 automated tests, including a golden test proving the default output is byte-identical.

## I. Uneven bits and choosing n1, n2
- **Say:** "The background decides file size, the foreground decides what people notice. Keep n1 small, raise n2 until the background is acceptable."
- **Number:** video2 (2,6) vs (4,4): subject +9.2 dB, 41% fewer bytes. With n1 fixed at 2, the foreground stays at 47.7 dB while the file drops from 93.9 to 13.7 MB.

## J. Extra credit
- **Mode 1, zigzag + run-length:** zeros bunch at the end of each block and are stored as a count. Identical pixels, 29 to 40% smaller, decodes faster. `./myencoder clip.mp4 2 5 --mode rle`.
- **Mode 2, motion compensation:** every second frame predicted from the previous decoded frame moved by the motion vectors; only the difference is stored. 36 to 51% smaller, within 0.24 dB.
- **Why groups of 2:** I measured 2 to 8; with 2^n rounding, small changes get lost on each predicted frame, so longer groups were both larger and worse.
- **Why the encoder predicts from the decoded frame:** so encoder and decoder stay in sync and errors don't build up.

## K. Limits (say them before he finds them)
- **Slow distant walker, Stairs:** moves about 2 px against the camera, too close to the camera model's error; missed in 74 of 346 frames, so he gets the background step.
- **Parallax, video2:** near fence slides faster than the far background. A filter cut video2's foreground from 7.25% to 4.29% but in sampled frames it also erased a real person (a skateboarder on video1), so it is off.
- **Head-on motion (field clip):** an object driving at the camera grows instead of sliding; block matching misses it.
- **Flat colours:** black clothing against black has no texture to match.
- **Uncovered background:** the wall that appears behind a moving person has no match in the previous frame and can look like motion.

## L. Field clips (my own videos)
- Five phone clips, 1080x1920: cars still, cars both ways, shoppers, scooter followed, scooter fast. All played with 0 dropped frames, within 0.17% of clip length; encode 40 to 149 s.
- Found well: sideways cars, the scooter even while panning, 29.97 fps kept exactly. Missed: head-on car, black shirt on black baskets, two people walking together merged, near poles while panning.

## M. Process and tools
- AI assistance was used for planning, code review and drafting documents; every choice was measured and written down, and I can explain all of it.
- Thresholds were chosen once for all four clips together.
- The lab tested ideas without touching the graded code. One idea (warping the background by the camera model) failed a pass bar I set before measuring, so I dropped it.

## N. Demo recovery
| Problem | Fix |
|---|---|
| Stutter at start | It's the first run after a build; replay it (warm-up done) |
| "not a .cmp file" | Wrong argument; give the .cmp, not the .mp4 |
| FFmpeg not found | `conda activate base` |
| s does nothing | Give the original mp4 as the second argument |
| Anything else | Play the backup recording and keep talking |

## O. Two more weeks?
- Sum leftover motion over several frames to catch slow movers.
- A camera model that understands depth, to handle parallax.
- A real entropy coder after run-length, for files closer to an mp4.
