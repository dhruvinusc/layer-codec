# One frame, mp4 to screen: SAL frame 218

The walker crosses in front of the brick wall while the camera pans to follow him. We follow this one frame through the whole codec. Paths are under `src/main/java/codec/`. Numbers are Mac numbers from `docs/RESULTS.md`, the Mac run log `out/mac/SAL_seg.csv`, and the lab story.

Every chapter has a **Decision pointer**: the choice, what the brief asked, and the before/after number that proves it. Those pointers are what connects the slides.

**Frame 218 at a glance (Mac log):** camera model homography; 72.2% of squares trusted; 82.8% of those fit the camera; 2.07% of squares foreground in 2 regions; motion search 185 ms, segmentation 12.9 ms.

---

## Chapter 1. The frame arrives

Everything starts with one picture: frame 218 of SAL's 437 frames, 1920 by 1080, 30 frames per second.

**Reading.** FFmpeg opens the mp4 and pipes raw pixels to the Java code, 3 bytes per pixel: red, green, blue. Java bytes run from -128 to 127, so a bright 200 would read as -56. `& 0xFF` turns it back into 200.

**Padding.** Motion works on 16 by 16 squares. 1920 divides by 16 (120 across); 1080 does not. So the bottom row is copied 8 more times: 1088 rows, 68 squares down, 8160 squares. The player cuts those rows off again. Copying the edge, not filling with black, keeps the bottom squares matchable: a black stripe would look the same in every frame and confuse the motion search.

**Brightness only.** To find motion each pixel becomes one brightness number, about 30% red, 59% green, 11% blue. A third of the work, same arrows. Compression still uses full red, green and blue.

**Code:** `common/Pad.java` lines 35 to 46
```java
for (int y = 0; y < h; y++) {
    System.arraycopy(src, s, dst, d, w);
    int edge = src[s + w - 1];
    for (int x = w; x < pw; x++) {           // only if the width needs padding; SAL's 1920 does not
...
int lastRow = (h - 1) * pw;
for (int y = h; y < ph; y++) {               // rows 1080 to 1087
    System.arraycopy(dst, lastRow, dst, y * pw, pw);   // repeat the last real row
```
- Lines 1 and 2: copy each real row into the bigger picture.
- Lines 3 and 4: repeat the last pixel of a row to the right, if needed.
- Lines 6 to 8: fill the 8 extra rows with copies of row 1079.

**Say:** "Each frame arrives as raw RGB. I pad 1080 to 1088 by repeating the last row, so the 16 by 16 grid fits exactly, and I use brightness only to find motion."

---

## Chapter 2. Where did each square come from?

Now frame 218 is a grid of 8160 squares, and for each one we ask: where was it in frame 217?

**Motion vector.** The answer is an arrow, the shift (dx, dy) to the best matching spot in frame 217.

**How squares are numbered.** Like seats in a cinema, numbered row by row. 1920 / 16 = 120 squares per row, 1088 / 16 = 68 rows. Square number = row x 120 + column. Pixel (320, 160) sits in column 320 / 16 = 20, row 160 / 16 = 10, so square 10 x 120 + 20 = 1220. Backwards: 1220 / 120 = 10 remainder 20, so row 10, column 20. In code: `row = i / 120` (whole-number division), `column = i % 120` (the remainder).

**SAD.** "Best match" means the lowest SAD: lay the square over a candidate spot and add up the 256 brightness differences. The brief says MAD, which is SAD divided by 256, so both choose the same arrow. SAD stays a whole number, so ties are exact.

**Hierarchical search, in one idea.** Do not search the big picture widely. Search a small copy widely, then use that rough answer to search the big picture narrowly. A 6 pixel move is only 1.5 pixels at quarter size, so it is found cheaply there, then corrected on the way back up. Deep dive 2A walks one square through it.

**Decision pointer.** Brief: brute force or a faster search ("even better"). Choice: 3-level search plus a neighbour-agreement penalty. Number: 190 ms per SAL frame instead of 386 ms for the full search within 16 pixels, and 89.9% of textured squares get the same arrow (within 1 px). Real misses: 3.9%. Most other differences are equally good matches on repeating bricks.

**Code:** `encoder/MotionEstimator.java` lines 188 to 199
```java
int[] starts = coarseStarts(pc[top], pp[top], ...);    // the 3 best arrows on the quarter-size picture
for (int s = 0; s < starts.length; s += 2) {
    ...
    for (int k = top - 1; k >= 0; k--) {               // half size, then full size
        int sx = r.vx * 2;                             // twice the picture, twice the arrow
        int sy = r.vy * 2;
        searchWindow(pc[k], pp[k], ..., sx, sy, p.refine(), ...);   // fix it within 2 pixels
```
- Line 1: wide search on the small picture; keep three good guesses, not one, in case blur fooled it.
- Lines 2 and 4: take each guess up through the two bigger sizes.
- Lines 5 and 6: one pixel at quarter size is two at half size, so the arrow doubles.
- Line 7: search only 2 pixels around the doubled arrow.

**Say:** "I search a quarter-size copy widely, then double the answer and correct it twice. Same arrow as the full search on 9 in 10 squares, in half the time."

### Deep dive 2A: one square, step by step

Units first. A **spot** is one candidate position the square is tried at. Trying one spot means **comparing every pixel** of the square with the pixel under it: a 16 x 16 square is 256 comparisons, a 4 x 4 square is 16.

Take a wall square in frame 218. The camera panned, so the wall slid 6 pixels left in the picture: in frame 217 this square was **6 pixels to the right**. The correct arrow is (+6, 0).

| Picture size | Square is | Spots tried | Best answer, in that picture's pixels |
|---|---|---|---|
| Quarter: 480 x 272 | 4 x 4 pixels | every shift from -8 to +8 both ways: 17 x 17 = 289 spots | 6 / 4 = 1.5, but only whole pixels exist, so +1 or +2. Keep the 3 best guesses |
| Half: 960 x 544 | 8 x 8 pixels | double the guess (+2 or +4), then try 2 either side: 5 x 5 = 25 spots | +3 |
| Full: 1920 x 1088 | 16 x 16 pixels | double again (+6), then try 2 either side: 25 spots | **+6** |

Then a few extra guesses at full size (no motion, the left, top and top-right neighbours' arrows, last frame's arrow, the camera's arrow) and a final 1 pixel polish.

**How much work, for this one square:**

| | Spots | Comparisons per spot | Total comparisons |
|---|---|---|---|
| Full search, shifts up to 16 | 33 x 33 = 1,089 | 256 | about 279,000 |
| Hierarchical: quarter level | 289 | 16 | 4,624 |
| Hierarchical: half level, 3 guesses | 3 x 25 = 75 | 64 | 4,800 |
| Hierarchical: full level, 3 guesses | 3 x 25 = 75 | 256 | 19,200 |
| Hierarchical: extras and polish | about 15 | 256 | about 3,800 |
| **Hierarchical total** | | | **about 32,000** |

About 9 times less work on paper. Measured: 190 ms per frame against 386 ms, only 2 times faster, because the full search abandons a bad spot halfway through its 256 comparisons.

**Why it reaches further.** Shifts up to 8 at quarter size are shifts up to 32 in the real picture. video2's camera moves 16+ pixels per frame, which a full search up to 16 cannot even reach; a full search up to 32 would be 65 x 65 = 4,225 spots per square.

**The penalty.** Score = SAD + 4 x (distance from the neighbours' middle arrow). On bricks, "one brick over" can match almost as well as the true spot; the penalty breaks that near-tie in favour of what the neighbours say.

---

## Chapter 3. What did the camera do?

Now we know where every square came from, but in frame 218 the camera moved too, so even the wall squares have arrows of about 6 pixels.

**Camera motion.** The camera pans to follow the walker. "Background is what stands still" cannot work, because nothing stands still. Instead: background is whatever moves the way the camera makes it move.

**Translation vs homography.** One arrow for the whole frame (2 numbers) handles a pure slide. A homography (8 numbers) also handles turning, zooming and tilting, so each point gets its own predicted arrow. It is exact for a flat surface. Deep dive 3A shows what the 8 numbers do.

**RANSAC.** To fit the camera without the walker spoiling it: pick 4 random trusted squares, build a homography from them, count how many squares it predicts within 2.5 pixels. Repeat 500 times, keep the winner, refit it on all its supporters. The walker is about 2 squares in 100 on this frame, so he is always outvoted. Fixed seed, so the same frame always gives the same camera.

**Decision pointer.** Brief: background = one constant arrow for a moving camera. Choice: homography, falling back to simpler models. Number: on Stairs one constant arrow explains 56 to 76% of trusted squares, the homography 89 to 95%. On SAL they are close (the wall is flat and the pan is smooth), so SAL is not where this decision pays; Stairs is.

**Code:** `encoder/GlobalMotion.java` lines 130 to 158
```java
Random rnd = new Random(c.seed());             // fixed seed: same camera every run
for (int it = 0; it < c.iterations(); it++) {  // 500 tries
    pick(rnd, n, sample);
    double[] h = solve(kind, sample, ...);
    ...                                        // count squares within 2.5 px of h's prediction
    if (count > bestCount || (count == bestCount && err < bestErr)) {
        best = h;
```
- Line 3: four random trusted squares.
- Line 4: the 8 camera numbers those four imply.
- Lines 6 and 7: keep the rule with the most supporters; ties go to the smaller error.

**Say:** "I fit the camera with RANSAC: 500 random four-square guesses, and the background always outvotes the walker."

### Deep dive 3A: the 8 numbers, by example

**The job.** For any point on the wall in frame 218, the camera model answers: "where was this point in frame 217?" The arrow is the difference.

**Code:** `encoder/GlobalMotion.java` lines 57 to 61 (`Model.predict`)
```java
public void predict(double x, double y, double[] out) {
    double w = h[6] * x + h[7] * y + h[8];
    out[0] = (h[0] * x + h[1] * y + h[2]) / w - x;
    out[1] = (h[3] * x + h[4] * y + h[5]) / w - y;
}
```
- Line 2: the tilt divider `w`. With no tilt it is exactly 1.
- Line 3: where the point was in x, minus where it is now: the arrow's x part.
- Line 4: same for y.

**Start with "no camera motion":** `h[0] = h[4] = h[8] = 1`, all others 0. Then x goes in, x comes out, and every arrow is (0, 0).

Now change one group at a time. Take two wall points: A at (100, 500) on the left, B at (1900, 500) on the right.

| Camera did | Numbers changed | Arrow at A (left) | Arrow at B (right) | What you see |
|---|---|---|---|---|
| Pan (slide) | `h[2] = 6` | (+6, 0) | (+6, 0) | every point, the same arrow. This is translation: 2 numbers, `h[2]` and `h[5]` |
| Zoom out 2% | `h[0] = h[4] = 0.98` | (-2, -10) | (-38, -10) | arrows grow with distance from the top-left corner. Turning works the same way through `h[1]` and `h[3]`. These 4 plus the 2 slides = affine, 6 numbers |
| Tilt | `h[6] = 0.00001` | (-0.1, -0.5) | (-35, -9) | left side barely moves, right side shrinks toward it: a wall seen at an angle. `h[6]` and `h[7]` = the last 2 numbers, the homography's 8 |

So: translation = 2 numbers (slide only), affine = 6 (adds zoom and turn), homography = 8 (adds tilt). `h[8]` is always 1, so it does not count.

**What "explains 82.8% of squares" means, on frame 218:**
1. 5,890 of the 8,160 squares are trusted (enough texture, good match).
2. For each one, `predict` says where the camera would send it.
3. Compare with the square's own measured arrow. If the two land within 2.5 pixels of each other, the camera explains that square.
4. 4,880 of 5,890 pass: 82.8%. The other 1,010 are the walker, bad brick matches, and trees at a different depth.

**Code:** `encoder/GlobalMotion.java` lines 389 to 396 (`err2`)
```java
double w = h[6] * x + h[7] * y + h[8];
double ex = (h[0] * x + h[1] * y + h[2]) / w - u;   // camera's guess minus the square's own answer, x
double ey = (h[3] * x + h[4] * y + h[5]) / w - v;   // same for y
return ex * ex + ey * ey;                           // squared miss; passes if under 2.5 x 2.5
```

**The safety net (lines 114 to 123).** If the 8-number model explains fewer than 3 in 10 trusted squares, the frame is too messy for it (many movers, little texture, a blurry jump). The code then tries the 6-number model, and if that also fails, a plain slide. A simpler model has fewer ways to go wrong when the evidence is thin.

**The decision in one line:** on Stairs, a plain slide explains 56 to 76 squares in 100; the 8-number model explains 89 to 95, because the stairs are flat but seen at an angle, which needs tilt.

### Defence: why not a fundamental matrix? (PM ruling)

Suggested alternative: replace the homography with a fundamental or essential matrix (RANSAC), so static points at any depth (fence and trees) stay background.

**Required?** No. The brief asks only for one constant arrow under a moving camera. The homography is already a step beyond it. Code froze on Nov 29; this is a "next steps" item, not a change.

**Can we defend not doing it? Yes, on four grounds:**
1. **It breaks on our best clips.** A fundamental matrix needs the camera to move sideways through a scene with depth. For a pure pan (SAL) or a flat scene (the SAL wall, Stairs) it is undefined or not unique. The homography is exactly right there.
2. **It is a weaker test.** It maps a point to a line, not a point. Anything moving along that line looks static. In video2 the joggers move with the camera's travel, which is that exact case: the same reason the parallax filter deleted a real person.
3. **Our arrows are too coarse for it.** One whole-pixel arrow per 16 x 16 square, with 0.5 to 1 px camera error. Epipolar fitting is sensitive to that noise.
4. **Optical flow is out of scope.** The brief asks for one arrow per 16 x 16 macroblock; dense per-pixel flow replaces the brief's own motion vectors.

**Say:** "A fundamental matrix would help the video2 fence, but it is undefined for SAL's pure pan and flat wall, and it cannot see a person moving along the camera's direction. I kept the homography and list depth-aware models as future work." Not tried in the lab, so do not claim measured results.

---

## Chapter 4. What is moving on its own?

Now we know what the camera did in frame 218, so for each square we can ask how much motion is left once the camera is taken away.

**Residual.** A square's arrow minus the camera's arrow at that spot, like your speed on a train minus the train's. A wall square leaves almost nothing. Over 2.5 pixels it becomes a candidate, unless the camera's arrow fits the square almost as well.

**Region growing.** Bricks give some wrong arrows, and those leave big residuals too. So candidates must form a group: a BFS flood fill that joins a neighbour only if their residuals are within 2 pixels, or both over 4 pixels and within 30 degrees. Walker squares agree; wrong brick arrows scatter and the pieces are too small to keep.

**Temporal vote.** A square stays foreground only if it is foreground in at least 2 of frames 217, 218, 219, following its arrow.

**Decision pointer.** Brief: foreground must be contiguous and consistent in direction ("important!"). Choice: BFS with the agreement rule, the camera-fit check, and the vote. Number: the simplest rule (residual over 3 px, groups of 4) marks 8.68% of SAL's squares; mine marks 1.07% over the clip, and 2.07% (2 regions) on frame 218, which is the walker. Same arrows, same camera: only the rule changed.

**The limit: parallax.** On video2 the near fence slides faster than the far trees; one flat camera model cannot explain both depths. A filter cut video2 from 7.25% to 4.29% but also deleted a real person, so it is off.

**Code:** `encoder/Segmenter.java` lines 234 to 243
```java
int i = queue[head++];
int cx = i % cols;
int cy = i / cols;
int[] nb = {cx > 0 ? i - 1 : -1, cx < cols - 1 ? i + 1 : -1, cy > 0 ? i - cols : -1, cy < rows - 1 ? i + cols : -1};
for (int j : nb) {
    if (j >= 0 && cand[j] && !seen[j] && consistent(rx, ry, i, j, c, cosMax)) {   // the brief's rule
        seen[j] = true;
        queue[tail++] = j;
```
- Lines 1 to 3: take the next square off the queue and find its column and row.
- Line 4: its left, right, up, down neighbours; -1 where the picture ends.
- Line 6: a neighbour joins only if it is a candidate, not yet visited, and moves the same way.
- Lines 7 and 8: mark it and queue it, so the region keeps spreading from there.

**Say:** "A square is foreground only if it moves after removing the camera, its neighbours move the same way, and two of three frames agree. On SAL that takes false foreground from 8.68 to 1.07 percent."

---

## Chapter 5. Squeezing the frame

Now frame 218 has a label per 16 by 16 square, so we switch to 8 by 8 squares, 32640 of them, and each takes the label of the big square it sits in.

**DCT.** Each 8 by 8 square, for red, green and blue separately, is rewritten as 64 weights of standard patterns. Weight (0,0) is the flat pattern (the average); moving right adds side-to-side ripples, moving down adds up-and-down ripples. Nothing is lost: the inverse DCT gives back the same pixels. Flat square of 200: subtract 128 to get 72, the flat weight is 8 x 72 = 576, and all 63 others are 0.

**Quantization 2^n.** Every weight is divided by 2^n and rounded. The demo command uses n1 = 2 for the walker (step 4) and n2 = 5 for the wall (step 32). Small weights round to 0 at step 32. Deep dive 5A shows one square both ways.

**Decision pointer.** Brief: uniform 2^n for every coefficient. Choice: one step for all 64 weights, rounded to the nearest (not chopped), which halves the average error. Number: on a real walker square, step 4 zeroes 19 of 64 weights, step 32 zeroes 53.

**Code:** `common/Quant.java` lines 26 to 39
```java
return 1 << n;                                   // 2^n: n = 2 gives 4, n = 5 gives 32
...
double x = c / step(n);
long q = (long) Math.floor(Math.abs(x) + 0.5);   // round to nearest, same for negatives
if (x < 0) q = -q;
...
return (short) q;
```
- Line 1: the step is 2 to the n, a bit shift.
- Line 3: divide the weight by the step.
- Lines 4 and 5: round to the nearest whole number; this rounding is the only loss in the codec.
- Line 7: store it as a 16-bit number.

**Say:** "The DCT loses nothing; the only loss is dividing each weight by 2 to the n and rounding. Step 4 for the walker, 32 for the wall."

### Deep dive 5A: one 8 x 8 square, through DCT, rounding and zigzag

Computed with the same formula as `common/Dct.java` (shift by 128, orthonormal 8 x 8 DCT). The square: brightness rising left to right (100 to 156), a bright mortar line on row 5 (+30), a few small specks (+5). Like a patch of lit wall.

```
pixels (row 0 and row 5)   105 108 116 124 132 140 148 161
                           130 143 146 154 162 170 178 186
```

**DCT weights, row 0 and column 0 (rounded):**
```
row 0   :  36 -146   2  -15   1  -5   1  -1     side-to-side patterns: the left-to-right ramp
column 0:  36  -24 -15   42 -29  -8  40 -35     up-and-down patterns: the mortar line
```
All other weights are between -5 and +6. 36 is the flat weight (average 132.5, minus 128, times 8).

**After rounding:**

| | Step 4 (n = 2, walker) | Step 32 (n = 5, wall) |
|---|---|---|
| Non-zero weights | 22 | 7 |
| Zeros | 42 | 57 |
| Biggest pixel error after decoding | 2 | 12 |
| Mortar row 5, decoded | 129 143 147 155 162 170 177 186 | 127 131 139 149 160 170 178 182 |

At step 32 the ramp survives (the big weights), but the mortar line is smeared and the specks are gone. That is "blockier and blurrier".

**Baseline file:** all 64 weights are stored as they are, 2 bytes each, zeros included: 128 bytes per channel either way. Zip then squeezes the zeros.

**Zigzag (extra 1) on the same square.** Read weights diagonal by diagonal: (0,0), (0,1), (1,0), (2,0), (1,1), (0,2), ... flat to busy. At step 32:
```
zigzag:  1 -5 -1 0 0 0 0 0 0 1 -1 0 ... 0 1 0 ... 0 -1, then 28 zeros
stored:  (0,1) (0,-5) (0,-1) (6,1) (0,-1) (10,1) (13,-1) END
```
Each pair is "zeros skipped, then the value": 3 bytes per pair, 1 byte for END. Step 32: 22 bytes instead of 128. Step 4: 67 bytes. Same weights exactly, so the same pixels.

---

## Chapter 6. Writing and playing it back

Now every square of frame 218 is a type byte plus rounded weights, so we write it to the file and later show it on time.

**.cmp format.** A 48-byte header, then frame after frame. Inside a frame, square by square in reading order: 1 byte (1 = moving, 0 = background), then that square's 64 red weights, 64 green, 64 blue. Deep dive 6A shows the bytes.

**Frame-parallel decode.** One SAL frame takes 42.4 ms to decode on one core, but there are only 33.3 ms per frame. So four threads each decode a whole frame at once into numbered slots: 81.0 frames per second, identical to decoding one by one.

**The clock.** Frame i is due at start plus i over 30. The player waits for that moment, not "33 ms after the last one", so delays never pile up. A frame that is too late is skipped and counted.

**Decision pointer.** Brief: play at the original rate. Choice: 4 decode threads plus a deadline clock. Number: full SAL played 437 frames in 14.58 s for a 14.57 s clip, 0 skipped, 2 late. With Java's built-in scaling instead of my own, all 437 were late and the clip ran 43% long.

**Code:** `decoder/Player.java` lines 117 to 118, 204 to 209
```java
return t0 + (i - i0) * periodNum / periodDen;     // frame i's deadline
...
long wait = due(next) - now.getAsLong();
if (wait > 0) {
    return screen.waitKey(Math.min(wait, KEY_POLL_NANOS));   // early: wait, but keep listening for keys
}
long behind = (now.getAsLong() - t0) * periodDen / periodNum;
int target = (int) Math.min(frameCount - 1, Math.max(next, i0 + behind));   // the frame that should be up now
```
- Line 1: deadline = start time plus i frame periods; the rate is an exact fraction from the header.
- Lines 3 to 6: not due yet, so wait.
- Lines 7 and 8: if we are late, jump to the frame that belongs on screen now; anything skipped is counted (lines 210 to 214).

**Say:** "Four threads decode ahead, and a clock shows frame i at start plus i over fps. On SAL, 0 frames were skipped and the clip ran within a hundredth of a second."

### Deep dive 6A: what is actually in the file

```
HEADER (48 bytes, once)
  "LYRC" tag | version | flags | width 1920 | height 1080 | padded 1920 x 1088
  fps as a fraction (num, den) | frame count 437 | n1 = 2 | n2 = 5 | where the frame table starts

FRAME 218 (zipped on its own)
  square 0:      [type 0] [R0 R1 ... R63] [G0 ... G63] [B0 ... B63]
  square 1:      [type 0] [R0 ... R63]    [G0 ... G63] [B0 ... B63]
  ...
  square 32639:  ...

FRAME TABLE (at the end): where each frame starts, so the player can step back
```
- "64 red weights" = the 64 DCT weights of that square's red channel after rounding (chapter 5), in plain row order: (0,0), (0,1), ... (7,7).
- Each weight is a 16-bit signed number (2 bytes), because weights can be negative and up to about 1000.
- One square = 1 + 3 x 64 x 2 = **385 bytes**. One frame = 32640 x 385 = 12.57 MB before zip. All of SAL = 5.49 GB before zip.
- Zip (lossless) shrinks it to 424.7 MB at (2,5), about 13 times, mostly by packing the zeros that step 32 creates on the wall.
- Why it is still bigger than the 27.8 MB mp4: every frame is stored whole, and an mp4 stores most frames as "same as before, except...".

**Code:** `common/CmpFormat.java` lines 142, 161 to 163
```java
t[by * blocksX + bx] = (byte) (labels.get(bx / per, by / per) != 0 ? 1 : 0);   // 8x8 inherits its 16x16 label
...
buf.put((byte) type);
for (int i = 0; i < COEF_PER_BLOCK; i++) {          // 192 = 64 red + 64 green + 64 blue
    buf.putShort(coef[b * COEF_PER_BLOCK + i]);     // 2 bytes each
```

**Say if asked:** "Per square: one type byte, then 64 red, 64 green, 64 blue weights, 2 bytes each, 385 bytes, in the brief's order. A tool can print any frame in the brief's text layout."

---

## Chapter 7. Going further

Now frame 218 plays back correctly, so the last questions are: can the file be smaller, and does the split really work?

**Zigzag and run-length (extra 1).** Same rounded weights, stored as "zeros skipped, then the value" in flat-to-busy order (deep dive 5A). Same pixels exactly; SAL drops from 424.7 to 269.0 MB, 37% smaller.

**Motion compensation (extra 2).** Frames are taken in pairs. The first of each pair is stored as usual. For the second, each 8 by 8 square is predicted by taking the previous decoded frame and moving it along that square's arrow; only the difference (prediction error) is DCT'd, rounded with the same n1 or n2, and stored with zigzag. The 8160 arrows are stored too, 2 bytes each. The encoder predicts from its own decoded copy, not the original, so encoder and decoder never drift apart.

**What "51% smaller, walker 47.52 to 47.31 dB" means.** The file drops from 424.7 to 207.3 MB, about half. The walker's quality drops 0.21 dB. Every 6 dB is half the error, so 0.21 dB is about 5% more error: invisible. Pairs only, because longer chains were both bigger and worse in tests.

**Decision pointer, the payoff.** Brief: the cleaner layer must follow n1 and n2, and flip when swapped. Frame 218 at (2,5): walker 48.1 dB, wall 34.6 dB. At (5,2): walker 35.3 dB, wall 47.9 dB. Whole clip: 47.52 / 34.34 becomes 34.40 / 47.72. The swapped file is 1142.8 MB instead of 424.7 MB, because the wall is about 99% of the squares.

**Code:** `common/RunLength.java` lines 67 to 75
```java
short c = coef[base + ZIGZAG[i]];    // next weight in flat-to-busy order
if (c == 0) {
    run++;
} else {
    out.write(run);                  // how many zeros were skipped
    out.write((c >> 8) & 0xFF);
    out.write(c & 0xFF);
    run = 0;
```
- Line 1: `ZIGZAG[i]` says which of the 64 weights comes i-th on the diagonal walk.
- Lines 2 and 3: a zero is not written, only counted.
- Lines 5 to 7: write the count, then the value in 2 bytes.
- After the last weight one END byte (line 77) covers all trailing zeros.

**Say:** "Swap n1 and n2 and the sharpness swaps with them: on frame 218 the walker goes from 48.1 to 35.3 dB and the wall from 34.6 to 47.9."
