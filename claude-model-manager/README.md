# Claude 多模型管理工具

快速配置和管理多个 Claude 兼容模型（Doubao、GLM、DeepSeek 等）。

## ✨ 新特性

### 🚀 自动初始化项目结构

**现在 `create-claude-model` 支持自动检测和创建项目目录！**

无论您在哪里运行脚本，如果检测到 `~/claude-model` 目录不存在，脚本会自动：

- ✅ 创建完整的目录结构
- ✅ 生成 `package.json` 配置文件
- ✅ 自动安装 Claude CLI 依赖
- ✅ 配置 PATH 环境变量
- ✅ 复制管理脚本到正确位置

**这意味着您可以从任何位置运行脚本，它会自动完成所有初始化工作！**

## 目录结构

```
~/claude-model/
├── bin/
│   ├── create-claude-model    # 自动化创建脚本
│   ├── claude-doubao          # Doubao 模型配置
│   └── claude-*               # 其他模型配置
├── .claude-doubao/            # Doubao 配置目录
├── .claude-*/                 # 其他模型配置目录
└── node_modules/              # Claude CLI
```

## 快速开始

### 1. 创建新模型配置

#### 方式一：交互式创建（推荐）

```bash
create-claude-model
```

然后按提示输入：
- 模型名称（如：glm-4.6, deepseek）
- API Key
- Base URL
- 模型ID
- API超时时间（可选）

#### 方式二：命令行参数

```bash
create-claude-model \
  -n glm-4.6 \
  -k "your-api-key" \
  -u "https://api.example.com" \
  -m "glm-4-plus"
```

### 2. 使用模型

创建完成后，直接运行对应命令：

```bash
# 使用 Doubao
claude-doubao

# 使用 GLM
claude-glm-4.6

# 使用原生 Claude
claude
```

## 支持的参数

| 参数 | 简写 | 说明 | 必需 |
|------|------|------|------|
| --name | -n | 模型名称 | ✓ |
| --key | -k | API Key | ✓ |
| --url | -u | Base URL | ✓ |
| --model | -m | 模型ID | ✓ |
| --timeout | -t | 超时时间（毫秒） | ✗ |
| --help | -h | 显示帮助 | ✗ |

## 常见模型配置示例

### Doubao (已配置)

```bash
模型名称: doubao
Base URL: https://ark.cn-beijing.volces.com/api/compatible
模型ID: doubao-seed-code-preview-latest
```

### GLM-4

```bash
create-claude-model \
  -n glm-4.6 \
  -k "your-zhipu-api-key" \
  -u "https://open.bigmodel.cn/api/paas/v4" \
  -m "glm-4-plus"
```

### DeepSeek

```bash
create-claude-model \
  -n deepseek \
  -k "your-deepseek-api-key" \
  -u "https://api.deepseek.com" \
  -m "deepseek-coder"
```

### Kimi

```bash
create-claude-model \
  -n kimi \
  -k "your-kimi-api-key" \
  -u "https://api.moonshot.cn/v1" \
  -m "moonshot-v1-32k"
```

## 管理现有配置

### 查看所有模型

```bash
ls -la ~/claude-model/bin/claude-*
```

### 编辑配置

```bash
nano ~/claude-model/bin/claude-模型名
```

### 删除配置

```bash
rm ~/claude-model/bin/claude-模型名
rm -rf ~/claude-model/.claude-模型名
```

## 安全建议

### 1. 使用环境变量（推荐）

不要直接在脚本中写入 API Key，改用环境变量：

在 `~/.zshrc` 中添加：
```bash
export DOUBAO_API_KEY="your-key"
export GLM_API_KEY="your-key"
```

修改脚本：
```bash
export ANTHROPIC_AUTH_TOKEN="${DOUBAO_API_KEY}"
```

### 2. 使用密钥管理工具

```bash
# macOS Keychain
security add-generic-password -a "$USER" -s "doubao-api" -w "your-key"

# 在脚本中读取
API_KEY=$(security find-generic-password -a "$USER" -s "doubao-api" -w)
export ANTHROPIC_AUTH_TOKEN="$API_KEY"
```

### 3. 限制文件权限

```bash
chmod 700 ~/claude-model/bin/claude-*
```

## 故障排除

### 命令未找到

```bash
# 重新加载 shell 配置
source ~/.zshrc

# 验证 PATH
echo $PATH | grep claude-model
```

### 查看版本

```bash
create-claude-model -h
claude-doubao --version
```

### 测试配置

```bash
# 检查脚本内容
cat ~/claude-model/bin/claude-doubao

# 检查可执行权限
ls -la ~/claude-model/bin/claude-doubao
```

## 卸载

```bash
# 删除整个项目
rm -rf ~/claude-model

# 从 ~/.zshrc 中移除 PATH 配置
# 删除这一行: export PATH="$HOME/claude-model/bin:$PATH"
```

## 更新

### 更新 Claude CLI

```bash
cd ~/claude-model
npm update @anthropic-ai/claude-code
```

### 更新创建脚本

重新运行初始安装命令即可覆盖。

## 技术支持

- Claude CLI: https://github.com/anthropics/anthropic-sdk-typescript
- Doubao API: https://www.volcengine.com/docs/82379
- 问题反馈: 创建 Issue

## License

MIT
