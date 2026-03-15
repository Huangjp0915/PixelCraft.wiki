# PixelCraft

**A powerful desktop pixel art converter and editor**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue.svg)](https://www.typescriptlang.org/)
[![Rust](https://img.shields.io/badge/Rust-1.70+-orange.svg)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-2.1-24C8DB.svg)](https://tauri.app/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://reactjs.org/)

![PixelCraft Screenshot](../docs/screenshots/screenshot-main.png)

**Convert images to pixel art and edit them with professional tools**

---

## About

PixelCraft is a modern, cross-platform desktop application that transforms regular images into pixel art and provides a comprehensive editing suite. Built with Tauri 2, React, and Rust, it combines the power of native performance with a beautiful, responsive user interface.

### Why PixelCraft?

- **🖼️ High-Quality Conversion**: Advanced algorithms for color quantization and dithering
- **🖌️ Full-Featured Editor**: Professional pixel art editing tools
- **💾 Project Management**: Save and load your work as `.pixproj` files
- **🌍 Cross-Platform**: Works on Windows, macOS, and Linux
- **⚡ Native Performance**: Built with Rust for fast image processing
- **🎨 Modern UI**: Clean, intuitive interface with dark/light themes

## Features

### Core Functionality

- **🖼️ Image to Pixel Art Conversion**
  - Support for JPG and PNG formats
  - Customizable resolution (width × height)
  - Color palette quantization (2-256 colors)
  - Floyd-Steinberg error diffusion dithering
  - Nearest-neighbor resizing algorithm

- **🎨 Advanced Pixel Editor**
  - **Brush Tool**: Paint pixels with customizable size
  - **Eraser Tool**: Remove pixels with precision
  - **Eyedropper Tool**: Pick colors from the canvas
  - **Paint Bucket Tool**: Fill areas with flood fill algorithm
  - **Selection Tool**: Select and manipulate pixel regions
  - **Mirror Drawing**: Horizontal and vertical mirror modes

- **💾 Project Management**
  - Save projects as `.pixproj` files
  - Load and restore previous work
  - Recent projects list
  - Unsaved changes indicator
  - File association support (double-click to open)

- **📤 Export Options**
  - Export as PNG (with transparency support)
  - Export as JPG (with quality control)
  - Custom export sizes
  - Preview before export

### User Experience

- **🌓 Theme Support**: Dark and light themes with system preference detection
- **⌨️ Customizable Shortcuts**: Fully customizable keyboard shortcuts
- **🌍 Internationalization**: English and Chinese (Simplified) support
- **📐 Window State Memory**: Automatically saves and restores window position and size
- **🖱️ Drag & Drop**: Drag image files directly into the application
- **📝 Command Line Support**: Open files via command line arguments
- **💬 Toast Notifications**: User-friendly feedback system
- **📊 Status Bar**: Real-time information display

### Desktop Integration

- **📁 File Association**: Double-click `.pixproj` files to open
- **📝 Command Line**: Open files from terminal/command prompt
- **🪟 Window Management**: Remember window state across sessions

## Screenshots

### Main Interface
![Main Interface](../docs/screenshots/screenshot-main.png)

### Editor View
![Editor View](../docs/screenshots/screenshot-editor.png)

### Export Dialog
![Export Dialog](../docs/screenshots/screenshot-export.png)

## Quick Links

- 📦 [Installation Guide](Installation)
- 🚀 [Getting Started](Getting-Started)
- ⌨️ [Keyboard Shortcuts](Keyboard-Shortcuts)
- 🛠️ [Development Guide](Development)
- 🔨 [Building Guide](Building)
- 🤝 [Contributing](Contributing)

## Resources

- **GitHub Repository**: [PixelCraft](https://github.com/Huangjp0915/PixelCraft)
- **Issues**: [Report a Bug](https://github.com/Huangjp0915/PixelCraft/issues)
- **Releases**: [Download Latest](https://github.com/Huangjp0915/PixelCraft/releases)

---

**Made with ❤️ by PixelCraft Team**
