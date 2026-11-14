# 防止gdm3界面下系统自动挂起

我使用了gdm3作为登录管理器。尽管我已经设置了用户使用过程中，系统不会因为长时间没有活动就自动挂起，但在gdm3这个界面下，如果长时间没有操作，系统仍会挂起。

这个问题在gdm3的配置文件中已经有所考虑了。

只需要查看`/etc/gdm3/greeter.dconf-defaults`文件，即可发现`[org/gnome/settings-daemon/plugins/power]`段落，其中部分语句被注释掉了，只要修改一下就可以了。我是这样修改的：
```text
# Automatic suspend
# =================
[org/gnome/settings-daemon/plugins/power]
# See /usr/share/glib-2.0/schemas/org.gnome.settings-daemon.plugins.power.gschema.xml
# - Time inactive in seconds before suspending with AC power
#   1200=20 minutes, 0=never
sleep-inactive-ac-timeout=0
# - What to do after sleep-inactive-ac-timeout
#   'blank', 'suspend', 'shutdown', 'hibernate', 'interactive' or 'nothing'
sleep-inactive-ac-type='suspend'
# - As above but when on battery
sleep-inactive-battery-timeout=1200
sleep-inactive-battery-type='suspend'
```
