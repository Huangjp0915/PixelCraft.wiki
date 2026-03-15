# 贡献指南

感谢您对为 PixelCraft 做出贡献感兴趣！本文档提供了贡献的指南和说明。

## 如何贡献

### 报告 Bug

如果您发现 Bug：

1. 检查 [GitHub Issues](https://github.com/Huangjp0915/PixelCraft/issues) 中是否已存在该问题
2. 如果不存在，请创建新问题，包含：
   - 清晰的标题和描述
   - 重现步骤
   - 预期与实际行为
   - 系统信息（操作系统、版本）
   - 如果适用，请附上截图

### 建议功能

欢迎功能请求！建议功能时：

1. 检查是否已请求
2. 创建问题，包含：
   - 功能的清晰描述
   - 用例和好处
   - 任何 mockup 或示例

### 代码贡献

1. **Fork 仓库**
   ```bash
   # 在 GitHub 上 Fork，然后克隆您的 Fork
   git clone https://github.com/YOUR_USERNAME/PixelCraft.git
   cd PixelCraft
   ```

2. **创建功能分支**
   ```bash
   git checkout -b feature/AmazingFeature
   ```

3. **进行更改**
   - 遵循现有的代码风格
   - 编写清晰、有意义的代码
   - 为复杂逻辑添加注释
   - 测试您的更改

4. **提交更改**
   ```bash
   git commit -m '添加一些 AmazingFeature'
   ```
   - 编写清晰、描述性的提交消息
   - 如果适用，引用问题编号

5. **推送到您的 Fork**
   ```bash
   git push origin feature/AmazingFeature
   ```

6. **打开 Pull Request**
   - 提供清晰的描述
   - 引用相关问题
   - 等待审查和反馈

## 开发指南

### 代码风格

- **TypeScript**：遵循现有模式，使用类型注释
- **Rust**：遵循 Rust 风格指南，使用 `rustfmt`
- **React**：使用函数组件和 Hooks
- **命名**：使用描述性名称，遵循现有约定

### 提交消息

编写清晰、描述性的提交消息：

```
好的：添加镜像绘制功能以创建对称像素画
不好的：修复东西
```

### 测试

- 彻底测试您的更改
- 如果可能，在多个平台上测试
- 检查现有功能是否有回归

### 文档

- 如果添加功能，请更新文档
- 为复杂代码添加注释
- 如果需要，更新此 Wiki

## 贡献领域

- 🐛 **Bug 修复**：查看开放的问题
- ✨ **新功能**：先在问题中讨论
- 📚 **文档**：改进指南和注释
- 🎨 **UI/UX**：设计改进
- 🌍 **翻译**：添加更多语言
- ⚡ **性能**：优化代码
- 🧪 **测试**：添加自动化测试

## 行为准则

- 保持尊重和包容
- 欢迎 newcomers
- 专注于建设性反馈
- 帮助他人学习

## 获取帮助

- 查看现有的[问题](https://github.com/Huangjp0915/PixelCraft/issues)
- 在问题讨论中提问
- 查看[开发指南](Development-zh)

## 认可

贡献者将：
- 在项目 README 中列出
- 在发布说明中署名
- 受到社区的赞赏！

感谢您为 PixelCraft 做出贡献！🎨

---

[← 返回首页](Home-zh)
