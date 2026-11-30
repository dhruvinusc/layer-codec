# How the layer codec works: an explainer

One page per idea, in the order of the talk. Each section has five parts: **Intuition** (the problem and an analogy), **Implementation** (the real code with a link to the exact lines on `main`), **Evidence** (a measured number and where it is proven), **Trade-off** (what was given up or rejected, and why) and a **Say it** box to speak from.

All numbers are from `docs/RESULTS.md` on `main`, measured on the MacBook Air unless marked "build env". Four figures follow the corrected values: mode 2 within 0.3 dB, the Stairs walker missed in 74 of 345 frames, the parallax filter 6.95% to 4.15%, and the Stairs homography about 90%.

## Contents
- [1. The layer idea and n1, n2](#1-the-layer-idea-and-n1-n2)
- [2. Motion vectors and the hierarchical search](#2-motion-vectors-and-the-hierarchical-search)
- [3. Camera motion: homography and RANSAC (used only for segmentation)](#3-camera-motion-homography-and-ransac-used-only-for-segmentation)
- [4. Foreground: residual, region growing, temporal vote](#4-foreground-residual-region-growing-temporal-vote)
- [5. DCT and the level shift](#5-dct-and-the-level-shift)
- [6. Quantization: the step is 2^n, n is the exponent](#6-quantization-the-step-is-2n-n-is-the-exponent)
- [7. The .cmp format](#7-the-cmp-format)
- [8. Decoder threads and the clock](#8-decoder-threads-and-the-clock)
- [9. Mode 1: zigzag and run-length](#9-mode-1-zigzag-and-run-length)
- [10. Mode 2: motion compensation (MID cancellation, decoded-frame reference, GOP 2)](#10-mode-2-motion-compensation-mid-cancellation-decoded-frame-reference-gop-2)
- [11. Limits](#11-limits)
- [Don't confuse](#dont-confuse)
- [Self-test](#self-test)

---

## 1. The layer idea and n1, n2

**Intuition.** A video has a few things people watch (a walker) and a lot they barely notice (a wall). Spending the same bits everywhere wastes most of them on the wall. The analogy: a photographer keeps the subject sharp and lets the background blur; we do the same with compression. n1 sets how finely the foreground is stored and n2 the background.

**Implementation.**

[`src/main/java/codec/common/FrameEncoder.java` lines 87 to 98](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/FrameEncoder.java#L87-L98)
```java
for (int by = from; by < to; by++) {
    for (int b = by * bx; b < (by + 1) * bx; b++) {
        int n = types[b] == 1 ? h.n1() : h.n2();
        int x0 = (b % bx) * Types.BLK;
        int y0 = by * Types.BLK;
        int base = b * CmpFormat.COEF_PER_BLOCK;
        Dct.forward(p.r(), stride, x0, y0, c, tmp);
        Quant.quantizeBlock(c, n, coef, base);
        Dct.forward(p.g(), stride, x0, y0, c, tmp);
        Quant.quantizeBlock(c, n, coef, base + 64);
        Dct.forward(p.b(), stride, x0, y0, c, tmp);
        Quant.quantizeBlock(c, n, coef, base + 128);
```

For every 8x8 block in scan order, line 89 picks the exponent from the block's type: n1 for foreground (type 1), n2 for background (type 0). Lines 93 to 98 run the DCT on red, green and blue and quantize each with that one exponent. That single line is the whole layer idea in the encoder.

**Evidence.** On SAL with real labels, (2,5) gives foreground 47.52 dB and background 34.34 dB in a 424.7 MB file; swapping to (5,2) flips them to 34.40 and 47.72 dB and the file grows to 1142.8 MB ([RESULTS, swap table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L65-L66), picture [original, (2,5), (5,2)](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p3r_SAL_swap_crop_x3.png)). The file grows because about 99% of SAL's blocks are background ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L68)). Test: [`DecodeCoreTest.blockTypeChoosesTheExponent`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L99-L110).

**Trade-off.** Labels are per 16x16 block, so the sharp region has square edges and carries a little background with it. The same step is used for all 64 frequencies in a block (no perceptual weighting), because the brief asks for a uniform 2^n step and it keeps the loss easy to reason about.

> **Say it:** "Every 8x8 block carries one byte saying foreground or background, and that byte picks the step: 2 to the n1 or 2 to the n2. Since the background is about 99% of the blocks, n2 decides the file size and n1 decides how good the subject looks."

---

## 2. Motion vectors and the hierarchical search

**Intuition.** To know what moves, each 16x16 block asks: where was I in the previous frame? The answer is a motion vector. Trying every position within 16 px is exact but slow, and video2's camera moves more than that. The analogy: finding a street on a map, you look at the country map first, then the city, then the street, instead of reading every street sign in the country.

**Implementation.**

[`src/main/java/codec/encoder/MotionEstimator.java` lines 190 to 200](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L190-L200)
```java
for (int s = 0; s < starts.length; s += 2) {
    Best r = new Best();
    r.vx = starts[s];
    r.vy = starts[s + 1];
    // Finer levels: refine around the doubled vector.
    for (int k = top - 1; k >= 0; k--) {
        int sx = r.vx * 2;
        int sy = r.vy * 2;
        r = new Best();
        searchWindow(pc[k], pp[k], w >> k, h >> k, k, bx, by, sx, sy, p.refine(), predX, predY, p.lambda(), r);
    }
```

The search first tries every offset within +/-8 on a quarter-size picture (8 coarse pixels are 32 real ones) and keeps the 3 best starting points (`starts`). For each start, lines 195 to 200 go one level finer at a time (half size, then full size), double the vector and search only +/-2 around it. The match score is the sum of absolute brightness differences over the 256 pixels ([`sad`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L112-L125)), plus a small penalty for disagreeing with the neighbours' vectors ([`tryPoint`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L302-L311)).

**Evidence.** The exact search at +/-16 costs 1.24 s per 1080p frame ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L29)); the fast search takes 190 ms per SAL frame and agrees with the exact one within 1 px on 89.9% (SAL) to 95.9% (video2) of textured blocks ([RESULTS, motion search table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L24-L25)). It finds a 30 px shift that a +/-16 exact search cannot: [`HierarchicalSearchTest.recovers30PixelShiftThatFullSearch16Cannot`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/HierarchicalSearchTest.java#L76-L78).

**Trade-off.** The fast search sometimes misses the best match: on SAL 3.9% of blocks are a real miss (error more than 10% worse), against 1.6% on video2 (same table). The smoothness penalty fixes "one brick over" mistakes on repeating walls but can hand a small, flat object its neighbours' vector, which is part of why the distant Stairs walker is missed ([design decisions](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L28)).

> **Say it:** "For each 16x16 block I find where it came from by the smallest sum of absolute differences, which picks the same vector as the brief's MAD. I search coarse to fine on a picture pyramid, so I cover 32 pixels in 190 ms instead of 1.24 seconds for an exact search over 16."

---

## 3. Camera motion: homography and RANSAC (used only for segmentation)

**Intuition.** All four clips are filmed with a moving camera, so even the wall has motion vectors. We need to know what the camera alone would do at every block; whatever the camera explains is background. A homography is the rule for how a flat scene moves under pan, tilt, zoom and perspective. RANSAC finds that rule while ignoring the people. The analogy: a class vote where a few loud students cannot win because most of the room agrees on something else.

**Implementation.**

[`src/main/java/codec/encoder/GlobalMotion.java` lines 147 to 158](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L147-L158)
```java
for (int i = 0; i < n; i++) {
    double e = err2(h, px[i], py[i], qx[i], qy[i]);
    if (e <= thr2) {
        count++;
        err += e;
    }
}
if (count > bestCount || (count == bestCount && err < bestErr)) {
    best = h;
    bestCount = count;
    bestErr = err;
}
```

Each of 500 tries builds one candidate homography from 4 random trusted blocks. Then every trusted block votes (lines 147 to 153): it agrees if its own vector lands within 2.5 px of where the candidate says it should go (`thr2` is 2.5 squared). Lines 154 to 158 keep the candidate with the most votes, and on a tie the smaller total error. The seed is fixed, so every run picks the same samples ([settings: 500, 2.5 px, 30%, seed 576](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L37-L39)). If fewer than 30% agree, it falls back to an affine model, then a single shift ([fallback chain](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L114-L123)).

**Used only for segmentation.** The camera model is fitted inside the segmentation loop, right after motion search, and feeds the labels ([Segmenter lines 574 to 578](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L574-L578)). Inside segmentation it also gives the next frame's search a starting guess ([line 585](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L585)). It never reaches the .cmp file: the baseline stores no vectors at all, and mode 2 finds its own vectors with the camera hint set to zero ([McEncode lines 119 to 120](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/tools/McEncode.java#L119-L120)).

**Evidence.** RESULTS lists 1680 frame pairs over the four clips: the homography was used on all but one, and only one video2 pair fell back to a single shift ([RESULTS, camera table, build env](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L33-L38)). On Stairs the homography explains about 90% of trusted blocks (0.902 mean) with 0.72 px average error ([Stairs row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L37)), where one shift explains only 56% to 76% ([decision log](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L156)). Test: [`GlobalMotionTest.homographyWithThirtyPercentOutliersRecoveredWithinHalfPixel`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/GlobalMotionTest.java#L71-L78) (30% junk vectors, still within 0.5 px).

**Trade-off.** One flat model cannot fit near and far scenery at once, so on video2 the near fence slides faster than the background and looks like foreground (parallax). Using this homography to predict the whole background in mode 2 was also measured and rejected before building: 21% better on SAL but 16% to 117% worse on the other three clips, which have depth ([report draft](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L168)).

> **Say it:** "I fit the camera's motion with RANSAC: 500 times I build a camera rule from 4 random blocks, and every trusted block votes for it if its own arrow lands within 2.5 pixels of the rule's prediction; the most votes wins. People are a small share of the blocks moving their own way, so they never win, and this camera model is used only to decide labels, never to code pixels."

---
## 4. Foreground: residual, region growing, temporal vote

**Intuition.** Once the camera is known, a block's leftover motion (its vector minus the camera's) says whether it moves on its own. But single blocks lie: bricks and leaves give random vectors. The brief asks for regions that are connected and move one way, and labels should not flicker. The analogy: one person waving in a crowd photo is noise; a group of people all walking the same way, seen in two of three photos, is a real group.

**Implementation.**

[`src/main/java/codec/encoder/Segmenter.java` lines 574 to 579](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L574-L579)
```java
MotionEstimator.Result me = MotionEstimator.hierarchical(y, prevY, w, h, hp, prevField, hint[0], hint[1]);
long t1 = System.nanoTime();
boolean[] rel = reliable(y, w, h, me, sc);
GlobalMotion.Model cam = GlobalMotion.fit(me.field(), rel, w, h, gc);
Labels raw = fill(group(me.field(), foregroundEligible(y, prevY, w, h, me, cam, sc), cam, sc), sc);
Labels fin = temporal.push(raw, me.field());
```

The whole pipeline per frame, in order: motion search (line 574), the trust test for each block (576), the camera fit (577), then on line 578 the candidates (trusted, not explained by the camera, leftover motion over 2.5 px), region growing and cleanup, and on line 579 the vote over three frames.

- **Region growing** is a breadth-first search over the block grid: a neighbour joins only if its leftover motion is within 2 px of the block that reached it, or both are over 4 px and point within 30 degrees ([grow](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L238-L245), [agree rule](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L308-L320)). Regions under 4 blocks or 0.2% of the frame are dropped ([keep test](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L248-L254)).
- **Temporal vote:** a block is foreground if at least 2 of the previous, this and the next frame say so, reading the neighbours along the block's own motion vector, because the camera can move two blocks per frame ([vote](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L506-L510)).

**Evidence.** On the same vectors and camera model, the simple rule (leftover over 3 px, groups of 4) labels SAL 8.68% foreground and video2 16.56%; the final rules give 1.07% and 7.25% while keeping the walkers ([RESULTS, Segmentation](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L11-L16)). Pictures: [naive SAL](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/naive_SAL.jpg) against [final SAL](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p1_final_SAL.jpg). Tests: [`SegmenterGroupTest.randomDirectionAliasPatchIsDropped`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L72-L89), [`SegmenterTemporalTest.singleFrameBlipIsRemovedAndOneFrameGapIsFilled`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterTemporalTest.java#L42-L52).

**Trade-off.** When unsure, the rules lean toward foreground, because a blurred person is a visible mistake while extra foreground only costs bytes ([design decisions](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L50-L53)). Growing every region by one block was tried and rejected because it doubled foreground on every clip ([report draft](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L40)). Two people walking side by side join into one region, and an object seen for a single frame is lost to the vote.

> **Say it:** "A block is a candidate if its leftover motion, its vector minus the camera's, is over 2.5 pixels; candidates grow into regions only through neighbours that move the same way, and a block must be foreground in 2 of 3 frames. On the same vectors this cut SAL from 8.68% to 1.07% foreground and video2 from 16.56% to 7.25%."

---

## 5. DCT and the level shift

**Intuition.** Pixels next to each other are usually similar, so storing all 64 values of a block repeats a lot. The DCT rewrites a block as 64 weights of fixed patterns, from flat to finely striped. Most real blocks need a big flat weight and small stripe weights. The analogy: describing a chord by its notes instead of the raw sound wave. The level shift subtracts 128 first, so pixel values centre on zero (-128 to 127) instead of all being positive.

**Implementation.**

[`src/main/java/codec/common/Dct.java` lines 53 to 62](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Dct.java#L53-L62)
```java
for (int y = 0; y < N; y++) {
    int row = (y0 + y) * stride + x0;
    for (int u = 0; u < N; u++) {
        double s = 0;
        for (int x = 0; x < N; x++) {
            s += BASIS[u * N + x] * (plane[row + x] - LEVEL_SHIFT);
        }
        tmp[y * N + u] = s;
    }
}
```

For each row of the 8x8 block (line 53) and each pattern (line 55), line 58 multiplies the pixel, shifted down by 128 (`LEVEL_SHIFT`), by the pattern's cosine value and adds it up. A second identical pass down the columns finishes the 2D transform ([lines 63 to 72](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Dct.java#L63-L72)). The patterns use the class formula, scaled so the transform is orthonormal and loses nothing ([basis](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Dct.java#L36-L39)).

**Evidence.** A flat block of 200 becomes 72 after the shift, giving DC = 64 x 72 / 8 = 576 and 63 zeros: [`DctTest.flatBlockOf200HasDc576AndNoAc`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DctTest.java#L72-L80). The DCT and its inverse return the input within 1e-9: [`DctTest.forwardThenInverseReturnsInput`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DctTest.java#L59-L69). At n = 0 the whole codec still reaches 59.47 dB on video2 and 58.97 dB on SAL, losing only the final rounding ([RESULTS, Compression](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L48-L59)).

**Trade-off.** A floating-point DCT is slower than an integer one, which is part of why the decoder needs four threads at 1080p. It was kept because it matches the class formula exactly and makes the "only quantization loses" argument clean. Without the level shift a flat mid-grey block would carry a large DC value for no reason; with it, mid-grey is zero.

> **Say it:** "The DCT rewrites each 8x8 block as 64 pattern weights and loses nothing; at n equals 0 the codec still gives 59 dB. I subtract 128 first so the values centre on zero, which makes a flat block of 200 a single weight of 576 and 63 zeros."

---

## 6. Quantization: the step is 2^n, n is the exponent

**Intuition.** Quantization is the only place information is thrown away. Each DCT weight is divided by a step and rounded to a whole number, so small weights become 0 and are cheap to store. n is the exponent: the step is 2^n, so n = 2 means step 4 and n = 5 means step 32. The analogy: measuring with a ruler marked every 4 mm versus every 32 mm; the coarser ruler is quicker to write down but less exact.

**Implementation.**

[`src/main/java/codec/common/Quant.java` lines 30 to 39](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L30-L39)
```java
public static short quantize(double c, int n) {
    double x = c / step(n);
    long q = (long) Math.floor(Math.abs(x) + 0.5);
    if (x < 0) {
        q = -q;
    }
    if (q < Short.MIN_VALUE || q > Short.MAX_VALUE) {
        throw new ArithmeticException("quantized value " + q + " does not fit a short (c=" + c + ", n=" + n + ")");
    }
    return (short) q;
```

Line 31 divides the weight by the step, which is `1 << n` ([step](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L24-L27)). Line 32 rounds the size to the nearest whole number, a half going up. Lines 33 to 35 put the sign back, so a negative weight rounds away from zero exactly like a positive one. Lines 36 to 38 refuse a value too big to store. Decoding multiplies back by the same step ([dequantize](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L43-L45)). n must be 0 to 10, because above 2^10 every weight would round to zero ([range check](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L71-L75)).

**Evidence.** Rounding has about half the error of cutting off: over 20,000 random weights the ratio is between 0.45 and 0.55 ([`QuantTest.roundingHasAboutHalfTheErrorOfTruncation`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L57-L69)). On video2 with test labels, (2,5) stores 0.35 MB per frame with foreground 48.14 dB and background 34.39 dB; (4,4) stores 0.26 MB at 38.80 dB for both ([RESULTS, Compression](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L49-L52)).

**Trade-off.** One uniform step for all 64 weights ignores that the eye is less sensitive to fine stripes; a JPEG-style table would save more. It was not used because the brief asks for a uniform 2^n step and because a single step makes the layer comparison fair: the only difference between the layers is n.

> **Say it:** "n is an exponent: each DCT weight is divided by 2 to the n and rounded, and this is the only lossy step in the codec. Rounding half away from zero has about half the error of cutting off, and I tested that on 20,000 values."

---

## 7. The .cmp format

**Intuition.** The decoder must play the file with nothing else, so the file has to say the picture size, frame rate, frame count, n1 and n2. The brief's text layout has none of these and would be enormous. The analogy: a shipping box with a label on the outside listing what is inside, plus an index card so you can pull out item 300 without unpacking the first 299.

**Implementation.**

[`src/main/java/codec/common/CmpFormat.java` lines 188 to 194](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L188-L194)
```java
static byte[] headerBytes(Header h, int frameCount, long footerOffset) {
    ByteBuffer b = ByteBuffer.allocate(HEADER_BYTES);
    b.putInt(MAGIC).putShort((short) VERSION).putShort((short) h.flags())
            .putInt(h.width()).putInt(h.height()).putInt(h.paddedW()).putInt(h.paddedH())
            .putInt(h.fpsNum()).putInt(h.fpsDen()).putInt(frameCount)
            .put((byte) h.n1()).put((byte) h.n2()).putShort((short) 0).putLong(footerOffset);
    return b.array();
```

The 48-byte header, field by field: the magic word "LYRC", version and flags (line 190), true and padded width and height (191), frame rate as an exact fraction and the frame count (192), then n1, n2, two spare bytes and the position of the frame table at the end (193). After the header, each 8x8 block is 385 bytes: 1 type byte and 64 R, 64 G, 64 B values as 16-bit numbers, in scan line order ([block writer](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L156-L165)). Each frame is packed with zlib, which is lossless ([writePayload](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L259-L268)).

**Evidence.** The header test: [`CmpFormatTest.headerIs48BytesWithPatchedCountsAndZeroReserved`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L78-L99); block order and size: [`CmpFormatTest.blocksAreInScanLineOrder385BytesEach`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L123-L142). As text, SAL would exceed 15 GB ([design decisions](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L62)); zlib saves 3x to 9.6x and without it a 1080p frame is 12.57 MB ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L59)). The real SAL file at (2,5) is 424.7 MB against a 27.8 MB mp4 ([RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L172-L174)).

**Trade-off.** Binary is not readable by eye, so `CmpDump` prints any frame in the brief's exact text layout ([`CmpDumpTest.printsTheBriefsTextLayout`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/tools/CmpDumpTest.java#L19-L48)). zlib runs at its fastest level, 1, to keep encoding quick rather than squeeze the last bytes ([Zio lines 21 to 22](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Zio.java#L21-L22)). The file stays far bigger than the mp4 because the baseline has no prediction between frames, which the brief does not require.

> **Say it:** "The .cmp keeps the brief's content and order, n1, n2, then per block a type byte and 192 coefficients, but in binary with a 48-byte header, so the decoder needs nothing else. As text SAL would be over 15 GB; in binary with lossless zlib it is 424.7 MB."

---
## 8. Decoder threads and the clock

**Intuition.** At 30 fps each frame has 33.3 ms, and one 1080p frame takes longer than that to decode on one core. So several frames must be decoded at once and then shown in order, on time. The analogy: four cooks each make a whole dish, the dishes wait under numbered lids, and the waiter serves lid 1, 2, 3 on a fixed schedule; if a dish is very late, the waiter skips it rather than slowing the whole meal.

**Implementation.**

[`src/main/java/codec/decoder/Player.java` lines 204 to 215](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/Player.java#L204-L215)
```java
long wait = due(next) - now.getAsLong();
if (wait > 0) {
    return screen.waitKey(Math.min(wait, KEY_POLL_NANOS));
}
long behind = (now.getAsLong() - t0) * periodDen / periodNum;
int target = (int) Math.min(frameCount - 1, Math.max(next, i0 + behind));
for (int d = next; d < target; d++) {
    if (!interrupted) {
        dropped[d] = true; // per-frame record: first pass only (trace, report windows)
    }
    droppedCount++;
}
```

Line 204 asks how long until the next frame is due; if there is time, the player just waits for a key (lines 205 to 207). Otherwise line 208 counts how many frame periods have passed since the clock started, and line 209 picks the frame that should be on screen now. Lines 210 to 215 skip and count every frame in between, so the video keeps its real speed instead of slowing down. The due time is start + (i - start frame) x period, with the frame rate as an exact fraction ([Clock](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Clock.java#L42-L44)). Behind it, 4 workers each decode whole frames and drop frame k into slot k ([publish](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L228-L240)), and the player waits for exactly slot k ([get](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L154-L162)).

**Evidence.** One 1080p frame takes 54.1 ms on one core against the 33.3 ms budget ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L92)); 4 workers decode SAL at 81.0 fps and Stairs at 82.9 fps ([RESULTS, decode speed](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L89-L90)). All 12 files played with 0 dropped frames and within 0.10% of the clip length ([RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L176)). Parallel output equals serial decoding: [`DecodePipelineTest.everyFrameIdenticalToSerialDecode`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodePipelineTest.java#L72-L79); dropping keeps the rate: [`PlayerTest.slowDecodeDropsFramesButKeepsTheOriginalRate`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/PlayerTest.java#L99-L112).

**Trade-off.** About 8 decoded frames are held in memory ([design decisions](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L68)). 6 workers were measured and rejected: on 200 SAL frames, 4 workers averaged 3.5% late frames and 6 workers 5.75%, because the display's scaling shares the same cores ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L111)). Java's built-in scaling was also rejected: it made SAL 100% late, our own scaler 0.5% ([RESULTS, scaler table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L105-L109)).

> **Say it:** "Four threads each decode a whole frame into a numbered slot, and a clock shows frame i at the start time plus i over the frame rate, skipping a frame only if it is already a full period late. One core needs 54 ms per 1080p frame against a 33 ms budget; four workers reach about 81 fps with 0 dropped frames."

---

## 9. Mode 1: zigzag and run-length

**Intuition.** After quantization most of a block's 64 weights are zero, and the zeros sit at the fine-stripe end. Reading the block in zigzag order (low frequencies first) bunches those zeros at the end. Then instead of writing each zero, write how many came before each nonzero value, and stop after the last one. The analogy: instead of "no, no, no, no, yes", you write "four no's, then yes".

**Implementation.**

[`src/main/java/codec/common/RunLength.java` lines 65 to 76](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/RunLength.java#L65-L76)
```java
int run = 0;
for (int i = 0; i < 64; i++) {
    short c = coef[base + ZIGZAG[i]];
    if (c == 0) {
        run++;
    } else {
        out.write(run);
        out.write((c >> 8) & 0xFF);
        out.write(c & 0xFF);
        run = 0;
    }
}
```

For each colour channel, line 66 walks the 64 weights in zigzag order. A zero only adds 1 to the count (lines 68 to 69). A nonzero value is written as the count of zeros before it, then the value in two bytes (lines 70 to 74). The zeros after the last nonzero value are never written; one end-of-block byte closes the channel ([line 77](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/RunLength.java#L77)).

**Evidence.** 29% to 40% smaller than the baseline with identical pixels ([RESULTS, Extra credit](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L119-L122); [`FrameDecodeTest.mode1DecodesToTheSamePixelsAsBaselineThroughThePipeline`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/FrameDecodeTest.java#L50-L67)). It also decodes faster: 95.0 to 105.1 fps on 1080p against 77.2 to 81.5 for the baseline ([RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L171-L172)). An all-zero channel costs 1 byte instead of 128: [`RunLengthTest.allZeroChannelCostsOneByteInsteadOf128`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/RunLengthTest.java#L71-L75).

**Trade-off.** This is run-length coding, not entropy coding: every value still takes 2 bytes no matter how common it is. The only Huffman coding in the file is inside zlib's deflate, which packs every frame; I did not write my own entropy coder. Mode 1 is off by default (`--mode rle`), so the graded baseline file never changes ([`GoldenBaselineTest.baselineFileIsByteIdentical`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/GoldenBaselineTest.java#L66-L74)).

> **Say it:** "Mode 1 stores the same quantized weights in zigzag order and writes each run of zeros as one count, ending each block after its last nonzero value. The pictures are identical and the files are 29% to 40% smaller."

---

## 10. Mode 2: motion compensation (MID cancellation, decoded-frame reference, GOP 2)

**Intuition.** Two frames in a row look almost the same, so instead of storing frame 2, store "frame 1 moved by these vectors, plus a small correction". The correction (the residual) is mostly near zero and quantizes to zeros. The analogy: telling a friend "same as yesterday, but the car moved left and the sign changed" instead of describing the whole street again.

**Implementation.**

[`src/main/java/codec/common/McCodec.java` lines 113 to 121](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/McCodec.java#L113-L121)
```java
predict(st, intra, ch, x0, y0, dx, dy);
int[] plane = in[ch];
for (int i = 0; i < 64; i++) {
    st.blk[i] = plane[(y0 + (i >> 3)) * st.pw + x0 + (i & 7)] - st.pred[i] + MID;
}
Dct.forward(st.blk, 8, 0, 0, st.c, st.tmp); // subtracts 128: the DCT of the residual
int off = b * CmpFormat.COEF_PER_BLOCK + ch * 64;
Quant.quantizeBlock(st.c, n, coef, off);
reconstruct(st, coef, off, n, ch, x0, y0);
```

Line 113 builds the prediction for this 8x8 block: the previous decoded frame moved by its macroblock's vector. Line 116 takes the real pixel minus the prediction and adds `MID` (128). Line 118 runs the normal DCT, which subtracts the 128 level shift, so **MID and the level shift cancel** and the DCT sees the pure difference. Line 120 quantizes it with n1 or n2 as usual, and line 121 immediately rebuilds the block the way the decoder will.

[`src/main/java/codec/common/McCodec.java` lines 208 to 215](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/McCodec.java#L208-L215)
```java
private static void reconstruct(State st, short[] coef, int off, int n, int ch, int x0, int y0) {
    Quant.dequantizeBlock(coef, off, n, st.c);
    Dct.inverseZeroSkip(st.c, st.px, st.tmp);
    int[] dst = st.cur[ch];
    for (int i = 0; i < 64; i++) {
        dst[(y0 + (i >> 3)) * st.pw + x0 + (i & 7)] = Quant.toPixel(st.px[i] - MID + st.pred[i]);
    }
}
```

This is the one rebuild routine both the encoder and the decoder call. It multiplies back by 2^n (line 209), runs the inverse DCT, which adds 128 back (line 210), then removes `MID`, adds the prediction, and rounds and clamps to 0 to 255 (line 213). The result becomes the next reference frame. Because the encoder predicts from this **decoded** frame and not the original, both sides hold the same reference and errors cannot build up. Frames are coded in **groups of 2**: every even frame is coded on its own and every odd frame is predicted ([isIntra](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/McCodec.java#L43-L45)).

**Evidence.** 36% to 51% smaller than the baseline ([RESULTS, Extra credit](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L119-L122)), within 0.3 dB on every clip and layer; the largest drop is Stairs foreground, 48.13 to 47.84 dB, 0.29 dB ([RESULTS, Final check, Stairs row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L171)). Encoder and decoder references stay identical bit for bit: [`McCodecTest.encoderAndDecoderReferencesStayBitIdenticalOverSeveralGroups`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L67-L83).

The group length was chosen by a sweep on video2's first 96 frames at (2,5), build env ([RESULTS, group length table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L126-L135)):

| Group length | Size | PSNR all |
|---|---|---|
| baseline | 20.2 MB | 34.28 dB |
| 2 | 13.2 MB | 34.24 dB |
| 3 | 13.0 MB | 33.99 dB |
| 4 | 13.4 MB | 33.75 dB |
| 6 | 13.7 MB | 33.39 dB |
| 8 | 14.2 MB | 33.12 dB |

**Trade-off.** Groups of 3 were 0.2 MB smaller than groups of 2 but 0.25 dB worse, and from 4 up groups were both bigger and worse: with 2^n rounding, small changes round to zero on every predicted frame, so the error grows until the next full frame. Groups of 2 were the only length that kept baseline quality (34.24 against 34.28 dB). The cost is that at most half the frames are predicted, so mode 2 saves 36% to 51% where a real codec saves far more.

> **Say it:** "Mode 2 predicts every second frame from the previous decoded frame moved by one vector per macroblock, and stores only the difference; the encoder rebuilds each frame exactly like the decoder, so they never drift apart. It is 36% to 51% smaller within 0.3 dB, and I chose groups of 2 because longer groups lost quality on every predicted frame."

---

## 11. Limits

**Intuition.** Motion-only segmentation can only see what moves differently from the camera, across a visible distance, on blocks with texture. Anything that breaks one of those three conditions is missed or mislabelled. The analogy: a guard who spots people only by their walking; someone standing nearly still far away, or wearing the same colour as the wall, slips by.

**Implementation.**

[`src/main/java/codec/encoder/Segmenter.java` lines 292 to 303](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L292-L303)
```java
double mx = median(tx);
double my = median(ty);
cam.predict(sx / k, sy / k, v);
double cm = Math.hypot(v[0], v[1]);
double rm = Math.hypot(mx, my);
if (cm >= c.parallaxMinCam() && rm > 0 && (mx * v[0] + my * v[1]) / (cm * rm) >= cosMax) {
    for (int i = 0; i < id.length; i++) {
        if ((id[i] & 0xFF) == r) {
            id[i] = 0;
        }
    }
}
```

This is the parallax filter, built but kept off. Lines 292 to 293 take the region's typical leftover motion; line 294 asks the camera model how the region's centre moves. Lines 295 to 297 test whether the camera moves at least 4 px and the leftover points the same way; if so, lines 298 to 302 erase the region as near scenery sliding past. It only runs when its angle setting is above 0, and the default is 0 ([lines 207 to 209](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L207-L209), [default](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L58)).

**Evidence.**

| Limit | Number | Proof |
|---|---|---|
| Slow distant walker, Stairs | no foreground in 74 of 345 analysed frames; he moves about 2 px against a camera model with 0.72 px error | [RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L15), [camera row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L37), [report](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L164) |
| Parallax, video2 | the filter would cut foreground from 6.95% to 4.15% (build env) but deletes a person walking against the camera | [RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L40), [`SegmenterParallaxTest.offByDefault`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterParallaxTest.java#L44-L47) |
| Head-on motion | a car driving at the camera grows instead of sliding and is missed | [report](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L136) |
| Flat colours | a black shirt on black baskets has no texture, so its vectors are not trusted | [report](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L137) |
| Uncovered background | revealed wall behind a walker has no match and can look like motion (not measured separately) | [report](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L166) |

**Trade-off.** The parallax filter stays off because its errors are blurred people, the mistake a viewer notices most. Adding up slow motion over several frames was built for the Stairs walker, measured and removed: it found almost nothing new and raised video2's false foreground ([decision log](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L300-L312)). A depth-aware camera model would fix parallax but was out of scope.

> **Say it:** "My method misses what barely moves against the camera, what moves toward it, and what has no texture; the distant Stairs walker has no foreground in 74 of 345 frames. I built a parallax filter that would cut video2's foreground from 6.95% to 4.15%, but it can delete a real person, so I kept it off."

---
## Don't confuse

| These two | First one | Second one |
|---|---|---|
| Level shift vs camera shift | Subtracting 128 from every pixel before the DCT, so values centre on zero ([Dct line 58](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Dct.java#L58)). Nothing moves. | The camera's motion between two frames, fitted as a homography, used to find foreground ([GlobalMotion](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L104-L124)). |
| DCT vs quantization | Rewrites 64 pixels as 64 pattern weights; loses nothing (59 dB at n = 0). | Divides each weight by 2^n and rounds; the only step that loses information. |
| Run-length vs entropy coding | Mode 1: writes "how many zeros, then the value"; every value still costs 2 bytes. Written by me. | Gives common values shorter codes (Huffman). The only entropy coding in the file is inside zlib's deflate (LZ77 plus Huffman), which packs every frame; I did not write my own. |
| Homography vs motion vectors | One camera rule per frame, used only to decide foreground and background. Never stored in the file. | One vector per 16x16 block. Used for segmentation, and in mode 2 also stored in the file to predict frames. |
| Motion estimation vs motion compensation | Finding where each block came from (the search, section 2). | Using those vectors to predict a frame and store only the difference (mode 2, section 10). |
| 2 of 3 frame vote vs RANSAC vote | Labels over time: a block is foreground if 2 of 3 frames in a row say so. | The camera fit: blocks vote for a camera guess if their vector lands within 2.5 px of it. |

---

## Self-test

Answer out loud first, then open the answer.

<details><summary>1. What do n1 and n2 control, and which one decides the file size?</summary>

They are exponents: the step is 2^n1 for foreground blocks and 2^n2 for background blocks. n2 decides the size, because about 99% of blocks are background; SAL is 424.7 MB at (2,5) and 1142.8 MB at (5,2).
</details>

<details><summary>2. Why is SAD fine when the brief asks for MAD?</summary>

MAD is SAD divided by 256, the same number for every candidate, so the smallest SAD is also the smallest MAD and the same vector wins. SAD stays a whole number, which keeps results exact.
</details>

<details><summary>3. How does the hierarchical search reach 32 px cheaply?</summary>

It searches +/-8 on a quarter-size picture, where 8 pixels are 32 real ones, then refines +/-2 at half and full size. It takes 190 ms per SAL frame against 1.24 s for an exact search over only +/-16.
</details>

<details><summary>4. In RANSAC, who votes, and what counts as agreeing?</summary>

Every trusted 16x16 block votes on each of 500 camera guesses. It agrees if its own vector lands within 2.5 px of where the guess predicts. The guess with the most agreeing blocks wins, if at least 30% agree.
</details>

<details><summary>5. Is the homography used to compress pixels?</summary>

No. It only decides labels (and gives the next frame's search a starting guess). The baseline stores no vectors, and mode 2 finds its own per-block vectors with the camera hint set to zero.
</details>

<details><summary>6. How often did the camera fit fall back from a homography?</summary>

Once in 1680 frame pairs: one video2 pair fell back to a single shift (build env).
</details>

<details><summary>7. What is leftover motion, and what threshold makes a block a candidate?</summary>

The block's vector minus the camera's vector at the block's centre. A trusted block with leftover motion over 2.5 px is a candidate.
</details>

<details><summary>8. Why do the region rules beat the naive rule on SAL?</summary>

Brick-wall false matches point in random directions, so neighbours rarely agree and the region falls apart and is dropped; a walker's blocks move one way. Same vectors: 8.68% foreground naive, 1.07% final.
</details>

<details><summary>9. What does the level shift do to a flat block of 200?</summary>

200 becomes 72. The DCT gives DC = 64 x 72 / 8 = 576 and 63 zeros.
</details>

<details><summary>10. Where is information lost in the codec?</summary>

Only in quantization: dividing by 2^n and rounding. The DCT, zlib and the file are lossless; at n = 0 the codec still reaches 59 dB.
</details>

<details><summary>11. Why does the .cmp need a 48-byte header?</summary>

The decoder must play the file alone, and the brief's text layout has no size, frame rate or frame count. The header holds those plus n1, n2 and where the frame table starts.
</details>

<details><summary>12. Why 4 decoder workers and not 6?</summary>

One core is too slow (54.1 ms per 1080p frame against 33.3 ms). 4 workers already reach about 81 fps; 6 gave more late frames (5.75% against 3.5%) because the display shares the cores.
</details>

<details><summary>13. Is mode 1 entropy coding?</summary>

No. It is zigzag order plus run-length; every stored value is still 2 bytes. The only Huffman coding is inside zlib's deflate, which I did not write. Mode 1 is 29% to 40% smaller with identical pixels.
</details>

<details><summary>14. In mode 2, why add MID, and why predict from the decoded frame?</summary>

Adding 128 cancels the DCT's level shift, so the DCT sees the pure difference. Predicting from the decoded frame means encoder and decoder hold the same reference, so errors cannot build up.
</details>

<details><summary>15. Why groups of 2 in mode 2, and how close is the quality?</summary>

On video2 the sweep gave 13.2 MB at 34.24 dB for 2, 13.0 MB at 33.99 dB for 3 and 14.2 MB at 33.12 dB for 8, against a 34.28 dB baseline. Only 2 kept baseline quality. Over the four clips mode 2 stays within 0.3 dB (worst 0.29 dB, Stairs foreground).
</details>
