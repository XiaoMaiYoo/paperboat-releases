# Paperboat

在附近两台设备之间直接传文件：接收方显示 6 位配对码，发送方输入后经蓝牙配对，文件通过同一个 Wi-Fi 直接传输，不经过任何服务器。

这里只存放安装包和自动更新清单。到 [Releases](../../releases/latest) 下载对应系统的安装包：

| 系统 | 安装包 |
|---|---|
| macOS（Apple 芯片） | `Paperboat_<版本>_aarch64.dmg` |
| macOS（Intel） | `Paperboat_<版本>_x64.dmg` |
| Windows | `Paperboat_<版本>_x64-setup.exe` |
| Linux | `.AppImage`（支持自动更新）、`.deb` 或 `.rpm` |

装好之后，Paperboat 会自动检查这里的新版本，有更新时在界面底部提示，点一下即可更新并重启。

安装包没有代码签名：macOS 第一次打开时请到“系统设置 → 隐私与安全性”点“仍要打开”；Windows 可能出现 SmartScreen 提示。更新包另有签名，App 只会安装经过验证的更新。
