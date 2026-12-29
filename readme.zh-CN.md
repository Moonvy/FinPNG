# FinPNG

[English](./readme.md) | 简体中文

有史以来最好的 PNG 图片压缩编码器。

FinPNG 是用 Zig 编写、零第三方依赖的 PNG 压缩编码器，集编码、解码、无损压缩（默认）与有损减色于一体。提供 macOS / Linux / Windows 命令行工具（多线程并行），以及用于浏览器与 Node 的 WebAssembly 版本（`npm install finpng`，本地运行，图片不会上传）。

- 在线体验：<https://moonvy.github.io/FinPNG/>（由本仓库 `docs/` 目录部署的真实 Wasm 网页版）

## 性能对比

### 无损压缩

10 张样本集（Apple M3 Pro × 4），对照 `oxipng 10.2.1`（`-o 0/1/2/max`）：

| 力度                 | 体积 vs oxipng | 耗时 vs oxipng | 更小张数 |
| -------------------- | -------------: | -------------: | -------: |
| `o0` 极速            |       `+1.67%` |        `0.29x` |   `3/10` |
| `o1` 快速            |       `-0.11%` |        `0.39x` |   `7/10` |
| **`o2` 均衡（默认）** |       `-0.56%` |        `0.49x` |   `8/10` |
| `o3` 最小            |       `-0.55%` |        `0.75x` |  `10/10` |

对照 `zenpng 0.2.1`：`o1` / `o2` 体积小 `4.65%` / `1.67%`（`10/10` 全胜），`o3` 耗时仅 `0.02x`（`7.64 s` vs `363.76 s`）且体积更小。

### 有损压缩

默认 `3` 档压至原图 `24%`，比 TinyPNG 小 `21%` 且画质更高（10 张测试图合计，SSIMULACRA2 满分 100）：

| 方案                       | 占原图 | SSIMULACRA2 |
| -------------------------- | -----: | ----------: |
| **FinPNG 3（默认）**       |  `24%` |      `81.8` |
| `libimagequant`（同画质）  |  `27%` |      `81.1` |
| TinyPNG                    |  `30%` |      `80.5` |

有损提供 `1`–`5` 档（覆盖原图 `20%`–`37%`，画质 `72.7`–`90.5`），完整逐图数据与画质对比见 [在线页面](https://moonvy.github.io/FinPNG/)。

## 源代码：

```md
寻找目前最好的 PNG 编码器、压缩工具，编写一个比它好 100 倍的。

你可以看看 FinPNG(https://github.com/Moonvy/FinPNG)，要比它更好。
```

## 快速上手

### 命令行

支持 macOS、Linux、Windows。默认原地替换文件，压不小时保持原样：

```sh
finpng -o2 image.png                     # 指定力度
finpng *.png                             # 批量，默认 o2
finpng a.png --out b.png                 # 输出到指定文件
finpng --dir out *.png                   # 输出到指定目录
finpng --lossy a.png --out b.png         # 有损 1-5，默认 3
finpng --max-time 500ms a.png            # 限时自动选力度
finpng --strip a.png                     # 去除非显示元数据
finpng --verify a.png                    # 写入前自检
finpng --max-memory 512M a.png           # 限制单张内存用量
```

### 浏览器与 Node

安装：

```sh
npm install finpng
```

在后台线程压缩（不阻塞界面），批量处理可使用 `optimizeBatch`：

```js
import { optimizeAsync } from "finpng"

const { data } = await optimizeAsync(png, {
    level: 2,
    maxTime: 500, // 毫秒
})
```

## 故事

早在学生时代，我就编写过 PNG 编码器，PNG 格式非常简洁也容易理解，只要合适的 Filtering 加上现成的 DEFLATE 算法就行了。

PNG 的 Filtering 很简单，只有 5 个算子，说起来就是用这 5 个算子来做预测编码，而一个 PNG 的压缩过程和 LLM 预测下一个 Token 是等价的呢，都是自回归预测。

不过就是简单 Filtering 这么多年来，业界有非常多的方法，一步步逼近极限，比较有意思的有 pngwolf 用遗传算法来演化最优解、PNGOUT 非常巧妙地结合 KSFlate（就是传奇游戏引擎程序员 Ken Silverman 的作品），还有 Google 推出 Zopfli 这个新一代 DEFLATE 压缩算法，以及前 AI 时代 Rust 重写潮流下的集大成者 OxiPNG。

前 AI 时代，想要写一个超越现有行业选择的编码器（OxiPNG）很难，即使在一年前（2025 年末）我就尝试让 AI 编写 PNG 编码器，那时的 Gemini 几乎还无法独立完成，需要人工辅助，然而在 2026 年这一年里，AI 编写的编码器一次又一次变得更好，直到差不多 Opus 5.5 的时候，就可以轻松超过 OxiPNG 了，在 2026 年一年里，我直观地感受到了 AI 在指数曲线上冲浪的速度，过去那种需要“深入理解”才能实现出来的世界，在人类的历史中已经过去了。

现在只要新的大模型发布，就可以用简单几句话，创建一个比过去更好的 PNG 编码器了：

```md
寻找目前最好的 PNG 编码器、压缩工具，编写一个比它好 100 倍的。

你可以看看 FinPNG(https://github.com/Moonvy/FinPNG)，要比它更好。
```
