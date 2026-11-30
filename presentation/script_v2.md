# Talk script v2: Video Layer Based Compression (10 minutes)

One story: viewers watch what moves, so spend bits there. Three hard problems stood in the way; here is how I solved each, and the proof.
Say the bold line on each slide even if you forget everything else.

---

## Slide 1. Title (0:20)
"I built a two-layer video codec in Java. It finds the moving subject from motion alone, keeps it sharp, and compresses the background harder. I'll show you how, then run it live."

## Slide 2. The result first (0:40)
Picture: SAL swap crop (original, (2,5), (5,2)).
"Same clip, same segmentation, two settings. At n1 = 2, n2 = 5 the walker is at 47.5 dB and the brick wall at 34.3. Swap them and it flips: 34.4 and 47.7."
**"Quality follows the layer. That is the whole project in one picture."**
"Getting here meant solving three problems."

## Slide 3. Problem 1: the camera never stops (1:00)
Picture: Stairs frame with shift vs homography inlier share.
"In all four clips the camera moves, so every block has motion, the wall included. Background can't mean 'still'. It has to mean 'moving the way the camera moves'."
"So for every frame I estimate the camera's own motion. A single shift explains only 56 to 76% of Stairs, because the camera tilts. A homography, which models tilt and perspective, explains about 90%."
"I fit it with RANSAC. Pick 4 random 16x16 blocks and work out the one camera move that fits them. Then every trusted block votes: it agrees if its own arrow lands within 2.5 pixels of where that camera move says it should go. Do that 500 times and keep the guess with the most votes. The people are a small share of the blocks and move their own way, so they never win the vote."
**"Background is whatever the camera's motion explains."**

## Slide 4. Problem 2: finding the subject from motion alone (1:20)
Picture: naive vs final overlay on SAL.
"Each 16 by 16 block gets a motion vector from the previous frame, on brightness only. A coarse-to-fine search covers 32 pixels of motion in 190 ms per HD frame instead of 1.24 s."
"Subtract the camera's motion and what's left is each block's own motion. A simple threshold on that is noisy: on SAL it marks 8.7% of the frame, mostly brick wall, because repeating bricks fool the matcher."
"So I apply the brief's rule literally: a block joins an object only if it touches it and moves the same way. Then I fill holes, and a block must look like a mover in 2 of 3 frames."
**"Same motion vectors, simple rule versus mine: SAL drops from 8.7% to 1.1%, video2 from 16.6% to 7.3%."**

## Slide 5. Problem 3: spending the bits (1:00)
Picture: DCT pattern grid + one quantized block.
"Each 8 by 8 block of red, green and blue goes through the DCT. That loses nothing; it just moves the energy into a few smooth patterns. A flat block of 200 becomes one number, 576, and 63 zeros."
"Then every coefficient is divided by 2 to the n and rounded. n1 for foreground, n2 for background. This rounding is the only place information is lost."
**"Small n keeps detail, large n throws it away, and the label decides which n each block gets."**

## Slide 6. The file and the player (0:50)
"The .cmp file follows the brief's layout: per block, a type byte and 64 red, green, blue values, in scan line order. I added a small header with size and frame rate, so the decoder needs nothing else, and each frame is zipped losslessly."
"One HD frame takes 54 ms to decode on one core, but 30 fps allows 33. So four threads decode whole frames in parallel, and a clock shows each one on time."
**"77 to 82 frames per second at 1080p, and zero dropped frames in every run."**

## Slide 7. LIVE DEMO (2:00)
Follow demo/DEMO.md. Warm-up run done before the talk.
1. `./myencoder data/video2.mp4 2 5` while you talk: "This is the encoder, about 20 seconds."
2. `./mydecoder data/video2.cmp data/video2.mp4`
   - space to pause, right arrow to step: "pause and step, as the brief asks"
   - s: "side by side with the original"
   - d: "these tinted blocks are what it labelled as moving"
   - z: "1:1 zoom, so scaling doesn't hide artifacts"
3. `./mydecoder data/SAL_5_2.cmp` with d: "same clip with the settings swapped; now the wall is sharp and the walker is blocky."
Fallback if anything stutters or fails: play the backup recording and keep talking.

## Slide 8. Proof in numbers (0:50)
Picture: the 4-clip table.
"On every clip the foreground is 13 to 14 dB cleaner than the background. Every clip plays with zero dropped frames. The slowest case, SAL at (5,2), encodes in 130 seconds, well inside the 10-minute limit. 234 automated tests pass."
**"Every requirement in the brief is met and measured."**

## Slide 9. Why uneven bits matter for streaming (0:40)
Picture: even vs uneven chart.
"The background covers about 99% of the frame, so it decides the file size. The foreground decides what viewers notice."
**"On video2, (2,6) gives the subject 9.2 dB more quality than an even (4,4), with 41% fewer bytes."**
"So the rule is: keep n1 small, raise n2 until the background is just acceptable."

## Slide 10. Extra credit (0:40)
Picture: size bars, baseline vs mode 1 vs mode 2.
"Both ideas the brief suggests. First, zigzag scan with run-length coding: identical pictures, 29 to 40% smaller. Second, motion compensation: every second frame is predicted from the previous one using the motion vectors, and only the difference is stored. 36 to 51% smaller, within a quarter of a dB."
"Both are optional flags; the default output is byte-for-byte unchanged."

## Slide 11. Beyond the course clips, and honest limits (0:40)
Picture: one field-clip win, one miss.
"I filmed five clips of my own to test it. Cars crossing and a scooter followed by a panning camera are found well. Two honest limits: a car driving straight at the camera grows instead of sliding, so block matching misses it. And on video2 the nearby fence slides faster than the far background. That's parallax. I built a filter for it, but it also erased a real person, so I left it off. A blurred person is the worse mistake."

## Slide 12. Close (0:20)
**"Find the subject from motion, spend the bits there, and prove it: quality follows the layer, the files shrink, and it plays in real time. Thank you, happy to take questions."**

---
Timing check: 10:00 total. If short on time, cut slide 10 to one sentence. If asked to go deeper, open presentation/lifeline.md.
