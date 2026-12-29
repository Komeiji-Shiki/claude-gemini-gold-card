# Claude × Gemini 沉金收藏卡 · 图案素材

黑色油墨、白色丝印、沉金，正面 Claude 娘，背面 Gemini 娘。这里只有处理好的分层图案和水印，没有电路、PCB 工程和 Gerber。你可以拿去做自己的 PCB，也可以印在别的东西上，但不能商用。

| 正面 | 背面 |
| --- | --- |
| ![正面](preview/front.png) | ![背面](preview/back.png) |

预览图是模拟渲染，不是实物照片。

## 文件

- `front/`、`back/`：分层图案。`gold` 是金色，`silk` 是白色，`raised` 是水印和边框，`color.svg` 是分好组的彩色合成图。
- `watermark/`：没有被人物遮挡的完整水印，可以自己缩放、旋转。
- `outline.svg`：卡片外形，85.6 × 53.98 mm，圆角 R3.18。
- `preview/`：透明底预览图。

各层都有 SVG 和 PNG。SVG 以毫米为单位，PNG 为黑白图，每毫米 60 像素，黑色是图案。同一面的各层画布相同，左上角对齐即可重合。

## 做成 PCB

| 效果 | 铜层 | 阻焊开窗 | 丝印 |
| --- | --- | --- | --- |
| 金色 | `gold` | `gold` | |
| 白色 | | | `silk` |
| 油墨下的鼓起 | `raised` | | |

表面处理选沉金，油墨选黑色。背面图案是从背面直接看到的样子，放到底层时要确认只镜像一次。

如果软件导入时裁掉了四周空白，就按下表摆放各层。坐标从卡片左上角算起，单位是毫米。

| 图层 | 效果 | 图案左上角 x, y | 图案宽 × 高 | 占单面面积 |
| --- | --- | --- | --- | --- |
| `front/gold` | 沉金 | 1.50, 0.40 | 83.48 × 53.18 | 18.4% |
| `front/silk` | 白色丝印 | 4.80, 3.25 | 80.03 × 50.33 | 19.4% |
| `front/raised` | 油墨下的鼓起 | 1.50, 1.50 | 82.60 × 50.98 | 6.5% |
| `back/gold` | 沉金 | 0.50, 0.40 | 83.60 × 53.18 | 15.0% |
| `back/silk` | 白色丝印 | 17.20, 13.47 | 63.90 × 40.12 | 8.3% |
| `back/raised` | 油墨下的鼓起 | 1.50, 1.50 | 82.60 × 50.98 | 4.4% |

- 图案按原尺寸设计，个别金线和间隙接近 0.1 mm，缩小后可能丢失细节。下单前请按板厂的工艺要求检查。
- 金色铜层可以比开窗每边大约 0.05 mm，给对位误差留余量。
- 这份图案还没有经过实物打样验证。

## 来源与许可

全部图案采用 [CC BY-NC-SA 4.0](LICENSE)：注明出处，不得商用，改动后用相同许可分享。

- **正面人物**：改编自 [Nyankomint](https://github.com/Nyankomintsu) 的 [`f_eye.png`](https://github.com/Nyankomintsu/world-execute-me-lyric-mv/blob/main/assets/character/f_eye.png)，来自 [world-execute-me-lyric-mv](https://github.com/Nyankomintsu/world-execute-me-lyric-mv)，原图采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)。改动：裁切放大，分成金、白、黑三层，头发改成竖线，加了套色错位边、横向错位条带、文字、标志和边框。
- **背面人物**：原图由 AI 生成，之后做了同样的分层和线条处理。
- 正面原图也是原作者用 AI 图像生成工具制作的。

使用时可以直接复制这段署名：

```text
Claude × Gemini 沉金收藏卡图案 © Komeiji-Shiki，CC BY-NC-SA 4.0
https://github.com/Komeiji-Shiki/claude-gemini-gold-card
正面人物改编自 Nyankomint 的 world-execute-me-lyric-mv，CC BY-NC-SA 4.0
https://github.com/Nyankomintsu/world-execute-me-lyric-mv
```

这是非官方的同人作品，与 Anthropic、Google 无关。Claude、Anthropic、Gemini、Google 的名称、标志和字标归各自权利人所有，不在上述许可范围内，`watermark/` 里的两个字标也是如此。

## English

Layered artwork for a black, white and gold PCB art card: Claude on the front, Gemini on the back. SVG layers are in millimetres; PNG layers are black on white at 60 px/mm. For gold, use `gold` on both copper and solder mask opening. For white, use `silk` on silkscreen. For the raised watermark, use `raised` on copper only. Back artwork is drawn as seen from the back. No circuit, PCB project or Gerber files are included, and the design has not been verified on a physical board.

Licensed under [CC BY-NC-SA 4.0](LICENSE). The front character is adapted from [`f_eye.png`](https://github.com/Nyankomintsu/world-execute-me-lyric-mv/blob/main/assets/character/f_eye.png) by Nyankomint (CC BY-NC-SA 4.0): cropped and enlarged, separated into gold, white and black layers, hair redrawn as vertical lines, with offset edges, glitch bands, text, logo and frame added. Both source characters were made with AI image tools. Unofficial fan work; names, logos and wordmarks of Anthropic and Google belong to their owners and are not covered by this licence.
