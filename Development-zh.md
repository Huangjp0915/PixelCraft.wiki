# 开发指南

本指南将帮助您设置 PixelCraft 的开发环境。

## 前置要求

- **Node.js** 18+ 和 npm
- **Rust** 1.70+ ([rustup](https://rustup.rs/))
- **Tauri CLI**: `npm install -g @tauri-apps/cli@latest`

## 平台特定要求

### Windows

- Microsoft Visual C++ Build Tools 或 Visual Studio 2019+
- Windows SDK

### macOS

- Xcode Command Line Tools: `xcode-select --install`
- macOS 10.13+

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install libwebkit2gtk-4.0-dev \
    build-essential \
    curl \
    wget \
    libssl-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev
```

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/Huangjp0915/PixelCraft.git
cd PixelCraft
```

### 2. 安装依赖

```bash
npm install
```

### 3. 运行开发模式

```bash
npm run tauri dev
```

这将：
- 启动 Vite 开发服务器（前端）
- 编译并运行 Rust 后端
- 打开应用程序窗口
- 为前端更改启用热重载

### 4. 构建生产版本

```bash
npm run tauri build
```

## 开发脚本

```bash
# 开发
npm run dev          # 启动 Vite 开发服务器（仅前端）
npm run tauri dev    # 启动 Tauri 开发模式（完整应用）

# 构建
npm run build        # 仅构建前端
npm run tauri build  # 构建完整应用程序

# 代码质量
npm run lint         # 运行 ESLint
npm run format       # 使用 Prettier 格式化代码
```

## 项目结构

```
PixelCraft/
├── src/                    # 前端源代码
│   ├── app/               # 主应用组件
│   ├── components/        # React 组件
│   │   ├── about/         # 关于对话框
│   │   ├── common/        # 通用 UI 组件
│   │   ├── editor/        # 编辑器组件
│   │   ├── export/        # 导出对话框
│   │   ├── help/          # 帮助对话框
│   │   ├── import/         # 导入组件
│   │   ├── layout/        # 布局组件
│   │   ├── palette/        # 调色板编辑器
│   │   └── transform/     # 转换控件
│   ├── hooks/             # React Hooks
│   ├── locales/           # 国际化
│   ├── services/          # 服务层
│   ├── store/             # Zustand 状态管理
│   ├── styles/            # 全局样式
│   ├── types/             # TypeScript 类型
│   └── utils/            # 工具函数
├── src-tauri/             # Rust 后端
│   ├── src/
│   │   ├── commands/      # Tauri 命令
│   │   ├── errors/        # 错误类型
│   │   ├── image_core/     # 图像处理
│   │   ├── models/        # 数据模型
│   │   └── main.rs        # 入口点
│   ├── icons/             # 应用程序图标
│   ├── capabilities/      # Tauri 权限
│   └── tauri.conf.json    # Tauri 配置
├── docs/                  # 文档
├── scripts/               # 构建脚本
└── package.json           # Node.js 依赖
```

## 技术栈

### 前端

- **React 18.3** - UI 框架
- **TypeScript 5.5** - 类型安全
- **Vite 5.4** - 构建工具和开发服务器
- **Konva 10.0** - 2D 画布库
- **React Konva 18.2** - Konva 的 React 绑定
- **Zustand 5.0** - 状态管理
- **React Router 6.26** - 路由（如需要）

### 后端

- **Rust 1.70+** - 系统编程
- **Tauri 2.1** - 桌面框架
- **image 0.25** - 图像处理
- **color_quant 1.1** - 颜色量化（NeuQuant）
- **serde 1.0** - 序列化

### 开发工具

- **ESLint** - 代码检查
- **Prettier** - 代码格式化
- **TypeScript** - 类型检查

## 代码风格

- 遵循现有的代码风格和模式
- 使用 TypeScript 确保类型安全
- 编写有意义的提交消息
- 为复杂逻辑添加注释
- 保持函数专注且小巧

## 调试

### 前端

- 使用浏览器 DevTools（在开发模式下可用）
- 推荐使用 React DevTools 扩展
- 检查控制台中的错误和警告

### 后端

- Rust 编译器提供出色的错误消息
- 使用 `println!` 或 `dbg!` 宏进行调试
- 在控制台中检查 Tauri 日志

## 测试

目前使用手动测试。未来可能会添加自动化测试。

## 贡献

有关如何为项目做出贡献的信息，请参阅[贡献指南](Contributing-zh)。

---

[← 返回首页](Home-zh) | [下一步：构建指南 →](Building-zh)
