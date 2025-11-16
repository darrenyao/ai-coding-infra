# 快速开始指南 🚀

## 一分钟上手

### 场景 1：全新安装

如果您是第一次使用，只需运行：

```bash
./create-claude-model
```

脚本会自动：
1. 创建 `~/claude-model` 目录
2. 安装所有依赖
3. 配置环境变量
4. 引导您创建第一个模型配置

### 场景 2：快速创建模型

如果项目已初始化，直接创建模型：

```bash
create-claude-model -n my-model -k "your-api-key" -u "https://api.example.com" -m "model-id"
```

### 场景 3：从任意位置初始化

**新特性！** 现在可以从任何目录运行：

```bash
# 即使不在 claude-model 目录下也能工作
cd ~/Downloads
./create-claude-model  # 自动创建并初始化项目
```

## 常见使用流程

### 📦 初次安装

```bash
# 1. 下载或创建脚本
cd ~/Downloads
# [获取 create-claude-model 脚本]

# 2. 运行脚本（自动初始化）
bash create-claude-model

# 3. 重新加载 shell 配置
source ~/.zshrc

# 4. 验证安装
which create-claude-model  # 应该显示 ~/claude-model/bin/create-claude-model
```

### 🔧 创建第一个模型

#### 交互式方式（推荐）

```bash
create-claude-model
```

按提示输入：
```
模型名称: glm-4.6
API Key: sk-xxxxxxxxxxxxx
Base URL: https://open.bigmodel.cn/api/paas/v4
模型ID: glm-4-plus
API超时时间(默认3000000): [直接回车使用默认值]
```

#### 命令行方式

```bash
create-claude-model \
  -n glm-4.6 \
  -k "sk-xxxxxxxxxxxxx" \
  -u "https://open.bigmodel.cn/api/paas/v4" \
  -m "glm-4-plus"
```

### ▶️ 使用创建的模型

```bash
# 直接运行
claude-glm-4.6

# 或者带参数
claude-glm-4.6 --help
```

## 实战示例

### 示例 1：配置智谱 GLM-4

```bash
create-claude-model \
  -n glm-4.6 \
  -k "your-zhipu-api-key" \
  -u "https://open.bigmodel.cn/api/paas/v4" \
  -m "glm-4-plus" \
  -t 5000000
```

使用：
```bash
claude-glm-4.6
```

### 示例 2：配置 DeepSeek

```bash
create-claude-model \
  -n deepseek \
  -k "your-deepseek-key" \
  -u "https://api.deepseek.com" \
  -m "deepseek-coder"
```

使用：
```bash
claude-deepseek
```

### 示例 3：配置多个模型

```bash
# GLM-4
create-claude-model -n glm-4 -k "$GLM_KEY" -u "https://api.glm.com" -m "glm-4-plus"

# DeepSeek
create-claude-model -n deepseek -k "$DS_KEY" -u "https://api.deepseek.com" -m "deepseek-coder"

# Kimi
create-claude-model -n kimi -k "$KIMI_KEY" -u "https://api.moonshot.cn/v1" -m "moonshot-v1-32k"
```

快速切换：
```bash
claude-glm-4     # 使用 GLM-4
claude-deepseek  # 使用 DeepSeek
claude-kimi      # 使用 Kimi
```

## 故障排除

### ❌ 命令未找到

```bash
# 方案 1：重新加载配置
source ~/.zshrc

# 方案 2：手动添加到 PATH
echo 'export PATH="$HOME/claude-model/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# 方案 3：使用绝对路径
~/claude-model/bin/create-claude-model
```

### ❌ npm 未安装

```bash
# macOS
brew install node

# 验证
npm --version
```

### ❌ 权限问题

```bash
# 确保脚本可执行
chmod +x ~/claude-model/bin/create-claude-model
chmod +x ~/claude-model/bin/claude-*
```

### ❌ 覆盖已存在的配置

如果提示模型已存在：
```
警告: claude-glm-4 已存在，是否覆盖？ [y/N]: y
```

输入 `y` 确认覆盖，或 `N` 取消。

## 下一步

- 📖 查看完整文档：`cat ~/claude-model/README.md`
- 📝 查看更新日志：`cat ~/claude-model/CHANGELOG.md`
- 🔍 列出所有模型：`ls ~/claude-model/bin/claude-*`
- ✏️ 编辑配置：`nano ~/claude-model/bin/claude-模型名`
- 🗑️ 删除模型：`rm ~/claude-model/bin/claude-模型名`

## 提示和技巧

### 💡 使用环境变量管理 API Key

在 `~/.zshrc` 中：
```bash
export GLM_API_KEY="sk-xxxxx"
export DEEPSEEK_API_KEY="sk-yyyyy"
```

然后：
```bash
create-claude-model -n glm-4 -k "$GLM_API_KEY" -u "..." -m "..."
```

### 💡 查看模型配置

```bash
cat ~/claude-model/bin/claude-glm-4
```

### 💡 批量创建模型

创建配置脚本 `setup-models.sh`：
```bash
#!/bin/bash

models=(
  "glm-4:$GLM_KEY:https://api.glm.com:glm-4-plus"
  "deepseek:$DS_KEY:https://api.deepseek.com:deepseek-coder"
)

for model in "${models[@]}"; do
  IFS=':' read -r name key url model_id <<< "$model"
  create-claude-model -n "$name" -k "$key" -u "$url" -m "$model_id"
done
```

### 💡 测试连接

创建后测试：
```bash
claude-glm-4 --version  # 查看版本
# 或直接使用
claude-glm-4
```

---

**Happy Coding! 🎉**

需要帮助？查看 [README.md](./README.md) 或 [CHANGELOG.md](./CHANGELOG.md)
