# 安装

## 环境与版本要求

- **DSH：** 需满足包内声明的 `engines.dsh`：`>=0.2.0-rc.2 || >=0.2.1-rc.2 || >=0.2.2-rc.1`。版本不满足时插件不会被加载，插件详情页会给出提示。
- **Node：** >= 20。
- 面向现代 Chromium/Electron 渲染进程（`File`/`Blob`、`createImageBitmap`、`canvas.toBlob`、`DataTransfer`/`DragEvent` 等）；缺失部分能力时有显式降级，见[常见问题](FAQ)。

## 安装方式

把下面命令里的 `<profile>` 换成 DSH 实际使用的 profile（Linux 上通常是 `~/.dsh/profiles/<profile>/`）。

### 1. 从 npm registry 安装（推荐）

包里是预构建产物（渲染端 bundle、宿主入口、加载补丁、展示元数据与多语言文档），直接拉取即可：

```bash
dsh plugin --profile <profile> add dsh-paste-image
```

### 2. 从 GitHub 安装（绕开 registry）

```bash
dsh plugin --profile <profile> add github:pengtang1024/dsh-paste-image
```

### 3. 本地工作副本（开发用）

```bash
dsh plugin --profile <profile> add file:/absolute/path/to/dsh-paste-image
```

- 必须用**绝对路径**：相对的 `file:` 路径是在 profile 目录里解析的，不是 shell 的当前目录。
- 当前 DSH 构建会把 `file:` 安装**复制**到 profile 中；改了本地检出后，仅重载页面不会生效，需要重新执行上面的 `add` 命令。

确认是否装好：`~/.dsh/profiles/<profile>/package.json` 的 `dependencies` 中应含 `dsh-paste-image`，且 `node_modules/dsh-paste-image/client.js` 存在。

## 重载与重启

**装完必须重载页面**（`Ctrl+R`，macOS 为 `Cmd+R`）：客户端模块只在渲染进程加载时注入，没重载之前插件不会拦截任何粘贴或拖放。

- 首次安装 / 修改配置入口可见性：重载窗口即可；若仍不生效，完全退出并重启 DSH。
- 升级插件包后：旧进程可能仍在运行，建议**完全退出并重新启动 DSH**，或在窗口内重载。
- 卸载：

  ```bash
  dsh plugin --profile <profile> remove dsh-paste-image
  ```

  然后重载页面。监听器绑在 `document` 上，会一直存活到页面重新加载，所以移除包后当前会话仍可能继续拦截；只有重载才真正卸载。

下一步：[配置](Configuration) · [使用](Usage) · 返回[首页](Home)
