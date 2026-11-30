# agent安装和技巧

## codex

* [github](https://github.com/openai/codex.git)
* [官网](https://openai.com)

### 安装 (建议采用openai提供的脚本进行安装，不建议手动下载codex二进制到.local/bin[自己没手动安装成功，所以不清楚具体安装逻辑])

```shell
# linux 
curl -fsSL https://chatgpt.com/codex/install.sh | sh
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh  # 直接从github下载 不从https://releases.openai.com/codex下载

# windows
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
$env:CODEX_INSTALLER_USE_RELEASES_OPENAI_COM='false'; irm https://chatgpt.com/codex/install.ps1 | iex

# npm方式
npm install -g @openai/codex

# 二进制方式 (需要下载codex和bwrap两个的二进制并解压到~/.local/bin)
#   1 打开https://github.com/openai/codex/releases 找到最新
#   2 linux 下载 bwrap-x86_64-unknown-linux-musl.tar.gz codex-x86_64-unknown-linux-musl.tar.gz  
#   3 解压到$HOME/.local/bin  并重命名wbrap codex
#   4 bwrap解压之后安装到/usr/bin/bwrap
#   5 创建脚本并执行 修复bwrap报错 (可用shell在attach下) https://blog.chaos.run/dreams/codex-ubuntu-bubblewrap-fix/ 

# linux
#   x86_64  codex-x86_64-unknown-linux-musl.tar.gz
#   arm64   codex-aarch64-unknown-linux-musl.tar.gz

# macos
#   Apple Silicon/arm64: codex-aarch64-apple-darwin.tar.gz
#   x86_64 (older Mac hardware): codex-x86_64-apple-darwin.tar.gz
```

### 配置本地模型

- 准备工作

```text
1 创建config.toml和auth.json文件到 ~/.codex
```

- config.toml内容

```toml
# ~/.codex/config.toml
model_provider = "newapi"
# 模型名称
model = "Qwen3.8-27B-FP8"
model_reasoning_effort = "high"
approvals_reviewer = "user"

[model_providers.newapi]
name = "newapi"
base_url = "http://192.168.0.1:3000/v1"
wire_api = "responses"
# 这里一定要设置true 然后在auth.json中放自己的key
requires_openai_auth = true
# 禁用websocket 
supports_websockets = false
# 这个方式没成功过
# env_key = NEWAPI_API_KEY
```

- auth.json内容

```json
{
     "OPENAI_API_KEY": "自己apiKey"
}
```

### 自定义命令

- 准备工作

```text
1检查~/.codex是否有prompts文件夹 没有则创建
```

- 说明

```text
一个文件是一个命令 文件名是命令
```

- 样例 文件名=git_diff.md
- 
```markdown
对比分支 $1 与 $2 的差异，用自然语言总结
```

### 启动程序

```shell
# 1 kill掉当前的codex全部进程 (这步如果没有启动过codex可不执行)
# linux
ps -aux | grep codex | grep -v grep | awk '{print $2}' | xargs -n 1 kill 15
# windows

# 2 启动codex
codex
```

### 配置skills

- 创建~/.agents/skills
- 将使用的skills移动到.agents/skills下
- codex pi 默认支持读取.agents/skills下的技能

```text
codex 默认读取skills目录

repo    $CWD/.agents/skills $CWD/../.agents/skills 直到 $REPO_ROOT/.agents/skills
user    $HOME/.agents/skills
admin   /etc/codex/skills
system  Bundled with Codex by OpenAI.
```

### 个人config.toml

```toml
#:schema https://developers.openai.com/codex/config-schema.json
# https://learn.chatgpt.com/docs/config-file/config-reference

# ~/.codex/config.toml
model_provider = "newapi"
# 模型名称
model = "Qwen3.8-27B-FP8"
model_reasoning_effort = "high"
approvals_reviewer = "user"

# 本地模型上下文窗口：256k
model_context_window = 262144

# 自动压缩阈值：留 10%–20% 余量
model_auto_compact_token_limit = 220000

# 审批和沙箱按你的安全需求改
# untrusted(最严格,除了安全只读外多数命令都需要确认)
# on-request(模型自己判断,沙箱内常规操作自动，越界或高风险需确认)
# on-failure(沙箱先跑，失败或需要越界在确认)
# never(不弹框 不等审批)
approval_policy = "on-request"
# read-only(只读，能看文件目录但不可改文件不能写文件)
# workspace-write(工作区可读可写)
# danger-full-access(移除文件系统和网络沙箱的边界，几乎放开全部权限)
sandbox_mode = "workspace-write"

# model_catalog_json = "/home/user/.codex/newapi-models.json"

[model_providers.newapi]
name = "newapi"
base_url = "http://192.168.0.1:3000/v1"
wire_api = "responses"
# 这里一定要设置true 然后在auth.json中放自己的key
requires_openai_auth = true
# 禁用websocket 
supports_websockets = false
# 这个方式没成功过
# env_key = NEWAPI_API_KEY

[features]
memories = true
daemon_auto_start = false
```

## claude-code

* [官网](https://claude.com/)

### 安装

```shell
# linux 
curl -fsSL https://claude.ai/install.sh | bash

# npm方式
npm install -g @anthropic-ai/claude-code
npm install -g @musistudio/claude-code-router

# win-get 
winget install Anthropic.ClaudeCode
```

### 配置本地模型

- 准备工作

```text
1 创建config.json文件到 ~/.claude-code-router
```

- config.json内容

```json
{
    "Providers": [
        {
            "name": "modelscope",
            "api_base_url": "https://api-inference.modelscope.cn/v1/chat/completions",
            "api_key": "",
            "models": [
                "Qwen/Qwen3-Coder-480B-A35B-Instruct",
                "Qwen/Qwen3-235B-A22B-Thinking-2507"
            ],
            "transformer": {
                "use": [
                    [
                        "maxtoken",
                        {
                            "max_tokens": 65536
                        }
                    ],
                    "enhancetool"
                ],
                "Qwen/Qwen3-235B-A22B-Thinking-2507": {
                    "use": [
                        "reasoning"
                    ]
                }
            }
        },
        {
            "name": "gemini",
            "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
            "api_key": "sk-xxx",
            "models": [
                "gemini-2.5-flash",
                "gemini-2.5-pro"
            ],
            "transformer": {
                "use": [
                    "gemini"
                ]
            }
        },
        {
            "name": "openrouter",
            "api_base_url": "https://open.bigmodel.cn/api/pass/v4/chat/completions",
            "api_key": "sk-xxx",
            "models": [
                "glm-4.5"
            ],
            "transformer": {
                "use": [
                    "openrouter"
                ]
            }
        }
    ],
    "Router": {
        "default": "modelscope,Qwen/Qwen3-Coder-4808-A35B-Instruct",
        "think": "gemini,gemini-2.5-pro"
    },
    "PORT": 23456
}
```

- auth.json内容

```json
{
     "OPENAI_API_KEY": "自己apiKey"
}
```

### 自定义命令

- 准备工作

```text
1检查~/.claude/是否有commands文件夹 没有则创建
```

- 说明

```text
一个文件是一个命令 文件名是命令
```

- 样例 文件名=code_review.md
- 
```markdown
对比这个分支: $ARGUMENTS, 与main分支的差异，并提出你的review意见。
```

### 启动程序

```shell
ccr stop && ccr code 
```

## pi

* [github](https://github.com/earendil-works/pi)
* [官网](https://pi.dev)

### 安装 (推荐使用shell脚本安装采用managed模式安装到~/.pi/agent/bin)

```shell
# shell 
curl -fsSL https://pi.dev/install.sh | sh
# npm 
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
# powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

### 配置本地模型

- 1创建 ~/.pi/agent/models.json
- 2编辑 models.json

* 注意事项
- api字段支持 openai-completions, openai-responses, anthropic-messages, google-generative-ai 实测anthropic-messages是可用并且稳定的
- input需要根据模型填写 默认只有text

```json
{
    "$schema": "https://pi.dev/schemas/models.schema.json",
    "providers": {
        "xjipc-newapi": {
            "baseUrl": "http://192.168.0.0:3000",
            "api": "anthropic-messages",
            "apiKey": "自己newapi中key",
            "models": [
                {
                    "id":"Qwen3.8-27B-FP8",
                    "name":"Qwen3.8-27B-FP8",
                    "input": ["text", "image"],
                    "contextWindow": 262144
                },
                {
                    "id": "Qwen3.6-35B-A3B-FP8",
                    "name": "Qwen3.6-35B-A3B-FP8",
                    "input": ["text", "image"],
                    "contextWindow": 262144
                },
                {
                    "id": "Qwen3.8-27B-Coder390-Q2",
                    "name": "Qwen3.8-27B-Coder390-Q2",
                    "input": ["text", "image"],
                    "contextWindow": 262144
                }
            ]
        }
    }
}
```

### 默认读取skills目录

```text
repo $CWD/.agents/skills
user $HOME/.agents/skills
```

### 个人使用settings.json

```json
{
  "$schema": "https://pi.dev/schemas/settings.schema.json",
  "theme": "dark",
  "packages": [
    "npm:pi-web-access",
    "npm:@narumitw/pi-goal",
    "npm:pi-mcp-adapter",
    "npm:pi-generative-ui",
    "npm:@juicesharp/rpiv-todo",
    "npm:@narumitw/pi-plan-mode",
    "npm:billion-context"
  ],
  "compaction": {
    "enabled": true,
    "reserveTokens": 50000,
    "keepRecentTokens": 65536
  },
  "retry": {
    "enabled": true,
    "maxRetries": 3,
    "baseDelayMs": 2000,
    "maxAgentDelayMs": 60000,
    "provider": {
      "timeoutMs": 3600000,
      "maxRetries": 0,
      "maxRetryDelayMs": 60000
    }
  },
  "hideThinkingBlock": false,
  "thinkingBudgets": {
    "minimal": 1024,
    "low": 4096,
    "medium": 10240,
    "high": 32768
  },
  "branchSummary": {
    "reserveTokens": 16384,
    "skipPrompt": false
  },
  "cacheWarming": "off",
  "quietStartup": "header",
  "skills": [
    "/home/user/.agents/skills"
  ],
  "extensions": [
    "+builtin:codemode",
    "-builtin:mcp"
  ],
  "defaultTools": [
    "+codemode"
  ],
  "notices": {
    "cacheMisses": true,
    "cacheWarming": true,
    "compactionCosts": true,
    "reasoningDrops": true
  }
}
```
