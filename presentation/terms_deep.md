# Terms, deep pass (rehearsal Part 1)

Line numbers checked against the repo on Nov 29. Paths are under `src/main/java/codec/`. Numbers come from script.md, qa.md, DEMO.md and code_glossary.md (Mac runs).

---

## 1. Motion vector (J6, J7)
**Plain:** for each 16x16 block, the shift (dx, dy) to where it best matches in the previous frame. Analogy: "where were you standing in last year's class photo". Breaks: one arrow per block, so a block that is half person and half wall gets a compromise arrow.
**Code:** `encoder/MotionEstimator.java` 55 to 65
```java
int cols = w / MB;                       // 1920/16 = 120 blocks across
int rows = h / MB;                       // 1088/16 = 68 down
short[] dx = new short[n];               // one slot per block
for (int by = 0; by < rows; by++)
  for (int bx = 0; bx < cols; bx++)
    searchBlock(..., bx, by, by * cols + bx, dx, dy, sadBest, sadZero);
```
Block index i = by * cols + bx (scan order). Its arrow lives in dx[i], dy[i]. Pixel (320,160) is block 1220.
**Project:** 120 x 68 = 8160 arrows per 1080p frame, measured on brightness (Y) only. Convention (D12): block at (x,y) in frame t matches (x+dx, y+dy) in frame t-1.
**Say:** "Every 16 by 16 square gets one arrow: the shift into the previous frame with the lowest difference score."

## 2. SAD (J5)
**Plain:** sum of absolute differences over the 256 pixels of two blocks; lower is a better match. Analogy: a spot-the-difference score. Breaks: a lighting change raises it with no motion at all.
**Code:** `encoder/MotionEstimator.java` 112 to 125
```java
static int sad(int[] cur, int[] prev, int w, int cx, int cy, int px, int py, int limit) {
    int sum = 0;
    for (int row = 0; row < MB; row++) {
        int c = (cy + row) * w + cx;      // start of this row in the current frame
        int p = (py + row) * w + px;      // start of this row in the shifted previous frame
        for (int k = 0; k < MB; k++) sum += Math.abs(cur[c + k] - prev[p + k]);
        if (sum > limit) return sum;      // already worse than the best: stop early
```
- Line 1: compare block at (cx,cy) now with block at (px,py) before.
- Lines 4 to 5: turn (x, y) into a position in the flat pixel array.
- Line 6: add up the pixel differences of one row.
- Line 7: early exit once this candidate cannot win. Uses strictly greater so ties stay exact.
**Project:** brief says MAD. MAD = SAD / 256, a constant, so the same vector wins; SAD stays an integer, so ties are deterministic (comment at lines 12 to 13). 139.6 ns per SAD.
**Say:** "SAD adds up the 256 brightness differences; MAD is the same divided by 256, so they pick the same arrow, but SAD stays an exact integer."

## 3. Hierarchical search (J7, J8)
**Plain:** shrink the picture twice, search widely on the tiny version, then refine at each bigger size. Analogy: find the neighborhood on a zoomed-out map, then zoom in to the street. Breaks: tiny or thin objects can vanish at quarter size.
**Code:** `encoder/MotionEstimator.java` 170, 188, 196 to 199, 338
```java
pc[k] = half(pc[k - 1], ...);                          // 170: next pyramid level, 2x2 average
int[] starts = coarseStarts(pc[top], ...);             // 188: full search at quarter size, keep best few
int sx = r.vx * 2;                                     // 196: double the arrow when going one size up
searchWindow(pc[k], pp[k], ..., sx, sy, p.refine(), ...); // 199: refine +/-2 around it
```
Defaults: `HierParams(3, 8, 2, 4)` at line 137: 3 levels, +/-8 at quarter size (= +/-32 px), refine +/-2, lambda 4. Cost = SAD + 4 x distance to the median of the left, top, top-right arrows (J8), which stops bricks picking a wrong "one brick over" arrow.
**Project:** video2's camera moves 16+ px per frame. Full search at +/-16 already costs 1.24 s per 1080p frame; hierarchical reaches about 32 px in 190 ms. Agrees with full search within 1 px on 89.9% (SAL) to 95.9% (video2) of textured blocks.
**Say:** "I search widely on a quarter-size picture, then double and refine twice, so I cover 32 pixels of motion in 190 ms instead of over a second."

## 4. Camera motion (global motion) (J10, J12)
**Plain:** the motion every pixel gets just because the camera moved. Analogy: everything in your phone shifts when you turn the phone, not because the world moved. Breaks: near things shift more than far things (parallax, term 17).
**Code:** `encoder/GlobalMotion.java` 114 to 123
```java
Model hom = ransac(Kind.HOMOGRAPHY, 4, px, py, qx, qy, ...);   // try the full camera model
if (hom != null && hom.inlierRatio() >= c.minInlierRatio()) return hom;
Model aff = ransac(Kind.AFFINE, 3, ...);                        // else a simpler one
...
Model tr = ransac(Kind.TRANSLATION, 1, ...);                    // else one arrow for all
```
- Fit input: each trusted block's centre (px,py) and where its arrow says it came from (qx,qy), lines 93 to 96.
- Accept a model only if at least 30% of blocks agree (minInlierRatio 0.3, line 39).
**Project:** all four clips have a moving camera, so background = "moves the way the camera makes it move". Homography accepted on 1679 of 1680 frame pairs; explains 74 to 90% of trusted blocks.
**Say:** "Nothing stands still in my clips, so background means whatever the camera's own motion explains."

## 5. Translation vs homography (J11)
**Plain:** translation = one arrow for the whole frame (2 numbers). Homography = 8 numbers that describe slide, turn, tilt and zoom of a flat sheet, so each point gets its own predicted arrow. Analogy: sliding a photo on a table vs tilting a slide projector. Breaks: exact only for flat scenes or pure rotation.
**Code:** same chain as term 4; homography needs 4 point pairs = 8 equations for 8 unknowns, solved by Gaussian elimination (`GlobalMotion.java` 235, 341).
**Project:** Stairs: translation explains 56 to 76% of blocks, homography 89 to 95%. The brief allows one constant vector; I generalised it.
**Say:** "One constant arrow explains about two thirds of Stairs; the homography explains about 9 in 10, because the stairs are flat but seen in perspective."

## 6. RANSAC (J10)
**Plain:** pick 4 random blocks, build a camera rule from them, count how many other blocks agree; repeat, keep the rule with the most votes. Analogy: many small random committees propose a rule; the one most people vote for wins, so a few liars (walkers) cannot rig it. Breaks: if movers are the majority, they win.
**Code:** `encoder/GlobalMotion.java` 130 to 158
```java
Random rnd = new Random(c.seed());              // 130: fixed seed 576, same result every run
for (int it = 0; it < c.iterations(); it++) {   // 500 tries
    pick(rnd, n, sample);                       // 137: 4 random blocks
    double[] h = solve(kind, sample, ...);      // their camera rule
    ... count blocks within 2.5 px of the rule's prediction ...
    if (count > bestCount || (count == bestCount && err < bestErr)) best = h;  // 154
```
Then two rounds of least-squares refit on the agreeing blocks (lines 163 to 175).
**Project:** 500 iterations, 2.5 px agreement, seed 576 (`GmConfig.DEFAULT`, line 39). Same input gives byte-identical labels; across machines 0.11% differ only because FFmpeg decodes slightly different pixels. Recovers the model within 0.5 px with 30% outliers (test).
**Say:** "RANSAC lets the background outvote the people: 500 random 4-block guesses, keep the one most blocks agree with, fixed seed so it is repeatable."

## 7. Residual (leftover motion) (J13, J14)
**Plain:** a block's arrow minus the camera's arrow at that spot. Analogy: walking on a moving train; your speed minus the train's is what you did yourself. Breaks: a bad match also leaves a fake residual.
**Code:** `encoder/Segmenter.java` 93 to 95
```java
cam.predict(blockCentreX, blockCentreY, v);   // where the camera says this block came from
rx[i] = (float) (mv.dx()[i] - v[0]);          // block arrow minus camera arrow, x
ry[i] = (float) (mv.dy()[i] - v[1]);          // same for y
```
Candidate if residual length > 2.5 px (resPx, line 58; used at 199) AND the camera's own arrow does not match the block almost as well (J14, lines 174 to 182).
**Project:** the 2.5 px threshold was chosen looking at all four clips together. Stairs fails here: the far walker has only about 2 px residual.
**Say:** "I subtract the camera's arrow from each block's arrow; if more than 2.5 pixels is left, the block might be moving on its own."

## 8. Region growing (J15, J16)
**Plain:** BFS flood fill over the block grid from each candidate, joining a 4-neighbour only if its residual agrees. Analogy: flood fill that only spreads to neighbours walking the same way. Breaks: a swinging arm can split off.
**Code:** `encoder/Segmenter.java` 234 to 243 and 308 to 320
```java
int i = queue[head++];                                  // 234: next block in the BFS queue
int[] nb = {left, right, up, down};                     // 238: 4 neighbours, -1 at the edge
if (j >= 0 && cand[j] && !seen[j] && consistent(rx, ry, i, j, c, cosMax)) {
    seen[j] = true; queue[tail++] = j;                  // 243: join the region
}
// consistent(): residuals within 2.0 px of each other, OR both longer than 4 px and within 30 degrees
```
Region kept only if big enough (at least 4 blocks and 0.2% of the frame) and its residual spread is under 3 px (line 247).
**Project:** this is the brief's "contiguous and consistent" (B7). Naive rule vs mine on the same arrows: SAL 8.68% to 1.07% of blocks, video2 16.56% to 7.25%.
**Say:** "A region grows like BFS, but a neighbour joins only if it moves the same way, so random brick arrows never form a region."

## 9. Temporal vote (J19)
**Plain:** a block stays foreground only if it is foreground in at least 2 of 3 frames (previous, current, next), following its arrow. Analogy: best of three referees. Breaks: costs one frame of delay; something visible for one frame only is lost.
**Code:** `encoder/Segmenter.java` 507 to 510
```java
byte p = prev == null ? c : prev.id()[shifted(cx, cy, curMv.dx()[i], curMv.dy()[i], ...)];   // same block, previous frame
byte n = next == null ? c : next.id()[shifted(cx, cy, -nextMv.dx()[i], -nextMv.dy()[i], ...)]; // next frame
int votes = (c != 0 ? 1 : 0) + (p != 0 ? 1 : 0) + (n != 0 ? 1 : 0);
out[i] = votes >= 2 ? ... : 0;                 // 2 of 3 wins
```
- `shifted` follows the arrow, so a walking person is checked where they actually were.
**Project:** one of the three things that take SAL from 8.68% to 1.07%. Frame 0 reuses frame 1's labels (J20).
**Say:** "A block counts as moving only if two of three neighbouring frames agree, following its arrow, which kills one-frame noise."

## 10. DCT (J25)
**Plain:** rewrites an 8x8 block's 64 pixels as 64 weights of standard patterns, from flat to busy. Analogy: describing a chord by its notes instead of the sound wave. Breaks: nothing is lost here; the DCT is exactly reversible.
**Code:** `common/Dct.java` 53 to 68
```java
for (int y = 0; y < N; y++)                    // row pass
  for (int u = 0; u < N; u++)
    s += BASIS[u * N + x] * (plane[row + x] - LEVEL_SHIFT);   // 58: shift by 128, multiply by pattern
...
s += BASIS[v * N + y] * tmp[y * N + u];        // 68: column pass on the row results
```
Separable: 8x8 rows then columns, so 2 x 512 multiplies instead of 4096.
**Project:** a flat block of 200 gives DC = 576 (200 - 128 = 72, times 8) and all other weights 0. Done for R, G and B separately.
**Say:** "The DCT turns 64 pixels into 64 pattern weights; it loses nothing, it just puts the energy into a few smooth patterns."

## 11. Quantization 2^n (J26)
**Plain:** divide each weight by step 2^n and round to the nearest whole number. Analogy: rounding prices to the nearest $2^n. Breaks: this is the only lossy step.
**Code:** `common/Quant.java` 26, 31 to 39
```java
return 1 << n;                                  // 26: step = 2^n (n=2 -> 4, n=5 -> 32)
double x = c / step(n);                         // 31: divide
long q = (long) Math.floor(Math.abs(x) + 0.5);  // round half away from zero
if (x < 0) q = -q;                              // keep the sign symmetric
return (short) q;                               // 39: stored as 16 bits
```
Decoder multiplies back: q x 2^n (line 44).
**Project:** n1 for foreground, n2 for background. Step 4 zeroes 19 of 64 weights, step 32 zeroes 53 of 64. At n = 0 only integer rounding is lost: 59 dB. Rounding (not truncating) halves the average error.
**Say:** "Every weight is divided by 2 to the n and rounded; that is the only place information is lost."

## 12. PSNR
**Plain:** how close the decoded picture is to the original, in decibels; higher is closer. Analogy: a closeness score. Breaks: does not exactly match what eyes notice.
**Code:** `tools/Psnr.java` 36 to 43
```java
public static double psnr(long sse, long n) {    // sse = sum of squared errors over n samples
    if (sse == 0) return CAP;                    // identical: report the cap
    return Math.min(CAP, 10 * Math.log10(255.0 * 255.0 * n / sse));
}
```
PSNR = 10 log10(255^2 / MSE), over R, G, B, measured separately for foreground and background blocks.
**Project:** SAL swap: walker 47.5 to 34.4 dB, wall 34.3 to 47.7 dB. About 6 dB = half the error. Above 40 looks near perfect; around 34 blocks show.
**Say:** "I measure PSNR separately for moving and still blocks, because the walker is only about 1% of the picture and one overall number would hide the effect."

## 13. .cmp format (J24, J28, J29, J30)
**Plain:** my binary output file: header, then per frame each 8x8 block's type byte and its 64 R, 64 G, 64 B weights, zipped per frame. Analogy: a shipping manifest followed by labelled boxes. Breaks: much bigger than an mp4 (no prediction, no entropy coder).
**Code:** `common/CmpFormat.java` 142, 161 to 163, 190 to 193
```java
t[by*blocksX+bx] = (byte)(labels.get(bx/per, by/per) != 0 ? 1 : 0);  // 142: 8x8 takes its 16x16 label
buf.put((byte) type);                                                // 161: 1 type byte
for (int i = 0; i < COEF_PER_BLOCK; i++) buf.putShort(coef[...]);    // 192 weights x 2 bytes
b.putInt(MAGIC)...putInt(h.fpsNum()).putInt(h.fpsDen())...put((byte) h.n1()).put((byte) h.n2()); // 190: 48-byte header
```
1 + 192 x 2 = 385 bytes per block (test `blocksAreInScanLineOrder385BytesEach`). Frame table at the end lets the player jump back (J30).
**Project:** same content and order as the brief's text layout, but text has no size/fps and SAL as text would exceed 15 GB. video2 at (2,5): 85.4 MB vs 2.7 MB mp4. CmpDump (demo menu 8) prints any frame in the brief's text layout.
**Say:** "Same order as the brief: type, then 64 red, green, blue weights per block. I added a 48-byte header so the player needs nothing else."

## 14. Frame-parallel decode (J37, J38)
**Plain:** several threads each decode a whole frame at the same time into numbered slots; the player takes exactly frame k when it is due. Analogy: a kitchen preps plates ahead so the waiter always has one ready. Breaks: needs memory for the queue.
**Code:** `decoder/DecodePipeline.java` 80 to 82, 212, 154
```java
for (int i = 0; i < workers; i++)
    threads.add(new Thread(this::workerLoop, "decode-" + i));   // 80: start the workers
k = next++;                                                     // 212: a worker claims the next frame number
while (!ready.containsKey(k)) { ... wait ... }                  // 154: player waits for exactly frame k
```
Player clock (`Player.java` 196 to 214): show frame i at start + i / fps; a late frame is dropped and counted.
**Project:** one 1080p frame takes 54 ms on one core, budget is 33.3 ms. 4 workers give 77 to 82 fps, bit-identical to serial decode. 0 dropped frames in every Mac run, duration within 0.10%.
**Say:** "Four threads decode whole frames in parallel, and a clock shows frame i at start plus i over fps, so one slow frame never delays the rest."

## 15. Zigzag + run-length (extra credit 1) (J44, J45)
**Plain:** read the 64 weights diagonal by diagonal from smooth to busy, so the zeros cluster at the end, then store "how many zeros, then the value". Analogy: instead of writing "0,0,0,0,0,7" write "5 zeros, then 7". Breaks: gains little on blocks with few zeros (fine foreground).
**Code:** `common/RunLength.java` 35, 67 to 77
```java
for (int s = 0; s <= 14; s++)                 // 35: one anti-diagonal (u+v = s) at a time
short c = coef[base + ZIGZAG[i]];             // 67: next weight in zigzag order
if (c == 0) run++;                            // count zeros
else { out.write(run); out.write(c >> 8); out.write(c & 0xFF); run = 0; }  // run, then value
out.write(EOB);                               // 77: end of block, the trailing zeros cost 1 byte
```
**Project:** lossless, identical pixels, file 29 to 40% smaller. video2: 85.4 to 60.9 MB.
**Say:** "Zigzag puts the zeros at the end, so I store zero runs as a count; same pixels, about a third smaller."

## 16. Motion compensation (extra credit 2) (J46)
**Plain:** for every second frame, predict each block by moving the previous decoded block along its arrow, and compress only the difference. Analogy: "same as last page, moved 3 px right, plus these small corrections". Breaks: rounding error builds up over a chain of predicted frames.
**Code:** `common/McCodec.java` 110 to 120
```java
int dx = intra ? 0 : mv.dx()[mb];       // 110: arrow of the 16x16 block this 8x8 sits in
predict(st, intra, ch, x0, y0, dx, dy); // 113: previous DECODED frame moved by the arrow
st.blk[i] = plane[...] - st.pred[i] + MID;   // difference, centred
Dct.forward(...); Quant.quantizeBlock(st.c, n, coef, off);   // 120: same DCT and 2^n on the difference
reconstruct(...);                       // keep what the decoder will see, so both stay in sync
```
**Project:** 36 to 51% smaller, at most 0.24 dB lost. video2: 54.5 MB. Longer groups tested: both bigger and worse, so groups of 2.
**Say:** "Every second frame stores only the difference from the motion-shifted previous frame; about half the size, at most 0.24 dB worse."

## 17. Parallax (J22)
**Plain:** when the camera moves, near things slide across the picture faster than far things. Analogy: finger in front of your face while you move your head. Breaks the homography: one flat model cannot explain two depths.
**Code:** `encoder/Segmenter.java` 207, 265
```java
if (c.parallaxDeg() > 0) {                 // 207: filter runs only if switched on
    dropParallax(id, r[0], r[1], cam, cols, c);  // drop regions whose residual points along the camera flow
}
// SegConfig.DEFAULT has parallaxDeg = 0.0, so it is OFF
```
**Project:** video2 fence slides faster than far trees and is sometimes marked moving. Filter took it from 6.95 to 4.15% (sandbox) but also deleted a real person walking against the camera, so it is off. Rule: when unsure, call it foreground.
**Say:** "Near objects slide faster than the camera model predicts; I built a filter but kept it off because it also removed a real person, and a blurred person is worse than a sharp fence."
