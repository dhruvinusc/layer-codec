# Lifeline, full version: every answer with its proof

This is `lifeline.md` with proof under every claim: a link to the exact lines on GitHub, the real code, what each line does in plain words, where each number is measured, and how to show it live. All numbers are measured on the MacBook Air unless a line says "build env" (the Linux build machine, used only for sizes, counts and label checks). Links point to `main`; line numbers were checked against `main` when this file was written.

How to run a single test live: `./gradlew test --tests 'codec.common.DctTest.flatBlockOf200HasDc576AndNoAc'` (swap in any test name below). The demo menu is `bash demo/demo.sh`.

## Contents
- [If you freeze](#if-you-freeze)
- [A. The brief, quick facts](#a-the-brief-quick-facts)
- [B. Motion vectors](#b-motion-vectors)
- [C. Camera motion](#c-camera-motion)
- [D. Choosing foreground](#d-choosing-foreground)
- [E. DCT and quantization](#e-dct-and-quantization)
- [F. The .cmp file](#f-the-cmp-file)
- [G. Decoder and player](#g-decoder-and-player)
- [H. Results](#h-results)
- [I. Uneven bits and choosing n1, n2](#i-uneven-bits-and-choosing-n1-n2)
- [J. Extra credit](#j-extra-credit)
- [K. Limits (say them before he finds them)](#k-limits-say-them-before-he-finds-them)
- [L. Field clips (my own videos)](#l-field-clips-my-own-videos)
- [M. Process and tools](#m-process-and-tools)
- [N. Demo recovery](#n-demo-recovery)
- [O. Two more weeks?](#o-two-more-weeks)

---

## If you freeze
- "Let me show you rather than describe it." Then open the code file or run the demo item.
- "Good question; the measured answer is in my results." Then find it below.
- It is fine to say "I tested that, and here is what I found, including where it fails."
- Every requirement of the brief and its proof is listed in one table: [the requirements checklist](https://github.com/dhruvinusc/layer-codec/blob/main/docs/SPEC_CHECKLIST.md?plain=1#L1-L69). Every design choice with its reason and cost: [the design decisions](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L1-L83).

---

## A. The brief, quick facts

### A1. What does n1 / n2 mean?
**Answer:** Quantization exponent: step 2^n1 for foreground, 2^n2 for background. n range 0 to 10.

[`src/main/java/codec/common/Quant.java` lines 24 to 27](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L24-L27)
```java
public static int step(int n) {
    checkN(n);
    return 1 << n;
}
```
- L24: `step(n)` is the quantizer step for exponent n.
- L25: first refuse any n outside the allowed range.
- L26: `1 << n` is 2 to the power n, so n = 5 gives step 32.
- L27: end of the method.

[`src/main/java/codec/common/Quant.java` lines 71 to 75](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L71-L75)
```java
private static void checkN(int n) {
    if (n < MIN_N || n > MAX_N) {
        throw new IllegalArgumentException("n must be " + MIN_N + ".." + MAX_N + ", got " + n);
    }
}
```
- L71: the range check every exponent goes through.
- L72: anything below 0 or above 10 (the limits are set at [lines 15 to 18](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L15-L18)) is rejected.
- L73: with a clear message naming the allowed range.
- L74 to L75: otherwise the value is accepted.

[`src/main/java/codec/common/FrameEncoder.java` lines 87 to 92](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/FrameEncoder.java#L87-L92)
```java
for (int by = from; by < to; by++) {
    for (int b = by * bx; b < (by + 1) * bx; b++) {
        int n = types[b] == 1 ? h.n1() : h.n2();
        int x0 = (b % bx) * Types.BLK;
        int y0 = by * Types.BLK;
        int base = b * CmpFormat.COEF_PER_BLOCK;
```
- L87 to L88: walk every 8x8 block, row by row.
- L89: the block's type picks the exponent: type 1 (foreground) uses n1, type 0 (background) uses n2.
- L90 to L91: the block's top-left pixel position.
- L92: where this block's 192 numbers go in the output.

**Proof:** [`EncoderMainTest.boundaryExponentsAccepted`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/EncoderMainTest.java#L32-L37) (0 and 10 accepted), [`EncoderMainTest.outOfRangeAndNonIntegerExponentsRejected`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/EncoderMainTest.java#L52-L58), [`DecodeCoreTest.blockTypeChoosesTheExponent`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L99-L110), [`QuantTest.exponentOutsideRangeIsRejected`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L79-L82).

**Show it live:** `./myencoder data/video2.mp4 2 11` prints the range error. Demo menu 5 shows the effect of swapping n1 and n2.

### A2. Which channel for motion?
**Answer:** Brightness (Y) only, as the brief allows. DCT runs on R, G, B.

[`src/main/java/codec/common/ColorConv.java` lines 21 to 23](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/ColorConv.java#L21-L23)
```java
public static int luma(int r, int g, int b) {
    return (WR * r + WG * g + WB * b + 128) >> 8;
}
```
- L21: brightness of one pixel from its red, green and blue.
- L22: weights 77, 150, 29 add up to 256, so `>> 8` (divide by 256) gives a value 0 to 255; the `+ 128` rounds.
- L23: end.

[`src/main/java/codec/encoder/EncoderMain.java` lines 89 to 94](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/EncoderMain.java#L89-L94)
```java
while (in.read(f)) {
    Frame p = Pad.toMacroblocks(f);
    waiting.add(p);
    long s0 = System.nanoTime();
    List<Labels> ready = seg.push(ColorConv.luma(p));
    segNanos += System.nanoTime() - s0;
```
- L89: read the next frame of the mp4.
- L90: pad it to whole 16x16 blocks.
- L91: keep the colour frame waiting until its labels are ready.
- L92: start a timer.
- L93: only the brightness plane `ColorConv.luma(p)` goes to motion search and segmentation.
- L94: add the time spent.

[`src/main/java/codec/common/FrameEncoder.java` lines 93 to 98](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/FrameEncoder.java#L93-L98)
```java
Dct.forward(p.r(), stride, x0, y0, c, tmp);
Quant.quantizeBlock(c, n, coef, base);
Dct.forward(p.g(), stride, x0, y0, c, tmp);
Quant.quantizeBlock(c, n, coef, base + 64);
Dct.forward(p.b(), stride, x0, y0, c, tmp);
Quant.quantizeBlock(c, n, coef, base + 128);
```
- L93 to L94: DCT of the red plane, then quantize its 64 numbers.
- L95 to L96: the same for green, stored 64 places later.
- L97 to L98: the same for blue, 128 places later. So the DCT runs on R, G and B.

**Proof:** [`ColorConvTest.knownValues`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ColorConvTest.java#L19-L25), [`ColorConvTest.withinOneLevelOfFloatFormula`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ColorConvTest.java#L35-L44).

### A3. Block sizes?
**Answer:** 16x16 for motion and labels; 8x8 for the DCT. Each 8x8 takes its 16x16 label.

[`src/main/java/codec/common/CmpFormat.java` lines 137 to 146](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L137-L146)
```java
public static byte[] blockTypes(Types.Labels labels, int blocksX, int blocksY) {
    byte[] t = new byte[blocksX * blocksY];
    int per = Types.MB / Types.BLK;
    for (int by = 0; by < blocksY; by++) {
        for (int bx = 0; bx < blocksX; bx++) {
            t[by * blocksX + bx] = (byte) (labels.get(bx / per, by / per) != 0 ? 1 : 0);
        }
    }
    return t;
}
```
- L137: build one type byte per 8x8 block from the 16x16 labels.
- L138: one entry per 8x8 block.
- L139: `per` is 16 / 8 = 2: two 8x8 blocks fit across one 16x16 block.
- L140 to L141: walk the 8x8 grid row by row.
- L142: the 8x8 block at (bx, by) sits inside 16x16 block (bx / 2, by / 2); any foreground label there makes it type 1, otherwise 0.
- L143 to L146: close the loops and return the types.

**Proof:** [`CmpFormatTest.blockTypeOf8x8IsItsMacroblockLabel`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L145-L152). On the real files: 0 mismatches over 34.1 million 8x8 blocks, [RESULTS, Compression, block types table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L70-L79).

### A4. File order?
**Answer:** Scan line order, left to right, top to bottom.

[`src/main/java/codec/common/CmpFormat.java` lines 156 to 165](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L156-L165)
```java
for (int b = 0; b < blocks; b++) {
    int type = types[b] & 0xFF;
    if (type > 1) {
        throw new CmpException("block " + b + " has block_type " + type + ", must be 0 or 1");
    }
    buf.put((byte) type);
    for (int i = 0; i < COEF_PER_BLOCK; i++) {
        buf.putShort(coef[b * COEF_PER_BLOCK + i]);
    }
}
```
- L156: blocks are written in index order 0, 1, 2, ..., which is left to right, then the next row: scan line order.
- L157 to L160: read the block's type and refuse anything other than 0 or 1.
- L161: write the 1 type byte.
- L162 to L163: then its 192 numbers (64 R, 64 G, 64 B) as 2-byte values.
- L164 to L165: close the loops.

**Proof:** [`CmpFormatTest.blocksAreInScanLineOrder385BytesEach`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L123-L142).

**Show it live:** demo menu 8 (`CmpDump`) prints the first blocks of frame 0 in this order.

### A5. Frame 0?
**Answer:** No previous frame, so it reuses frame 1's labels.

[`src/main/java/codec/encoder/Segmenter.java` lines 609 to 612](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L609-L612)
```java
if (fs.frame() == 1) {
    ready.add(fin);   // frame 0 has no previous frame, so it reuses frame 1's labels
    stats.add(new FrameStats(0, fs.camera(), fs.inlierRatio(), fs.reliablePct(), fs.rawFgPct(), fs.fgPct(), fs.regions(), 0, 0));
}
```
- L609: when the labels for frame 1 come out...
- L610: ...add them once extra, in front, as frame 0's labels.
- L611: record matching stats for frame 0.
- L612: end.

**Proof:** [`SegmenterTemporalTest.runEmitsOneLabelSetPerFrameFrameZeroCopiesFrameOneAndIsDeterministic`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterTemporalTest.java#L68-L79).

### A6. Sizes not divisible by 16?
**Answer:** 1080 padded to 1088 by repeating the edge; cropped on decode.

[`src/main/java/codec/common/Types.java` lines 21 to 23](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Types.java#L21-L23)
```java
public static int paddedSize(int n) {
    return (n + MB - 1) / MB * MB;
}
```
- L21 to L22: round the size up to the next multiple of 16: (1080 + 15) / 16 * 16 = 1088.
- L23: end.

[`src/main/java/codec/common/Pad.java` lines 35 to 43](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Pad.java#L35-L43)
```java
for (int y = 0; y < h; y++) {
    int s = y * w;
    int d = y * pw;
    System.arraycopy(src, s, dst, d, w);
    int edge = src[s + w - 1];
    for (int x = w; x < pw; x++) {
        dst[d + x] = edge;
    }
}
```
- L35: for each real row of the picture.
- L36 to L37: where the row starts in the source and in the padded copy.
- L38: copy the row.
- L39: remember its last pixel.
- L40 to L42: repeat that pixel out to the padded width.
- L43: end of the row loop. [Lines 44 to 47](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Pad.java#L44-L47) then copy the last real row into every extra row at the bottom (rows 1080 to 1087 of a 1080p frame).

**Proof:** [`PadTest.hd1080PadsBottomRowsByReplication`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/PadTest.java#L31-L42), [`PadTest.cropUndoesPad`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/PadTest.java#L66-L72), [`DecodeCoreTest.nZeroRoundTripIsNearlyExactAndCropped`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L73-L80) (decoder output has the true size).

### A7. Language?
**Answer:** Java 21. myencoder / mydecoder launchers take exactly the brief's arguments. FFmpeg only reads mp4 frames.

[`src/main/java/codec/encoder/EncoderMain.java` lines 164 to 168](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/EncoderMain.java#L164-L168)
```java
} else if (argv.length != 3) {
    throw new IllegalArgumentException("expected 3 arguments, got " + argv.length);
}
Path input = Path.of(argv[0]);
if (!Files.isRegularFile(input)) {
```
- L164: anything other than 3 arguments (or 3 plus the optional mode flag) is an error.
- L165: with a message saying how many were given.
- L166: end of the check.
- L167 to L168: the first argument must be an existing file.

[`src/main/java/codec/common/VideoIO.java` lines 127 to 134](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/VideoIO.java#L127-L134)
```java
List<String> cmd = new ArrayList<>(List.of(ffmpegBin(), "-nostdin", "-v", "error",
        "-noautorotate", "-i", clip.toString(), "-map", "0:v:0", "-an", "-sn"));
String filter = rotationFilter(info.rotationCw());
if (!filter.isEmpty()) {
    cmd.add("-vf");
    cmd.add(filter);
}
cmd.addAll(List.of("-f", "rawvideo", "-pix_fmt", "rgb24", "pipe:1"));
```
- L127 to L128: run FFmpeg on the clip with its own auto-rotation off.
- L129: our own rotation filter for the clip's rotation tag.
- L130 to L133: add the filter only if the clip is rotated.
- L134: FFmpeg's only job: send raw RGB frames through a pipe. Every codec step after that is our Java code.

**Proof:** [the last line of `myencoder`](https://github.com/dhruvinusc/layer-codec/blob/main/myencoder#L19) runs `codec.encoder.EncoderMain` with Java 21; [`EncoderMainTest.wrongArgumentCountRejected`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/EncoderMainTest.java#L40-L42), [`EncoderMainTest.cmpPathKeepsFolderAndStem`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/EncoderMainTest.java#L61-L65) (output is `input_video.cmp`), [`VideoIOTest.rotationFromEitherFfmpegVersion`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/VideoIOTest.java#L46-L53).

**Show it live:** `./myencoder` with no arguments prints `usage: myencoder input_video.mp4 n1 n2`.

---
## B. Motion vectors
- **Say:** "For each 16x16 block I find where it was in the previous frame, by the smallest sum of absolute differences. MAD is the same divided by 256, so it picks the same vector."

[`src/main/java/codec/encoder/MotionEstimator.java` lines 113 to 124](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L113-L124)
```java
int sum = 0;
for (int row = 0; row < MB; row++) {
    int c = (cy + row) * w + cx;
    int p = (py + row) * w + px;
    for (int k = 0; k < MB; k++) {
        sum += Math.abs(cur[c + k] - prev[p + k]);
    }
    if (sum > limit) {
        return sum;
    }
}
return sum;
```
- L113: start the total at zero.
- L114: go down the 16 rows of the block.
- L115 to L116: where this row starts in the current frame and in the previous frame.
- L117 to L118: add the absolute difference of each of the 16 pixel pairs.
- L120 to L122: stop early once the total is already worse than the best match so far; it cannot win.
- L124: the total is the SAD for this candidate position.

[`src/main/java/codec/encoder/MotionEstimator.java` lines 34 to 36](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L34-L36)
```java
public double mad(int i) {
    return sadBest[i] / (double) PIXELS;
}
```
- L34 to L35: the brief's MAD is SAD divided by 256 pixels. Dividing every candidate by the same number cannot change which one is smallest.
- L36: end.

**Proof:** [`MotionEstimatorTest.recoversKnownShiftsIncludingNegative`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/MotionEstimatorTest.java#L65-L70), [`MotionEstimatorTest.matchesTextbookOracleOnMixedContent`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/MotionEstimatorTest.java#L161-L191) (agrees with a plain brute-force search written separately inside the test), [`MotionEstimatorTest.sadZeroAndMadAreReportedCorrectly`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/MotionEstimatorTest.java#L110-L120).

- **Speed:** full search +/-16 costs 1.24 s per HD frame. Coarse-to-fine search (quarter, half, full size) covers about 32 px in 190 ms.

[`src/main/java/codec/encoder/MotionEstimator.java` lines 136 to 143](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L136-L143)
```java
public record HierParams(int levels, int coarseRange, int refine, int lambda) {
    public static final HierParams DEFAULT = new HierParams(3, 8, 2, 4);

    public HierParams {
        if (levels < 1 || levels > 4 || coarseRange < 1 || refine < 1 || lambda < 0) {
            throw new IllegalArgumentException("bad hierarchical params");
        }
    }
```
- L136: the settings of the fast search.
- L137: 3 levels (full, half, quarter size), search +/-8 on the quarter-size picture (8 x 4 = 32 real pixels), refine +/-2 at each finer level, smoothness weight 4.
- L139 to L143: refuse settings that make no sense.

[`src/main/java/codec/encoder/MotionEstimator.java` lines 169 to 172](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L169-L172)
```java
for (int k = 1; k < levels; k++) {
    pc[k] = half(pc[k - 1], w >> (k - 1), h >> (k - 1));
    pp[k] = half(pp[k - 1], w >> (k - 1), h >> (k - 1));
}
```
- L169: build each smaller level from the one above it.
- L170: the current frame at half the size (each pixel is the average of 4).
- L171: the same for the previous frame.
- L172: end.

**Numbers:**
- 1.24 s per 1080p frame for the exact search at +/-16: [RESULTS, Segmentation, text under the motion search table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L29) and [design decisions, motion search](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L22).
- 190 ms per SAL frame for the fast search (exact search at the same range: 386 ms): [RESULTS, motion search table, SAL row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L24).
- 32 px reach: [`HierarchicalSearchTest.recovers30PixelShiftThatFullSearch16Cannot`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/HierarchicalSearchTest.java#L76-L78).

- **Accuracy:** agrees with full search within 1 px on 89.9% (SAL) to 95.9% (video2) of textured blocks. Most SAL disagreements are equally good matches on repeating bricks.

**Numbers:** 89.9% [RESULTS, SAL row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L24), 95.9% [RESULTS, video2 row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L25); "Worse" (a real miss, more than 10% higher error) is only 3.9% on SAL and 1.6% on video2, same rows. The repeating-bricks remark: [RESULTS, text under the table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L29).

- **Code:** `encoder/MotionEstimator.java` (`sad`, hierarchical search): [`sad`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L112-L125), [`hierarchical`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L161-L224), [`fullSearch` (the exact reference)](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L53-L68).

- **If asked "why a smoothness penalty?":** bricks repeat, so a wrong "one brick over" vector can match almost as well; a small penalty for disagreeing with neighbours picks the right one.

[`src/main/java/codec/encoder/MotionEstimator.java` lines 302 to 311](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L302-L311)
```java
private static void tryPoint(int[] cur, int[] prev, int w, int h, int bx, int by, int vx, int vy,
                             int predX, int predY, int lambda, Best b) {
    int x0 = bx * MB;
    int y0 = by * MB;
    if (x0 + vx < 0 || y0 + vy < 0 || x0 + vx + MB > w || y0 + vy + MB > h) {
        return;
    }
    int s = sad(cur, prev, w, x0, y0, x0 + vx, y0 + vy, Integer.MAX_VALUE);
    consider(b, vx, vy, s, s + (long) lambda * (Math.abs(vx - predX) + Math.abs(vy - predY)));
}
```
- L302 to L303: try one candidate vector (vx, vy) for one block.
- L304 to L305: the block's top-left pixel.
- L306 to L308: skip candidates that would leave the frame.
- L309: its plain SAD.
- L310: the cost is SAD plus 4 for every pixel the vector differs from the neighbours' median vector (`predX`, `predY`). Two near-equal matches are split by this, so the one that agrees with the neighbours wins.
- L311: end.

[`src/main/java/codec/encoder/MotionEstimator.java` lines 180 to 184](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/MotionEstimator.java#L180-L184)
```java
for (int by = 0; by < rows; by++) {
    for (int bx = 0; bx < cols; bx++) {
        int i = by * cols + bx;
        int predX = median3(at(dx, cols, bx - 1, by), at(dx, cols, bx, by - 1), at(dx, cols, bx + 1, by - 1));
        int predY = median3(at(dy, cols, bx - 1, by), at(dy, cols, bx, by - 1), at(dy, cols, bx + 1, by - 1));
```
- L180 to L182: for each block in scan order.
- L183: the predicted x movement is the median of the left, top and top-right neighbours.
- L184: the same for y.

**Proof:** [design decisions, smoothness penalty](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L25-L28) (including its cost: it is one reason the distant Stairs walker is missed).

**Show it live:** open [`docs/img/p12_mv_arrows_SAL218_video2_191.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p12_mv_arrows_SAL218_video2_191.jpg) (motion vectors drawn on SAL and video2), or run `./gradlew test --tests 'codec.encoder.HierarchicalSearchTest'`.

---

## C. Camera motion
- **Say:** "All four clips have a moving camera, so I estimate the camera's motion per frame and treat whatever it explains as background."
- **Model:** homography (models pan, tilt, zoom, perspective of a flat scene). Falls back to affine, then a single shift.

[`src/main/java/codec/encoder/GlobalMotion.java` lines 114 to 123](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L114-L123)
```java
Model hom = ransac(Kind.HOMOGRAPHY, 4, px, py, qx, qy, width, height, c);
if (hom != null && hom.inlierRatio() >= c.minInlierRatio()) {
    return hom;
}
Model aff = ransac(Kind.AFFINE, 3, px, py, qx, qy, width, height, c);
if (aff != null && aff.inlierRatio() >= c.minInlierRatio()) {
    return aff;
}
Model tr = ransac(Kind.TRANSLATION, 1, px, py, qx, qy, width, height, c);
return tr != null ? tr : score(Kind.TRANSLATION, translation(median(qx, px), median(qy, py)), px, py, qx, qy, c);
```
- L114: first try a homography, fitted from samples of 4 blocks.
- L115 to L117: keep it if at least 30% of blocks agree with it.
- L118: otherwise try an affine model, samples of 3 blocks.
- L119 to L121: same 30% test.
- L122: otherwise a single shift, samples of 1 block.
- L123: and if even that fails, the median shift of all blocks.

- **Fit:** RANSAC: 500 tries, 4 random blocks each, agreement within 2.5 px, fixed seed so results repeat exactly.

[`src/main/java/codec/encoder/GlobalMotion.java` lines 37 to 39](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L37-L39)
```java
public record GmConfig(int iterations, double inlierPx, double minInlierRatio, int minPoints,
                       double maxCornerShift, long seed) {
    public static final GmConfig DEFAULT = new GmConfig(500, 2.5, 0.3, 8, 0.2, 576L);
```
- L37 to L38: the camera-fit settings.
- L39: 500 tries, 2.5 px agreement distance, at least 30% agreeing, at least 8 trusted blocks, corners may move at most 20% of the frame, random seed 576.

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
- L147 to L148: for every trusted block, how far its vector is from what this candidate model predicts (squared, in pixels).
- L149 to L152: within 2.5 px (compared as 2.5 squared) it agrees: count it and add its error.
- L154: keep the model with the most agreeing blocks; on a tie, the smaller total error.
- L155 to L157: remember it.

The seed is used at [line 130](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L130) (`new Random(c.seed())`), so every run draws the same samples.

- **Numbers:** Stairs: shift explains 56 to 76% of blocks, homography about 90% on average (0.902). Accepted on 1679 of 1680 frame pairs.
  - Note: the earlier sheet said "homography 89 to 95%". The repo's measured figure is the Stairs mean, 0.902 of trusted blocks: [RESULTS, camera table, Stairs row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L37). Say "about 90%".
  - 56 to 76% for one shift on Stairs: [segmentation decision log, camera model options](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L156).
  - 1679 of 1680: the camera table has 517 + 382 + 345 + 436 = 1680 frame pairs, and only one (video2) fell back to a single shift: [RESULTS, camera table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L33-L38) (build env).

**Proof:** [`GlobalMotionTest.homographyWithThirtyPercentOutliersRecoveredWithinHalfPixel`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/GlobalMotionTest.java#L71-L78) (30% junk vectors, still within 0.5 px), [`GlobalMotionTest.sameInputGivesIdenticalModel`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/GlobalMotionTest.java#L91-L97) (fixed seed), [`GlobalMotionTest.collinearPointsFallBackToTranslation`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/GlobalMotionTest.java#L119-L138) (the fallback), [`SegmenterCameraTest.blockThatMovesWithTheCameraIsExplainedEvenIfItsOwnVectorIsWrong`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterCameraTest.java#L36-L44).

- **Code:** `encoder/GlobalMotion.java`: [`fitPoints`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L104-L124), [`ransac`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/GlobalMotion.java#L127-L175).
- **If asked "where does it fail?":** deep scenes, where near and far objects move differently (parallax, video2). Proof: [video2 fence picture](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p1_parallax_video2_off.jpg) and [design decisions, camera trade-off](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L33). Full answer under K.

---

## D. Choosing foreground
- **Say:** "Leftover motion is a block's vector minus the camera's. Blocks with more than 2.5 px left over, that touch each other and move the same way, form an object."

[`src/main/java/codec/encoder/Segmenter.java` lines 92 to 96](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L92-L96)
```java
for (int i = 0; i < n; i++) {
    cam.predict((i % mv.cols()) * Types.MB + Types.MB / 2.0, (i / mv.cols()) * Types.MB + Types.MB / 2.0, v);
    rx[i] = (float) (mv.dx()[i] - v[0]);
    ry[i] = (float) (mv.dy()[i] - v[1]);
}
```
- L92: for every block.
- L93: ask the camera model where the block's centre would move if only the camera moved.
- L94 to L95: leftover motion = the block's own vector minus the camera's.
- L96: end.

[`src/main/java/codec/encoder/Segmenter.java` lines 199 to 202](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L199-L202)
```java
double t2 = c.resPx() * c.resPx();
for (int i = 0; i < n; i++) {
    cand[i] = eligible[i] && (double) r[0][i] * r[0][i] + (double) r[1][i] * r[1][i] > t2;
}
```
- L199: the threshold, squared (2.5 px).
- L200 to L201: a block is a candidate only if it passed the trust test and its leftover motion is longer than 2.5 px.
- L202: end.

- **Steps:** trusted blocks only (texture and good match) → leftover motion > 2.5 px → grow regions only through neighbours that agree → drop specks, fill holes → foreground in 2 of 3 frames.

Step 1, trust:

[`src/main/java/codec/encoder/Segmenter.java` lines 128 to 131](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L128-L131)
```java
long maxSad = (long) c.maxMatchMad() * Types.MB * Types.MB;
for (int i = 0; i < ok.length; i++) {
    ok[i] = me.sadBest()[i] <= maxSad
            && blockVariance(y, w, (i % cols) * Types.MB, (i / cols) * Types.MB) >= c.candMinVar();
```
- L128: the worst allowed match: a MAD of 12, written as a SAD over 256 pixels.
- L129 to L131: a block may be a candidate only if it matched well and has some texture. (The stricter test for the camera fit, texture of at least 100, is at [lines 69 to 73](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L69-L73).)

Step 3, grow regions through agreeing neighbours (a breadth-first search over the block grid):

[`src/main/java/codec/encoder/Segmenter.java` lines 238 to 245](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L238-L245)
```java
int[] nb = {cx > 0 ? i - 1 : -1, cx < cols - 1 ? i + 1 : -1, cy > 0 ? i - cols : -1, cy < rows - 1 ? i + cols : -1};
for (int j : nb) {
    // A neighbour joins only if its residual agrees with the block that reached it.
    if (j >= 0 && cand[j] && !seen[j] && consistent(rx, ry, i, j, c, cosMax)) {
        seen[j] = true;
        queue[tail++] = j;
    }
}
```
- L238: the 4 neighbours (left, right, up, down), or -1 at the frame edge.
- L239: look at each one.
- L241: it joins only if it is a candidate, not yet in a region, and its leftover motion agrees with the block that reached it.
- L242 to L243: mark it and queue it, so its own neighbours are checked next.

[`src/main/java/codec/encoder/Segmenter.java` lines 309 to 319](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L309-L319)
```java
double dx = rx[i] - rx[j];
double dy = ry[i] - ry[j];
if (dx * dx + dy * dy <= c.consPx() * c.consPx()) {
    return true;
}
double mi = Math.hypot(rx[i], ry[i]);
double mj = Math.hypot(rx[j], ry[j]);
if (mi < c.consMinMag() || mj < c.consMinMag()) {
    return false;
}
return (rx[i] * rx[j] + ry[i] * ry[j]) / (mi * mj) >= cosMax;
```
- L309 to L313: two leftover motions within 2 px of each other agree.
- L314 to L315: otherwise compare their lengths.
- L316 to L318: short ones (under 4 px) that differ do not agree.
- L319: long ones agree if they point within 30 degrees of each other.

Step 4, drop specks and fill holes:

[`src/main/java/codec/encoder/Segmenter.java` lines 248 to 254](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L248-L254)
```java
if (tail >= minSize && spread(rx, ry, queue, tail) <= c.maxSpreadPx()) {
    kept++;
    byte label = (byte) Math.min(kept, 255);
    for (int k = 0; k < tail; k++) {
        out[queue[k]] = label;
    }
}
```
- L248: keep a region only if it has at least the minimum size (4 blocks and 0.2% of the frame, set at [line 204](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L204)) and its members' motions do not spread more than 3 px.
- L249 to L253: give every member the region's number.

[`src/main/java/codec/encoder/Segmenter.java` lines 363 to 367](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L363-L367)
```java
public static Labels fill(Labels in, SegConfig c) {
    int cols = in.cols();
    int rows = in.rows();
    byte[] id = vote(in.id(), cols, rows);
    fillHoles(id, cols, rows);
```
- L363 to L365: clean one frame's labels.
- L366: a block with 3 of its 4 neighbours in one region joins it.
- L367: holes enclosed by one region are filled.

Step 5, 2 of 3 frames:

[`src/main/java/codec/encoder/Segmenter.java` lines 506 to 510](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L506-L510)
```java
byte c = cur.id()[i];
byte p = prev == null ? c : prev.id()[shifted(cx, cy, curMv.dx()[i], curMv.dy()[i], cols, rows)];
byte n = next == null ? c : next.id()[shifted(cx, cy, -nextMv.dx()[i], -nextMv.dy()[i], cols, rows)];
int votes = (c != 0 ? 1 : 0) + (p != 0 ? 1 : 0) + (n != 0 ? 1 : 0);
out[i] = votes >= 2 ? (c != 0 ? c : p != 0 ? p : n) : 0;
```
- L506: this frame's label for the block.
- L507: the previous frame's label, read where the block came from (along its vector), not at the same grid square.
- L508: the next frame's label, read the same way.
- L509: count the votes.
- L510: foreground only if at least 2 of the 3 say so.

**Proof:** [`SegmenterGroupTest.consistencyRule`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L129-L138), [`SegmenterGroupTest.randomDirectionAliasPatchIsDropped`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L72-L89), [`SegmenterGroupTest.touchingPatchesMovingOppositeWaysBecomeTwoRegions`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L61-L69), [`SegmenterFillTest.enclosedHoleInsideOneRegionIsFilled`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterFillTest.java#L37-L52), [`SegmenterTemporalTest.singleFrameBlipIsRemovedAndOneFrameGapIsFilled`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterTemporalTest.java#L42-L52), [`SegmenterTemporalTest.neighboursAreReadThroughMotionNotAtTheSameGridPosition`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterTemporalTest.java#L55-L65).

- **Numbers:** final foreground share: SAL 1.07%, video2 7.25%, video1 2.66%, Stairs 1.57%. Naive rule on the same vectors: SAL 8.68%, video2 16.56%.
  - All from [RESULTS, Segmentation, first table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L11-L16). The naive rule (leftover over 3 px, groups of 4) is [`naive`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L106-L118).
  - Pictures: [`docs/img/naive_SAL.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/naive_SAL.jpg) against [`docs/img/p1_final_SAL.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p1_final_SAL.jpg); [`docs/img/naive_video2.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/naive_video2.jpg) against [`docs/img/p1_final_video2.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p1_final_video2.jpg).
- **Code:** `encoder/Segmenter.java` (region growing is a BFS over the block grid): [`grow`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L218-L257), with all thresholds in one line, [`SegConfig.DEFAULT`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L58).
- **If asked "why lean toward foreground?":** a missed person gets blurred, which viewers notice; extra foreground only costs bits. Proof: [design decisions, lean toward foreground](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L50-L53).
- **If asked "did you tune per clip?":** no, one set of thresholds for all four clips. Proof: the encoder always passes the single default, [EncoderMain lines 84 to 85](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/EncoderMain.java#L84-L85); [design decisions, tune on all four clips](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L80-L83).

**Show it live:** demo menu 9 makes naive and final pictures of video2 frame 100.

---
## E. DCT and quantization
- **Say:** "The DCT turns 64 pixels into 64 pattern weights and loses nothing. Dividing by 2^n and rounding is the only lossy step."

[`src/main/java/codec/common/Dct.java` lines 36 to 39](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Dct.java#L36-L39)
```java
double c = k == 0 ? Math.sqrt(1.0 / N) : Math.sqrt(2.0 / N);
for (int i = 0; i < N; i++) {
    t[k * N + i] = c * Math.cos((2 * i + 1) * k * Math.PI / (2.0 * N));
}
```
- L36: the scale factor: square root of 1/8 for the flat pattern (k = 0), square root of 2/8 for the others. This makes the transform orthonormal, so nothing is lost.
- L37 to L38: the k-th cosine pattern sampled at the 8 pixel positions: cos((2i + 1) k pi / 16), the class formula.
- L39: end.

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
- L53 to L54: for each of the 8 rows of the block.
- L55: for each of the 8 patterns.
- L56 to L59: multiply the row's pixels (shifted down by 128) by the pattern and add up.
- L60: store the weight. A second, identical pass down the columns (lines 64 to 72) finishes the 2D transform.

[`src/main/java/codec/common/Quant.java` lines 30 to 35](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L30-L35)
```java
public static short quantize(double c, int n) {
    double x = c / step(n);
    long q = (long) Math.floor(Math.abs(x) + 0.5);
    if (x < 0) {
        q = -q;
    }
```
- L30: quantize one coefficient with exponent n.
- L31: divide by the step 2^n.
- L32: round the size to the nearest whole number (a half goes up).
- L33 to L35: put the sign back, so negative values round away from zero exactly like positive ones.

**Proof that only quantization loses:** [`DctTest.forwardThenInverseReturnsInput`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DctTest.java#L59-L69) (DCT then inverse gives the input back, error under 1e-9); [`FrameEncoderTest.roundTripAtN0IsNearlyExact`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/FrameEncoderTest.java#L42-L53).

- **Worked example:** flat block of 200: subtract 128 → 72; DC = 64 x 72 / 8 = 576; the other 63 are 0.

[`src/test/java/codec/common/DctTest.java` lines 72 to 79](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DctTest.java#L72-L79)
```java
void flatBlockOf200HasDc576AndNoAc() {
    int[] b = new int[64];
    java.util.Arrays.fill(b, 200);
    double[] c = fwd(b);
    assertEquals(576.0, c[0], EPS); // 64 * (200 - 128) / 8
    for (int i = 1; i < 64; i++) {
        assertEquals(0.0, c[i], EPS);
    }
```
- L72: the test's name states the claim.
- L73 to L74: a block of 64 pixels, all 200.
- L75: forward DCT.
- L76: the first weight (DC) must be 576; the existing comment shows the sum.
- L77 to L79: every other weight must be 0.

- **Rounding:** half away from zero; rounding halves the average error compared with cutting off.

[`src/test/java/codec/common/QuantTest.java` lines 57 to 68](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L57-L68)
```java
void roundingHasAboutHalfTheErrorOfTruncation() {
    Random rnd = new Random(5);
    int n = 4;
    double round = 0;
    double trunc = 0;
    for (int t = 0; t < 20000; t++) {
        double c = (rnd.nextDouble() - 0.5) * 2048;
        round += Math.abs(Quant.dequantize(Quant.quantize(c, n), n) - c);
        trunc += Math.abs(((long) (c / 16)) * 16.0 - c);
    }
    double ratio = round / trunc;
    assertTrue(ratio > 0.45 && ratio < 0.55, "ratio " + ratio);
```
- L57: the test's name states the claim.
- L58 to L59: fixed random numbers, step 2^4 = 16.
- L60 to L61: running totals of the error for rounding and for cutting off.
- L62 to L63: 20,000 random coefficients between -1024 and 1024.
- L64: error after quantize then dequantize (rounding).
- L65: error if we simply cut off the fraction.
- L67 to L68: rounding's error must be between 0.45 and 0.55 of cutting off's: about half.

**Proof:** also [`QuantTest.halvesRoundAwayFromZeroSymmetrically`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L25-L36) and [`QuantTest.errorIsAtMostHalfAStepAndGrowsWithN`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L39-L54).

- **At n = 0:** only rounding is lost, 59 dB. Proof: video2 at (0,0) 59.47 dB [RESULTS, Compression, video2 (0,0) row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L48); SAL 58.97 dB [SAL (0,0) row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L53); the statement itself [text under the table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L59).
- **Code:** `common/Dct.java`, `common/Quant.java`: [`Dct.forward`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Dct.java#L51-L73), [`Quant.quantize` and `dequantize`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Quant.java#L29-L45).

**Show it live:** `./gradlew test --tests 'codec.common.DctTest.flatBlockOf200HasDc576AndNoAc'` and `./gradlew test --tests 'codec.common.QuantTest'`.

---

## F. The .cmp file
- **Say:** "Same content and order as the brief's text layout, but binary, with a 48-byte header so the decoder needs nothing else."

[`src/main/java/codec/common/CmpFormat.java` lines 17 to 27](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L17-L27)
```java
* Header, 48 bytes
*   0  4  magic "LYRC"            20 4  padded height        36 1  n1 (0..10)
*   4  2  version = 1             24 4  fps numerator        37 1  n2 (0..10)
*   6  2  flags                   28 4  fps denominator      38 2  reserved, written 0
*   8  4  true width              32 4  frame count *        40 8  footer offset *
*  12  4  true height                                        (* patched at close)
*  16  4  padded width
* flags: bit 0 = zlib payloads, bits 1..3 = mode (0 = baseline), all other bits 0.
* Per frame: int compressed length, int raw length, payload (zlib'd if bit 0).
* Baseline payload: every 8x8 block of the padded frame in scan line order, 385 bytes each:
*   1 byte block_type (0 background, 1 foreground), 64 R, 64 G, 64 B shorts, row-major.
```
- L17: the header is 48 bytes.
- L18 to L23: what each byte position holds: the magic word "LYRC", version, flags, true size, padded size, frame rate as a fraction, frame count, n1, n2, and where the frame table starts. Two columns of the table read side by side.
- L24: flags say whether frames are zipped and which mode (0 is the baseline).
- L25: each frame starts with its zipped and unzipped length.
- L26 to L27: each 8x8 block is 385 bytes: 1 type byte, then 64 R, 64 G, 64 B numbers.

[`src/main/java/codec/common/CmpFormat.java` lines 189 to 193](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L189-L193)
```java
ByteBuffer b = ByteBuffer.allocate(HEADER_BYTES);
b.putInt(MAGIC).putShort((short) VERSION).putShort((short) h.flags())
        .putInt(h.width()).putInt(h.height()).putInt(h.paddedW()).putInt(h.paddedH())
        .putInt(h.fpsNum()).putInt(h.fpsDen()).putInt(frameCount)
        .put((byte) h.n1()).put((byte) h.n2()).putShort((short) 0).putLong(footerOffset);
```
- L189: a 48-byte buffer.
- L190: magic word, version, flags.
- L191: true width and height, padded width and height.
- L192: frame rate numerator and denominator, frame count.
- L193: n1, n2, 2 spare bytes written as 0, and the position of the frame table.

- **Per block:** 1 type byte + 64 R + 64 G + 64 B values as 16-bit numbers = 385 bytes. Each frame zipped losslessly. A table at the end allows stepping back.

[`src/main/java/codec/common/CmpFormat.java` lines 54 to 56](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L54-L56)
```java
public static final int COEF_PER_BLOCK = 3 * 64;
/** Bytes per baseline block: 1 type byte + 192 shorts. */
public static final int BYTES_PER_BLOCK = 1 + COEF_PER_BLOCK * 2;
```
- L54: 3 x 64 = 192 numbers per block.
- L55: the existing comment.
- L56: 1 + 192 x 2 = 385 bytes.

[`src/main/java/codec/common/CmpFormat.java` lines 260 to 267](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L260-L267)
```java
byte[] stored = header.zlib() ? Zio.deflate(raw, 0, raw.length) : raw;
if (count == offsets.length) {
    offsets = java.util.Arrays.copyOf(offsets, count * 2);
}
offsets[count++] = pos;
out.write(ByteBuffer.allocate(FRAME_PREFIX).putInt(stored.length).putInt(raw.length).array());
out.write(stored);
pos += FRAME_PREFIX + stored.length;
```
- L260: zip the frame (lossless) if the zip flag is set.
- L261 to L263: grow the list of frame positions if needed.
- L264: remember where this frame starts: this list becomes the table at the end.
- L265: write the zipped and unzipped lengths.
- L266 to L267: write the frame and move on.

[`src/main/java/codec/common/CmpFormat.java` lines 280 to 285](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L280-L285)
```java
long footer = pos;
ByteBuffer f = ByteBuffer.allocate(count * 8);
for (int i = 0; i < count; i++) {
    f.putLong(offsets[i]);
}
out.write(f.array());
```
- L280: the table starts where the last frame ended.
- L281 to L284: write one 8-byte position per frame.
- L285: so the decoder can jump straight to any frame. (Lines 287 to 291 then fill the frame count and table position into the header.)

**Proof:** [`CmpFormatTest.headerIs48BytesWithPatchedCountsAndZeroReserved`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L78-L99), [`CmpFormatTest.blocksAreInScanLineOrder385BytesEach`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L123-L142), [`CmpFormatTest.threeFramesRoundTripIdenticallyWithAndWithoutZlib`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L102-L120), [`DecoderMainTest.cmpOnly`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecoderMainTest.java#L19-L24) (the decoder needs only the .cmp).

- **Why binary:** the text layout has no size or frame rate; SAL as text would exceed 15 GB. Proof: [design decisions, binary .cmp](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L60-L63) and [compression decision log, file format problem](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P2-compression.md?plain=1#L81).
- **Why bigger than the mp4:** no prediction between frames and no entropy coding in the baseline (the brief says not expected). Mode 2 adds prediction. Proof: SAL 424.7 MB against a 27.8 MB mp4, [RESULTS, Final check, SAL row and input sizes](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L172-L174); mode 2 is 207.3 MB on the same row.
- **Show it:** CmpDump prints any frame in the brief's text layout (demo menu 8). Proof: [`CmpDumpTest.printsTheBriefsTextLayout`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/tools/CmpDumpTest.java#L19-L48).
- **Sizes:** SAL 424.7 MB at (2,5), 1142.8 MB at (5,2). Background is about 99% of blocks, so it decides the size. Proof: [RESULTS, swap with real labels table and the text under it](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L65-L68); SAL foreground share 1.07% [block types table, SAL row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L77).

**Show it live:** demo menu 8, or `java -cp build/libs/layer-codec.jar codec.tools.CmpDump data/video2.cmp --frame 0 --blocks 3`.

---

## G. Decoder and player
- **Say:** "Four threads decode whole frames in parallel into numbered slots, and a clock shows frame i at start plus i over fps."

[`src/main/java/codec/decoder/DecodePipeline.java` lines 96 to 99](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L96-L99)
```java
public static int defaultWorkers() {
    int cores = Runtime.getRuntime().availableProcessors();
    return Math.max(2, Math.min(cores - 2, cores / 2));
}
```
- L96: how many decode workers by default.
- L97: count the cores (8 on the MacBook Air).
- L98: max(2, min(8 - 2, 8 / 2)) = 4, leaving cores free for the display.
- L99: end.

[`src/main/java/codec/decoder/DecodePipeline.java` lines 228 to 238](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L228-L238)
```java
private synchronized void publish(int k, int gen, DecodeCore.Decoded result, IOException error) {
    decodedCount++;
    if (gen != generation || k < base || closed) {
        return; // stale work from before a seek, or a frame the consumer already passed
    }
    if (error != null) {
        failed.put(k, error);
    } else {
        ready.put(k, result);
        peakBuffered = Math.max(peakBuffered, ready.size());
    }
```
- L228: a worker hands in frame k.
- L229: count it.
- L230 to L232: throw it away if the player has already moved past it.
- L233 to L234: a decode error is kept for that frame only.
- L236: the frame goes into the slot numbered k, so frames can finish out of order but are read in order.
- L237: track how many are buffered at most.
- L238: end of the else.

[`src/main/java/codec/decoder/DecodePipeline.java` lines 154 to 162](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L154-L162)
```java
while (!ready.containsKey(k)) {
    IOException e = failed.get(k);
    if (e != null) {
        throw new IOException("frame " + k + " failed to decode: " + e.getMessage(), e);
    }
    ensureOpen();
    wait();
}
return ready.get(k);
```
- L154: the player asks for exactly frame k and waits until slot k is filled.
- L155 to L158: if that frame failed, report it.
- L159 to L160: otherwise sleep until a worker fills a slot.
- L162: hand frame k over.

[`src/main/java/codec/common/Clock.java` lines 42 to 44](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Clock.java#L42-L44)
```java
public long dueNanos(int frameIndex) {
    return t0 + (frameIndex - i0) * 1_000_000_000L * fpsDen / fpsNum;
}
```
- L42: when frame i is due.
- L43: the start time plus (i minus the start frame) frame periods, with the frame rate kept as an exact fraction, so 29.97 fps never drifts.
- L44: end.

- **Numbers:** one HD frame on one core: 54 ms (budget 33.3 ms). 4 workers: 77 to 82 fps. 0 dropped frames, duration within 0.10% of the clip.
  - 54.1 ms and the 33.3 ms budget: [RESULTS, Decoder and playback, text under the speed table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L92).
  - 77 to 82 fps: 82.9 (Stairs) and 81.0 (SAL) [RESULTS, decode speed table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L89-L90); 81.5 and 77.2 in the final run [RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L171-L172).
  - 0 dropped and within 0.10%: [RESULTS, Final check, first bullet](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L176); full-length SAL played 14.58 s for a 14.57 s clip [SAL (2,5) row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L98).
- **Late frames:** dropped to hold the original rate and counted on screen.

[`src/main/java/codec/decoder/Player.java` lines 208 to 215](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/Player.java#L208-L215)
```java
long behind = (now.getAsLong() - t0) * periodDen / periodNum;
int target = (int) Math.min(frameCount - 1, Math.max(next, i0 + behind));
for (int d = next; d < target; d++) {
    if (!interrupted) {
        dropped[d] = true; // per-frame record: first pass only (trace, report windows)
    }
    droppedCount++;
}
```
- L208: how many whole frame periods have passed since the clock started.
- L209: the frame that should be on screen now.
- L210 to L215: every frame between the next one and that target is skipped and counted as dropped, so the video keeps its real speed instead of slowing down.

**Proof:** [`PlayerTest.slowDecodeDropsFramesButKeepsTheOriginalRate`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/PlayerTest.java#L99-L112), [`ClockTest.deadlinesComeFromIndexNotFromLastFrame`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ClockTest.java#L12-L19), [`ClockTest.ntscRationalRate`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ClockTest.java#L40-L45), [`DecodePipelineTest.everyFrameIdenticalToSerialDecode`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodePipelineTest.java#L72-L79), [`DecodePipelineTest.framesComeOutInOrderUnderRandomWorkerDelays`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodePipelineTest.java#L82-L93).

- **Step back:** last 30 frames cached, older ones re-decoded using the frame table.

[`src/main/java/codec/decoder/FrameCache.java` lines 75 to 83](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/FrameCache.java#L75-L83)
```java
public Entry get(int k) throws IOException, InterruptedException {
    Integer slot = slotOf.get(k);
    if (slot != null) {
        hits++;
        return slots[slot];
    }
    misses++;
    return insert(k, pipeline.get(k));
}
```
- L75: get frame k for the screen.
- L76 to L80: if it is one of the last 30 shown (the size is set at [line 30](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/FrameCache.java#L30)), return it straight away.
- L81 to L82: otherwise ask the decoder for it.

[`src/main/java/codec/decoder/DecodePipeline.java` lines 171 to 178](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L171-L178)
```java
private void restartAt(int k) {
    generation++;
    ready.clear();
    failed.clear();
    base = k;
    next = k;
    notifyAll();
}
```
- L171: going back further than the buffer restarts decoding at k.
- L172 to L174: forget the frames decoded for the old position.
- L175 to L176: start the workers at frame k; they read it directly through the frame table, not from the start of the file.
- L177: wake the workers.

**Proof:** [`FrameCacheTest.stepBackOneIsServedFromTheRing`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/FrameCacheTest.java#L57-L72), [`FrameCacheTest.stepBackFiftyFrom100CrossesTheCacheBoundaryCorrectly`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/FrameCacheTest.java#L75-L97), [`DecodePipelineTest.seekBackAndJumpAheadReturnTheRightImage`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodePipelineTest.java#L110-L120), [`PlayerTest.pauseStepAndStepBackMoveOneFrameAndStopTheClock`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/PlayerTest.java#L122-L139).

- **Overlay:** reads the type byte in the file; the decoder has no segmentation code.

[`src/main/java/codec/common/Display.java` lines 480 to 488](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/Display.java#L480-L488)
```java
int rowBlocks = (y >> 3) * blocksX;
for (int x = 0; x < w; x++) {
    int i = y * w + x;
    int p = src[i];
    if (types[rowBlocks + (x >> 3)] == 1) {
        int r = (((p >>> 16) & 0xFF) * (8 - TINT_EIGHTHS) + 255 * TINT_EIGHTHS) >> 3;
        int g = (((p >>> 8) & 0xFF) * (8 - TINT_EIGHTHS)) >> 3;
        int b = ((p & 0xFF) * (8 - TINT_EIGHTHS)) >> 3;
        p = (r << 16) | (g << 8) | b;
```
- L480: which row of 8x8 blocks this pixel row is in.
- L481 to L483: for each pixel.
- L484: look up its block's type byte from the file (`x >> 3` is x divided by 8).
- L485 to L488: if it is 1 (foreground), mix the pixel with red.

**Proof:** [`DisplayViewTest.overlayTintsOnlyForegroundBlocks`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DisplayViewTest.java#L118-L133), [`DecodeCoreTest.returnsTheBlockTypeMap`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L113-L118). The decoder package has no `Segmenter` or `MotionEstimator` import: `git grep -n "encoder" src/main/java/codec/decoder` finds nothing.

- **Code:** `decoder/DecodePipeline.java`, `decoder/Player.java`: [`workerLoop`](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecodePipeline.java#L196-L226), [the playback step](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/Player.java#L204-L232).

**Show it live:** demo menu 3 (play: space pause, right step, left step back), menu 4 (s side by side, z 1:1 zoom, d overlay), menu 7 (speed with 4 workers).

---

## H. Results
| Clip | Foreground | Background | .cmp | Encode | Dropped |
|---|---|---|---|---|---|
| video1 | 48.0 dB | 37.6 dB | 65 MB | 25 s | 0 |
| video2 | 47.8 dB | 34.0 dB | 85 MB | 19 s | 0 |
| Stairs | 48.1 dB | 35.2 dB | 291 MB | 85 s | 0 |
| SAL | 47.5 dB | 34.3 dB | 425 MB | 115 s | 0 |

**Proof, row by row:** [video1](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L169), [video2](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L170), [Stairs](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L171), [SAL](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L172) (RESULTS, Final check, baseline column); 0 dropped in every run [first bullet under the table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L176).

- Swap on SAL: (2,5) 47.5 / 34.3 dB → (5,2) 34.4 / 47.7 dB. Proof: [RESULTS, swap with real labels](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L65-L66); picture [`docs/img/p3r_SAL_swap_crop_x3.png`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p3r_SAL_swap_crop_x3.png) (original, (2,5), (5,2)).
- Worst case for the 10-minute limit: SAL (5,2), 130 s encode + real-time play. Proof: [RESULTS, Final check, time limit bullet](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L177).
- PSNR: closeness to the original in dB; above 40 looks near perfect; about 6 dB means half the error.

[`src/main/java/codec/tools/Psnr.java` lines 36 to 44](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/tools/Psnr.java#L36-L44)
```java
public static double psnr(long sse, long n) {
    if (n == 0) {
        return Double.NaN;
    }
    if (sse == 0) {
        return CAP;
    }
    return Math.min(CAP, 10 * Math.log10(255.0 * 255.0 * n / sse));
}
```
- L36: PSNR from the total squared error `sse` over `n` values.
- L37 to L39: no pixels: not a number.
- L40 to L42: identical frames: the fixed top value.
- L43: 10 x log10(255 squared / mean squared error). Halving the typical error divides the squared error by 4, and 10 x log10(4) is about 6 dB.

**Proof:** [`PsnrTest.knownErrorGivesKnownPsnr`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/tools/PsnrTest.java#L20-L30), [`PsnrTest.foregroundAndBackgroundAreSeparated`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/tools/PsnrTest.java#L33-L47).

- 234 automated tests, including a golden test proving the default output is byte-identical. Proof: [RESULTS, Final check, first line](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L165); [`GoldenBaselineTest.baselineFileIsByteIdentical`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/GoldenBaselineTest.java#L66-L74).

**Show it live:** `./gradlew build` (runs all 234 tests); demo menu 5 for the swap.

---
## I. Uneven bits and choosing n1, n2
- **Say:** "The background decides file size, the foreground decides what people notice. Keep n1 small, raise n2 until the background is acceptable."
- **Number:** video2 (2,6) vs (4,4): subject +9.2 dB, 41% fewer bytes. With n1 fixed at 2, the foreground stays at 47.7 dB while the file drops from 93.9 to 13.7 MB.

**Proof:** (2,6) against (4,4) [RESULTS, Uneven bits table, second row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L144); n1 fixed at 2 [first row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L143); why the background decides the size [text under the table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L147). Pictures: [`docs/img/rd_video2_even_vs_uneven.png`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/rd_video2_even_vs_uneven.png), [`docs/img/rd_video2_fixed_n1.png`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/rd_video2_fixed_n1.png), [`docs/img/sizes_4clips.png`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/sizes_4clips.png).

The rule itself is one line of the encoder (A1): the block type picks n1 or n2, [FrameEncoder line 89](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/FrameEncoder.java#L89). With about 99% of blocks in the background ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L68)), n2 sets the size.

**Show it live:** demo menu 5 plays SAL at (2,5) and then (5,2) next to the original.

---

## J. Extra credit
- **Mode 1, zigzag + run-length:** zeros bunch at the end of each block and are stored as a count. Identical pixels, 29 to 40% smaller, decodes faster. `./myencoder clip.mp4 2 5 --mode rle`.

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
- L65: no zeros counted yet.
- L66 to L67: read the 64 numbers in zigzag order (low frequencies first).
- L68 to L69: a zero only adds 1 to the count.
- L70 to L73: a nonzero value is written as (how many zeros came before it, the value in 2 bytes).
- L74: start counting again.
- L76: the zeros after the last nonzero value are never written; an end marker (line 77) closes the block.

**Proof:** identical pixels [`FrameDecodeTest.mode1DecodesToTheSamePixelsAsBaselineThroughThePipeline`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/FrameDecodeTest.java#L50-L67); [`RunLengthTest.zigzagIsTheJpegOrderAndVisitsEveryCoefficientOnce`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/RunLengthTest.java#L39-L50); [`RunLengthTest.allZeroChannelCostsOneByteInsteadOf128`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/RunLengthTest.java#L71-L75). 29 to 40% smaller: [RESULTS, Extra credit table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L119-L122). Decodes faster: mode 1 95.0 to 105.1 fps against baseline 77.2 to 81.5 on 1080p, [RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L171-L172).

- **Mode 2, motion compensation:** every second frame predicted from the previous decoded frame moved by the motion vectors; only the difference is stored. 36 to 51% smaller, within 0.3 dB.
  - Note: the earlier sheet said "within 0.24 dB". The final check shows a largest drop of 0.29 dB (Stairs foreground, 48.13 to 47.84): [RESULTS, Final check, Stairs row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L171). Say "within 0.3 dB".

[`src/main/java/codec/common/McCodec.java` lines 43 to 45](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/McCodec.java#L43-L45)
```java
public static boolean isIntra(int k) {
    return k % GOP == 0;
}
```
- L43: is frame k a full frame?
- L44: yes when k is a multiple of 2 (frames 0, 2, 4, ...); odd frames are predicted.
- L45: end.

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
- L113: the prediction for this 8x8 block: the previous decoded frame moved by its macroblock's vector (128 everywhere for a full frame).
- L114 to L117: the difference between the real pixels and the prediction, plus 128.
- L118: DCT of that difference (the existing comment notes the 128 comes off again here).
- L119 to L120: quantize it with n1 or n2, as in the baseline.
- L121: rebuild the block exactly as the decoder will.

**Proof:** 36 to 51% [RESULTS, Extra credit table](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L119-L122); [`McCodecTest.predictedFramesAreMuchSmallerThanIntraFrames`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L86-L97); [`McCodecTest.layersStillWorkInsideResiduals`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L113-L134).

- **Why groups of 2:** I measured 2 to 8; with 2^n rounding, small changes get lost on each predicted frame, so longer groups were both larger and worse.

**Proof:** [RESULTS, group length table and the text under it](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L126-L135) (2: 13.2 MB at 34.24 dB; 8: 14.2 MB at 33.12 dB); [`McCodecTest.groupLengthIsTwo`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L159-L162).

- **Why the encoder predicts from the decoded frame:** so encoder and decoder stay in sync and errors don't build up.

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
- L208: the one rebuild routine both the encoder and the decoder call.
- L209: multiply back by 2^n.
- L210: inverse DCT.
- L211 to L214: take off the 128, add the prediction, round and clamp to 0 to 255, and store it as the next reference frame.
- L215: end. Same function, same numbers in, same pixels out on both sides.

**Proof:** [`McCodecTest.encoderAndDecoderReferencesStayBitIdenticalOverSeveralGroups`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L67-L83), [`McCodecTest.atN0EveryFrameIsNearlyExactSoNothingDrifts`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L100-L110). Both modes are off by default and the baseline bytes are pinned: [`GoldenBaselineTest.baselineFileIsByteIdentical`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/GoldenBaselineTest.java#L66-L74).

**Show it live:** demo menu 0 encodes all three modes, menu 6 prints the sizes and plays mode 1 and mode 2. By hand: `./myencoder data/video2_rle.mp4 2 5 --mode rle` and `java -cp build/libs/layer-codec.jar codec.tools.McEncode data/video2.mp4 2 5 data/video2_mc.cmp`, then `./mydecoder` on either file.

---

## K. Limits (say them before he finds them)
- **Slow distant walker, Stairs:** moves about 2 px against the camera, too close to the camera model's error; missed in 74 of 345 analysed frames, so he gets the background step.
  - Note: the earlier sheet said "74 of 346". Stairs has 346 frames, but frame 0 copies frame 1, so 345 are analysed: [RESULTS, Segmentation, Stairs row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L15).
  - The camera model's error on Stairs is 0.72 px on average: [RESULTS, camera table, Stairs row](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L37). About 2 px and the dark, flat jacket taking the camera's vector: [report draft, limits](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L164) and [design decisions, smoothness penalty cost](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L28).
  - What I tried (adding up slow motion over several frames) and why it was taken out: [segmentation decision log](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L300-L312).
- **Parallax, video2:** near fence slides faster than the far background. A filter cut video2's foreground from 6.95% to 4.15% (build env), but it also erased a real person walking against the camera's direction on video1, so it is off.
  - Note: the earlier sheet said "7.25% to 4.29%" and "a skateboarder". The measured filter numbers are 6.95% to 4.15% in the build env: [RESULTS, Segmentation, last paragraph](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L40) and [design decisions, lean toward foreground](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L52). The person it deleted was walking against the camera on video1: [segmentation decision log, parallax option 2](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L291). The skateboarder was erased by a different rejected setting (looser camera test plus 8-block minimum): [same log, tuning](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L278). 7.25% is the Mac figure with the filter off (D above).

[`src/main/java/codec/encoder/Segmenter.java` lines 294 to 297](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L294-L297)
```java
cam.predict(sx / k, sy / k, v);
double cm = Math.hypot(v[0], v[1]);
double rm = Math.hypot(mx, my);
if (cm >= c.parallaxMinCam() && rm > 0 && (mx * v[0] + my * v[1]) / (cm * rm) >= cosMax) {
```
- L294: the camera's motion at the region's centre.
- L295 to L296: its length, and the length of the region's typical leftover motion.
- L297: if the camera moves at least 4 px and the leftover points the same way (within the set angle), the region is treated as near background sliding past, and lines 298 to 300 erase it. The default angle is 0 ([line 58](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L58)), and the filter only runs when the angle is above 0 ([lines 207 to 209](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L207-L209)), so by default it never runs.

  **Proof:** [`SegmenterParallaxTest.offByDefault`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterParallaxTest.java#L44-L47), [`SegmenterParallaxTest.regionSlidingFurtherWithTheCameraIsDroppedWhenOn`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterParallaxTest.java#L50-L53), [`SegmenterParallaxTest.regionMovingAgainstTheFlowIsKept`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterParallaxTest.java#L56-L59). Pictures: [`docs/img/p1_parallax_video2_off.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p1_parallax_video2_off.jpg) against [`docs/img/p1_parallax_video2_on.jpg`](https://github.com/dhruvinusc/layer-codec/blob/main/docs/img/p1_parallax_video2_on.jpg).
- **Head-on motion (field clip):** an object driving at the camera grows instead of sliding; block matching misses it. Proof: [report draft, field clips, honest misses](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L136).
- **Flat colours:** black clothing against black has no texture to match. Proof: [report draft](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L137); the texture test that rejects such blocks is [Segmenter lines 129 to 131](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L129-L131) and [`SegmenterReliabilityTest.flatBlockIsUnreliableTexturedGoodMatchIsReliable`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterReliabilityTest.java#L32-L43).
- **Uncovered background:** the wall that appears behind a moving person has no match in the previous frame and can look like motion. Proof: [report draft, limits](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L166) (not measured separately).

**Show it live:** demo menu 4 on Stairs (`./mydecoder data/Stairs.cmp data/Stairs.mp4`, press d) shows the walker without the overlay in the early frames.

---

## L. Field clips (my own videos)
- Five phone clips, 1080x1920: cars still, cars both ways, shoppers, scooter followed, scooter fast. All played with 0 dropped frames, within 0.17% of clip length; encode 40 to 149 s.

  **Proof:** [RESULTS, Field clips table and the text under it](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L153-L161).
- Found well: sideways cars, the scooter even while panning, 29.97 fps kept exactly. Missed: head-on car, black shirt on black baskets, two people walking together merged, near poles while panning.

  **Proof:** found well and missed [report draft, field clips](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L133-L139); 29.97 fps kept because the header stores the rate as a fraction [RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L161), see the clock in G and [`ClockTest.ntscRationalRate`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ClockTest.java#L40-L45).

---

## M. Process and tools
- AI assistance was used for planning, code review and drafting documents; every choice was measured and written down, and I can explain all of it. Proof that choices were written down: [design decisions](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L1-L83) and the day-by-day log in [docs/history/decision-log](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md).
- Thresholds were chosen once for all four clips together. Proof: [design decisions, tune on all four clips](https://github.com/dhruvinusc/layer-codec/blob/main/docs/DECISIONS.md?plain=1#L80-L83); one default record [Segmenter line 58](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/encoder/Segmenter.java#L58).
- The lab tested ideas without touching the graded code. One idea (warping the background by the camera model) failed a pass bar I set before measuring, so I dropped it. Proof: 21% better on SAL but 16% to 117% worse on the other three clips, [report draft, one idea that did not work](https://github.com/dhruvinusc/layer-codec/blob/main/docs/final_report_draft.md?plain=1#L168).

---

## N. Demo recovery
| Problem | Fix |
|---|---|
| Stutter at start | It's the first run after a build; replay it (warm-up done) |
| "not a .cmp file" | Wrong argument; give the .cmp, not the .mp4 |
| FFmpeg not found | `conda activate base` |
| s does nothing | Give the original mp4 as the second argument |
| Anything else | Play the backup recording and keep talking |

**Where each comes from:**
- Stutter: demo menu 1 is the warm-up (`./mydecoder data/video2.cmp --bench`), [demo debug sheet, first row](https://github.com/dhruvinusc/layer-codec/blob/main/demo/DEBUG.md?plain=1#L5).
- "not a .cmp file": the decoder checks the magic word first.

[`src/main/java/codec/common/CmpFormat.java` lines 199 to 202](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/CmpFormat.java#L199-L202)
```java
int magic = b.getInt();
if (magic != MAGIC) {
    throw new CmpException(String.format("not a .cmp file (magic 0x%08x, expected LYRC)", magic));
}
```
- L199: read the first 4 bytes.
- L200 to L201: if they are not "LYRC", stop with this exact message.
- L202: end.

  Test: [`DecoderMainErrorsTest.anMp4OrOtherFileGivenAsTheCmpExits1`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecoderMainErrorsTest.java#L74-L79). Fix line: [demo debug sheet](https://github.com/dhruvinusc/layer-codec/blob/main/demo/DEBUG.md?plain=1#L8).
- FFmpeg not found: the menu checks it at [demo.sh line 25](https://github.com/dhruvinusc/layer-codec/blob/main/demo/demo.sh#L25); fix [demo debug sheet](https://github.com/dhruvinusc/layer-codec/blob/main/demo/DEBUG.md?plain=1#L9).
- s does nothing: the player needs the original as the second argument, [DecoderMain usage text](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/decoder/DecoderMain.java#L33-L35); [demo debug sheet](https://github.com/dhruvinusc/layer-codec/blob/main/demo/DEBUG.md?plain=1#L12).

---

## O. Two more weeks?
- Sum leftover motion over several frames to catch slow movers. (Tried once in a simple form; it found almost nothing and added false patches: [segmentation decision log](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L300-L312). The next version would also fix the search so flat objects keep their own vector, same log line 307.)
- A camera model that understands depth, to handle parallax. (Listed as the right fix but out of scope: [segmentation decision log, parallax option 3](https://github.com/dhruvinusc/layer-codec/blob/main/docs/history/decision-log/P1-segmentation.md?plain=1#L292).)
- A real entropy coder after run-length, for files closer to an mp4. (Mode 1 already puts the zeros together, [RunLength lines 65 to 77](https://github.com/dhruvinusc/layer-codec/blob/main/src/main/java/codec/common/RunLength.java#L65-L77); the gap today is SAL 207.3 MB in mode 2 against a 27.8 MB mp4, [RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L172-L174).)
