# RunningHub Agent Skill

让 AI Agent（Hermes、Claude Code、Codex 等）用自然语言调用 RunningHub 工作流。

## 安装

### 1. 安装 rh CLI

```bash
pip install git+https://github.com/didiwaiwai/rh-cli-ai.git
```

### 2. 配置 API Key

```bash
# Windows PowerShell
$env:RH_API_KEY = "你的RunningHub API Key"

# Linux / macOS
export RH_API_KEY=你的RunningHub_API_Key
```

获取 Key：https://www.runninghub.ai → 个人中心 → API 控制台

### 3. 安装技能到 Agent

#### Hermes Agent

```bash
# 克隆技能仓库
git clone https://github.com/didiwaiwai/runninghub-skill.git

# 复制到 Hermes 技能目录
cp runninghub-skill/SKILL.md ~/.hermes/skills/runninghub/SKILL.md
# 或 Windows
copy runninghub-skill\SKILL.md %LOCALAPPDATA%\hermes\skills\runninghub\SKILL.md

# 启动
hermes -s runninghub
```

#### Claude Code / 其他支持 agentskills.io 的 Agent

```bash
npx skills add didiwaiwai/runninghub-skill --skill runninghub

# 或手动复制
mkdir -p ~/.agents/skills/runninghub
cp SKILL.md ~/.agents/skills/runninghub/
```

## 使用

### 对话示例

```
运行工作流 2078330044749197314

上传 D:/photo.jpg 到工作流 2078330044749197314 的节点 123

把文档 D:/prompt.txt 的内容写进工作流 2078330044749197314 的节点 53

批量处理 D:/图片文件夹，工作流 2078330044749197314，节点 111 字段 image

搜索 RunningHub 文生图应用
```

## 功能

| 功能 | 命令 |
|------|------|
| 工作流运行 | `rh workflow run` + `rh task wait` |
| 文件夹批量 | `rh workflow batch`（自适应并发） |
| TXT 读入提示词 | `rh workflow run --node-file` |
| 图片/视频上传 | `rh workflow run --file` |
| AI 应用搜索 | `rh app list --search` |
| AI 应用运行 | `rh app run` |

## 环境变量

| 变量 | 说明 |
|------|------|
| `RH_API_KEY` | RunningHub API Key（必需） |

## 依赖

- [rh-cli-ai](https://github.com/didiwaiwai/rh-cli-ai) — RunningHub CLI 工具（.ai 版本）
- Python 3.8+
