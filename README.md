# 自定义释放虚拟机输入

在插件设置里填写「释放快捷键」。默认是 `Ctrl+Shift+F12`。按住 Ctrl、Alt、Shift、Win 中的至少一个，并搭配最多三个普通键。普通键可用 A–Z、0–9 或 F1–F12，也支持 `Ctrl+A+Z`。

打开「鼠标移出时释放」后，指针可移出虚拟机窗口。移出时释放键盘和鼠标，点进虚拟机画面即可再次捕获输入。此模式使用绝对指针。

插件使用 Reims-Go 的 `envFromSettings` 启动规则。运行时需包含对应的 reims-vgpu 源码修改，并在运行时清单声明 `window-release-shortcut` 能力。两个选项在虚拟机下次启动时生效，原有 `Ctrl+Alt+Win` 也可用于释放。

0.2.2 基于 Reims-Go v0.2.12，要求客户端提供 Plugin API 1.2。发布 ZIP 之前，请用包含该 API 的客户端打包。

启用插件并选择配套运行时后，关机再启动虚拟机。在该虚拟机的 `logs/qemu.log` 中搜索 `input settings:`，可以核对本次启动读取的快捷键和鼠标开关。

```powershell
reims-go plugin pack --out reims-capture-shortcut.zip .
```
