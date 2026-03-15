# 构建指南

本指南说明如何为不同平台从源代码构建 PixelCraft。

## 前置要求

在构建之前，请确保您已完成[开发指南](Development-zh)的设置。

## 构建所有平台

```bash
npm run tauri build
```

这将为您的当前平台构建。

## 构建特定平台

### Windows

```bash
npm run tauri build -- --target x86_64-pc-windows-msvc
```

**输出位置：**
- MSI 安装程序：`src-tauri/target/release/bundle/msi/`
- NSIS 安装程序：`src-tauri/target/release/bundle/nsis/`

### macOS

#### Intel (x86_64)

```bash
npm run tauri build -- --target x86_64-apple-darwin
```

#### Apple Silicon (ARM64)

```bash
npm run tauri build -- --target aarch64-apple-darwin
```

**输出位置：**
- DMG：`src-tauri/target/release/bundle/macos/`

### Linux

```bash
npm run tauri build -- --target x86_64-unknown-linux-gnu
```

**输出位置：**
- AppImage：`src-tauri/target/release/bundle/appimage/`
- DEB 包：`src-tauri/target/release/bundle/deb/`

## 构建配置

构建配置位于 `src-tauri/tauri.conf.json`。关键设置：

- **版本**：在 `package.json`、`Cargo.toml` 和 `tauri.conf.json` 中更新
- **图标**：位于 `src-tauri/icons/`
- **打包设置**：在 `tauri.conf.json` 的 `bundle` 下配置

## 代码签名（可选）

### Windows

要在 Windows 上进行代码签名：
1. 获取代码签名证书
2. 在 `tauri.conf.json` 中配置 `bundle.windows.certificateThumbprint`

### macOS

要在 macOS 上进行代码签名：
1. 获取 Apple Developer 证书
2. 在 `tauri.conf.json` 中配置 `bundle.macOS.signingIdentity`
3. 如果需要，设置权限

## 故障排除

### 构建失败

- 确保所有依赖项都已安装
- 检查 Rust 版本：`rustc --version`（应为 1.70+）
- 验证 Node.js 版本：`node --version`（应为 18+）
- 清除构建缓存：在 `src-tauri/` 目录中运行 `cargo clean`

### 缺少依赖项

- **Windows**：安装 Visual C++ Build Tools
- **macOS**：安装 Xcode Command Line Tools
- **Linux**：安装所有必需的系统库（参见开发指南）

### 打包体积过大

- 确保您在发布模式下构建（`tauri build` 默认使用）
- 检查是否有不必要的依赖项
- 优化图片和资源

## 性能提示

1. 使用 `--release` 标志（`tauri build` 自动使用）
2. 确保前端使用生产优化构建
3. 检查 `tauri.conf.json` 中的优化设置

## 版本管理

发布新版本时，更新：

1. `package.json` - `version` 字段
2. `src-tauri/Cargo.toml` - `version` 字段
3. `src-tauri/tauri.conf.json` - `version` 字段

三者必须匹配！

## 持续集成

对于 CI/CD 流水线：

```bash
# 安装依赖
npm install

# 构建
npm run tauri build
```

可以设置 GitHub Actions 工作流来自动为多个平台构建。

---

[← 返回首页](Home-zh) | [下一步：贡献指南 →](Contributing-zh)
