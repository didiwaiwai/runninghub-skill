---
name: runninghub
description: 通过 RunningHub 云端 ComfyUI 平台调用 AI 工作流生成图片和视频。支持工作台工作流、AI 应用市场、文件夹批量处理、自适应并发。
version: 1.1.0
platforms: [win32, linux, darwin]
metadata:
  hermes:
    tags: [ai-generation, image, video, comfyui, media]
    category: media-generation
---

# RunningHub 技能

通过 `rh` CLI 调用 RunningHub 云端 ComfyUI 工作流，支持图片/视频生成。

## 前置

1. 安装 rh CLI：`pip install git+https://github.com/didiwaiwai/rh-cli-ai.git`
2. 设置 API Key：`$env:RH_API_KEY = "你的Key"` 或在每个命令加 `--api-key`

## 命令参考

### 工作流（workspace workflow）

```bash
# 第1步：提交（秒返 taskId）
rh workflow run <workflowId> --no-wait --api-key $RH_API_KEY

# 第2步：等待+下载
rh task wait <taskId> --api-key $RH_API_KEY

# 带文本参数
rh workflow run <workflowId> --node "6:prompt=描述" --no-wait --api-key $RH_API_KEY

# 从文件读提示词
rh workflow run <workflowId> --node-file "53:prompt=文件.txt" --no-wait --api-key $RH_API_KEY

# 上传图片
rh workflow run <workflowId> --file "111:image=图片.jpg" --no-wait --api-key $RH_API_KEY
```

### 批量处理文件夹

```bash
rh workflow batch <workflowId> --input-dir "文件夹路径" --file-node "111:image" --api-key $RH_API_KEY
```

### AI 应用市场

```bash
rh app list --search "关键词" --api-key $RH_API_KEY
rh app info <webappId> --api-key $RH_API_KEY
rh app run <webappId> --node "6:prompt=描述" --api-key $RH_API_KEY
```

## 执行规则

1. `rh workflow run` 始终加 `--no-wait`，然后跟 `rh task wait <taskId>` 下载结果
2. 批量用 `rh workflow batch`，不是 `rh workflow run`
3. Windows 路径用正斜杠 /
4. 语义里`--api-key` 必须始终添加否则会报错，`--node` 关键词前要先确定节点编号，`--node-file` 读取本地 TXT 输入提示词
