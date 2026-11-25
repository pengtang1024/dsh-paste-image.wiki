# 常见问题

插件没有自己的界面，每次成功和失败都会写进浏览器控制台。排查的第一步通常是：打开 DevTools（`Ctrl+Shift+I`，macOS 为 `Cmd+Option+I`）→ Console → 级别下拉勾选 **Verbose**（默认级别会隐藏 `console.debug`）→ 过滤 `dsh-paste-image`。

## 配置按钮找不到怎么办？

1. **重启 / 重载 DSH。** 完全退出并重新启动 DSH，或在窗口内 `Ctrl+R`（`Cmd+R`）重载。配置页依赖的 UI 服务在渲染进程加载时才就绪。
2. **确认入口位置：** 主界面侧栏「插件」→ **dsh-paste-image** → `paste-image` 行的「配置」。插件行还会显示一行"已启用/已停用"摘要。
3. **确认版本不低于 0.4.2。** 0.4.0 有配置页回归，0.4.1/0.4.2 多次修复了配置页注册问题（factory 的 `inject` 声明、服务门问题）。升级后重启。
4. 若按钮仍不出现，可用备用方式临时改 `localStorage` 键 `dsh-paste-image.settings.v1`，详情见[配置](Configuration)。

## 安装后完全没有反应 / 粘贴图片无反应

1. **重载页面**（安装并不会热注入客户端模块）；升级后建议完全重启 DSH，排除旧进程。
2. **确认插件在 profile 里：** `~/.dsh/profiles/<profile>/package.json` 的 `dependencies` 含 `dsh-paste-image`，且 `node_modules/dsh-paste-image/client.js` 存在。`file:` 安装改过代码后要重新执行 `add`，并用绝对路径。
3. **看 Verbose 日志：** 有 `image/xpm -> image/png` 之类行说明成功；`keep original (...)` 说明转码失败，冒号后是原因；一行都没有说明事件没到插件（监听没装上或没重载）。
4. **检查输入框卡片：** Console 运行 `document.querySelector('[data-composer-card]')`。返回 `null` 时插件**故意放手**——不 claim、不 `preventDefault()`，原生粘贴照常进行，但也不会转码。这是失败安全设计，不是崩溃；若返回 null 说明 DSH 构建改了标记结构，请反馈。
5. **确认事件里真有图片且没超限：** 纯文本/非图片不处理；一次粘贴超过"单次最大文件数"（默认 8）整批交回原生路径。
6. 仍无反应请提 issue，附上 DSH 版本、插件版本、安装方式、操作系统/桌面会话、Verbose 下完整的 `[dsh-paste-image]` 行和第一条红色错误。

## 仍然出现红字"仅支持 PNG、JPG、WebP、GIF"

两种失败原因：**事件从未被拦截**（内容无文件、文件数超限、没有图片候选、插件未加载、找不到 `[data-composer-card]`），或**转换失败**（日志有 `keep original (...)`，原因如 `bmp: unsupported bpp 2`、`xpm: bad header`、`svg: decode failed`，以及 TIFF/HEIC 缺解码器）。HEIC 需先转成 PNG/JPEG。若日志显示成功 `-> image/png` 但输入框仍拒绝，那是插件下游的宿主限制，请带完整日志提 issue。

## 大图片失败 / 变慢

- 转码图会缩到最长边 ≤ **4096 px**（保持宽高比，可配）；6000 px 截图会以 4096 px 交付。原生 PNG/JPEG/WebP/GIF 不缩放，宿主拒绝属宿主限制。
- 解码会绘制到 canvas：4096×4096 约需 64 MiB RGBA 内存。一次贴多张大图会成倍增长，变慢或崩溃时减少单次数量或先转小图。
- 超过 64 Mi 像素的 BMP/XPM 在分配前就被拒绝。

## 控制台日志怎么过滤 / 看不到日志？

DevTools → Console → 级别下拉勾选 **Verbose** → 过滤框输入 `dsh-paste-image`。成功行格式：`[dsh-paste-image] <声明类型> -> image/png <宽>x<高>`；失败行：`[dsh-paste-image] keep original (<声明类型>): <原因>`。`(no type)` 表示文件没有 MIME 类型。若关掉了 `logConversions` 配置则不会有转换日志。

## XPM / BMP / SVG / ICO 转换失败

- **XPM**：只支持 XPM3 文本（`/* XPM */` 头 + 四数字行 + 颜色表 + 带引号像素行）；只读 `c` 颜色键，颜色须是合法 CSS 颜色名，`None` 表示透明。格式错误常见 `xpm: no strings` / `xpm: bad header`。
- **BMP**：支持 1/4/8/16/24/32 位、RLE4/RLE8、BITFIELDS、OS/2 头、无头 DIB；2 位/64 位与 CMYK 变体不支持；`BI_JPEG`/`BI_PNG` 内嵌数据会拆出交给浏览器。
- **SVG**：外部 `<image href>` 引用可能失败（object URL 无 base URL），内联图形和 data URL 可用。
- **ICO/CUR**：浏览器失败时仅支持 PNG 压缩条目，纯 DIB 条目会回退到原文件。

## 卸载

```bash
dsh plugin --profile <profile> remove dsh-paste-image
```

然后重载页面（当前会话中监听器会一直存活到重载）。`file:` 安装的本地检出不会被删除。

返回[首页](Home) · [安装](Installation) · [使用](Usage)
