# PixelCraft

**强大的桌面像素画转换与编辑器**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue.svg)](https://www.typescriptlang.org/)
[![Rust](https://img.shields.io/badge/Rust-1.70+-orange.svg)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-2.1-24C8DB.svg)](https://tauri.app/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://reactjs.org/)

![PixelCraft 截图](../docs/screenshots/screenshot-main.png)

**将图片转换为像素画，并使用专业工具进行编辑**

---

## 关于

PixelCraft 是一款现代化的跨平台桌面应用程序，可以将普通图片转换为像素画，并提供完整的编辑套件。使用 Tauri 2、React 和 Rust 构建，它结合了原生性能的强大功能和美观、响应式的用户界面。

### 为什么选择 PixelCraft？

- **🖼️ 高质量转换**：先进的颜色量化和抖动算法
- **🖌️ 功能完整的编辑器**：专业的像素画编辑工具
- **💾 项目管理**：将作品保存为 `.pixproj` 文件
- **🌍 跨平台**：支持 Windows、macOS 和 Linux
- **⚡ 原生性能**：使用 Rust 构建，图像处理速度快
- **🎨 现代界面**：简洁直观的界面，支持深色/浅色主题

## 功能特性

### 核心功能

- **🖼️ 图片转像素画**
  - 支持 JPG 和 PNG 格式
  - 可自定义分辨率（宽 × 高）
  - 调色板量化（2-256 种颜色）
  - Floyd-Steinberg 误差扩散抖动
  - 最近邻缩放算法

- **🎨 高级像素编辑器**
  - **画笔工具**：使用可自定义大小的画笔绘制像素
  - **橡皮工具**：精确擦除像素
  - **吸管工具**：从画布上拾取颜色
  - **油漆桶工具**：使用洪水填充算法填充区域
  - **框选工具**：选择和操作像素区域
  - **镜像绘制**：水平和垂直镜像模式

- **💾 项目管理**
  - 将项目保存为 `.pixproj` 文件
  - 加载和恢复之前的工作
  - 最近项目列表
  - 未保存更改指示器
  - 文件关联支持（双击打开）

- **📤 导出选项**
  - 导出为 PNG（支持透明）
  - 导出为 JPG（可控制质量）
  - 自定义导出尺寸
  - 导出前预览

### 用户体验

- **🌓 主题支持**：深色和浅色主题，支持系统偏好检测
- **⌨️ 可自定义快捷键**：完全可自定义的键盘快捷键
- **🌍 国际化**：支持英文和简体中文
- **📐 窗口状态记忆**：自动保存和恢复窗口位置和大小
- **🖱️ 拖拽支持**：直接将图片文件拖入应用程序
- **📝 命令行支持**：通过命令行参数打开文件
- **💬 提示通知**：用户友好的反馈系统
- **📊 状态栏**：实时信息显示

### 桌面集成

- **📁 文件关联**：双击 `.pixproj` 文件即可打开
- **📝 命令行**：从终端/命令提示符打开文件
- **🪟 窗口管理**：记住会话之间的窗口状态

## 截图

### 主界面
![主界面](../docs/screenshots/screenshot-main.png)

### 编辑器视图
![编辑器视图](../docs/screenshots/screenshot-editor.png)

### 导出对话框
![导出对话框](../docs/screenshots/screenshot-export.png)

## 快速链接

- 📦 [安装指南](Installation-zh)
- 🚀 [快速开始](Getting-Started-zh)
- ⌨️ [快捷键](Keyboard-Shortcuts-zh)
- 🛠️ [开发指南](Development-zh)
- 🔨 [构建指南](Building-zh)
- 🤝 [贡献指南](Contributing-zh)

## 资源

- **GitHub 仓库**：[PixelCraft](https://github.com/Huangjp0915/PixelCraft)
- **问题反馈**：[报告 Bug](https://github.com/Huangjp0915/PixelCraft/issues)
- **发布版本**：[下载最新版](https://github.com/Huangjp0915/PixelCraft/releases)

---

**由 PixelCraft 团队用 ❤️ 制作**
