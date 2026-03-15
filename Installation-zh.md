# 安装指南

本指南将帮助您在系统上安装 PixelCraft。

## Windows

1. 从 [Releases](https://github.com/Huangjp0915/PixelCraft/releases) 下载最新版本
2. 运行安装程序（`.msi` 或 `.exe`）
3. 按照安装向导操作
4. 从开始菜单启动 PixelCraft

## macOS

1. 从 [Releases](https://github.com/Huangjp0915/PixelCraft/releases) 下载最新的 `.dmg` 文件
2. 打开 DMG 文件
3. 将 PixelCraft 拖到应用程序文件夹
4. 从应用程序启动（可能需要在系统偏好设置 > 安全性与隐私中允许）

## Linux

### AppImage

```bash
# 下载 AppImage 文件
chmod +x PixelCraft-*.AppImage
./PixelCraft-*.AppImage
```

### DEB 包（Ubuntu/Debian）

```bash
sudo dpkg -i pixelcraft_*.deb
sudo apt-get install -f  # 如果需要，安装依赖项
```

### RPM 包（Fedora/RHEL）

```bash
sudo rpm -i pixelcraft-*.rpm
```

## 系统要求

### 最低要求

- **Windows**：Windows 10 或更高版本
- **macOS**：macOS 10.13 或更高版本
- **Linux**：支持 GTK 3.0+ 的现代 Linux 发行版

### 推荐配置

- 4 GB 内存
- 500 MB 可用磁盘空间
- 现代 CPU（多核推荐以获得更好性能）

## 故障排除

### Windows

- 如果安装程序失败，请尝试以管理员身份运行
- 确保有足够的磁盘空间
- 检查 Windows Defender 或防病毒软件是否阻止安装

### macOS

- 如果看到"无法打开 PixelCraft，因为它来自未识别的开发者"：
  1. 前往系统偏好设置 > 安全性与隐私
  2. 点击关于 PixelCraft 的消息旁边的"仍要打开"
- 对于 Gatekeeper 问题，可能需要在安全性与隐私设置中允许该应用

### Linux

- 如果遇到缺少依赖项的问题，请使用包管理器安装：
  ```bash
  # Ubuntu/Debian
  sudo apt-get install libwebkit2gtk-4.0-dev libgtk-3-dev
  
  # Fedora/RHEL
  sudo dnf install webkit2gtk3 gtk3-devel
  ```

## 下一步

安装完成后，请查看[快速开始](Getting-Started-zh)指南，了解如何使用 PixelCraft。

---

[← 返回首页](Home-zh) | [下一步：快速开始 →](Getting-Started-zh)
