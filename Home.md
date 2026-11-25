# dsh-paste-image

把几乎任何图片粘进或拖进 DeepSeek Harness —— 哪怕剪贴板把它标成 `image/xpm`，或者干脆把 MIME 类型写错了。

`dsh-paste-image` 是一个只运行在 DSH 渲染进程里的插件：它读取剪贴板/拖放事件的真实字节，识别真实格式，必要时解码并重新编码为所选输出格式（默认 PNG），再交回 DSH 原生附件通道。没有宿主进程、不轮询剪贴板、不发网络请求、不上传图片。

## 功能亮点

- **看字节，不看声明。** 用魔数嗅探真实格式，BMP 顶着 `image/png` 的标签也会被识破并转码。
- **接管常见"怪"格式。** XPM3 文本、BMP/DIB（含 RLE、BITFIELDS、OS/2 头、无头 DIB）、SVG、ICO/CUR 都有自带兜底解码路径。
- **原生格式零开销直通。** PNG / JPEG / WebP / GIF 且声明类型一致时逐字节放行，不读全文件、不重编码。
- **输出格式可选。** PNG（默认，无损）、JPEG（体积小，透明合成白底）、WebP（透明 + 小体积）。
- **可视化配置。** 启用开关、文件数/长边上限、各格式转换开关、控制台日志均可配置，保存后立即生效。
- **失败安全。** 找不到输入框卡片或不支持的格式时，原样放行给原生粘贴，不吞事件。

## 快速开始

```bash
# 安装（<profile> 换成实际使用的 profile）
dsh plugin --profile <profile> add dsh-paste-image

# 重载 DSH 窗口（Ctrl+R / Cmd+R）—— 必须重载，模块只在渲染进程加载时注入
```

随后用平常的截图工具截图并粘进输入框，或把图片文件拖进去。打开开发者工具（`Ctrl+Shift+I`）→ Console → 级别切到 **Verbose** → 过滤 `dsh-paste-image`，成功时应看到：

```text
[dsh-paste-image] image/xpm -> image/png 1440x900
```

## Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [安装](Installation) | 安装方式（registry / GitHub / 本地 file:）、DSH 版本要求、重载与重启 |
| [配置](Configuration) | 全部配置项、设置入口、localStorage 备用方式、生效时机 |
| [使用](Usage) | 粘贴/拖放用法、支持格式、原生直通、输出格式、HEIC/TIFF 边界 |
| [常见问题](FAQ) | 配置按钮找不到、粘贴无反应、大图片、日志过滤等排查步骤 |
| [更新日志](Changelog) | 主要版本条目摘要 |

仓库源码、Issue 与完整文档见 [GitHub 仓库](https://github.com/pengtang1024/dsh-paste-image)。如果这款插件帮到了你，欢迎点个 ⭐ star。
