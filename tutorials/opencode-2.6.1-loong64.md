# OpenCode 2.6.1 LoongArch64 构建与使用

OpenCode 是一个开源的 AI 编程助手。本文记录 OpenCode 2.6.1 在 LoongArch64
（loong64）上的原生构建、安装和基本使用。

## 版本与功能

- 版本：**2.6.1**
- TUI：OpenTUI 0.9.18（原生 `libopentui.so`）
- 集成终端：`opencode-pty` 0.6.1（Ghostty VT）
- 内嵌 Web UI：官方 2.6.1 的 Rune（Rust/wasm32）资源包
- 内嵌 ripgrep 16.0.0
- 文件搜索：fff 0.10.5
- 文件监听：`@parcel/watcher` 2.5.1（重新构建，无 libnode 依赖）

## 仓库与下载

- 我的仓库（源码、补丁、构建脚本）：
  <https://github.com/zevanzhao/opencode/tree/loong64-2.6.1>
- 上游项目：
  <https://github.com/anomalyco/opencode>
- Release：
  <https://github.com/zevanzhao/opencode/releases/tag/v2.6.1-loong64>

| 格式 | 下载 |
| --- | --- |
| deb | <https://github.com/zevanzhao/opencode/releases/download/v2.6.1-loong64/opencode_2.6.1_loong64.deb> |
| tar.gz | <https://github.com/zevanzhao/opencode/releases/download/v2.6.1-loong64/opencode-linux-loong64-2.6.1.tar.gz> |
| tar.xz | <https://github.com/zevanzhao/opencode/releases/download/v2.6.1-loong64/opencode-linux-loong64-2.6.1.tar.xz> |
| 校验和 | <https://github.com/zevanzhao/opencode/releases/download/v2.6.1-loong64/SHA256SUMS.release> |

SHA-256：

```text
28041823c9ef149ed99b98b2c3e0e5cefffa1942701f51274d933340c43e76cb  opencode_2.6.1_loong64.deb
1f4ea696d3f3cef189c222105942d97af0934e7516b42dee6667fe6fb42770d5  opencode-linux-loong64-2.6.1.tar.gz
c176e5092edfdcfffa3afb449d23a793322d57c6eecbb87fbdad3608ed617ac7  opencode-linux-loong64-2.6.1.tar.xz
```

## 安装

deb 包会安装到 `/usr/lib/opencode`，并提供 `/usr/bin/opencode`：

```sh
sudo dpkg -i opencode_2.6.1_loong64.deb
opencode --version
```

也可以使用独立压缩包：

```sh
tar -xJf opencode-linux-loong64-2.6.1.tar.xz
./opencode --version
```

独立包需要把 `opencode`、`libopentui.so`、`parcel-watcher.node`、`libfff_c.so`
放在同一目录。

## 快速验证

```sh
opencode --version          # opencode v2.6.1
opencode serve --port 5983  # 启动服务，检查内嵌 Web UI
```

浏览器访问 `http://127.0.0.1:5983/` 应能看到 Web UI。TUI、PTY、文件监听和
内嵌 ripgrep 的验证细节见构建仓库的 `loong64/docs/STATUS.md`。

## 配置与 API Key

- 全局配置：`~/.config/opencode/opencode.jsonc`
- 项目配置：项目根目录的 `opencode.json` 或 `opencode.jsonc`
- API Key：通过 `opencode auth login` 管理，保存在
  `~/.local/share/opencode/auth.json`（明文，注意权限，不要提交到 Git）

`auth.json` 里按 provider 名称保存，例如：

```json
{
  "alibaba-token-plan-cn": {
    "type": "api",
    "key": "sk-sp-..."
  }
}
```

## 注意事项

- 官方没有 loong64 资产，**不要使用 `opencode upgrade`**；升级时重新下载 deb
  或压缩包覆盖安装。
- 本项目使用 bun 1.4.0 构建（上游要求 1.4.4，构建时放宽了版本检查）。
- iroh / machine-link 在 loong64 上禁用。
- PTY 快照使用纯文本 checkpoint，重新 attach 时不会恢复 SGR 样式。
- OpenTUI 未启用 FFmpeg：图片可用，视频/音频终端功能不可用。

## 构建

源码分支、补丁和完整构建步骤：

- <https://github.com/zevanzhao/opencode/tree/loong64-2.6.1/loong64>
- 构建说明：`loong64/docs/BUILD-loong64.md`
- 验证结果与校验和：`loong64/docs/STATUS.md`
