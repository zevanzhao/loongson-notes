# 龙芯平台 Clash Verge 界面空白 / EGL surfaceless 报错的解决

本文记录在龙芯笔记本上运行 Clash Verge（Rev）时遇到的两个相关故障：启动直接 abort，以及更新后能启动但窗口空白。二者根因都指向 WebKitGTK 在 LoongGPU 上的 EGL / GBM 渲染路径。

## 0. 环境

| 项目 | 值 |
|---|---|
| 系统 | Debian GNU/Linux forky/sid, loongarch64 |
| 内核 | 6.18.15+deb14-nl38-loong64 |
| GPU | LoongGPU(TM) LG110（另有 gsgpu 设备） |
| 厂商 GL 库 | `loonggl 1.0.2-lnd25.1`（提供 `libEGL_loonggpu` / `libEGL_gsgpu`） |
| 系统 Mesa | 26.1.6（`libgl1-mesa-dri`，含 `swrast_dri.so` 等） |
| Clash Verge | 2.4.6（Tauri，使用 webkit2gtk-4.1） |
| WebKitGTK | 2.52.6-1 |

会话为 X11（`XDG_SESSION_TYPE=x11`，MATE 桌面）。

## 1. 症状

### 1.1 启动直接 abort

```text
libEGL warning: MESA-LOADER: failed to open swrast: /usr/lib/dri/swrast_dri.so: 无法打开共享目标文件: 没有那个文件或目录 (search paths /usr/lib/loongarch64-linux-gnu/loonggpu/dri:${ORIGIN}/dri:/usr/lib/dri, suffix _dri)

Could not create surfaceless EGL display: EGL_NOT_INITIALIZED. Aborting...
```

### 1.2 更新后能启动，但界面空白

进程和托盘都在，日志里能看到窗口创建成功，但界面不显示，关键报错是：

```text
Failed to create GBM buffer of size 1918x1107: no valid format found
```

同时 `libayatana-appindicator is deprecated` 和 `Gdk-CRITICAL ... gdk_window_thaw_toplevel_updates` 都会出现，但这两条只是警告，与本故障无关。

## 2. 根因

### 2.1 WebKitGTK 的渲染路径

WebKitGTK 默认通过 **EGL + GBM DMA-BUF** 做加速合成。在这块 LoongGPU 上创建 GBM buffer 失败（`no valid format found`），WebKit 拿不到可用的合成缓冲，窗口内容就渲染不出来，表现为「窗口存在但空白」。

### 2.2 `surfaceless EGL` 报错来自 WebKit 自己

那句 `Could not create surfaceless EGL display ... Aborting...` 并不是 Mesa 或 libEGL 打印的，而是 **libwebkit2gtk 自身**里的字符串，可以直接验证：

```bash
grep -ral 'Could not create surfaceless EGL display' /usr/lib/loongarch64-linux-gnu/
# /usr/lib/loongarch64-linux-gnu/libwebkit2gtk-4.1.so.0.21.10
```

也就是说 WebKit 会主动创建 surfaceless EGL display，失败就 `abort()`。因此仅禁用 DMABUF 渲染还不够，必须让 surfaceless EGL 能成功初始化。

### 2.3 厂商 EGL 找不到 swrast

厂商 `loonggl` 的 EGL 搜索路径是：

```text
/usr/lib/loongarch64-linux-gnu/loonggpu/dri : ${ORIGIN}/dri : /usr/lib/dri
```

而系统的 `swrast_dri.so` 实际在：

```text
/usr/lib/loongarch64-linux-gnu/dri/swrast_dri.so
```

这个目录不在厂商 EGL 的搜索路径里，所以回退软件渲染时找不到 swrast。

### 2.4 不能直接把系统 swrast 塞给厂商 EGL

把系统（Mesa 26.1.6）的驱动目录直接指给厂商 EGL，会报版本不匹配：

```text
libEGL fatal: did not find extension DRI_Mesa version 1
```

这是因为 `loonggl` 内置的是旧版 Mesa，与系统 Mesa 的 DRI 接口对不上。所以正确做法是**让 EGL 使用系统 Mesa 的供应商**，而不是让旧 loader 去加载新 swrast。

## 3. 定位过程（最小复现）

用一个最小的 EGL surfaceless 测试程序，绕开 eglinfo 的额外干扰，直接验证不同供应商组合：

```c
// /tmp/egltest.c
#include <EGL/egl.h>
#include <EGL/eglext.h>
#include <stdio.h>

int main(void) {
    PFNEGLGETPLATFORMDISPLAYEXTPROC getpd =
        (PFNEGLGETPLATFORMDISPLAYEXTPROC)eglGetProcAddress("eglGetPlatformDisplayEXT");
    EGLDisplay d = getpd
        ? getpd(EGL_PLATFORM_SURFACELESS_MESA, EGL_DEFAULT_DISPLAY, NULL)
        : eglGetDisplay(EGL_DEFAULT_DISPLAY);
    if (d == EGL_NO_DISPLAY) {
        printf("no display err=0x%x\n", eglGetError());
        return 1;
    }
    EGLint maj, min;
    if (!eglInitialize(d, &maj, &min)) {
        printf("init failed err=0x%x\n", eglGetError());
        return 2;
    }
    printf("OK EGL %d.%d vendor=%s\n", maj, min, eglQueryString(d, EGL_VENDOR));
    return 0;
}
```

```bash
gcc /tmp/egltest.c -lEGL -o /tmp/egltest
```

三种情况实测结果：

```bash
# 1) 默认（厂商 loonggl EGL）——失败
/tmp/egltest
# libEGL warning: MESA-LOADER: failed to open swrast: /usr/lib/dri/swrast_dri.so ...
# init failed err=0x3001        # EGL_NOT_INITIALIZED

# 2) 只把驱动目录指给厂商 EGL——失败（版本不匹配）
LIBGL_DRIVERS_PATH=/usr/lib/loongarch64-linux-gnu/dri /tmp/egltest
# libEGL fatal: did not find extension DRI_Mesa version 1

# 3) 强制使用系统 Mesa 的 EGL 供应商 + 系统 DRI 目录——成功
__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json \
LIBGL_DRIVERS_PATH=/usr/lib/loongarch64-linux-gnu/dri /tmp/egltest
# OK EGL 1.5 vendor=Mesa Project
```

结论：**禁用 DMABUF 渲染（解决 GBM 报错）+ 强制系统 Mesa EGL 供应商（解决 surfaceless EGL abort）**。

## 4. 解决方案

新建一个用户级启动包装器 `~/.local/bin/clash-verge`：

```sh
#!/bin/sh
# Workaround for LoongArch + loonggl vendor EGL:
#  - WebKitGTK 的 DMA-BUF/GBM 渲染在 LoongGPU 上创建缓冲失败，窗口空白
#  - 厂商 loonggl EGL 找不到 swrast，surfaceless EGL 初始化失败并 abort
# 解决：禁用 DMABUF 渲染，并让 EGL 使用系统 Mesa(含 swrast)。
export WEBKIT_DISABLE_DMABUF_RENDERER=1
export WEBKIT_DISABLE_COMPOSITING_MODE=1
export __EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json
export LIBGL_DRIVERS_PATH=/usr/lib/loongarch64-linux-gnu/dri
exec /usr/bin/clash-verge "$@"
```

```bash
chmod +x ~/.local/bin/clash-verge
```

各个变量的作用：

| 变量 | 作用 |
|---|---|
| `WEBKIT_DISABLE_DMABUF_RENDERER=1` | 关闭 WebKit 的 DMA-BUF 渲染，解决 `Failed to create GBM buffer` |
| `WEBKIT_DISABLE_COMPOSITING_MODE=1` | 关闭加速合成，走非 GPU 的合成路径 |
| `__EGL_VENDOR_LIBRARY_FILENAMES=.../50_mesa.json` | 让 glvnd 只使用系统 Mesa 的 EGL 供应商（26.1.6） |
| `LIBGL_DRIVERS_PATH=/usr/lib/loongarch64-linux-gnu/dri` | 指定含 `swrast_dri.so` 的系统 DRI 目录 |

之所以用 `~/.local/bin` 包装器，而不是改 desktop 文件：图形会话的 `PATH` 中 `~/.local/bin` 排在 `/usr/bin` 之前，因此终端里的 `clash-verge`、应用菜单里的 `Exec=clash-verge %u`、以及 `~/.config/autostart/clash-verge.desktop` 都会优先命中这个包装器。原程序 `/usr/bin/clash-verge` 保持不变，系统包升级也不会覆盖包装器。

> 排查时可用 `command -v clash-verge` 确认命中的是 `~/.local/bin/clash-verge`。

## 5. 验证

启动后日志不再出现 `Failed to create GBM buffer` 和 `Aborting`，并且 UI 加载阶段完整走到：

```text
[Cmd] UI加载阶段更新: Loading
[Cmd] UI加载阶段更新: DomReady
[Cmd] UI加载阶段更新: ResourcesLoaded
[Window] UI已标记为完全就绪
```

可以用窗口截图进一步确认（ImageMagick 的 `import`）：

```bash
wmctrl -l | grep -i 'Clash Verge'
import -window <窗口ID> /tmp/clash.png
```

## 6. 备注与踩坑

- `libayatana-appindicator is deprecated`、`Gdk-CRITICAL ... gdk_window_thaw_toplevel_updates` 都是无害警告，可以忽略。
- 不建议把系统 `swrast_dri.so` 软链接进 `/usr/lib/dri` 或厂商目录来「补路径」：厂商 EGL 是旧 Mesa，加载系统新 swrast 会因 `DRI_Mesa version` 不匹配而失败甚至段错误。应改用系统 Mesa 供应商（本文做法）。
- 深链接处理文件 `~/.local/share/applications/clash-verge-handler.desktop` 里用的是绝对路径 `/usr/bin/clash-verge`，冷启动 `clash://` 链接时会绕过包装器。日常从终端/菜单/自启动启动不受影响；如需覆盖，可另行把该入口的 `Exec` 也指到包装器。
- 这几个环境变量是**针对 clash-verge 单独生效**的（通过包装器注入），不会影响系统里其他需要 LoongGPU 硬件加速的 EGL 程序。