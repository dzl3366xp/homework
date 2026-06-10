
# AI 编程辅助工具 —— 从注册到使用

## 一、目的

通过本资料，你将能够：

- 了解主流的 AI 模型（DeepSeek、GPT、Claude 等）
- 了解主流的 Agent，以及 Agent 与模型之间的关系
- 了解主流的 AI 编程辅助工具（Claude Code、GitHub Copilot、Cline 等）
- 掌握在 VS Code 插件中部署 AI 编程辅助工具的具体方法

---

## 二、主流的 AI 模型

AI 模型是编程辅助工具的“大脑”，决定了理解代码和生成代码的质量。

### 2.1 主流模型概览

| 模型 | 开发方 | 核心特点 | 代码能力 |
|------|--------|----------|----------|
| **DeepSeek-V4 / R1** | 深度求索 | 开源、高性价比、1M 上下文 | ★★★★★ |
| **GPT-5.5** | OpenAI | 多模态、推理能力强 | ★★★★★ |
| **Claude 4.6 Sonnet / Opus** | Anthropic | 代码生成质量高、安全性强 | ★★★★★ |

### 2.2 模型选型建议

| 使用场景 | 推荐模型 |
|----------|----------|
| 日常编程辅助（免费/低成本） | DeepSeek-V4 |
| 复杂代码生成与重构 | Claude 4.6 Sonnet、GPT-5.5 |
| 需要深度推理（算法、调试） | GPT-5.5、DeepSeek-R1 |
| 隐私/离线环境 | DeepSeek（开源） |

---

## 三、Agent 与模型的关系

### 3.1 核心区别

| 概念 | 定义 | 类比 |
|------|------|------|
| **模型** | 根据输入预测输出的数学函数 | 大脑（只有思考能力） |
| **Agent** | 模型 + 工具 + 记忆 + 规划循环 | 大脑 + 手 + 工具 + 计划表 |

### 3.2 主流编程 Agent 对比

| Agent | 底层模型 | 核心特点 | 适用场景 |
|-------|----------|----------|----------|
| **Claude Code** | Claude 4.6 Sonnet | 终端内运行、文件读写、命令执行 | 复杂编程任务自主完成 |
| **AutoGPT** | GPT-5.5 / Claude | 规划-执行-反思循环 | 实验性任务 |
| **Cline (prev. Claude Dev)** | Claude / GPT / DeepSeek | VS Code 插件、MCP 协议支持 | AI 辅助编码 |

### 3.3 Agent 的基本架构

```
┌─────────────────────────────────────────┐
│              用户目标                    │
└─────────────────┬───────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│  规划模块：将大任务拆解为子任务            │
└─────────────────┬───────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│  模型（大脑）：理解、推理、生成            │
└─────────────────┬───────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│  工具使用：读写文件、执行命令、调用 API    │
└─────────────────┬───────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│  记忆模块：短期（对话）+ 长期（向量库）     │
└─────────────────────────────────────────┘
```
---
## 四、主流 AI 编程辅助工具

### 4.1 工具对比一览

| 工具 | 类型 | 底层模型 | 代码补全 | 对话式 | 自主执行 | VS Code | 价格 |
|------|------|----------|----------|--------|----------|---------|------|
| **GitHub Copilot** | 插件 | GPT-5.5 / Codex | ✓ | ✓ | ✗ | ✓ | $10/月 |
| **Claude Code** | 终端工具 | Claude 4.7 | ✗ | ✓ | ✓ | 有限 | API 按量 |
| **Cline** | VS Code 插件 | 可配置多模型 | ✗ | ✓ | ✓ | ✓ | API 按量 |

### 4.2 重点工具详解

#### GitHub Copilot
- **特点**：最成熟的代码补全工具，与 VS Code 深度集成
- **适合**：日常编码加速、自动完成重复性代码
- **缺点**：不擅长跨文件重构，不能执行命令

#### Cline（原名 Claude Dev）
- **特点**：开源、支持任意模型、可执行终端命令、读写文件
- **适合**：需要 Agent 能力的 VS Code 用户
- **优点**：完全透明可见、可接入 DeepSeek 降低成本

#### Claude Code（Anthropic 官方）
- **特点**：终端内运行的 Agent，可读/写/搜索文件，执行命令
- **适合**：喜欢命令行的开发者、复杂任务自动化

---

## 五、VS Code 插件部署指南

### 5.1 准备工作

1. **安装 VS Code**（如未安装）：code.visualstudio.com
2. **获取 API Key**（任选其一）：
   - DeepSeek：platform.deepseek.com 注册 → 创建 API Key
   - OpenAI：platform.openai.com → 需充值
   - Anthropic：console.anthropic.com → 需申请

### 5.2 方案一：安装 Cline（推荐）

#### 步骤 1：安装插件
- 打开 VS Code → 扩展商店（Ctrl+Shift+X）
- 搜索 `Cline`（或 `claude dev`）
- 点击 **Install**

#### 步骤 2：配置 API
- 打开 Cline 侧边栏（左侧图标）
- 点击设置图标 ⚙️
- 选择模型提供商：

**以 DeepSeek 为例（低成本）：**
```
API Provider: OpenAI Compatible
Base URL: https://api.deepseek.com
Model ID: deepseek-chat
API Key: [粘贴你的 DeepSeek API Key]
```
![alt text](assets/image-2.png)

**以 OpenAI 为例：**
```
API Provider: OpenAI
Model ID: gpt-4o
API Key: [粘贴你的 OpenAI API Key]
```

#### 步骤 3：开始使用
- 在 Cline 对话框中输入任务，例如：
  - “帮我创建一个 Python 的快速排序函数”
  - “分析当前打开的 main.py 并指出潜在问题”
  - “创建一个简单的 Express 服务器”

![alt text](assets/image.png)

![alt text](assets/image-1.png)

### 5.3 方案二：安装 GitHub Copilot

#### 步骤 1：安装与登录
- 搜索 `GitHub Copilot` → Install
- 按提示登录 GitHub 账号
- 确认订阅（首次使用有 30 天试用）

#### 步骤 2：常用操作
| 功能 | 操作 |
|------|------|
| 代码补全 | 输入时自动出现，按 Tab 接受 |
| 生成代码 | 输入注释描述需求，回车 |
| 内联对话 | Ctrl + I（Windows/Linux）或 Cmd + I（Mac） |
| 侧边栏对话 | Ctrl + Shift + I |

---

## 六、实战：完成你的第一个任务

### 场景：用 Cline + DeepSeek 创建一个天气查询小工具

1. **打开 Cline**：VS Code 左侧图标
2. **输入指令**：
   ```
   帮我创建一个 Python 脚本 weather.py，功能如下：
   1. 使用 requests 库调用免费的天气 API（如 wttr.in）
   2. 接受城市名作为命令行参数
   3. 打印温度和天气状况
   4. 处理网络错误和无效城市名
   ```
3. **观察 Agent 工作**：
   - Cline 会创建文件
   - 写入代码
   - 提示你安装依赖（如 requests）
4. **运行验证**：
   ```bash
   python weather.py Beijing
   ```

## 七、课后作业

### 本地自行配置小龙虾（例如QClaw， OpenClaw），尝试与 AI 进行交互。

- **达成目的**：
  - 加深对提示词（Prompt）编辑与使用的理解
  - 学习如何将需求清晰描述，澄清指令内容，将自然语言精准转化为 AI 可执行的指令
  - 了解 AI 智能体（Agent）的关键概念，包括工具（Tool）和技能（Skill）

- **实现功能**：
  - 尝试让 Claw 定时发送每日上海天气预报
  - 尝试使用 Claw 进行自动化 Git 代码版本管理操作：
    - Fork [远端教学仓库](https://github.com/dzl3366xp/homework)（Repository）到你的GitHub 账户
    - 将本地任意内容的文本文件推送（Push）到远程仓库
    - 创建符合 GitHub 规范的 Pull Request 并提交代码合并请求
---
