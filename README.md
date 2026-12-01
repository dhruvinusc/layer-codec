# CSCI 576 Project: Two-Layer Video Codec

## What it is
I built a two-layer video codec that separates moving objects from the background using motion alone. It keeps the foreground sharp using a quantization step of 2^n1, while compressing the background more heavily using 2^n2. This lets me control the quality of the moving objects and the background independently.

## Requirements
- Java 21
- FFmpeg (used only to read frames from the input MP4)

Mac:
```bash
brew install --cask temurin@21
brew install ffmpeg
```
Windows: install Java 21 and FFmpeg, then use the .bat launchers shown below.

## Run it
```bash
git clone https://github.com/dhruvinusc/layer-codec.git
cd layer-codec
./gradlew build
```
Use any MP4. The four course clips are not included because of their size; put them in any folder and pass the path.

Encode a video (writes video.cmp next to the input):
```bash
./myencoder video.mp4 2 5
```
Play it at its original frame rate:
```bash
./mydecoder video.cmp
```
Compare side by side with the original:
```bash
./mydecoder video.cmp video.mp4
```
On Windows:
```
gradlew.bat build
myencoder.bat video.mp4 2 5
mydecoder.bat video.cmp video.mp4
```

Player controls:

| Key | Action |
|---|---|
| Space | Pause / play |
| Right / Left | Step forward / back one frame |
| s | Side-by-side view |
| z | 1:1 zoom (drag to pan) |
| d | Show foreground blocks |
| q | Quit |

## What you should see
With settings (2,5), the moving person stays sharp while the background looks more blocky. Swapping to (5,2) reverses this.
On the SAL clip, the foreground measures 47.5 dB and the background 34.3 dB at (2,5). With the settings reversed, the foreground measures 34.4 dB and the background 47.7 dB.

## How it works
- I calculate a motion vector for each 16x16 block using brightness.
- I estimate the camera's motion for every frame and subtract it from the block motion. All the test clips have a moving camera.
- Blocks that move differently from the camera, and move together, are classified as foreground.
- I apply an 8x8 DCT separately to the R, G and B channels, then divide the coefficients by 2^n and round them. This is the only lossy step.
- The .cmp file follows the block layout in the project brief, with a small header storing the video size, frame rate, frame count, n1 and n2.

## Results
Settings n1 = 2, n2 = 5.

| Clip | Foreground | Background | File size | Encode time |
|---|---:|---:|---:|---:|
| video1 | 48.0 dB | 37.6 dB | 65 MB | 25 s |
| video2 | 47.8 dB | 34.0 dB | 85 MB | 19 s |
| Stairs | 48.1 dB | 35.2 dB | 291 MB | 85 s |
| SAL | 47.5 dB | 34.3 dB | 425 MB | 115 s |

All clips play with 0 dropped frames. The project has 234 passing automated tests.

## Extra credit
- Zigzag scanning and run-length coding: stores the quantized coefficients more efficiently by counting runs of zeros. Files are 29 to 40% smaller with identical pictures.
  ```bash
  ./myencoder video.mp4 2 5 --mode rle
  ```
- Motion-compensated coding: predicts every second frame from the previous decoded frame using the motion vectors, and stores only the difference. Files are 36 to 51% smaller, with quality within 0.3 dB.
  ```bash
  java -cp build/libs/layer-codec.jar codec.tools.McEncode video.mp4 2 5
  ```
Both extra-credit files play with the same ./mydecoder.

## Known limits
- On Stairs, a very slow person walking in the distance is missed in 74 of 345 frames.
- On video2, a nearby fence sometimes appears to be moving because of parallax (near objects slide past faster than far ones).

## Where things are
```text
src/main/java/codec/   encoder, decoder, common, tools
src/test/              automated tests
docs/report.pdf        short report
docs/appendix.md       full results, requirement checklist, tests, extra experiments
```

## AI assistance
I used AI assistance for planning, code review and drafting. All design choices are mine, and I can explain any of them.
