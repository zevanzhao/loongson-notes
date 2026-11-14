# 在Debian Testing 中使用 7.1.13内核

## 起因

我需要在Debian testing系统中，使用loonggpu驱动，但目前这个驱动只适配到了linux 7.1。截至2026年10月24日，Debian Testing 默认的内核版本已经升级到了Linux 7.2。为了这个驱动，我决定先使用Linux 7.1内核。

## How？
要使用Linux 7.1，只能采取一些特殊的手段。

我查阅了Debian 的软件包追踪系统,查看了[linux](https://tracker.debian.org/pkg/linux)的更新历史，其中有这样的记录：
```text
 [2026-09-23] linux 7.2.6-1 MIGRATED to testing (Debian testing watch)
[2026-09-17] Accepted linux 7.2.6-1 (source) into unstable (Debian FTP Masters) (signed by: Salvatore Bonaccorso)
[2026-09-11] linux 7.1.13-1 MIGRATED to testing (Debian testing watch) 
```
因此，只要使用2026年9月11日到2026年9月23日的debian 软件源的snapshot,就可以安装linux 7.1.13。

剩下的事情就简单了，设置软件源，在`/etc/apt/source.list`中，添加
```text
deb [check-valid-until=no] https://snapshot.debian.org/archive/debian/20260912T022449Z forky main contrib non-free non-free-firmware
deb-src [check-valid-until=no] https://snapshot.debian.org/archive/debian/20260912T022449Z forky main contrib non-free non-free-firmware
```
注意，`check-valid-until=no`这个选项必须加上，这也是Debian 官方推荐的[做法](https://snapshot.debian.org/)。

最后，安装需要的内核文件：
```bash
sudo apt -o Acquire::http::proxy="http://127.0.0.1:7890" install linux-headers-7.1.13+deb14-common linux-headers-7.1.13+deb14-loong64 linux-image-7.1.13+deb14-loong64 linux-kbuild-7.1.13+deb14 linux-modules-7.1.13+deb14-loong64 linux-base-7.1.13+deb14-loong64 linux-binary-7.1.13+deb14-loong64
```
注意，我使用了代理服务器来加速deb包的下载，即命令行中的`-o Acquire::http::proxy="http://127.0.0.1:7890"`
