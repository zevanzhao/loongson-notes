# 国光 UT6500-LA6 3A6000笔记本电脑使用经验

我买了一台国光的3A6000笔记本，这里介绍一些我个人的使用经验。

## 基本参数

笔记本采用龙芯3A6000处理器，4核8线程，主频2.0GHz。单内存条插槽，最大支持单条32GB；存储上支持2TB的固态硬盘。屏幕大小14寸，分辨率1920\*1200。

这个笔记本电脑使用的显卡是7A2000桥片上自带的LG100 GPU, 显存2GB。

整机重量1.7Kg。自带电池容量为65Wh,续航在3小时左右。

笔记本电脑的左侧有4个接口，分别是USB type-C的电源接口，通用 USB type-C接口，HDMI接口以及标准USB接口。左侧还有两个指示灯，分别是电源指示灯以及呼吸灯。

右侧有三个接口，分别是网口、标准USB接口以及3.5mm 音频接口。

笔记本电源开关在键盘的右上角。系统信息显示，该电源开关内置了HOLTEK FocalTech的指纹识别模块，实际上因为没有驱动而不可用。

屏幕上方自带了一颗摄像头，有物理遮光罩可以完整的遮住摄像头。内置无线网卡，也有物理开关可以一键关闭无线网（注：该功能需要在BIOS中启用）。

此笔记本可以安装银河麒麟、统信UOS操作系统， 也可以安装Loongnix25 等新世界操作系统。如果安装新世界操作系统，需要注意部分硬件驱动可能不可用。

## 优点与缺点

由于采用了3A6000处理器，笔记本性能上基本可以满足日常办公、娱乐以及轻度开发的需求。重量上也基本可以满足移动办公的需求。

缺点分为两类：硬件上的不足以及以及软件生态的不成熟。

硬件上主要有两个缺点。

第一个缺点是功耗过大，以及由此带来的续航时间短、风扇噪音大的问题。功耗大一部分是因为3A6000处理器本身不是专门为移动需求设计的低功耗处理器，虽然已经降频了，最大功耗也有23W左右，待机功耗7W。另外一个原因是因为采用了7A2000桥片，并由其充当显卡。单单一个桥片的功耗就有10W。电池的续航时间只有3个小时，与主流商用产品动辄10小时的续航相比有些太弱了。

第二个缺点是图形显示性能不够，而且驱动只支持到OpenGL 2.1。任何依赖更高版本openGL的应用都无法运行。具体的表现就是，观看B站视频时，如果弹幕很多的话就会非常卡顿；obs studio, 《我的世界》游戏无法运行。

软件生态上的问题，主要的表现是龙芯的商业操作系统都是基于ABI 1.0（旧世界）开发的。而新世界操作系统目前还谈不上成熟。

## 需要注意的其他事项

### 多系统引导问题

理论上讲，磁盘上可以有多个EFI分区，启动的时候可以让用户选择从哪一个EFI分区启动。但国光笔记本电脑只支持从第一个EFI分区引导。统信UOS、银河麒麟等商用操作系统会强制用户使用第一个EFI分区，也是这个原因。

因此，同时安装多个操作系统的时候，多系统引导会成为一个问题。关于这个问题的解决方案，可以参见[三系统共存操作指南](./龙芯3A6000笔记本-三系统共存操作指南.md)。


### 触摸板的使用

当使用 Debian 官方内核的时候，笔记本的触摸板可能无法使用。该问题在[这里](https://loongfans.cn/zh/guides/errata-laptop)亦有描述。

触摸板是一颗 HID-over-I2C 设备（ACPI `PNP0C50`），中断线接在 LS7A 的 GPIO 上。旧内核的 `gpio-loongson-64bit` 驱动没有提供 LS7A GPIO 中断支持，导致触摸板一直停在 `waiting_for_supplier`，不会 probe。

最简单的办法是直接使用本文配套的 `6.17.12` 或 `6.18.15` 内核 deb（见[内核、驱动和用户态软件包](#内核驱动和用户态软件包)），这些内核已经包含所需补丁和配置，安装后触摸板即可使用。

如果自己编译内核，需要进行如下操作：

* 下载官方源码，并解压缩。
```bash
apt install linux-source-6.17
cd /usr/src/
tar xvfJ linux-source-6.17.tar.xz
cd linux-source-6.17
```

* 修改源码，打上[这里](https://github.com/AOSC-Tracking/linux/commit/e29193f3f1a3)的补丁，添加 LS7A GPIO 中断支持。

* 配置内核。
```bash
cp /boot/config-6.17.11 .config
make menuconfig
```
也可以使用 `/usr/src/linux-config-6.17/config.loong64_none_loong64` 这个配置文件。

配置时需要打开：

```text
CONFIG_GPIO_LOONGSON_64BIT=m
CONFIG_I2C_LS2X=m
CONFIG_I2C_HID_ACPI=m
CONFIG_I2C_HID_CORE=m
CONFIG_GPIO_GENERIC=m
CONFIG_PWM_LOONGSON=y
```

其中 PWM 配置是给背光用的，建议和触摸板配置一起打开。编译内核时不要开启调试选项，否则编译会非常耗时。

完成内核的编译以后，使用新的内核以及内核模块，触摸板就可以驱动了。可以这样检查：

```bash
lsmod | grep -E 'i2c_ls2x|i2c_hid|gpio_loongson|hid_multitouch'
grep -A4 -i touchpad /proc/bus/input/devices
```

正常情况下会看到 `PNP0C50:00 093A:0255 Touchpad`。

关于内核的编译，可以参考[kernel 6.x 内核编译编译](./kernel-compile.md)。

### 系统挂起唤醒问题

使用国光笔记本电脑的时候，如果安装了新世界操作系统，且使用的是上游内核，笔记本电脑挂起到内存以后可能无法正常唤醒。Loongnix 25 提供的 6.6.52 版本内核下，不存在这个问题。

这个问题疑似是笔记本的设计缺陷，可能可以通过升级固件来规避，但现阶段 3.5 版本的固件没有修复这个问题。

修复分两部分：内核平台补丁，以及 systemd-sleep 与 FUSE 的配置。

#### 内核平台补丁

自己编译内核时，需要打上：

* [ACPI 板级初始化代码](https://github.com/AOSC-Tracking/linux/commit/dbb668a14178)补丁。
* [修正 PWM 控制器默认频率](https://github.com/AOSC-Tracking/linux/commit/30b69e76d820)的补丁。
* [修复 S3 挂起以后无法唤醒](https://github.com/AOSC-Tracking/linux/commit/02bbc23d5c6124cf3d0db763501a65736b146092)的补丁。

本文配套的 `6.17.12` / `6.18.15` 内核 deb 已经包含这些补丁，可以直接使用。

#### systemd-sleep 与 FUSE 死锁

实测发现，挂起失败还有另一个独立原因：

- 直接执行 `echo mem | sudo tee /sys/power/state` 会绕过 systemd-sleep，通常可以正常挂起。
- `systemctl suspend`、合盖、电源按钮会经过 logind → systemd-sleep，先冻结 `user.slice`。
- 桌面环境里的 `gvfsd-fuse` / `portal` 属于 `user.slice`，被冻结后无法响应内核的 `filesystems_freeze()`，于是挂起卡死。

解决办法是让 systemd-sleep 不要预冻结用户会话：

```ini
# /etc/systemd/system/systemd-suspend.service.d/50-no-freeze-user.conf
[Service]
Environment=SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=0
```

创建并生效：

```bash
sudo mkdir -p /etc/systemd/system/systemd-suspend.service.d
sudo tee /etc/systemd/system/systemd-suspend.service.d/50-no-freeze-user.conf >/dev/null <<'EOF'
[Service]
Environment=SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=0
EOF
sudo systemctl daemon-reload
```

确认设置已经生效：

```bash
systemctl show systemd-suspend.service -p Environment -p DropInPaths
```

之后测试 `systemctl suspend`、合盖和电源按钮。唤醒后可以查看：

```bash
cat /sys/power/suspend_stats/success /sys/power/suspend_stats/fail
```

如果在去掉该设置后再次卡死，硬重启后查看上一次启动的日志：

```bash
journalctl -b -1 | tail -n 200
```

要临时去掉该设置，删除 drop-in 后重新加载即可：

```bash
sudo rm -f /etc/systemd/system/systemd-suspend.service.d/50-no-freeze-user.conf
sudo systemctl daemon-reload
```

> 这里的 gvfs/FUSE 设置是针对 1.0.2 驱动 + GDM3 的经验。1.0.1 驱动不能使用 GDM3，但也不需要这个特殊设置。

> 注意：本文配套的两个 DKMS deb 都只支持 `< 6.19` 内核。`7.1.13` 需要继续使用源码编译或其他旧包，不要使用这两个新 deb。

对于 `>= 6.19` 的内核，目前只测试过 `7.1.13`。在该内核上，无论是否使用 `loonggpu` 驱动，都无法正常使用挂起功能。

参考：[ABI 2.0 系统搭配 LoongGPU 驱动时背光调整功能不可用](https://loongfans.cn/pages/guides/errata-laptop.html)

### 屏幕亮度调节问题

屏幕亮度的调节，需要依赖`pwm-loongson`模块。背光需要以下条件：

- 厂商 `loonggpu` 驱动绑定显示控制器 `0000:00:06.1`（`loonggpu-dc`），并注册 `/sys/class/backlight/loonggpu-bl`。
- 内核启用 `CONFIG_PWM=y` 和 `CONFIG_PWM_LOONGSON=y`（内建），并包含 ACPI PWM3 lookup 补丁。
- 安装 `firmware-loongson-graphics` 固件包。
- `loongson` 模块被 blacklist，不能让它抢走 7A36。

本文配套的 `6.17.12` / `6.18.15` 内核 deb 以及 DKMS 包已经处理了这些条件。

> 注意：加载内核模块时，必须首先加载 `pwm-loongson` 模块，再加载 `loonggpu`，否则无法使用键盘上的背光调节功能。

检查背光：

```bash
ls /sys/class/backlight/
cat /sys/class/backlight/loonggpu-bl/brightness
cat /sys/class/backlight/loonggpu-bl/max_brightness
cat /sys/class/backlight/loonggpu-bl/actual_brightness
```

调节亮度：

```bash
echo 50 | sudo tee /sys/class/backlight/loonggpu-bl/brightness
```

如果 `/sys/class/backlight/` 为空，先确认 `0000:00:06.1` 绑定的是 `loonggpu-dc` 而不是 `loongson`：

```bash
basename "$(readlink -f /sys/bus/pci/devices/0000:00:06.1/driver)"
lsmod | grep -E '^loonggpu|^loongson'
```

### 内核、驱动和用户态软件包

本文配套的 deb 放在 [`GEIT-UT6500-LA6-files`](./GEIT-UT6500-LA6-files/) 目录，完整校验值见 [SHA256SUMS](./GEIT-UT6500-LA6-files/SHA256SUMS)。

#### 内核

| 内核 | 文件 | 说明 |
|---|---|---|
| 6.17.12 | `linux-image-6.17.12+deb14-nl38-loong64_6.17.12-gee46fa9f5ec8-2_loong64.deb`、`linux-headers-6.17.12+deb14-nl38-loong64_6.17.12-gee46fa9f5ec8-2_loong64.deb` | 已包含触摸板、背光、S3 相关补丁 |
| 6.18.15 | `linux-image-6.18.15+deb14-nl38-loong64_6.18.15-ga186526af668-2_loong64.deb`、`linux-headers-6.18.15+deb14-nl38-loong64_6.18.15-ga186526af668-2_loong64.deb` | 已包含触摸板、背光、S3 相关补丁 |

两个内核都可以在 [`GEIT-UT6500-LA6-files/kernels`](./GEIT-UT6500-LA6-files/kernels/) 找到。通常安装 `image` 和 `headers` 即可；`linux-libc-dev` 也一并提供，必要时使用。

安装示例：

```bash
cd tutorials/GEIT-UT6500-LA6-files/kernels
sudo apt install \
  ./linux-image-6.18.15+deb14-nl38-loong64_6.18.15-ga186526af668-2_loong64.deb \
  ./linux-headers-6.18.15+deb14-nl38-loong64_6.18.15-ga186526af668-2_loong64.deb
sudo reboot
```

#### loonggpu DKMS 驱动

这两个包的源码来自 AOSC-Tracking 的 loonggpu-kernel-dkms 仓库：

- 仓库：[AOSC-Tracking/loonggpu-kernel-dkms](https://github.com/AOSC-Tracking/loonggpu-kernel-dkms)
- 1.0.1：分支 [`aosc/v1.0.1-alpha-lnd25.5`](https://github.com/AOSC-Tracking/loonggpu-kernel-dkms/tree/aosc/v1.0.1-alpha-lnd25.5)，commit `e0fd738`
- 1.0.2：分支 [`aosc/v1.0.2-lnd25.1`](https://github.com/AOSC-Tracking/loonggpu-kernel-dkms/tree/aosc/v1.0.2-lnd25.1)，commit `42e77cb`

1.0.2 分支中关键的补丁是[这个](https://github.com/AOSC-Tracking/loonggpu-kernel-dkms/commit/aaee8cb5d7f879ba4cd2cb268a8591f99735b729)。截至 2026 年 10 月 24 日，已经确认 `aosc/v1.0.1-alpha-lnd25.5` 无法用于 `7.1.13` 内核，需要切换到 `aosc/v1.0.2-lnd25.1` 分支。

| 包 | 源码 | 适用范围 | 依赖 |
|---|---|---|---|
| `loonggpu-kernel-dkms_1.0.1-alpha-lnd25.5+rebuild2_loong64.deb` | `aosc/v1.0.1-alpha-lnd25.5` / `e0fd738` | `< 6.19` | 1.0.1 用户态；firmware `>= 1.0.1` |
| `loonggpu-kernel-dkms_1.0.2-lnd25.1+rebuild4_loong64.deb` | `aosc/v1.0.2-lnd25.1` / `42e77cb` | `< 6.19` | 1.0.2 用户态；firmware `>= 1.0.2-lnd25.1` 且 `< 1.0.3` |

两个包都：

- 自动把 `loongson` 加入 `/etc/modprobe.d/blacklist.conf`，已存在则不重复添加。
- 不把 `loonggpu` 加入 initramfs，并会清理旧包留下的相关 initramfs/dracut 配置。
- 按目标内核 `/boot/config-<kver>` 中的 `CONFIG_CC_VERSION_TEXT` 选择编译器。

| 驱动版本 | GDM3 | gvfs/FUSE 特殊设置 |
|---|---|---|
| 1.0.1 | 不能使用 GDM3 | 不需要 |
| 1.0.2 | 可以使用 GDM3 | 需要 `SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=0` |

这两个包都**不能**用于 `6.19` 及更新的内核。`7.1.13` 仍使用源码编译方式，不要安装这两个 deb。

#### 用户态软件包

1.0.1 用户态：

```text
libldrm_1.0.1-alpha-lnd25.5_loong64.deb
libloong-gpucomp_1.0.1-alpha-lnd25.5_loong64.deb
loonggl_1.0.1-alpha-lnd25.5_loong64.deb
loonggpu-settings_1.0.1-alpha-lnd25.5_loong64.deb
xserver-xorg-video-loonggpu_1.0.1-alpha-lnd25.5_loong64.deb
firmware-loongson-graphics_1.0.1-alpha-lnd25.5+rebuild1_loong64.deb
```

1.0.2 用户态：

```text
libldrm_1.0.2-lnd25.1_loong64.deb
libloong-gpucomp_1.0.2-lnd25.1_loong64.deb
loonggl_1.0.2-lnd25.1_loong64.deb
loonggpu-settings_1.0.2-lnd25.1_loong64.deb
xserver-xorg-video-loonggpu_1.0.2-lnd25.1_loong64.deb
firmware-loongson-graphics_1.0.2-lnd25.1+rebuild1_loong64.deb
```

全部文件在 [`GEIT-UT6500-LA6-files/loonggpu-graphics-drivers`](./GEIT-UT6500-LA6-files/loonggpu-graphics-drivers/) 中。

**不要混用 1.0.1 和 1.0.2 的用户态包。** DKMS 包已经通过版本依赖强制匹配：

- 1.0.1 DKMS 需要 1.0.1 用户态。
- 1.0.2 DKMS 需要 1.0.2 用户态。

推荐安装顺序：

1. 安装内核 `image` 和 `headers`，重启进入新内核。
2. 安装对应版本的用户态包、firmware 和 DKMS 包。
3. 再次重启。

示例（1.0.2 + 6.18.15）：

```bash
cd tutorials/GEIT-UT6500-LA6-files/loonggpu-graphics-drivers
sudo apt install \
  ./libldrm_1.0.2-lnd25.1_loong64.deb \
  ./libloong-gpucomp_1.0.2-lnd25.1_loong64.deb \
  ./loonggl_1.0.2-lnd25.1_loong64.deb \
  ./loonggpu-settings_1.0.2-lnd25.1_loong64.deb \
  ./xserver-xorg-video-loonggpu_1.0.2-lnd25.1_loong64.deb \
  ./firmware-loongson-graphics_1.0.2-lnd25.1+rebuild1_loong64.deb \
  ./loonggpu-kernel-dkms_1.0.2-lnd25.1+rebuild4_loong64.deb
sudo reboot
```

如果自行管理 initramfs，建议保持：

```text
/etc/initramfs-tools/modules:
pwm_loongson
i2c-ls2x
i2c-hid-acpi
gpio-loongson-64bit
#loonggpu
```

即把 `loonggpu` 保持注释，不让它进入 initrd。

### KVM虚拟机的使用

如果使用的内核版本是6.6.52, 且qemu版本高于（包含）10.1, 将无法启动KVM虚拟机。最后一个可以使用的KVM虚拟机版本是10.0.3。
要使用更高版本的qemu,需要升级内核版本到6.9以上。

### 无线网物理开关的使用

要使用无线网卡的物理开关，需要在BIOS中进行设置，启用物理开关。

### 固件更新

国光笔记本自带的固件版本为NL38_V2.6, 如果要更新固件，可以下载[固件压缩包](./UT6500-LA6.zip)。
该压缩包内，包含了V2.6以及V3.5两个版本的固件。请按照压缩包内的文档，更新EC固件以及BIOS。

**注意:**

经过本人以及网友测试，上述固件适用于采用NL38主板的国光笔记本电脑以及攀升笔记本电脑。理论上可以安装在其他采用了NL38主板的笔记本电脑上，但这里不做保证。

安装固件的时候，现有固件会对新固件进行验证，如果该固件不适合你的笔记本电脑，系统会拒绝更新固件。

2026年9月14日

更新： 经过网友 plum 实测，诚迈的望龙笔记本（NL38-N11），也可以使用V3.5版本的固件，以下是这位网友的反馈：

```text
使用V3.5版本的固件……除了 Logo 变成了国光的 Bios 分辨率很奇怪之外，其他的都还好。
3.5版本和ec可以刷给诚迈的笔记本，但是启动后bios分辨率不对，
其他异常还没发现，可能待机功耗变高？
不过那个2.6，不可用，刷了会黑屏。
升级要谨慎，没问题不要乱升级，型号不对也不要升级
```

---

2026年11月14日更新：

- 补充 `6.17.12` / `6.18.15` 内核 deb，以及 1.0.1 / 1.0.2 的 DKMS 和用户态 deb。
- 触摸板、背光优先使用配套内核和 DKMS 包，不再要求从旧内核源码重编。
- 修正 S3 挂起说明：`systemctl suspend` / 合盖 / 按钮路径需要设置
  `SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=0`，避免 systemd-sleep 预冻结
  `user.slice` 与 `gvfsd-fuse` / `portal` 发生 FUSE 死锁。
