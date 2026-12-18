# CUPS 2.4.21 打印白纸问题：排查、根因与修复

> **适用场景**：Linux + CUPS 2.4.21 + 传统 PPD/raster 驱动（Epson ESC/P-R、Canon UFR II、Gutenprint 等）。
>
> **典型症状**：打印机正常进纸、出纸，但页面全白、全黑或出现规则条纹；打印任务显示“成功”；`error_log` 没有明显报错；打印机自检页正常。
>
> **一句话结论**：这是 **CUPS 2.4.21 的回归**，不是打印机坏了。CUPS 2.4.21 把 `cupsRasterReadPixels()` 收紧为“一次只能读一行”，而很多老驱动一次读多行，拿到 0 字节后静默输出空页。升级到包含上游修复的 CUPS（预计 2.4.22+）即可；临时方案是降级到 2.4.20，或把驱动改成一次读一行。

---

## 目录

1. [现象](#1-现象)
2. [先排除硬件和文档问题](#2-先排除硬件和文档问题)
3. [根因](#3-根因)
4. [快速确认是不是这个 bug](#4-快速确认是不是这个-bug)
5. [修复方案](#5-修复方案)
6. [如何验证修复](#6-如何验证修复)
7. [上游讨论与时间线](#7-上游讨论与时间线)
8. [常见问题](#8-常见问题)
9. [报告 bug 时附上什么](#9-报告-bug-时附上什么)
10. [参考资料](#10-参考资料)
11. [附录 A：最小复现程序](#附录-a最小复现程序)
12. [附录 B：Epson ESC/P-R 驱动的临时补丁](#附录-bepson-escp-r-驱动的临时补丁)

---

## 1. 现象

升级到 CUPS 2.4.21 后，打印可能出现以下情况：

- 打印机正常走纸，但纸上什么都没有（全白）。
- 或者整页全黑、出现规则横条/竖条、内容错乱。
- CUPS 任务显示 `job-completed-successfully`。
- `lpstat -o` 看不到卡住的任务。
- `/var/log/cups/error_log` 里没有明显错误，或者只有正常的任务日志。
- 打印 CUPS 自带测试页、PDF、图片，结果都一样。
- 打印机自检页、喷嘴检查页正常。
- 同一台打印机换一台机器（或降级 CUPS）后恢复正常。

这类“任务成功但输出空白”的现象，很容易被误判为喷头堵塞、墨盒没墨、驱动没装好。

---

## 2. 先排除硬件和文档问题

在怀疑 CUPS 之前，先做几个基本检查：

```bash
# 打印机是否在线、是否接受任务
lpstat -p -d
lpstat -t

# 打印 CUPS 自带测试页
lp -d PRINTER /usr/share/cups/data/default-testpage.pdf
# 某些发行版路径是 /usr/share/cups/data/testprint
```

另外：

- 从打印机面板打印自检页 / 喷嘴检查页。如果自检页正常，基本可以排除喷头、墨路、硒鼓等硬件问题。
- 确认要打印的 PDF 不是空白，例如：

```bash
pdftotext input.pdf - | head
pdftoppm -f 1 -l 1 -r 60 -png input.pdf /tmp/page
```

- 网络打印机确认能访问管理页或 9100/631 端口。

如果满足以下条件，就高度怀疑本文描述的 bug：

- 打印机自检页正常；
- 所有内容（测试页、PDF、图片）都空白或条纹；
- 任务显示成功；
- `error_log` 没有明显报错；
- 最近升级过 CUPS，版本是 2.4.21。

---

## 3. 根因

### 3.1 CUPS 2.4.21 收紧了 `cupsRasterReadPixels()`

CUPS 2.4.21 中的提交：

- commit `4607efb`（2.4.x 分支）
- PR #1838：*Clarify and enforce the one line rule for cupsRasterRead/WritePixels*
- 合并时间：2026-12-01

在 `cups/raster-stream.c` 的 `_cupsRasterReadPixels()` 中增加了这个判断：

```c
if (r == NULL || r->mode != CUPS_RASTER_READ || r->remaining == 0 ||
    r->header.cupsBytesPerLine == 0 ||
    len != r->header.cupsBytesPerLine)
{
    return (0);
}
```

也就是说：

> `len` 必须**正好等于** `cupsBytesPerLine`（一行），否则直接返回 0。

### 3.2 但旧文档允许“一次读多行”

在 2.4.21 之前，CUPS 的 raster API 文档写的是：

> For best performance, filters should read **one or more whole lines**.
> The `cupsBytesPerLine` value from the page header can be used to allocate
> the line buffer and as the number of bytes to read.

很多老驱动就是按这个用法写的：

- **Epson ESC/P-R**（`epson-escpr-wrapper`）：一次读 128 行：

  ```c
  #define CUPS_READ_LINE 128
  ...
  readpixels = cupsRasterReadPixels(ras, image_raw,
                                    header.cupsBytesPerLine * cups_read_lines);
  ```

- **Canon UFR II / CAPT**：有的驱动一次读 138 行，甚至 483.5 行。
- **Gutenprint**：一次读部分行（partial line）。

在 2.4.21 里，这些调用都会得到 0。

### 3.3 为什么是“任务成功但空白”

`cupsRasterReadPixels()` 返回 0 时：

- 不会设置错误字符串；
- 不会在 `error_log` 里写错误；
- 驱动通常把 0 当作“这一页读完了”；
- 驱动继续生成一个“空页面”，然后退出 0；
- CUPS 只看到过滤器成功退出，于是任务显示 `job-completed-successfully`。

所以现象就是：**打印机收到了一页“空数据”，正常走纸，但纸上没有内容。**

### 3.4 不同驱动的表现

| 驱动 | 读取方式 | 2.4.21 下的表现 |
|---|---|---|
| Epson ESC/P-R | 一次 128 行 | 空白页；发往打印机的 ESC/P-R 数据只有几百字节，没有图像数据 |
| Canon UFR II / CAPT | 一次多行 | 空白、规则横条或整页异常 |
| Gutenprint | 部分行 | 空白、黑页或条纹；需要单独的 Gutenprint 修复 |

> 注意：上游 PR #1875/#1876 修复的是“多行整行读取”。Gutenprint 读的是“部分行”，所以即使升级到包含 #1875/#1876 的 CUPS，Gutenprint 仍可能需要自己的补丁。

---

## 4. 快速确认是不是这个 bug

### 4.1 看版本和驱动

```bash
# CUPS 版本
cups-config --version
# 或者
dpkg -l | grep -E '^ii\s+(cups|libcups)'
# Arch
pacman -Q cups libcups
# Fedora
rpm -q cups cups-libs
```

```bash
# 打印机和 PPD
lpstat -p -d
lpstat -l -p PRINTER
sudo grep -i cupsFilter /etc/cups/ppd/PRINTER.ppd
```

如果：

- CUPS 是 2.4.21；
- 用的是传统 PPD/raster 驱动（不是 driverless IPP）；
- 所有内容都空白/条纹，任务成功；

那么大概率就是这个 bug。

### 4.2 用最小 C 程序直接测试 `cupsRasterReadPixels()`

这是最直接的确认方式：写一个 2 行的 CUPS raster，然后一次性请求 2 行。

- 2.4.21：返回 0（bug）；
- 2.4.20 或修复后的版本：返回 48（2 行 × 24 字节）。

完整代码见[附录 A](#附录-a最小复现程序)。

编译（Debian/Ubuntu 需要开发头文件）：

```bash
sudo apt install libcups2-dev libcupsimage2-dev
gcc -O2 -o raster-test raster-test.c -lcups
./raster-test
echo $?
```

> 如果链接器提示找不到 `cupsRaster*` 符号，再在编译命令末尾加上 `-lcupsimage`。

退出码：

- `0`：已修复（多行读取被接受）；
- `1`：仍是 2.4.21 的严格单行行为；
- `2`：测试程序本身出错。

### 4.3 观察驱动实际发出的数据（可选）

如果想进一步确认“发出去的是空页”，可以抓取滤镜输出：

- Epson 的空页面 ESC/P-R 通常只有 **260 字节**左右，里面只有 `@EJL 1284.4`、`ESCPRLibHD`、`setj`（A4 尺寸）、`sttp`、`endp` 等指令，没有图像数据；
- 正常页面通常有几百 KB。

也可以对滤镜做 `strace`，观察 `cupsRasterReadPixels` 是否返回 0。对普通用户来说，4.2 的 C 程序已经足够。

---

## 5. 修复方案

### 5.1 首选：升级到修复版 CUPS

上游已经修复：

- PR #1875：允许一次读多行整行，读取尽可能多的整行，但不超过页面剩余数据；仍然拒绝部分行。
- PR #1876：把 #1875 移植到 2.4.x 分支。

相关提交在 2026-12-16 进入 2.4.x 分支。**包含该提交的下一个上游版本（预计 2.4.22 或后续版本）** 会修复这个问题。

检查你的发行版是否已经提供：

```bash
# Debian/Ubuntu
apt-cache policy cups libcups2t64 libcups2

# Arch
pacman -Q cups libcups

# Fedora
dnf info cups cups-libs
```

如果候选版本已经包含修复，直接升级即可。

> 注意：发行版的 **revision**（例如 Debian 的 `2.4.21-2`）不一定包含上游修复。
> 例如截至本文写作时，Debian sid 的 `2.4.21-2` 只改了 AppArmor 和 man page，
> 并没有包含 raster 修复。判断标准是上游版本/提交，而不是 revision 数字。

### 5.2 临时方案：降级到 CUPS 2.4.20

这是社区里最常见的临时方案。

#### Debian / Ubuntu

如果仓库里还有 2.4.20：

```bash
# 先确认实际可用的版本号
apt-cache policy cups libcups2t64 libcups2

# 假设版本是 2.4.20-3；t64 系统用 libcups2t64 / libcupsimage2t64
sudo apt install --allow-downgrades \
  cups=2.4.20-3 cups-bsd=2.4.20-3 cups-client=2.4.20-3 \
  cups-common=2.4.20-3 cups-core-drivers=2.4.20-3 \
  cups-daemon=2.4.20-3 cups-ipp-utils=2.4.20-3 \
  cups-ppdc=2.4.20-3 cups-server-common=2.4.20-3 \
  libcups2t64=2.4.20-3 libcupsimage2t64=2.4.20-3
```

> 上面的 `2.4.20-3` 只是示例，请换成 `apt-cache policy` 里实际显示的版本号。
> `apt install pkg=version` 不支持通配符，必须写完整版本号。
> 在 t64 过渡之前的系统上，库包名是 `libcups2` / `libcupsimage2`。

如果仓库里没有 2.4.20，可以从 snapshot.debian.org 下载对应版本的 `.deb`，再用：

```bash
# 把 cups / cups-bsd / cups-client / cups-common / cups-core-drivers /
# cups-daemon / cups-ipp-utils / cups-ppdc / cups-server-common /
# libcups2t64 / libcupsimage2t64 的 .deb 都下载到同一个目录
mkdir -p cups-2.4.20-debs
# ...下载 .deb 到 cups-2.4.20-debs/...
sudo apt install --allow-downgrades ./cups-2.4.20-debs/*.deb
```

降级后一定要 **锁定版本**，否则下一次 `apt upgrade` 会升回 2.4.21：

```bash
sudo apt-mark hold \
  cups cups-bsd cups-client cups-common cups-core-drivers cups-daemon \
  cups-ipp-utils cups-ppdc cups-server-common libcups2t64 libcupsimage2t64
```

> 非 t64 系统把最后两个包名换成 `libcups2` / `libcupsimage2`。

以后修复版发布后，解除锁定：

```bash
sudo apt-mark unhold \
  cups cups-bsd cups-client cups-common cups-core-drivers cups-daemon \
  cups-ipp-utils cups-ppdc cups-server-common libcups2t64 libcupsimage2t64
sudo apt update && sudo apt full-upgrade
```

#### Arch Linux

```bash
# 从 pacman 缓存安装旧版本（示例；文件名以实际缓存为准）
sudo pacman -U /var/cache/pacman/pkg/cups-*2.4.20*.pkg.tar.zst \
               /var/cache/pacman/pkg/libcups-*2.4.20*.pkg.tar.zst
```

在 `/etc/pacman.conf` 中临时加入：

```ini
IgnorePkg = cups libcups
```

等修复版进入仓库后，删除 `IgnorePkg` 并升级。

#### Fedora

```bash
sudo dnf downgrade cups cups-libs
```

并用 `dnf versionlock` 临时锁定。

> **安全提醒**：CUPS 2.4.21 修复了多个 CVE（至少包括 CVE-2026-118978、CVE-2026-107885、CVE-2026-107655）。
> 降级到 2.4.20 会重新暴露这些漏洞。建议只在临时排查、可信局域网、家用环境使用，
> 并尽快升级到包含修复的版本。

### 5.3 临时方案：把驱动改成“一次读一行”

如果不想降级 CUPS，可以给驱动打一个小补丁。以 Epson ESC/P-R 为例：

```diff
-#define CUPS_READ_LINE	128
+#define CUPS_READ_LINE	1
```

完整步骤见[附录 B](#附录-bepson-escp-r-驱动的临时补丁)。

这个方案的优缺点：

- 优点：不用降级 CUPS，安全补丁还在；
- 缺点：需要重新编译驱动；驱动包升级后可能被覆盖；其他驱动（Canon、Gutenprint）需要各自处理。

### 5.4 其他方案：driverless / IPP Everywhere

如果打印机支持 **IPP Everywhere / AirPrint**，可以改用 driverless 队列：

```bash
lpinfo -v
ippfind
```

或者通过桌面环境的“添加打印机”选择 driverless/IPP 方式。

driverless 打印不经过传统的 PPD raster 滤镜，因此不受这个 bug 影响。这是最省心的长期方案之一（前提是打印机支持）。

---

## 6. 如何验证修复

修复后建议做三层验证：

1. **实际打印 CUPS 测试页**：

   ```bash
   lp -d PRINTER /usr/share/cups/data/default-testpage.pdf
   ```

   应该能打出正常内容，而不是白纸/条纹。

2. **运行最小 C 程序**（附录 A）：

   ```bash
   ./raster-test
   echo $?
   ```

   退出码 `0` 表示多行读取已被接受。

3. **观察滤镜输出大小**（可选）：

   - Epson 正常页面通常是几百 KB；
   - 空页面只有约 260 字节。

---

## 7. 上游讨论与时间线

这件事在 OpenPrinting CUPS 上有完整记录：

| 时间 | 事件 |
|---|---|
| 2026-12-01 | PR #1838 合并，commit `4607efb` / `9e5f4e2`：收紧 `cupsRasterRead/WritePixels` 为严格单行 |
| 2026-12-08 | CUPS 2.4.21 发布 |
| 2026-12-10 | Issue #1857：*CUPS 2.4.21 cannot print using legacy raster drivers due to regression in cupsRasterReadPixels* |
| 2026-12-12 | Issue #1866：*cupsRasterReadPixels() silently returns 0 for multi-line reads since 2.4.21*（Canon UFR II 案例） |
| 2026-12-12 | PR #1867：尝试恢复多行读取，后来被标记为 wontfix |
| 2026-12-14 | PR #1875：允许一次读多行整行，拒绝部分行，并修正页尾越界问题 |
| 2026-12-15 | Issue #1885：*libcups 2.4.21 breaks many legacy drivers* |
| 2026-12-16 | PR #1876（#1875 的 2.4.x 移植）合入，commit `75b53d8` |
| 2026-12-18 | 2.4.22 尚未发布；Debian sid 为 2.4.21-2，testing 为 2.4.21-1，experimental 没有更新的版本 |

关键结论：

- 这不是 Epson 一家的问题，而是 CUPS 2.4.21 的 API 收紧导致的**批量回归**；
- Epson、Canon 等驱动是按旧文档的“one or more whole lines”写的，不能说完全是驱动的错；
- 上游已经接受并修复了多行整行读取；下一步是等发行版更新；
- Gutenprint 的部分行读取问题需要 Gutenprint 自己修。

---

## 8. 常见问题

### Q1：为什么任务显示成功？

驱动拿到 0 字节后，把它当成“页面结束”，继续生成一个空页并正常退出。CUPS 只看到过滤器退出码为 0，所以任务成功。

### Q2：为什么 `error_log` 没有报错？

`cupsRasterReadPixels()` 在这种情况下是**静默返回 0**，不设置错误字符串，也不写日志。这是这个问题最难排查的地方。

### Q3：Debian 的 2.4.21-2 修了吗？

没有。`2.4.21-2` 是 Debian 的打包 revision，不等于上游修复。截至本文写作时，它只包含 AppArmor 和 man page 改动。

### Q4：这是 Epson 驱动的锅吗？

主要是 CUPS 2.4.21 的回归。Epson 驱动遵循的是 2.4.21 之前官方文档的用法（一次读多行整行）。上游最终也是通过修改 CUPS 来恢复兼容性的。

当然，驱动如果改成一次读一行，会更健壮；这是很好的临时方案，但不是必须由 Epson 单方面承担的问题。

### Q5：改用 driverless 打印能绕过吗？

通常可以。driverless / IPP Everywhere 不经过传统 PPD raster 滤镜，所以不受这个 bug 影响。前提是打印机支持 IPP Everywhere / AirPrint。

### Q6：降级 CUPS 安全吗？

不理想。2.4.21 修复了多个 CVE，降级会重新暴露它们。建议只在临时排查、可信网络、家用环境使用，并尽快升级到修复版。

### Q7：哪些驱动会受影响？

任何在 `cupsRasterReadPixels()` 中一次读取多行或部分行的传统 raster 驱动，例如：

- Epson ESC/P-R / ESC/P-R2；
- Canon UFR II / CAPT；
- Gutenprint（部分行）；
- 其他第三方 PPD/raster 驱动。

driverless / IPP Everywhere 队列通常不受影响。

---

## 9. 报告 bug 时附上什么

如果你要向上游或发行版报告，建议附上：

- 发行版和版本；
- `cups-config --version`；
- 驱动包名和版本（如 `printer-driver-escpr`、`cups-filters`、`gutenprint`）；
- 打印机型号和连接方式（USB / socket / IPP / dnssd）；
- `lpstat -p -d` 和 `lpstat -o` 输出；
- `error_log` 中对应任务的日志；
- 是否所有内容都空白/条纹，测试页是否也这样；
- 同一个打印机用 driverless 队列是否正常；
- 最小 C 程序（附录 A）的退出码；
- 相关上游 issue 的链接（#1857、#1866、#1885）。

先搜索是否已有相同报告，避免重复提交。

---

## 10. 参考资料

- CUPS 2.4.21 release notes / `CHANGES.md`
- CUPS 2.4.21 release：<https://github.com/OpenPrinting/cups/releases/tag/v2.4.21>
- CUPS CHANGES.md：<https://github.com/OpenPrinting/cups/blob/master/CHANGES.md>
- PR #1838：<https://github.com/OpenPrinting/cups/pull/1838>
- Issue #1857（主 issue，已标记 FIX MERGED）：<https://github.com/OpenPrinting/cups/issues/1857>
- Issue #1866（Canon UFR II，条纹输出）：<https://github.com/OpenPrinting/cups/issues/1866>
- Issue #1871（Epson ESC/P-R 1.8.10，`CUPS_READ_LINE` 128 → 1）：<https://github.com/OpenPrinting/cups/issues/1871>
- Issue #1873（Epson XP-202，260 字节空页；#1857 的 duplicate）：<https://github.com/OpenPrinting/cups/issues/1873>
- Issue #1885（Epson XP-255，260 字节空页）：<https://github.com/OpenPrinting/cups/issues/1885>
- Issue #1884（另一个 2.4.21 回归：打印机列表为空，不是白纸）：<https://github.com/OpenPrinting/cups/issues/1884>
- PR #1875：<https://github.com/OpenPrinting/cups/pull/1875>
- PR #1876：<https://github.com/OpenPrinting/cups/pull/1876>
- CUPS Raster API：<https://www.cups.org/doc/api-raster.html>
- CUPS Raster 格式：<https://www.cups.org/doc/spec-raster.html>

### 社区讨论（案例与临时方案）

- Arch Linux Forum：*The Epson XP 645 is now only printing blank pages*
  <https://bbs.archlinux.org/viewtopic.php?pid=2316606>
- AUR `epson-inkjet-printer-escpr` 评论（多位用户确认 2.4.21 白纸、降级 2.4.20 解决）
  <https://aur.archlinux.org/packages/epson-inkjet-printer-escpr>
- LinuxQuestions：*Regression in CUPS 2.4.21 - all printed pages completely black*
  <https://www.linuxquestions.org/questions/slackware-14/regression-in-cups-2-4-21-all-printed-pages-completely-black-4175769000>


---

## 附录 A：最小复现程序

保存为 `raster-test.c`：

```c
/*
 * 测试 cupsRasterReadPixels() 是否允许一次读多行。
 *
 * 退出码：
 *   0 = 支持一次读多行（已修复）
 *   1 = 只允许一次读一行（CUPS 2.4.21 的回归仍在）
 *   2 = 测试本身出错
 *
 * 编译：
 *   Debian/Ubuntu: sudo apt install libcups2-dev libcupsimage2-dev
 *   Fedora:        sudo dnf install cups-devel
 *   Arch:          sudo pacman -S cups
 *   gcc -O2 -o raster-test raster-test.c -lcups
 */
#include <cups/raster.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

int
main(void)
{
  char path[] = "/tmp/cups-raster-multiline-XXXXXX";
  int fd = mkstemp(path);
  if (fd < 0)
    return 2;
  unlink(path);

  cups_raster_t *w = cupsRasterOpen(fd, CUPS_RASTER_WRITE);
  if (!w) { close(fd); return 2; }

  cups_page_header2_t h;
  memset(&h, 0, sizeof(h));
  h.cupsWidth        = 8;
  h.cupsHeight       = 2;
  h.HWResolution[0]  = 72;
  h.HWResolution[1]  = 72;
  h.PageSize[0]      = 8;
  h.PageSize[1]      = 2;
  h.cupsBitsPerColor = 8;
  h.cupsBitsPerPixel = 24;
  h.cupsBytesPerLine = 24;
  h.cupsColorOrder   = CUPS_ORDER_CHUNKED;
  h.cupsColorSpace   = CUPS_CSPACE_RGB;
  h.cupsCompression  = 0;

  if (!cupsRasterWriteHeader2(w, &h)) {
    cupsRasterClose(w); close(fd); return 2;
  }

  unsigned char line[24];
  memset(line, 0x80, sizeof(line));
  if (cupsRasterWritePixels(w, line, sizeof(line)) != sizeof(line)) {
    cupsRasterClose(w); close(fd); return 2;
  }
  if (cupsRasterWritePixels(w, line, sizeof(line)) != sizeof(line)) {
    cupsRasterClose(w); close(fd); return 2;
  }
  cupsRasterClose(w);

  if (lseek(fd, 0, SEEK_SET) < 0) { close(fd); return 2; }

  cups_raster_t *r = cupsRasterOpen(fd, CUPS_RASTER_READ);
  if (!r) { close(fd); return 2; }

  cups_page_header2_t rh;
  if (!cupsRasterReadHeader2(r, &rh)) {
    cupsRasterClose(r); close(fd); return 2;
  }

  unsigned char buf[48];
  unsigned got = cupsRasterReadPixels(r, buf, sizeof(buf));

  cupsRasterClose(r);
  close(fd);

  return (got == sizeof(buf)) ? 0 : 1;
}
```

运行：

```bash
./raster-test
echo $?
```

- `0`：当前 libcups 支持多行整行读取；
- `1`：仍是严格单行行为（2.4.21）；
- `2`：环境问题（头文件/库/权限等）。

---

## 附录 B：Epson ESC/P-R 驱动的临时补丁

如果暂时不能升级/降级 CUPS，可以改驱动：

```diff
--- a/src/wrapper.c
+++ b/src/wrapper.c
@@
-#define CUPS_READ_LINE	128
+#define CUPS_READ_LINE	1
```

大致步骤（Debian/Ubuntu 示例）：

```bash
# 安装构建依赖
sudo apt build-dep printer-driver-escpr

# 获取源码（需要先启用 deb-src，/etc/apt/sources.list 里的 deb-src 行）
apt-get source printer-driver-escpr
cd epson-inkjet-printer-escpr-*

# 修改读取行数
sed -i 's/^#define CUPS_READ_LINE.*/#define CUPS_READ_LINE\t1/' src/wrapper.c
# 如果 sed 的 \t 在你的系统上不生效，直接用编辑器把 128 改成 1

# 构建
./configure --prefix=/usr --with-cupsfilterdir=/usr/lib/cups/filter
make
# 如果 make 最后在 debian/control.in 步骤报错，但 src/epson-escpr-wrapper 已生成，
# 可以忽略该错误，继续安装。

# 备份并安装
sudo cp -a /usr/lib/cups/filter/epson-escpr-wrapper \
           /usr/lib/cups/filter/epson-escpr-wrapper.orig
sudo install -m 0755 src/epson-escpr-wrapper \
           /usr/lib/cups/filter/epson-escpr-wrapper
sudo systemctl restart cups
```

> 如果 `./configure` 报 "cannot guess build type"，更新源码里的 `config.sub` / `config.guess`，
> 或者指定 `--build=$(dpkg-architecture -qDEB_HOST_GNU_TYPE)`。

回滚：

```bash
sudo install -m 0755 /usr/lib/cups/filter/epson-escpr-wrapper.orig \
           /usr/lib/cups/filter/epson-escpr-wrapper
sudo systemctl restart cups
```

> 如果驱动包已经升级，备份可能已经过时；这时用
> `sudo apt install --reinstall printer-driver-escpr` 恢复更干净。

注意事项：

- 驱动包升级后，补丁可能被覆盖，需要重新打；
- 其他驱动（Canon UFR II、Gutenprint）需要各自的修改；
- 最推荐的长期方案仍然是升级到包含上游修复的 CUPS。

---

## 最后

这个问题的教训是：

> **“任务成功”不等于“真的打印出来了”。**
> 当 CUPS 的过滤器静默返回 0 时，任务仍会显示成功，但输出可能是空页。

如果你遇到类似“所有内容都空白/条纹、任务成功、日志无错误”的情况，先检查 CUPS 版本和驱动读取方式，再决定是升级、降级还是打驱动补丁。希望这篇教程能帮你少走弯路。
