# DeepSeek Harness 0.3.0-rc.4 LoongArch64 构建与使用

DeepSeek Harness 是一个基于 Agent 的 AI 工作台，支持工具调用、技能、会话、
Web UI 和桌面客户端。本文记录 DeepSeek Harness `0.3.0-rc.4` 在
LoongArch64（loong64）上的两种构建形态、安装和基本使用。

两种形态基于同一个上游 tag `dsh-v0.3.0-rc.4`（`22a53e17`），分别打包、独立发布：

- **CLI + Web 版**：终端 `dsh` 命令、`dsh web` 本地 Web UI 和后台服务
- **Desktop 版**：Electron 桌面应用，自带 DSH 运行时和桌面界面

## 版本与功能

- 上游版本：**0.3.0-rc.4**（`dsh-v0.3.0-rc.4`）
- CLI/Web：
  - `dsh` CLI（profile、插件、配置导出、headless/SDK 入口）
  - `dsh web` 本地 Web UI 与 HTTP/WebSocket 后端
  - deb 使用系统 `nodejs >= 24.22.3`；tar 包内置便携 Node.js 24.24.0
  - loong64 原生 `node-pty`、`sharp 0.35.5` + `libvips 8.18.7`、`koffi 3.1.1`、
    `node:sqlite`
- Desktop：
  - Electron 43.7.7（loong64 原生运行时，内置 Node 24.21.0）
  - Desktop runtime：Node 24.22.3、Python 3.12.15（numpy/pandas/Pillow/lxml）
  - Office 文档能力：LibreOffice WASM 0.2.4，支持 DOCX/XLSX/PPTX 转换
  - 语音输入运行时：sherpa-onnx 1.13.8（模型不随包提供，首次使用时在线下载）
  - **未签名/实验性构建**，不启用自动更新

## 仓库与下载

- 我的仓库（源码、补丁、构建脚本）：
  - CLI/Web：<https://github.com/zevanzhao/deepseek-harness/tree/loong64-dsh-v0.3.0-rc.4>
  - Desktop：<https://github.com/zevanzhao/deepseek-harness/tree/loong64-dsh-v0.3.0-rc.4-desktop>
- 上游项目：
  <https://github.com/deepseek-ai/deepseek-harness>
- Release：
  - CLI/Web：
    <https://github.com/zevanzhao/deepseek-harness/releases/tag/v0.3.0-rc.4-loong64>
  - Desktop：
    <https://github.com/zevanzhao/deepseek-harness/releases/tag/v0.3.0-rc.4-loong64-desktop>

### CLI + Web 版下载

| 格式 | 下载 |
| --- | --- |
| deb | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64/deepseek-harness_0.3.0-rc.4_loong64.deb> |
| tar.gz | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64/deepseek-harness-linux-loong64-0.3.0-rc.4.tar.gz> |
| tar.xz | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64/deepseek-harness-linux-loong64-0.3.0-rc.4.tar.xz> |
| 校验和 | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64/SHA256SUMS.release> |

SHA-256：

```text
8eaf83b3328df3b12218d85112a6586146186c41ac4a0ad4865b7aa01691194f  deepseek-harness_0.3.0-rc.4_loong64.deb
b1176d6a97151272fec033f010a37945035252fc67cda8650e88c5c0719399f5  deepseek-harness-linux-loong64-0.3.0-rc.4.tar.gz
bb5a27e4116a626a2db68e5236c5d8c72f4a844f3f6675e42202100315fe1a8f  deepseek-harness-linux-loong64-0.3.0-rc.4.tar.xz
```

### Desktop 版下载

| 格式 | 下载 |
| --- | --- |
| deb | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64-desktop/deepseek-harness_0.3.0.rc.4-3_loong64.deb> |
| tar.gz | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64-desktop/deepseek-harness-0.3.0-rc.4-linux-loong64.tar.gz> |
| tar.xz | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64-desktop/deepseek-harness-0.3.0-rc.4-linux-loong64.tar.xz> |
| 校验和 | <https://github.com/zevanzhao/deepseek-harness/releases/download/v0.3.0-rc.4-loong64-desktop/SHA256SUMS> |

SHA-256：

```text
97edcbd01f18acbd29f0e4724576855f9a238e2db219fa94c2898081dfaa1064  deepseek-harness_0.3.0.rc.4-3_loong64.deb
63c1b9e8bfc4e8827623169d6f03e0cc05581021e9f689b78e1d212af4ac0971  deepseek-harness-0.3.0-rc.4-linux-loong64.tar.gz
a860f27324a2861668296ecb33967651ad44aed54e335d2cf144170c80bbea40  deepseek-harness-0.3.0-rc.4-linux-loong64.tar.xz
```

## 安装

### CLI + Web 版（deb）

deb 包会安装 `/usr/bin/dsh`、`/usr/bin/deepseek-harness` 和运行时，依赖系统
Node.js（`>= 24.22.3`）：

```sh
sudo apt install ./deepseek-harness_0.3.0-rc.4_loong64.deb
dsh --version
dsh web
```

也可以使用独立压缩包（不需要系统 Node.js）：

```sh
tar -xJf deepseek-harness-linux-loong64-0.3.0-rc.4.tar.xz
cd deepseek-harness
./check-deps.sh
./dsh --version
./dsh web
```

`dsh web` 会输出带 token 的本地 URL，使用浏览器打开即可进入 Web UI。

### Desktop 版（deb）

deb 包会安装到 `/opt/deepseek-harness`，并提供 `/usr/bin/deepseek-harness`、
桌面入口和图标：

```sh
sudo apt install ./deepseek-harness_0.3.0.rc.4-3_loong64.deb
deepseek-harness
```

也可以从应用菜单启动。首次启动需要等待约 8–10 秒才会出现窗口。

Desktop deb 依赖 forky 常规源中的 `libxml2-16`；Python 轮子所需的旧
`libxml2.so.2` 已放在包内 `compat-libs` 中，不需要再从 snapshot 源安装旧
`libxml2` 包。

### Desktop 版（tar 包）

```sh
tar -xJf deepseek-harness-0.3.0-rc.4-linux-loong64.tar.xz
cd deepseek-harness-0.3.0-rc.4-linux-loong64
./deepseek-harness
```

也可以运行 `./install.sh`（系统安装）或 `./install.sh --user`（用户目录安装）。

### 两种 deb 的注意点

CLI/Web 版和 Desktop 版的 deb 包名都是 `deepseek-harness`，不能同时用 deb
安装。如果两个都想用，建议只装一个 deb，另一个用 tar 包解压到不同目录。

## 快速验证

CLI + Web 版：

```sh
dsh --version   # 0.3.0-rc.4
dsh web         # 输出本地 Web UI URL
```

Desktop 版：

```sh
deepseek-harness
```

窗口标题为“DeepSeek Harness”。终端中出现 `Failed to initialize cpuinfo` 或
EGL/GPU 相关日志时通常不影响窗口启动；如果窗口未出现，先确认等待时间是否足够，
并检查启动日志。

## 配置与 API Key

DeepSeek Harness 的配置目录默认为 `~/.dsh`：

- 凭据：`~/.dsh/.credentials.yaml`
- Desktop profile：`~/.dsh/profiles/desktop/`
- CLI/Web profile（`dsh web`）：`~/.dsh/profiles/web/`

打开 Web UI 后，在 **设置 → 模型** 中配置模型：

- 可以使用 DeepSeek 账号或 DeepSeek API Key。
- 也可以添加第三方提供商，例如阿里云 Token Plan：
  - 团队套餐：`qwen-token-plan-cn`
  - 个人套餐：`qwen-token-plan-individual-cn`
  - 中国大陆区端点：`https://token-plan.maas.qianwenaiapi.com/compatible-mode/v1`

在提供商编辑卡片中填入 API Key 并保存即可；密钥会只写存储在
`~/.dsh/.credentials.yaml` 中，`cordis.patch.yml` 只保存凭据引用。

Desktop 内置命令和应用主体共享 `~/.dsh` 下的会话、设置和凭据，但插件和运行
环境相互独立。

## 注意事项

- Desktop 版目前是**未签名/实验性构建**；Electron 使用 43.7.7（上游要求
  44.11.5，但 loong64 暂无构建）。
- **不要使用软件内置的自动更新器**：目前没有 loong64 更新源，升级时从
  GitHub Releases 重新下载安装包。
- Desktop 版不内置语音识别模型，只有 `sherpa-onnx` 运行时；首次使用语音输入
  时需要在线下载模型。
- CLI/Web 版的 tar 包内置 Node.js 24.24.0；`node-pty` 需要新世界 glibc
  `>= 2.42`。
- Desktop tar 包内置 `libxml2.so.2`、`libopenblas.so.0`、`libgfortran.so.5`
  等兼容库，不依赖系统额外安装。
- Desktop 的 deb 依赖 `libopenblas0-pthread`、`libxml2-16` 等 forky 常规源
  软件包；安装时需要 apt 能访问当前发行版源。
- 在部分龙芯 7A2000 / loonggpu-dc 桌面环境上如果窗口空白，可结合软件渲染
  相关启动参数排查（Chatbox 在该硬件上需要关闭 GPU 的变通方案）。

## 历史修复

- `0.3.0.rc.4-2`：修复 deb 的 `/usr/bin/deepseek-harness` 符号链接启动器递归
  `exec` 问题；启动器现在先解析符号链接，再定位
  `/opt/deepseek-harness/deepseek-harness.bin`。
- `0.3.0.rc.4-3`：deb 依赖从旧 ABI 的 `libxml2` 改为 forky 常规源中的
  `libxml2-16`，`libxml2.so.2` 继续由包内 `compat-libs` 提供。

## 构建

源码分支、补丁和完整构建步骤：

- CLI/Web：<https://github.com/zevanzhao/deepseek-harness/tree/loong64-dsh-v0.3.0-rc.4/loong64>
- Desktop：<https://github.com/zevanzhao/deepseek-harness/tree/loong64-dsh-v0.3.0-rc.4-desktop/loong64/desktop>
- 构建说明：`loong64/docs/BUILD-loong64.md`、`loong64/desktop/README-0.3.0-rc.4.md`
- 验证结果与校验和：`loong64/docs/STATUS.md`、`loong64/desktop/RELEASE_NOTES-0.3.0-rc.4.md`
