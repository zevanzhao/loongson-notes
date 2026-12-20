# Chatbox 1.25.1 LoongArch64 构建与使用

Chatbox 是一个支持多种 AI 模型的桌面客户端。本文记录 Chatbox 1.25.1 在
LoongArch64（loong64）上的原生构建、安装和基本使用。

## 版本与功能

- 版本：**1.25.1**
- Electron：35.4.0（loong64 原生运行时）
- 知识库 / 大附件 RAG：libsql 0.5.22（从源码构建的 Node 绑定）
- 语音输入：sherpa-onnx 1.13.8 + ONNX Runtime 1.23.2
- 文件搜索、会话、Provider、MCP 等常规功能

## 仓库与下载

- 我的仓库（源码、补丁、构建脚本）：
  <https://github.com/zevanzhao/chatbox/tree/loong64-1.25.1>
- 上游项目：
  <https://github.com/chatboxai/chatbox>
- Release：
  <https://github.com/zevanzhao/chatbox/releases/tag/v1.25.1-loong64>

| 格式 | 下载 |
| --- | --- |
| deb | <https://github.com/zevanzhao/chatbox/releases/download/v1.25.1-loong64/chatbox_1.25.1_loong64.deb> |
| tar.gz | <https://github.com/zevanzhao/chatbox/releases/download/v1.25.1-loong64/chatbox-linux-loong64-1.25.1.tar.gz> |
| tar.xz | <https://github.com/zevanzhao/chatbox/releases/download/v1.25.1-loong64/chatbox-linux-loong64-1.25.1.tar.xz> |
| 校验和 | <https://github.com/zevanzhao/chatbox/releases/download/v1.25.1-loong64/SHA256SUMS.release> |

SHA-256：

```text
66a9b69ca392bdb79a550f9cd7ae5012d077bb8f398a826571289db066daaee2  chatbox_1.25.1_loong64.deb
51587718a7fbc3cea6a013d93db3b374cdd28ba3c885fd50dda1a5350e83e840  chatbox-linux-loong64-1.25.1.tar.gz
f0016835a6d7277403f53a206769a3f4647d2aff3122c6d48a6cde11b184c543  chatbox-linux-loong64-1.25.1.tar.xz
```

## 安装

deb 包会安装到 `/opt/chatbox`，并提供 `/usr/bin/chatbox`、桌面入口和图标：

```sh
sudo dpkg -i chatbox_1.25.1_loong64.deb
chatbox
```

也可以使用独立压缩包：

```sh
tar -xJf chatbox-linux-loong64-1.25.1.tar.xz
./Chatbox/chatbox
```

独立包里的 `chrome-sandbox` 如果不是 root:root 4755，沙箱可能启动失败，可以：

```sh
sudo chown root:root Chatbox/chrome-sandbox
sudo chmod 4755 Chatbox/chrome-sandbox
```

或者临时用 `--no-sandbox` 启动。

## 知识库与语音输入

- 知识库、会话附件 RAG 使用本地 libsql 数据库，首次使用会在
  `~/.config/xyz.chatboxapp.ce/chatbox-databases/` 下创建数据库。
- 语音输入使用 sherpa-onnx，首次使用会下载 Qwen3-ASR 0.6B int8 模型；
  模型不在安装包里，需要联网。

## 部分龙芯集显的 GPU 问题（7A2000 / loonggpu-dc）

在 Loongson 7A2000 集显（`0014:7a36`，驱动 `loonggpu-dc`）的笔记本上，
Chromium 的 GBM/DMA-BUF 导出会失败：

```text
ERROR:gbm_wrapper.cc(79)] Failed to get fd for plane.: No such file or directory
ERROR:gbm_wrapper.cc(261)] Failed to export buffer to dma_buf: ...
```

表现是窗口纯白或主内容区空白。这是该机器 GPU 驱动的问题，不是 Chatbox
的默认行为；**独显机器不需要做这个处理**。

本机可以在 `~/.local/bin/chatbox` 放一个只影响当前用户的启动脚本：

```sh
mkdir -p ~/.local/bin
cat > ~/.local/bin/chatbox <<'EOF'
#!/bin/sh
exec env CHATBOX_DISABLE_GPU=1 /opt/chatbox/chatbox "$@"
EOF
chmod +x ~/.local/bin/chatbox
```

确保 `~/.local/bin` 在 `PATH` 中位于 `/usr/bin` 之前，然后运行 `chatbox`。
桌面启动可以再放一个 `~/.local/share/applications/chatbox.desktop`，把 `Exec`
指向这个脚本。

在这台 7A2000 机器上实测：`--disable-gpu-compositing` 只能恢复侧边栏，主内容
仍然空白；`CHATBOX_DISABLE_GPU=1` 可以完整显示，GBM 报错为 0。

更多说明：
<https://github.com/zevanzhao/chatbox/blob/loong64-1.25.1/loong64/docs/GPU-TROUBLESHOOTING.md>

## 注意事项

- 上游要求 Electron `^35.7.5`，但 loong64 只有 35.4.0 的构建，因此使用 35.4.0。
- 构建使用 Node 24（上游 `engines` 要求 22.x，已关闭 engine 检查）。
- `@napi-rs/canvas` 没有打包，启动时会出现一条警告；Chatbox 只用 pdfjs 提取
  PDF 文本，并用 polyfill 处理，警告不影响使用。
- 不要使用 `electron-updater`：官方更新只有 x64/arm64 资产。
- 托盘图标需要桌面环境支持状态图标。

## 构建

源码分支、补丁和完整构建步骤：

- <https://github.com/zevanzhao/chatbox/tree/loong64-1.25.1/loong64>
- 构建说明：`loong64/docs/BUILD-loong64.md`
- 验证结果与校验和：`loong64/docs/STATUS.md`
- GPU 问题：`loong64/docs/GPU-TROUBLESHOOTING.md`
