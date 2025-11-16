# 更新日志

## [v2.0.0] - 2025-11-16

### 🎉 重大改进

#### 自动初始化功能

**现在 `create-claude-model` 脚本支持智能检测和自动初始化！**

##### 新增功能

- ✅ **自动目录创建**: 检测 `~/claude-model` 不存在时自动创建
- ✅ **智能依赖安装**: 自动安装 `@anthropic-ai/sdk` 包
- ✅ **PATH 自动配置**: 自动添加到 shell 配置文件（`.zshrc` 或 `.bashrc`）
- ✅ **脚本自动复制**: 将管理脚本复制到正确的 `bin` 目录
- ✅ **友好的进度提示**: 5 步骤进度显示，清晰展示初始化过程

##### 使用示例

**之前**：需要手动创建目录、配置 PATH、安装依赖
```bash
mkdir -p ~/claude-model/bin
cd ~/claude-model
npm install @anthropic-ai/sdk
echo 'export PATH="$HOME/claude-model/bin:$PATH"' >> ~/.zshrc
# ... 更多手动步骤
```

**现在**：一键完成所有初始化
```bash
# 从任何地方运行，自动完成所有设置
./create-claude-model

# 或者使用命令行参数直接创建模型
create-claude-model -n glm-4.6 -k sk-xxx -u https://api.glm.com -m glm-4-plus
```

##### 初始化输出示例

```
========================================
检测到 claude-model 项目未初始化
正在自动创建项目结构...
========================================

[1/5] 创建目录: /Users/username/claude-model
[2/5] 创建 package.json
[3/5] 安装 Claude CLI 依赖
added 1 package
[4/5] 配置环境变量
  ✓ 已添加到 PATH: /Users/username/.zshrc
[5/5] 复制管理脚本
  ✓ 已复制到: /Users/username/claude-model/bin/create-claude-model

========================================
✓ 初始化完成！
========================================

请运行以下命令使配置生效:
  source ~/.zshrc
```

### 🔧 技术改进

- **更健壮的错误处理**: 更好的错误提示和回退机制
- **跨平台兼容**: 同时支持 zsh 和 bash
- **智能检测**: 自动检测脚本是否已在正确位置
- **用户友好**: 彩色输出和清晰的进度指示

### 📝 向后兼容

- ✅ 完全兼容现有配置
- ✅ 不影响已创建的模型配置
- ✅ 保留所有原有功能和参数

---

## [v1.0.0] - 2025-11-15

### 初始版本

- 基本的模型配置创建功能
- 交互式和命令行两种模式
- 支持自定义 API 参数
