# PixelCraft Wiki

欢迎来到 **PixelCraft** 的项目 Wiki。

PixelCraft 是一款基于 **Tauri 2 + React + Rust** 构建的跨平台桌面像素画转换与编辑器，目标是帮助用户将普通图片快速转换为像素画，并在桌面端完成精细编辑、保存工程与导出成品。

> 当前功能与开发进度请以仓库主分支、Release 页面和 Issues 为准。

---

## 项目简介

PixelCraft 专注于以下核心能力：

- 将本地 JPG / PNG 图片转换为像素画
- 支持自定义分辨率、画布大小、颜色数量等参数
- 提供像素级编辑能力，例如画笔、橡皮、吸管、油漆桶等
- 支持项目文件保存与恢复
- 支持导出 PNG / JPG

---

## 核心特性

### 图片转像素画
- 支持 JPG 和 PNG 格式
- 可调目标分辨率
- 可调色板颜色数量
- 支持抖动算法
- 支持最近邻缩放

### 像素编辑器
- 画笔工具
- 橡皮工具
- 吸管工具
- 油漆桶工具
- 框选工具
- 镜像绘制模式

### 项目管理
- 保存为 `.pixproj` 工程文件
- 重新打开历史工程
- 最近项目列表
- 未保存更改提示

### 导出能力
- 导出 PNG（支持透明背景）
- 导出 JPG（支持质量控制）
- 自定义导出尺寸
- 导出前预览

---

## 技术栈

### 前端
- React
- TypeScript
- Vite
- Konva
- React Konva
- Zustand

### 后端
- Rust
- Tauri 2
- image
- color_quant
- serde

---

## 快速入口

- [[Installation-and-Setup|安装与环境配置]]
- [[User-Guide|用户使用指南]]
- [[Keyboard-Shortcuts|快捷键说明]]
- [[Development-Guide|开发指南]]
- [[Project-Structure|项目结构]]
- [[FAQ|常见问题]]
- [[Roadmap|开发路线图]]
- [[Contributing|贡献指南]]

---

## 仓库链接

- GitHub: [Huangjp0915/PixelCraft](https://github.com/Huangjp0915/PixelCraft)
- Issues: [问题反馈](https://github.com/Huangjp0915/PixelCraft/issues)
- Releases: [版本发布](https://github.com/Huangjp0915/PixelCraft/releases)

---

## 适合谁使用

PixelCraft 适合以下用户：

- 想把普通图片快速转换为像素风格的创作者
- 想在本地桌面环境中编辑像素画的开发者或设计者
- 想寻找 Tauri + React + Rust 实战项目的学习者
- 需要可保存工程、可导出成品的像素画工具用户