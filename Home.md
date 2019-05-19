Welcome to the greenorange wiki!

Phones manufactured by RKG Group with brand name qingcheng ("青橙" in Chinese） has two  viruses ( GDownload and adups ) pre-installed as system application as show in this screen-shot

![](https://yadi.sk/i/g2OrBBvUF6C2bg)

These two virus are variants of adups and can be removed by the following command

adb shell pm list packages -f
adb shell pm uninstall -k --user 0 com.fw.upgrade.sysoper
adb shell pm uninstall -k --user 0 com.ragentek.ypush.service

Your phone is now virus clean.

![](https://github.com/zhou0/greenorange/blob/master/Screenshot_20190519-090335.png)
