# 更新日志

以下是主要版本条目的中文摘要。**完整更新日志见仓库 [CHANGELOG.md](https://github.com/pengtang1024/dsh-paste-image/blob/master/CHANGELOG.md)**，发布记录见 [Releases](https://github.com/pengtang1024/dsh-paste-image/releases)。本页遵循 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) 与[语义化版本](https://semver.org/spec/v2.0.0.html)。

## 0.4.2 — 2026-11-25

### 修复

- 配置页不显示：恢复工厂返回对象里的 module-level `inject: ['slots']`（宿主 facade 服务门）；0.4.1 删掉 inject 后读 `ctx.slots` 抛错被空 catch 吞掉，配置页从未注册。只声明 `slots`、不声明 `locale`，避免 locale 偶发缺失时 park 整个包。
- `locale` 改由 `ctx.inject(['slots', 'locale'], cb)` 延迟获取；配置页注册失败不再静默，只输出一行 `console.debug`。
- 保留 0.4.1 的粘贴优先与合成器失败安全：先挂监听，找不到 `[data-composer-card]` 时不 claim、放行原生 paste/drop。测试 90 个全通过。

## 0.4.1 — 2026-11-23

### 修复

- 配置页不再拖累粘贴链路：模块工厂先 `ctx.effect(install, 'paste-image')` 挂上 paste/drop 监听，再尽力注册配置页；UI 服务缺失或注册抛错时粘贴依旧可用。
- 不再吞掉原生粘贴：只有拿到真正的 `[data-composer-card]` 才 claim 并阻止默认行为；卡片不存在时直接返回，原生 paste/drop 继续执行。
- `package.json` 新增 `engines.dsh`（`>=0.2.0-rc.2 || >=0.2.1-rc.2 || >=0.2.2-rc.1`）。
- 展示描述同步实际行为：改为"PNG / JPEG / WebP（默认 PNG）"，并补充文件数与长边上限可配。测试 90 个全通过。

## 0.4.0 — 2026-11-21

### 新增

- **配置页面**：注册到插件管理器 `plugins.row.config`，入口"设置 → 插件 → dsh-paste-image → 配置"；含启用、XPM/BMP-DIB/SVG/ICO-CUR 转换开关、控制台日志、输出格式下拉、文件数（1–8）、长边（512–8192）、质量（0.1–1）等表单项。
- **运行时设置**：`getSettings()` / `applySettings()` / `resetSettings()`，默认值等同 0.3.1 行为；保存后立即生效，无需重载页面。
- **输出格式**：`outputFormat`（png/jpeg/webp，默认 png）与 `quality`（默认 0.92，仅 JPEG/WebP 生效）；JPEG 透明合成白底、PNG 无损、WebP 兼顾透明与体积；编码器不支持时回退。
- **持久化**：设置存在 `localStorage` 的 `dsh-paste-image.settings.v1`，不上传、不写宿主，损坏时回退默认值。
- **文档**：新增输出格式实测（`docs/output-formats.md`），结论：照片用 JPEG/WebP 约小 82%，UI 截图用 JPEG 反比 PNG 大，透明图避开 JPEG。

## 0.3.1 — 2026-11-21

### 性能与兼容性

- 嗅探只读至多 1 KiB 头，原生直通不再读取整文件（20 MiB PNG 直通从约 3.9 ms/op 降到 0.004–0.006 ms/op）。
- XPM 颜色解析复用 1×1 canvas、单字符用 Map 查表，512×512 XPM 解码约快 24%。
- 补齐 `AbortController`、`canvas.toBlob`、`DataTransfer`/`DragEvent`、类 File 对象缺 `slice()`/`size` 时的降级；CI 覆盖 Node 20/22/24，61 个测试。

## 0.3.0 — 2026-11-20

### 新增

- 项目转为以简体中文为主：README、`docs/`、贡献/更新/安全文档均为中文，英文版在 `README.en.md` 与 `docs/en/`。
- `locale/` 为界面支持的各语言提供展示元数据（`meta.title` / `meta.description` / `meta.detail`），插件列表与详情页按界面语言显示。

## 0.2.x / 0.1.0（摘要）

- **0.2.3**：`install()` 改为幂等，返回引用计数 disposer，修掉一次粘贴重复插入同一张图片的问题。
- **0.2.2**：新增 locale 展示元数据、图标与 `./locale/*.json` 导出；OIDC trusted publishing 发 npm。
- **0.2.0**：`decodeBmp()` 完整支持 BMP/DIB 各变体；SVG 光栅化；ICO/CUR 兜底；AVIF/HEIC/ICO/SVG/无头 DIB 魔数检测；MIME 别名表；64 Mi 像素保护。
- **0.1.0**：初版——捕获阶段拦截 `paste`/`drop`，魔数嗅探，XPM3 与 24/32 位 BMP 解码，canvas 重编码为 PNG（长边 4096），合成事件回投到 `[data-composer-card]`，MIT 许可证。

返回[首页](Home) · [安装](Installation) · [配置](Configuration)
