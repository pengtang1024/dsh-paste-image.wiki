# 使用

## 粘贴与拖放

插件在 `document` 上以捕获阶段监听 `paste` 与 `drop`，先于输入框自己的处理逻辑看到事件。用法与平时一样：

1. 用截图工具截图后直接粘进输入框（`Ctrl+V` / `Cmd+V`），或把图片文件从文件管理器拖进输入框。
2. 插件嗅探真实字节、按需解码并转码，然后把一张新的 `File` 以合成 `drop` 事件投到 `[data-composer-card]`，与真实拖拽走同一条路径。
3. 附件正常出现在输入框中；`__dshPasteImageRerouted` 标记防止插件截获自己投出的事件。

只有 MIME 以 `image/` 开头，或文件名以 `.png/.jpg/.jpeg/.jfif/.gif/.webp/.bmp/.dib/.tif/.tiff/.xpm/.avif/.ico/.cur/.svg/.heic/.heif` 结尾的文件才会被处理；同一次粘贴中的非图片文件原样转发。一次事件里的图片数超过上限（默认 8）时，整批交给原生路径。文件选择器等其它入口保持原生行为。

## 支持格式

| 格式 | 常见声明类型 | 处理方式 |
| --- | --- | --- |
| PNG / JPEG / WebP / GIF | 各自类型 | 原样放行，不改写、不缩放 |
| 上述格式但标签写错 | 如 `image/png` 实为 BMP | 按真实字节解码并转码，纠正类型 |
| XPM（XPM3 文本） | `image/xpm` | 自带 `decodeXpm()` 解码后转码 |
| BMP / DIB | `image/bmp` | 浏览器解码失败时用自带 `decodeBmp()` 兜底：1/4/8/16/24/32 位、RLE4/RLE8、BITFIELDS、OS/2 头、无头 DIB |
| SVG | `image/svg+xml` | 用 `<img>` 元素光栅化后转码 |
| ICO / CUR | `image/x-icon` | 浏览器失败时取最大的 PNG 压缩条目 |
| AVIF | `image/avif` | Chromium 可解码，转码（首帧） |
| TIFF / HEIC / HEIF | `image/tiff` / `image/heic` | **只识别不解码**（见下） |

常见 MIME 别名（`image/jpg`、`image/x-png`、`image/x-bmp`、`image/svg+xml` 等）视为一致类型。

## 原生格式直通

只有当「魔数嗅探属四种原生格式（PNG/JPEG/WebP/GIF）」**且**「声明类型与之一致」时才逐字节原样放行，不读整文件、不重编码、不缩放。声明类型为空的原生文件会按嗅探结果重新包一层 `File`（不重编码）；字节与声明不符的原生文件会被转码——这正是"MIME 标错"能被纠正的原因。转码开关关掉后，对应格式原样交给原生通道。

## 输出格式说明

转码产物按[配置](Configuration)里的 `outputFormat` 编码，默认 PNG，扩展名随实际编码类型（`.png/.jpg/.webp`）：

- **PNG**：无损；UI 截图、像素画通常更小。
- **JPEG**：照片体积约小 82%，但透明像素会被合成到白底。
- **WebP**：兼顾透明与小体积。
- 浏览器不支持所选编码器时按实际编码类型回退，识别不了回到 PNG。
- 转码后最长边默认缩到 ≤ 4096 px（可配）；动画、EXIF 和色彩配置不保留，结果是单帧静态图。

## 边界：HEIC / TIFF 只识别不解码

插件能通过魔数识别 HEIC/HEIF 与 TIFF，但 Chromium 不附带相应解码器，而插件刻意不捆绑第三方解码库。因此这类文件解码会失败，原始文件被转发，宿主仍会拒绝（红字"仅支持 PNG、JPG、WebP、GIF"）。建议先转成 PNG/JPEG 再粘贴。TIFF 是最有可能未来支持的格式；HEIC 因需要 HEVC 解码器，按设计只检测不处理。

日志与更多失败情形见[常见问题](FAQ) · 返回[首页](Home)
