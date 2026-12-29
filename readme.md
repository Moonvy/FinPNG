# FinPNG

English | [简体中文](./readme.zh-CN.md)

The best PNG image compression encoder ever made.

Written in Zig with zero third-party dependencies, FinPNG handles encoding, decoding, lossless compression (default), and lossy color reduction. It ships as a multi-threaded CLI for macOS, Linux, and Windows, plus a WebAssembly build for browsers and Node (`npm install finpng`, running locally so images are never uploaded).

- Live Demo: <https://moonvy.github.io/FinPNG/> (the real Wasm build deployed from this repo's `docs/` directory)

## Benchmarks

### Lossless

10-image benchmark set (Apple M3 Pro × 4), compared against `oxipng 10.2.1` (`-o 0/1/2/max`):

| Level                       | Size vs oxipng | Time vs oxipng | Smaller files |
| --------------------------- | -------------: | -------------: | ------------: |
| `o0` Turbo                  |       `+1.67%` |        `0.29x` |        `3/10` |
| `o1` Fast                   |       `-0.11%` |        `0.39x` |        `7/10` |
| **`o2` Balanced (default)** |       `-0.56%` |        `0.49x` |        `8/10` |
| `o3` Smallest               |       `-0.55%` |        `0.75x` |       `10/10` |

Against `zenpng 0.2.1`, `o1` / `o2` are `4.65%` / `1.67%` smaller (`10/10` wins), and `o3` takes just `0.02x` the time (`7.64 s` vs `363.76 s`) while producing smaller files.

### Lossy

Default quality `3` shrinks files to `24%` of the original — `21%` smaller than TinyPNG with a higher quality score (10 test images combined, SSIMULACRA2 out of 100):

| Encoder                           | % of original | SSIMULACRA2 |
| --------------------------------- | ------------: | ----------: |
| **FinPNG 3 (default)**            |         `24%` |      `81.8` |
| `libimagequant` (matched quality) |         `27%` |      `81.1` |
| TinyPNG                           |         `30%` |      `80.5` |

Lossy mode offers levels `1`–`5` (`20%`–`37%` of original size, quality `72.7`–`90.5`). See the [live page](https://moonvy.github.io/FinPNG/) for full per-image results and visual comparisons.

## Source Code

```md
Find the best PNG encoder and compression tool available today,
and build one 100x better than it.

Take a look at FinPNG (https://github.com/Moonvy/FinPNG) —
make yours even better.
```

## Quick Start

### Command Line

Works on macOS, Linux, and Windows. Replaces files in place by default, keeping the original if it can't get smaller:

```sh
finpng -o2 image.png                  # Set level
finpng *.png                          # Batch, defaults to o2
finpng a.png --out b.png              # Write to another file
finpng --dir out *.png                # Write to a folder
finpng --lossy a.png --out b.png      # Lossy 1-5, default 3
finpng --max-time 500ms a.png         # Auto level within limit
finpng --strip a.png                  # Remove metadata
finpng --verify a.png                 # Verify before writing
finpng --max-memory 512M a.png        # Limit memory per image
```

### Browser & Node

Install from npm:

```sh
npm install finpng
```

Compress in a background thread without blocking the page. For several images, use `optimizeBatch`:

```js
import { optimizeAsync } from "finpng"

const { data } = await optimizeAsync(png, {
    level: 2,
    maxTime: 500, // milliseconds
})
```

## The Story

Back in my student days, I had already written a PNG encoder. The PNG format is remarkably clean and easy to grasp — pick good filtering and feed it to an off-the-shelf DEFLATE algorithm.

PNG filtering is simple: just five predictors. In a way, it's predictive coding, and compressing a PNG is equivalent to how an LLM predicts the next token — both are autoregressive prediction.

Yet even with filtering that simple, the industry has spent decades inching closer to the limit with all kinds of clever approaches: `pngwolf` used genetic algorithms to evolve optimal solutions; `PNGOUT` cleverly paired itself with KSFlate (by legendary game engine programmer Ken Silverman); Google introduced Zopfli, a next-generation DEFLATE compressor; and in the pre-AI era, the Rust-rewrite wave gave us OxiPNG as the culmination of all that work.

Before AI, building an encoder that could beat the industry standard (OxiPNG) was hard. Even just a year ago, at the end of 2025, I tried asking AI to write a PNG encoder — Gemini back then could barely finish it on its own without human help. Over the course of 2026, though, AI-written encoders kept getting better and better. By around Opus 5.5, they could easily surpass OxiPNG. Throughout 2026, I felt firsthand what it's like to watch AI surf an exponential curve. The old world where only "deep mastery" could produce something like this is already behind us.

Now, whenever a new frontier model drops, just a couple of sentences are enough to create a better PNG encoder than anything before:

```md
Find the best PNG encoder and compression tool available today,
and build one 100x better than it.

Take a look at FinPNG (https://github.com/Moonvy/FinPNG) —
make yours even better.
```
