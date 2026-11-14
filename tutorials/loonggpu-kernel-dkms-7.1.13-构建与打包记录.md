# 编译 Linux 7.1.13 内核并为 loonggpu 打包 DKMS/固件 deb 记录

本文记录 2026 年 10 月，为「国光 UT6500-LA6（3A6000 笔记本）+ loonggpu 驱动」做的一整套工作：
在一台龙芯 3B6000 服务器上编译 Linux 7.1.13 内核、给内核源码打补丁、制作
`linux-image/linux-headers` 的 deb 包，把 loonggpu 驱动打包成可自动编译的 DKMS deb，
去除固件包对 6.6 内核头的依赖，并补上触摸板所需的 GPIO 中断支持。

配套文档：
[国光 UT6500-LA6 使用经验](./GEIT-UT6500-LA6.md) ·
[Debian Testing 中使用 7.1.13 内核](./Debian_testing_with_kernel_7.1.13.md) ·
[防止 gdm3 界面下系统自动挂起](./no_suspend_in_gdm3.md)

> 约定（为方便，本文不写具体机器地址与个人路径）：
> - 笔记本（记为 **LA6**）运行 `7.1.13+deb14-loong64`，是最终使用驱动的机器。
> - 编译在远程的龙芯 **3B6000** 服务器上完成（loongarch64，通过 SSH 操作）。
> - 下文用 `$KSRC` 表示 3B6000 上的内核源码目录，`$OUT` 表示打包输出 deb 的目录，
>   `$LDEB` 表示把 deb 拷回笔记本后存放的目录。按自己的实际路径替换即可。

---

## 0. 环境与前提

- 笔记本默认 `gcc` 是 **gcc-16**，但 Debian 7.1.13 内核是用 **gcc-15** 编译的
  （内核配置 `CONFIG_CC_VERSION_TEXT="loongarch64-linux-gnu-gcc-15 (Debian 15.3.0-2) 15.3.0"`）。
  因此**编译内核与内核模块都要显式使用 gcc-15**。
- gcc-15/16 默认 C 标准是 `-std=gnu23`（C23）。内核源码 / loonggpu 的 `conftest.sh` 需要 `-std=gnu11`；
  另外内核对匿名结构体依赖 `-fms-extensions`（内核 `Makefile` 通过 `CONFIG_CC_MS_EXTENSIONS=-fms-extensions` 传入）。
  这两点是后面 `conftest.sh` 出问题的根因。

### 3B6000 基本信息（实测）

| 项目 | 值 |
|---|---|
| 处理器 | Loongson-3B6000，12 核 ×2 线程 = 24 逻辑 CPU，1 socket，L3 32 MiB |
| 内存 | 31 GiB，Swap 31 GiB |
| 存储 | NVMe 238.5 G（`/`、swap、`/boot/efi`） + SATA 1.8 T（`/data`） |
| 自带内核 | `7.2.11+deb14-loong64` |

### 触摸板为什么会出问题（先给结论）

LA6 的触摸板是一颗 **HID-over-I2C** 设备（ACPI `PNP0C50`），中断线接到 LS7A 的某个 GPIO。
7.1 源码里的 `gpio-loongson-64bit` 驱动**尚未给 LS7A 提供中断支持**（且 LS7A 的 GPIO 4..56 共用一根中断引脚），
导致触摸板一直停在 `waiting_for_supplier`，从不 probe，表现为「触摸板完全不可用」。
这需要额外一个补丁，见 [第 2 节的第 4 个补丁](#24-第-4-个补丁触摸板与-ls7a-gpio-中断)。

---

## 1. 在 3B6000 上编译 7.1.13 内核并打成 deb

### 1.1 选择配置文件

Debian 提供两处配置：

- `/boot/config-7.1.13+deb14-loong64`（**运行内核实际使用的配置**）
- `/usr/src/linux-config-7.1/config.loong64_none_loong64.xz`

实测：对于 7.1.13，把上面 `linux-config` 的 xz 解压后与 `/boot/config-7.1.13+deb14-loong64`
**逐字节相同**（234133 字节、9449 行、`diff` 为空），用哪个都行。

但**一般应优先 `/boot/config-$(uname -r)`**：`linux-config-<系列>` 只对应该系列的最新补丁版本，
例如 `linux-config-7.2` 与 `/boot/config-7.2.11+deb14-loong64` 相同，
而与 `7.2.6/7.2.8/7.2.9` 的配置有十几行差异。

```bash
cd "$KSRC"
cp /boot/config-7.1.13+deb14-loong64 .config
```

### 1.2 打开需要的驱动选项、关闭调试

```bash
scripts/config --module  CONFIG_GPIO_LOONGSON_64BIT
scripts/config --module  CONFIG_I2C_LS2X
scripts/config --module  CONFIG_I2C_HID_ACPI
# 关闭调试信息（否则编译极慢）
scripts/config --enable  CONFIG_DEBUG_INFO_NONE
scripts/config --disable CONFIG_DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT
# 关键：用 gcc-15 规整配置，否则会把编译器探测结果写成 gcc-16
make olddefconfig CC=gcc-15
```

几个坑：

- **必须带 `CC=gcc-15`** 运行 `olddefconfig`，否则 `CONFIG_CC_VERSION_TEXT`/`CONFIG_GCC_VERSION` 等会被改写成 gcc-16。
- 只设 `CONFIG_DEBUG_INFO_NONE=y` 不够，还要同时关掉 `CONFIG_DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT`，
  否则 `olddefconfig` 会因 choice 默认值把它复位。
- 3B6000 上若未装 `rustc/bindgen`，`olddefconfig` 会自动关闭 `CONFIG_RUST` 及一批 Rust 符号（对本用途无影响）。
- 若在意体积/BTF：`pahole` 版本若与建内核时不一致，好在 BTF 已关，无影响。

### 1.3 编译 + 打 deb（`bindeb-pkg`）

```bash
# 需要：dpkg-dev、fakeroot、bc/bison/flex/cpio/rsync/zstd/openssl/kmod/pahole、
#       libelf-dev/libssl-dev/libncurses-dev、dh-dkms
setsid nohup env DEB_BUILD_OPTIONS=parallel=24 \
  make -j24 CC=gcc-15 LOCALVERSION=+deb14-nl38-loong64 \
       DPKG_FLAGS="-j24 --no-check-builddeps" bindeb-pkg \
  >/tmp/nl38-build.log 2>&1 &
```

踩坑记录：

- `bindeb-pkg` 会调 `dpkg-buildpackage ... -j1`，把并行度限成 1；
  用 `DPKG_FLAGS="-j24"` 追加一个 `-j24` 覆盖（最后的 `-j` 生效）。
- 生成的 `debian/control` 里 `Build-Depends` 含 `libdw-dev`，若未装 → 用 `--no-check-builddeps` 跳过。
- **Debian 包名不能含大写字母**：`LOCALVERSION` 里的 `NL38` 会让包名非法。
  `dpkg-deb` 会告警并把包名小写化；更严重的是 `builddeb` 用**包名**推导 headers 目录名，导致
  headers 装到 `/usr/src/linux-headers-...-nl38-...`（小写），而**模块目录用的是 `KERNELRELEASE`（大写）**
  `/lib/modules/7.1.13+deb14-NL38-loong64/`，二者不一致，`/lib/modules/<ver>/build` 链接会错位，DKMS 无法工作。
  **结论：`LOCALVERSION` 里别用大写。** 最终改成 `+deb14-nl38-loong64` 重编（只改 release 时，
  Kbuild 只重建版本派生部分 + `.module-common.o` + 重链所有 `.ko`，约 4 分钟）。

产物（在源码树上一级 `$OUT`）：

```
linux-image-7.1.13+deb14-nl38-loong64_..._loong64.deb
linux-headers-7.1.13+deb14-nl38-loong64_..._loong64.deb
linux-libc-dev_..._loong64.deb
```

把这三个 deb 拷到笔记本的 `$LDEB`，并核对两端 `sha256sum` 一致。

### 1.4 为什么没有 `linux-kbuild` / `linux-headers-*-common`？

这是**两套打包体系**的差异：

- 内核自带的 `bindeb-pkg`（`scripts/package/mkdebian`）是通用、自包含的打包器，
  只产出 `linux-image`、`linux-headers`、`linux-libc-dev`（以及可选 `-dbg`）。
  它的 headers 包**自带完整 `scripts/`(kbuild) 与 `tools/`**，所以既不需要单独的 `linux-kbuild`，也不需要 `-common`。
- `linux-kbuild-*`、`linux-headers-*-common` 是 Debian 官方 `linux` 源码包在它自己的 `debian/` 目录里定义的多 flavour 复用包；
  这棵上游源码树里**没有 Debian 的 `debian/`**（只有内核自带的 `scripts/package/debian/`），所以不会生成。

若要产出官方那套包，需要 Debian `linux` 源码包（`apt-get source linux` 或 `.dsc`+`.orig`+`.debian` 三件套）后走官方 `debian/rules`。

### 1.5 改 LOCALVERSION 不会全量重编

只改 `LOCALVERSION`/release 时，Kbuild 只重建：
版本头（`include/config/kernel.release`、`include/generated/utsrelease.h`）、
存放 vermagic 的共享对象 **`.module-common.o`**，并 **重链所有 `.ko` 与 vmlinux**；
耗时的 `.c` 编译被复用（实测整体只重编了 37 个普通 `.o`、重链约 2900 个 `.ko`，几分钟完成）。

> 注意：若改动的是**编译命令串**（如 `gcc-15` 被写成 `gcc`）或影响代码的配置，则会导致相关（甚至全部）重编。

---

## 2. 给 Linux 7.1 源码打补丁（并在 3B6000 建 git 仓库）

源码树在 3B6000 的 `$KSRC`。先 `git init` 初始化空仓库，之后按需逐个打补丁并提交。

在空仓库里 `git add -A` 会因内核 `.gitignore` 有一行 `/*` 而**暂存 0 个文件**，
需 `git add -A -f` 强制添加。补丁提交用 `--author` 保留原作者署名。

### 2.1 AOSC-Tracking 的四个补丁

| 补丁 | 提交 | 作用 |
|---|---|---|
| ACPI 板级初始化（LS7A PWM3 look-up，供背光） | `dbb668a14178` | 让 loonggpu 通过 ACPI 找到 PWM |
| 修正 PWM 控制器默认频率 50kHz→50MHz | `30b69e76d820` | 背光频率 |
| 修复 S3 挂起唤醒（cache flush 策略） | `02bbc23d5c61` | S3 唤醒 |
| **添加 LS7A GPIO 中断支持** | `e29193f3f1a3` | **触摸板**（见 2.4） |

处理方式：

- 先 `git apply --check` / `git apply --reverse --check` 判断是否已应用。
- ACPI 补丁的 `drivers/acpi/scan.c` hunk 与 7.1 树不符（本树是 `acpi_power_resources_init()` 而非
  `acpi_int340x_thermal_init()`）：用 `git apply --exclude=drivers/acpi/scan.c` 应用其余部分，
  再手工在 `acpi_init_lpit();` 之后插入 `acpi_ls7a_pwm_init();`。

### 2.2 递交的内核版本名

`bindeb-pkg` 生成的内核包版本类似 `7.1.13-g<短哈希>-<修订号>`；`release` 名由 `LOCALVERSION` 控制，
本文统一为 `7.1.13+deb14-nl38-loong64`。

### 2.3 git 历史（示意）

```
<base>     （本地导入）              Import Linux 7.1 source tree (loongarch64)     # 基线
<p1>       Xi Ruoyao <xry111@xry111.site>  AOSCOS: ACPI / scan: Add pwm_lookup_entry for PWM3 on LS7A
<p2>       Xi Ruoyao <xry111@xry111.site>  pwm: loongson: Fix LOONGSON_PWM_FREQ_DEFAULT
<p3>       Li Jun <lijun01@kylinos.cn>     LoongArch: Update the flush cache policy
<p4>       Xi Ruoyao <xry111@xry111.site>  AOSCOS: gpio: loongson-64bit: Add LS7A GPIO interrupt support
```

### 2.4 第 4 个补丁：触摸板与 LS7A GPIO 中断

**症状**：换上新编译的内核后，挂起正常了，但触摸板仍不可用。

**排查**（关键点）：

- 三个模块其实都**正常加载**：`i2c_hid_acpi`、`i2c_hid`、`i2c_ls2x`、`gpio_loongson_64bit` 都在。
- GPIO 控制器也正常：平台驱动名是 **`loongson-gpio`**（不是模块名 `gpio-loongson-64bit`），
  已绑定 ACPI `LOON0002:00`，并注册了 `gpiochip`（label `ls7a_gpio`）。
- 但触摸板设备（ACPI `PNP0C50:00`，HID-over-I2C）的 i2c 适配器一直卡在 **`waiting_for_supplier`**，
  从不 probe；`/proc/bus/input/devices` 里没有触摸板。
- 源码层面：本内核的 `gpio-loongson-64bit` 是较新版本，LS7A 走 `to_irq` 路径，而
  `loongson_gpio_ls7a_data` **没有中断支持**。原补丁要做的就是给它加 `is_ls7a` 标志，
  并把 IRQ 序号 clamp 到 4（因为 LS7A 的 GPIO 4..56 共用同一中断引脚，
  否则 `platform_get_irq(pdev, 50)` 会失败）。

**处理**：旧补丁基于更老版本的驱动，不能直接 `git apply`。按其语义在新版驱动上做等价改动：

```c
/* drivers/gpio/gpio-loongson-64bit.c */
#include <linux/minmax.h>                 /* 新增，用于 MIN */

struct loongson_gpio_chip_data {
    ...
    const struct irq_chip *girqchip;
    bool            is_ls7a;              /* 新增 */
};

static int loongson_gpio_to_irq(...) {
    ...
    if (lgpio->chip_data->is_ls7a)
        offset = MIN(offset, 4);          /* 新增 */
    return platform_get_irq(pdev, offset);
}

static const struct loongson_gpio_chip_data loongson_gpio_ls7a_data = {
    ...
    .inten_offset = 0xb00,
    .is_ls7a = true,                      /* 新增 */
};
```

### 2.5 先只重建 GPIO 模块（快速验证）

由于 `CONFIG_GPIO_LOONGSON_64BIT=m`，触摸板修复只涉及一个模块，可不必重编整个内核：

```bash
cd "$KSRC"
# 注意必须带 LOCALVERSION，否则 include/config/kernel.release 会被覆盖成 "7.1.13+"
make -j24 CC=gcc-15 LOCALVERSION=+deb14-nl38-loong64 modules
# 产物：drivers/gpio/gpio-loongson-64bit.ko，vermagic 应为 7.1.13+deb14-nl38-loong64
```

把该 `.ko` 拷到笔记本替换并用 root 重载（或重启）：

```bash
KVER="$(uname -r)"
DIR="/lib/modules/$KVER/kernel/drivers/gpio"
sudo cp gpio-loongson-64bit.ko "$DIR/gpio-loongson-64bit.ko"
sudo rm -f "$DIR/gpio-loongson-64bit.ko.xz"
sudo depmod -a "$KVER"
sudo modprobe -r gpio_loongson_64bit 2>/dev/null || true
sudo modprobe gpio_loongson_64bit
# 若热重载后触摸板仍不出现：更新 initramfs 后重启
sudo update-initramfs -u -k "$KVER" && sudo reboot
```

验证：`cat /proc/bus/input/devices | grep -i -A1 touch`；且
`ls /sys/bus/i2c/devices/i2c-PNP0C50:00/` 里不再有 `waiting_for_supplier`。

### 2.6 再把补丁并入内核 deb（持久化）

上一步只是热替换了一个 `.ko`；重装内核包会把它覆盖回去。要持久化，用同样的命令重跑 `bindeb-pkg`
（源码已含补丁），得到新的 `linux-image/linux-headers/linux-libc-dev`（`release` 名不变，
包版本因新提交而变化）。验证包内模块确为补丁版：

```bash
IMG=linux-image-7.1.13+deb14-nl38-loong64_*.deb
dpkg-deb -c "$IMG" | grep gpio-loongson-64bit            # 确认在包内
# 解出并反汇编，能看到 is_ls7a 判断与 clamp 到 4：
dpkg-deb --fsys-tarfile "$IMG" | tar -xO \
  ./lib/modules/7.1.13+deb14-nl38-loong64/kernel/drivers/gpio/gpio-loongson-64bit.ko.xz \
  | xz -dc > /tmp/gpio.ko
objdump -d /tmp/gpio.ko | sed -n '/<loongson_gpio_to_irq>:/,/^$/p'
```

安装新内核包（需 root）：

```bash
sudo dpkg -i "$LDEB"/*.deb
sudo update-initramfs -u -k 7.1.13+deb14-nl38-loong64   # linux-image 的 postinst 通常已做
sudo reboot
```

---

## 3. 把 loonggpu 驱动打包成可自动编译的 DKMS deb

参考已有的厂商包 `loonggpu-kernel-dkms_1.0.2-lnd25.1_loong64.deb`（由 `dh_dkms` 生成），
基于适配 7.1 的分支 `aosc/v1.0.2-lnd25.1` 重新打包。要求：安装后自动为当前内核编译，
且**内核 ≥ 7.2 时不编译**（7.2 起内核自带 loonggpu 驱动）。

### 3.1 内核版本门限（关键）

DKMS 3.2.2 支持在 `dkms.conf` 里做门限，命中时 `dkms build` 返回 **77**，
`/usr/lib/dkms/common.postinst` 与 `dkms_autoinstaller` 都会**优雅跳过**（不会让 postinst 失败）。
采用正则只允许 6.x/7.0/7.1：

```sh
BUILD_EXCLUSIVE_KERNEL="^(([0-6]\.)|(7\.[01]\.))"
```

同时把 `PACKAGE_VERSION` 改为 `#MODULE_VERSION#`，交给 `dh_dkms` 在打包时替换成上游版本 `1.0.2`。

### 3.2 打包方式：`debian/` + `dh_dkms`

```bash
sudo apt install dh-dkms        # 提供 dh_dkms 与 dh-sequence-dkms
dpkg-buildpackage -b -uc -us -d
```

`dh_dkms` 的约定（读它的实现确认）：

- 它把 `dkms.conf` 装到 `/usr/src/<name>-<ver>/`，**但不装源码树**——源码由我们的 `debian/install` 装到同一目录。
- 它自动在 postinst/prerm 里追加“DKMS 触发”段；自定义 `debian/postinst` 用 `#DEBHELPER#` 占位可精确控制顺序。

`debian/` 内容：`control`、`changelog`、`rules`（`dh $@` + 空 `override_dh_auto_*`）、
`source/format`（`3.0 (native)`）、`dkms`（指针→上游 `dkms.conf`）、`loonggpu-kernel-dkms.install`、
`70-loonggpu.rules`、`copyright`、以及自定义 `postinst`/`prerm`。

`debian/install` 里显式列出进 `/usr/src/loonggpu-1.0.2/` 的顶层项（不含 `dkms.conf`，由 dh_dkms 放）。

### 3.3 对参考包逻辑的修复

参考包的 postinst/prerm（厂商版）有几个隐藏问题，已修复：

1. prerm 删的是 `gsgpu-blacklist.conf`，而 postinst 写的是 `loongson-blacklist.conf` → **卸载残留**。已按正确名删。
2. 参考逻辑无条件检查 `linux-headers-$(uname -r)`，缺失就 `exit 1` —— 与「≥7.2 不编译」冲突。
   改为**先判断内核门限**：`>= 7.2` 直接跳过整段（不查 headers、不改 initramfs/dracut、不重生成 initrd）。
3. 去掉 prerm 里无效的 `/etc/initramfs-tools/module`（少个 s）逻辑。
4. `[ $no_initrd ] && return` 在 `set -e` 下写法脆弱，改为 `if [ -n "$no_initrd" ]; then return; fi`。
5. `Depends` 去掉硬编码的 `linux-headers-6.6.52-loong64`；headers 存在性由 postinst 按当前内核检查。
6. blacklist 沿用 `loongson`（保留，注释说明其作用可能有限）。

postinst 最终顺序：`门限判断 → headers 检查 + blacklist/initramfs/dracut 配置 → #DEBHELPER#(DKMS build/install) → 重生成 initrd`。

### 3.4 产物与验证

产物：`loonggpu-kernel-dkms_1.0.2-lnd25.1+7.1.13_loong64.deb`

```
Depends: dkms (>= 2.1.0.0), libc | libc6-dev, autoconf, automake,
         dracut | initramfs-tools, firmware-loongson-graphics
```

无需 root、用临时 dkms 树真实验证（`dkms --dkmstree ... --sourcetree ...`）：

- `dkms build -k 7.2.11+deb14-loong64` → **exit 77**，提示 `BUILD_EXCLUSIVE ... should not be built` ✔
- `dkms build -k 7.1.13+deb14-loong64` → **exit 0**，`Building module(s) ... done` ✔（DKMS 会自动用内核当初的编译器 gcc-15）

安装（需 root）：

```bash
sudo dpkg -i loonggpu-kernel-dkms_1.0.2-lnd25.1+7.1.13_loong64.deb
dkms status          # 期望: loonggpu/1.0.2, 7.1.13+deb14-loong64: installed
modprobe loonggpu && lsmod | grep loonggpu
```

---

## 4. 去掉固件包对 6.6 内核头的依赖

厂商固件包 `firmware-loongson-graphics_1.0.2-lnd25.1_loong64.deb`
带有 `Depends: linux-headers-6.6.52-loong64`。处理：

```bash
dpkg-deb -R <原deb> /tmp/fw                # 解包
# 删除 DEBIAN/control 里的 Depends: linux-headers-6.6.52-loong64
# 并把 Version 加后缀以区分：1.0.2-lnd25.1 -> 1.0.2-lnd25.1+7.1.13
fakeroot dpkg-deb --build --root-owner-group /tmp/fw <输出.deb>
```

产物：`firmware-loongson-graphics_1.0.2-lnd25.1+7.1.13_loong64.deb`
（无 `Depends`，保留 `Suggests: initramfs-tools`，文件与权限与原包一致）。

---

## 5. 关键路径与命令速查

目录约定（按实际替换）：

| 记号 | 含义 |
|---|---|
| `$KSRC` | 3B6000 上的内核源码目录（git 仓库，含各补丁） |
| `$OUT` | 3B6000 上 `bindeb-pkg` 输出 deb 的目录（源码树上一级） |
| `$LDEB` | 笔记本上存放各 deb 的目录 |
| `$DKMS` | 笔记本上 loonggpu-kernel-dkms 源码仓库目录 |

常用命令：

```bash
# 单独编译 loonggpu 内核模块（面向某 kernelver）
env LG_VERBOSE=1 make -j8 modules CC=gcc-15 LD=ld.bfd KERNEL_UNAME=7.1.13+deb14-nl38-loong64

# 重新打内核 deb（含补丁；$OUT 中生成）
make -j24 CC=gcc-15 LOCALVERSION=+deb14-nl38-loong64 \
     DPKG_FLAGS="-j24 --no-check-builddeps" bindeb-pkg

# 给某内核单独构建 DKMS 模块
sudo dkms install loonggpu/0.1 -k <kernelver>
```

---

## 6. 结论与注意事项

- **编译器必须匹配**：内核与模块都用 gcc-15；DKMS 3.2.2 会自动从内核 `CONFIG_CC_VERSION_TEXT` 选编译器。
- **`LOCALVERSION` 不要用大写**：Debian 包名只允许小写，且 `builddeb` 用包名推导 headers 目录，
  大写会导致 headers 目录与模块目录大小写不一致、`/lib/modules/<ver>/build` 错位、DKMS 失效。
- **只改 `LOCALVERSION` 不会全量重编**：Kbuild 只重建版本头 + `.module-common.o`(vermagic) + 重链所有 `.ko`/vmlinux。
- **内核版本依赖已内嵌模块**（`.modinfo` 的 `vermagic`）：为某 release 编的 `.ko` 不能给另一 release 用，需按新 `kernelver` 重编。
- **触摸板**：除了三个 `=m` 与关调试，还必须打 `e29193f3f1a3`（LS7A GPIO 中断），否则设备会卡在
  `waiting_for_supplier`。该驱动是模块，可先只重编该模块验证，再重打内核 deb 持久化。
- 给 7.1 源码打补丁后，DKMS 分支要用 `aosc/v1.0.2-lnd25.1`（`aosc/v1.0.1-alpha-lnd25.5` 无法用于 7.1.13）。

*记录时间：2026-10-25（初版），同日补充触摸板 / LS7A GPIO 中断补丁与内核 deb 重建。*