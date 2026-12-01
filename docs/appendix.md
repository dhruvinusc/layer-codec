# Technical appendix: Two-Layer Video Codec

Dhruvin Jhaveri, CSCI 576. This appendix backs the short report with full numbers, the requirement checklist, the automated tests and the extra experiments. Every number comes from [docs/RESULTS.md](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md), measured on a MacBook Air (Apple Silicon, 8 cores, Java 21, FFmpeg 7.1) unless marked "build env" (a Linux build machine, used only for sizes, counts and label checks that do not depend on the machine).

## Contents
- [A. Results](#a-results)
- [B. Requirements checklist](#b-requirements-checklist)
- [C. Tests](#c-tests)
- [D. Additional experiments](#d-additional-experiments)

## A. Results

All four course clips, encoded at (n1, n2) = (2, 5) in each of the three modes. PSNR is the mean over frames; foreground and background are measured separately using each block's stored type.

| Clip | Mode | File size | Foreground | Background | Encode | Decode speed |
|---|---|---:|---:|---:|---:|---:|
| video1 | Baseline | 65.0 MB | 48.01 dB | 37.62 dB | 25 s | 323 fps |
| video1 | Run-length | 38.7 MB | same as baseline | same as baseline | 25 s | 548 fps |
| video1 | Motion-compensated | 32.4 MB | 47.77 dB | 37.39 dB | 21 s | 448 fps |
| video2 | Baseline | 85.4 MB | 47.79 dB | 33.98 dB | 19 s | 395 fps |
| video2 | Run-length | 60.9 MB | same as baseline | same as baseline | 19 s | 495 fps |
| video2 | Motion-compensated | 54.5 MB | 47.56 dB | 33.75 dB | 16 s | 408 fps |
| Stairs | Baseline | 291.0 MB | 48.13 dB | 35.24 dB | 85 s | 81.5 fps |
| Stairs | Run-length | 193.9 MB | same as baseline | same as baseline | 86 s | 105.1 fps |
| Stairs | Motion-compensated | 151.1 MB | 47.84 dB | 35.04 dB | 75 s | 87.9 fps |
| SAL | Baseline | 424.7 MB | 47.52 dB | 34.34 dB | 115 s | 77.2 fps |
| SAL | Run-length | 269.0 MB | same as baseline | same as baseline | 113 s | 95.0 fps |
| SAL | Motion-compensated | 207.3 MB | 47.31 dB | 34.20 dB | 112 s | 78.9 fps |

Source: [RESULTS, Final check](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L163-L178). Run-length files decode to exactly the same pixels as the baseline. Motion-compensated files stay within 0.3 dB of the baseline on every clip and layer; the largest drop is Stairs foreground, 0.29 dB. All 12 files played with 0 dropped frames and within 0.10% of the clip length. The input mp4s are 3.6, 2.7, 21.9 and 27.8 MB.

**Swapping n1 and n2 on SAL.** The cleaner layer follows the smaller exponent. The (5,2) file is larger because about 99% of SAL's blocks are background and now get the fine step.

| SAL | File size | Foreground | Background | Encode |
|---|---:|---:|---:|---:|
| (2,5) | 424.7 MB | 47.52 dB | 34.34 dB | 115 s |
| (5,2) | 1142.8 MB | 34.40 dB | 47.72 dB | 130 s |

Source: [RESULTS, Compression](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L61-L68).

![SAL, 3x crop. Left: original. Middle: (2,5), the walker sharp and the wall blocky. Right: (5,2), the reverse.](img/p3r_SAL_swap_crop_x3.png)

**The 10-minute limit.** The worst case is SAL at (5,2): 130 s to encode, then real-time playback (14.58 s for the 14.57 s clip), well under 10 minutes ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L177)).

## B. Requirements checklist

Each requirement from the project brief, whether it is met, and the proof. Test names link to the test in the repository.

| Requirement | Met | Proof |
|----------------|--|------------------------------|
| `myencoder input_video.mp4 n1 n2` writes `input_video.cmp` | Yes | [`EncoderEndToEndTest.encodesEveryFrameWithTheHeaderTheDecoderNeeds`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/EncoderEndToEndTest.java#L37-L53); all 4 clips encoded (section A) |
| n1 is the foreground exponent, n2 the background exponent | Yes | [`DecodeCoreTest.blockTypeChoosesTheExponent`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L99-L110); SAL swap (section A) |
| `mydecoder input_video.cmp` decodes and plays | Yes | [`DecodePipelineTest.everyFrameIdenticalToSerialDecode`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodePipelineTest.java#L72-L79); 12 files played (section A) |
| The decoder needs only the .cmp | Yes | The header holds size, padded size, frame rate, frame count, n1 and n2: [`CmpFormatTest.headerIs48BytesWithPatchedCountsAndZeroReserved`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L78-L99), [`DecoderMainTest.cmpOnly`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecoderMainTest.java#L19-L24) |
| Frame 0 is an I frame | Yes | Every baseline frame is coded on its own; frame 0 reuses frame 1's labels: [`SegmenterTemporalTest.runEmitsOneLabelSetPerFrameFrameZeroCopiesFrameOneAndIsDeterministic`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterTemporalTest.java#L68-L79) |
| Later frames split into 16x16 macroblocks | Yes | [`MotionEstimatorTest.recoversKnownShiftsIncludingNegative`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/MotionEstimatorTest.java#L65-L70); 1080 padded to 1088: [`PadTest.hd1080PadsBottomRowsByReplication`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/PadTest.java#L31-L42) |
| One motion vector per macroblock, against the previous frame | Yes | [`MotionEstimatorTest.matchesTextbookOracleOnMixedContent`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/MotionEstimatorTest.java#L161-L191), [`HierarchicalSearchTest.recovers30PixelShiftThatFullSearch16Cannot`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/HierarchicalSearchTest.java#L76-L78) |
| Block matching by MAD, brute force or a fast search | Yes | Exact search kept as the reference, fast 3-level search by default; they agree within 1 px on 89.9% to 95.9% of textured blocks ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L20-L29)) |
| Search on one component (Y preferred) | Yes | Search runs on brightness only: [`ColorConvTest.knownValues`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ColorConvTest.java#L19-L25) |
| Background is zero motion or the camera's motion | Yes | Camera motion fitted as a homography, which includes the brief's single constant vector: [`GlobalMotionTest.homographyWithThirtyPercentOutliersRecoveredWithinHalfPixel`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/GlobalMotionTest.java#L71-L78), [`SegmenterCameraTest.blockThatMovesWithTheCameraIsExplainedEvenIfItsOwnVectorIsWrong`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterCameraTest.java#L36-L44) |
| Foreground regions are contiguous and consistent in direction | Yes | [`SegmenterGroupTest.consistencyRule`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L129-L138), [`SegmenterGroupTest.randomDirectionAliasPatchIsDropped`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L72-L89); on the same vectors SAL falls from 8.68% to 1.07% foreground ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L11-L16)) |
| Several independently moving regions | Yes | [`SegmenterGroupTest.touchingPatchesMovingOppositeWaysBecomeTwoRegions`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterGroupTest.java#L61-L69) |
| Labels from motion only, not content | Yes | Inputs are motion vectors, match errors and the camera model. Texture only decides whether a vector is trusted; no colour, shape or object detection. |
| Every macroblock of every frame is labelled | Yes | [`SegmenterTemporalTest.runStatsCoverEveryFrame`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterTemporalTest.java#L82-L95), [`LabelsIOTest.roundTripRandomAccessAndUnsignedIds`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/LabelsIOTest.java#L41-L51) |
| Visual demarcation of foreground and background | Yes | [`VizSegTest.backgroundTintIsGreenAndForegroundRed`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/tools/VizSegTest.java#L19-L30); images in section D |
| 8x8 blocks inherit their 16x16 macroblock's label | Yes | [`CmpFormatTest.blockTypeOf8x8IsItsMacroblockLabel`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L145-L152); 0 mismatches over 34.1 million blocks in the real files ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L70-L79)) |
| 8x8 DCT on R, G and B | Yes | [`DctTest.matchesTextbookOracleOnRandomBlocks`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DctTest.java#L50-L56), [`FrameEncoderTest.roundTripAtN0IsNearlyExact`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/FrameEncoderTest.java#L42-L53); 59 dB at n = 0 ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L48-L59)) |
| Uniform quantization, every step 2^n | Yes | [`QuantTest.errorIsAtMostHalfAStepAndGrowsWithN`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L39-L54), [`QuantTest.halvesRoundAwayFromZeroSymmetrically`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/QuantTest.java#L25-L36) |
| Blocks written in scan line order | Yes | [`CmpFormatTest.blocksAreInScanLineOrder385BytesEach`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L123-L142) |
| File holds n1, n2, then per block its type and 64 coefficients for each of 3 channels | Yes | [`CmpFormatTest.threeFramesRoundTripIdenticallyWithAndWithoutZlib`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L102-L120); the brief's text layout for any frame: [`CmpDumpTest.printsTheBriefsTextLayout`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/tools/CmpDumpTest.java#L19-L48) |
| Baseline without zigzag or entropy coding is acceptable | Yes | Coefficients stored row by row; zlib is lossless packing only ([`ZioTest.quantizedCoefficientsCompressWell`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ZioTest.java#L34-L61)); default file bytes pinned by [`GoldenBaselineTest.baselineFileIsByteIdentical`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/GoldenBaselineTest.java#L66-L74) |
| Decoder parses n1, n2, block types and coefficients | Yes | [`CmpFormatTest.ruleMagicRejected`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/CmpFormatTest.java#L165-L168) and the other file-rule tests; [`DecodeCoreTest.returnsTheBlockTypeMap`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L113-L118) |
| Decoder dequantizes each block with n1 or n2 by its type | Yes | [`DecodeCoreTest.storedThreeRebuildsAs12InForegroundAnd96InBackground`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L83-L96) |
| Inverse DCT, rebuild, display | Yes | [`DecodeCoreTest.nZeroRoundTripIsNearlyExactAndCropped`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/DecodeCoreTest.java#L73-L80), [`DctTest.zeroSkipInverseIsBitIdenticalToPlainInverse`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DctTest.java#L146-L163) |
| Plays at the original frame rate | Yes | [`PlayerTest.slowDecodeDropsFramesButKeepsTheOriginalRate`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/PlayerTest.java#L99-L112), [`ClockTest.ntscRationalRate`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/ClockTest.java#L40-L45); all 12 files within 0.10% of the clip length |
| Foreground cleaner when n1 < n2, reversed when swapped | Yes | SAL swap (section A) |
| Own display code for input and output | Yes | Own bilinear scaler: [`DisplayScalerTest.halvingAveragesNeighbours`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DisplayScalerTest.java#L44-L53); Java's built-in scaling made SAL 100% late, the own scaler 0.5% ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L103-L109)) |
| Play, pause, step frame by frame | Yes | [`PlayerTest.pauseStepAndStepBackMoveOneFrameAndStopTheClock`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/PlayerTest.java#L122-L139), [`FrameCacheTest.stepBackFiftyFrom100CrossesTheCacheBoundaryCorrectly`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/decoder/FrameCacheTest.java#L75-L97) |
| Output can be compared with the original | Yes | Side by side, 1:1 zoom and foreground overlay: [`DisplayViewTest.sideBySidePutsDecodedLeftAndOriginalRight`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DisplayViewTest.java#L39-L52), [`DisplayViewTest.zoomedSideBySideShowsTheSameRegionInBothHalves`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/DisplayViewTest.java#L98-L115) |
| Encode plus decode within 10 minutes | Yes | Worst case SAL (5,2): 130 s encode plus real-time playback (section A) |
| Extra credit: motion-compensated prediction | Yes | [`McCodecTest.encoderAndDecoderReferencesStayBitIdenticalOverSeveralGroups`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/McCodecTest.java#L67-L83); 36% to 51% smaller (section A) |
| Extra credit: better coefficient order (zigzag) | Yes | [`RunLengthTest.zigzagIsTheJpegOrderAndVisitsEveryCoefficientOnce`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/common/RunLengthTest.java#L39-L50); 29% to 40% smaller with identical pixels (section A) |

## C. Tests

The 234 JUnit tests, grouped by what they check. Run them all with `./gradlew build`, or one with `./gradlew test --tests 'codec.common.DctTest'`.

| Area | Tests | What they check |
|--------|--:|------------------------|
| Motion search | 12 | Exact and fast search recover known shifts, stay inside the frame, break ties the same way, and reach 30 px |
| Camera motion | 9 | The homography fit survives 30% junk vectors, falls back to affine and a single shift, and gives the same model every run |
| Segmentation | 35 | Trust test, leftover motion, region growing and the consistency rule, hole filling, the 2 of 3 frame vote, the parallax filter (off by default), label files |
| Encoder command line | 9 | Arguments are checked, the output name is derived, every frame is written, the run-length mode flag is optional |
| Colour, padding and video reading | 16 | Brightness formula, edge padding to 16, rotation of phone videos from either FFmpeg version |
| DCT and quantization | 21 | The DCT matches the textbook formula and is lossless, a flat block of 200 gives 576, rounding has half the error of cutting off, frames round-trip at n = 0 |
| .cmp file | 25 | The 48-byte header, 385-byte blocks in scan line order, zlib packing, every malformed file rejected with a clear message, default output pinned byte for byte |
| Extra credit codecs | 11 | Zigzag order and run-length are lossless, encoder and decoder references stay identical in motion-compensated mode, groups of 2 |
| Decoder | 52 | Parallel decoding equals serial, frames come out in order, seeking and step back, bounded memory, clear errors for bad files, the original video read alongside |
| Player and display | 29 | Steady clock and the exact 29.97 fps rate, late frames dropped to keep the rate, pause and step, side by side, 1:1 zoom, the foreground overlay, own scaler |
| Tools | 15 | PSNR, the brief's text layout dump, segmentation pictures, re-coding and the motion-compensated encoder |
| **Total** | **234** | |

Source: the test files under [src/test/java/codec](https://github.com/dhruvinusc/layer-codec/tree/main/src/test/java/codec).

## D. Additional experiments

Work beyond the brief, to test the codec on new material and to check the design choices.

### Five clips I filmed

Five phone clips (1080x1920 portrait), run through the final code with default settings. They are extra tests, not part of the official results ([RESULTS, Field clips](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L149-L161)).

| Clip | Scene | Frames | Frame rate |
|---|---|---:|---:|
| cars_still | traffic, camera still | 192 | 30 |
| cars_both_ways | traffic in both directions, camera still | 269 | 30 |
| shoppers | many people indoors | 617 | 30 |
| scooter_followed | scooter rider, camera follows | 541 | 29.97 |
| scooter_fast | fast scooter rider | 164 | 30 |

All five played with 0 dropped frames and within 0.17% of the clip length; encoding took 40 to 149 s per clip. The 29.97 fps clip kept its exact rate because the header stores the rate as a fraction.

- **Found well:** cars crossing sideways, and the scooter rider even while the camera pans to follow him.
- **Missed:** a car driving straight at the camera (it grows instead of sliding, so its blocks barely move sideways); a black shirt against black baskets (no texture, so its vectors are not trusted, and only the outline is found); two people walking side by side merge into one region; poles close to the camera while panning (parallax).

![Foreground overlays on my own clips. The scooter frame also shows the parallax effect on the near light pole and banner.](img/field_clips_overlays.jpg)

### Uneven bits: (2,6) against (4,4)

Measured after the code was final, with tools that call the same encoder classes.

| Test | Result |
|---|---|
| video2, (2,6) against (4,4) | the subject gets 9.2 dB more quality for 41% fewer bytes |
| video2, n1 fixed at 2, n2 raised | the foreground stays at 47.7 dB while the file falls from 93.9 to 13.7 MB |
| SAL at a 100 Mbps budget | the same foreground in every mode; background 23.2 dB in the baseline, 30.1 dB in motion-compensated mode |

Source: [RESULTS, Uneven bits](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L137-L147). The background is nearly all of the blocks, so n2 sets the file size and n1 sets the subject's quality.

![video2: even against uneven settings.](img/rd_video2_even_vs_uneven.png)

![File size of the three modes on the four clips.](img/sizes_4clips.png)

### Parallax filter: off against on

On video2 the camera runs beside the joggers, so the fence and trees close to the camera slide past faster than the far background, and one camera model marks them as moving. I built a filter that drops regions moving along the camera's own flow. It would cut video2's foreground from 6.95% to 4.15% (build env, [RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L40)), but it also erased a real person walking against the camera on video1. A blurred person is the worse mistake, so the filter is off by default ([`SegmenterParallaxTest.offByDefault`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterParallaxTest.java#L44-L47), [`SegmenterParallaxTest.regionMovingAgainstTheFlowIsKept`](https://github.com/dhruvinusc/layer-codec/blob/main/src/test/java/codec/encoder/SegmenterParallaxTest.java#L56-L59)).

![video2, same frames. Top: filter off, the near fence is marked as moving. Bottom: filter on, the fence is gone.](img/parallax_video2_off_on.jpg)

### Predicting the background from the camera model: rejected before building

For the motion-compensated mode I considered predicting the whole background from the single camera model instead of one vector per block. I set a pass bar before measuring and then measured the prediction error: 21% better on SAL, but 16% to 117% worse on the other three clips, which have depth. It failed the bar, so I did not build it.

### The slow, distant walker on Stairs: attempts that did not work

On Stairs, 74 of 345 analysed frames have no foreground ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L15)), mostly at the start while the walker is far away. He moves about 2 px per frame against the camera, close to the camera model's average error of 0.72 px on Stairs ([RESULTS](https://github.com/dhruvinusc/layer-codec/blob/main/docs/RESULTS.md?plain=1#L37)) and to the whole-pixel precision of block matching.

| Attempt | Result |
|---|---|
| Lower the motion threshold to 1.5 px | still found none of him; video2 false foreground rose by up to 3 points |
| Make the camera test exact | recovered about a quarter of him; video2 false foreground nearly doubled on a test frame (6.5% to 12.1%) |
| Scale the threshold to each frame's camera error | still missed him |
| Add up leftover motion over several frames | video2 false foreground rose from 6.95% to between 7.6% and 9.8%; Stairs gained at most 6 frames with foreground |

Why none worked: his dark, flat jacket has little texture, and the motion search's smoothness rule gives most of his blocks the camera's vector, so there is little motion to find or add up. 2 px is barely above the measurement noise, so any rule that catches him also catches noise everywhere else. I kept the default and documented the miss. The full reasoning is in the [decision log](https://github.com/dhruvinusc/layer-codec/blob/working-notes/docs/history/decision-log/P1-segmentation.md) on the `working-notes` branch.
