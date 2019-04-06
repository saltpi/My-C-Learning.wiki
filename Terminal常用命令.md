## 认识Terminal

掌握一些常用的命令可以使我们高效的工作
- Nginx虚拟目录开启目录流量
```bash
location /down/ {
alias /home/wwwroot/lnmp/test/;
autoindex on;
}
```
http字段添加：
```bash
autoindex on;
```
- macOS打开任意安装
```bash
sudo spctl --master-disable
```
- 重建缓存
```bash
#!/bin/sh
sudo chmod -Rf 755 /S*/L*/E*
sudo chown -Rf 0:0 /S*/L*/E*
sudo chmod -Rf 755 /L*/E*
sudo chown -Rf 0:0 /L*/E*
sudo rm -Rf /S*/L*/PrelinkedKernels/*
sudo rm -Rf /S*/L*/Caches/com.apple.kext.caches/*
sudo touch -f /S*/L*/E*
sudo touch -f /L*/E*
sudo kextcache -Boot -U /
```
- 安装SDK
```bash
brew cask install android-sdk android-platform-tools
```

- adb截屏命令
```bash
adb shell screencap -p /sdcard/screenshot.png   #截取当前屏幕，保存到sacard
adb pull /sdcard/screenshot.png .               #pull到当前目录
```

- adb安装命令
```bash
adb shell install -s pathOfPackage.apk
```

- adb隐藏虚拟按键
```bash
adb shell settings put global policy_control immersive.navigation=*
```

- adb调整dpi
```bash
adb shell wm density 410
```