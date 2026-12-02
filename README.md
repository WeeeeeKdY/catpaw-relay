# CatPaw Relay

把 Claude Code / Pi 的 Anthropic Messages API 请求（`/v1/messages`）转成 CatPaw 后端协议，让 CatPaw IDE 的内网模型可以在任何兼容 Anthropic API 的客户端中使用。

## 工作原理

Relay 监听本地 `127.0.0.1:8789`，对外暴露标准 Anthropic Messages API，内部根据请求是否包含工具调用，自动走两条通道：

| 场景 | 通道 | 上游端点 | 说明 |
|------|------|---------|------|
| 纯文本轮次 | Gateway | `catpaw.sankuai.com/api/gpt/openai/stream` | IDE 面板端点，官方额度计量 |
| 含工具 / tool_result | Agent | `catpaw-agent.sankuai.com` | FRIDAY agent 中继，支持工具闭环 |

Agent 通道的完整流程：

1. `POST /api/oauth/token-exchange` — SSO 换 agent access_token（~25min 有效，本地缓存 24min）
2. `POST /api/agent/conversation/round` — 开新轮次
3. `POST /api/agent/conversation/event` — 更新会话状态
4. `POST /api/agent/conversation/turn` — SSE 流式推理

工具通过 `toolConfigs.fromClient: true` 注册为客户端工具；模型发起 `tool_use` 后，客户端本地执行，结果以 `tool_result` 回传，形成完整闭环。

## 支持的模型

| 模型 ID | 类型码 |
|---------|--------|
| gpt-6.1-sol | 102 |
| gpt-6.1-luna | 103 |
| gpt-6-sol | 101 |
| gpt-6-luna | 100 |
| gpt-6-astra | 95 |
| gpt-5.6-sol | 82 |
| gpt-5.6-luna | 81 |
| gpt-5.6-terra | 80 |
| deepseek-v4-pro | 64 |
| deepseek-v4-flash | 63 |
| deepseek-v4.1-flash | 97 |
| kimi-k3 | 83 |
| kimi-k2.7-code | 78 |
| longcat-2.0 | 77 |
| glm-5.3 | 89 |
| glm-5.3-flash | 91 |
| glm-5.3-flash-advisor | 96 |
| glm-5.3-flashx | 98 |
| glm-5.2 | 75 |
| glm-5v-turbo | 60 |
| minimax-m3 | 70 |
| grok-4.6 | 92 |
| gemini-3.6-flash | 84 |
| gemini-3.7-flash | 90 |
| gemini-3.8-flash | 94 |
| claude-opus-5.5 | 99 |
| hy4-preview | 93 |

完整列表可通过 `GET /v1/models` 查询。

## 安装

### 前置条件

- Python 3.10+
- CatPaw IDE 已登录（SSO token 自动从 `~/.catpaw/sso_config.json` 或 IDE 的 `state.vscdb` 读取）

### 1. 下载脚本

```bash
# 克隆仓库
git clone https://github.com/WeeeeeKdY/catpaw-relay.git
cd catpaw-relay

# 把主脚本放到 home 目录（可选，方便管理脚本直接找到）
cp catpaw-anthropic-relay.py ~/catpaw-anthropic-relay.py
cp catpaw-relay.sh ~/catpaw-relay.sh
chmod +x ~/catpaw-relay.sh
```

### 2. 启动 Relay

**手动启动：**

```bash
python3 ~/catpaw-anthropic-relay.py --port 8789
```

**通过管理脚本：**

```bash
~/catpaw-relay.sh start    # 启动
~/catpaw-relay.sh status   # 查看状态
~/catpaw-relay.sh log      # 查看日志
~/catpaw-relay.sh restart  # 重启
~/catpaw-relay.sh stop     # 停止
```

### 3. 开机自启（macOS launchd）

```bash
# 编辑 plist 中的路径（把 YOUR_USERNAME 替换为实际用户名）
sed -i '' "s/YOUR_USERNAME/$(whoami)/g" com.catpaw.relay.plist.example

# 如果你的 python3 不在 /usr/bin/python3，也需要修改
# 比如用 conda: sed -i '' 's|/usr/bin/python3|/opt/anaconda3/bin/python3|g' com.catpaw.relay.plist.example

# 安装
cp com.catpaw.relay.plist.example ~/Library/LaunchAgents/com.catpaw.relay.plist
launchctl load ~/Library/LaunchAgents/com.catpaw.relay.plist
```

### 4. 验证

```bash
curl http://127.0.0.1:8789/health
# → {"ok": true, "token_loaded": true}
```

## 使用方式

### Claude Code

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:8789 claude --model gpt-6-sol
```

### Pi / Lyu-code

#### 方式 A：环境变量

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:8789 pi --model gpt-6-sol
```

#### 方式 B：Pi Provider 扩展（推荐）

Provider 扩展让 relay 在 Pi 中作为一等公民模型提供，支持 tab 补全选择：

```bash
# 将 provider/ 目录复制到 Pi 的扩展目录
cp -r provider ~/.pi/agent/extensions/catpaw-relay-provider
```

然后在 `~/.pi/agent/settings.json` 的 `packages` 中添加（如果还没有）：

```json
{
  "packages": [
    "~/.pi/agent/extensions/catpaw-relay-provider"
  ]
}
```

之后可以直接使用：

```bash
pi --model catpaw-relay/gpt-6-sol
pi --model catpaw-relay/gpt-5.6-luna
pi --model catpaw-relay/deepseek-v4-pro
```

### 任何 OpenAI/Anthropic 兼容客户端

只要客户端支持自定义 `base_url`，指向 `http://127.0.0.1:8789` 即可。Relay 完整实现了 Anthropic Messages API 的 stream 和 non-stream 模式，包括工具调用闭环。

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `CATPAW_MIS_ID` | 空 | SSO misId，未设置时从 sso_config.json / state.vscdb 自动读取 |

## API 端点

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/health` | 健康检查 |
| GET | `/v1/models` | 列出可用模型 |
| POST | `/v1/messages` | Anthropic Messages API（stream / non-stream） |

## 会话管理

Relay 内置会话管理：

- 相同的 (模型 + system prompt + 首条用户消息) 映射到同一个 CatPaw conversationId
- 增量发送：只发送上游未见过的新轮次，避免重复
- 长对话压缩：超过一定轮次后，将历史压缩为一条快照重新导入
- 自动重试：上游会话忙碌时（"会话正在被处理"）自动退避重试或新建会话
- 会话 TTL：4 小时无活动自动过期

## 架构

```
┌──────────────────┐     Anthropic Messages API     ┌──────────────────┐
│  Claude Code /   │ ─────────────────────────────→ │  catpaw-anthropic│
│  Pi / 任意客户端  │    http://127.0.0.1:8789      │  -relay.py       │
└──────────────────┘                                └────────┬─────────┘
                                                             │
                                              ┌──────────────┴──────────────┐
                                              │                             │
                                     纯文本轮次                     含工具轮次
                                              │                             │
                                              ▼                             ▼
                                    ┌─────────────────┐         ┌─────────────────┐
                                    │  CatPaw Gateway  │         │  CatPaw Agent   │
                                    │  /api/gpt/openai │         │  /api/agent/*   │
                                    │  /stream         │         │  (工具闭环)      │
                                    └─────────────────┘         └─────────────────┘
```

## 故障排查

**Token 未加载：**
```bash
# 确认 CatPaw IDE 已登录
ls ~/.catpaw/sso_config.json
# 如果文件不存在或 ssoid 为空，重新登录 CatPaw IDE
```

**端口被占用：**
```bash
# 检查端口
lsof -i :8789
# 使用其他端口
python3 catpaw-anthropic-relay.py --port 8790
```

**Agent 通道报 "会话正在被处理"：**
- Relay 会自动退避重试（0/2/4 秒），如果仍然失败，会丢弃旧会话创建新会话
- 如果持续出现，可能是上游确实在处理上一轮，等几秒再发请求

**Gemini 系模型报 `400 Duplicate function declaration found: xxx`：**
- 原因：Gemini 系模型（`gemini-4-carbon` / `gemini-4-argon`）的 agent 服务端自带一套内置函数声明，
  客户端工具与其中某个重名（实测：`write`、`read_file`、`grep`、`task`、`delete_file`、
  `web_fetch`、`list_dir`、`codebase_search`）就会被拒。
- Relay 会自动处理：这些名字在发给上游前加 `pi_` 前缀，回传时还原原名；
  另外首次请求会预读首帧，遇到报错里出现新的重名会自动加入名单并重试（最多 4 次）。
- 若日志出现 `工具名冲突，自动改名重试: xxx -> pi_xxx` 属于正常自愈行为。
- GPT / GLM / LongCat 系模型没有这个限制，工具名原样透传。

**工具调用报 `path: missing` / `content: missing`（字段名不对）：**
- 现象：模型要写文件，但参数是 `file_path` / `contents`，客户端报校验失败。
- 原因：CatPaw 服务端在 gateway（AGENT）通道**强制注入一套内置工具**
  （`write` / `read_file` / `string_replace` / `run_terminal_cmd` …），模型会直接
  调它们而忽略客户端通过 `agentModeConfig.mcpTools` 声明的工具（实测：只声明
  `pi_write`，deepseek 照样调内置 `write`）。内置工具用的是 CatPaw 的字段名。
- 修复：Relay 出站前做一次桥接（`_bridge_tool_call`）：
  - 工具名：`read_file→read`、`string_replace/MultiEdit→edit`、
    `run_terminal_cmd→bash`、`list_dir→ls`、`grep_search→grep`、
    `file_search/glob_file_search→glob|find`、`web_fetch→webfetch`、
    `todo_write→todo`、`CallMcpTool→对应 MCP 工具`
  - 参数名：`file_path/target_file→path`、`contents→content`、
    `old_string/new_string→oldText/newText`、`query→pattern` 等；
    并丢掉 `explanation` / `is_instructions` 这类客户端用不上的字段
  - 客户端没声明对应工具时**原样透传**，让客户端自己报错，不静默吞掉
- 因为要改写参数，流式下工具参数改为「攒齐再发」（正文/思考仍逐字流式）。
- 注意：另外两种声明同名工具会直接 400 —— `Duplicate function declaration`
  （Gemini 系）与 `Tool names must be unique`（gateway 通道），故冲突名统一
  加 `pi_` 前缀后再发（见上文）。
- agent 通道（`CATPAW_RELAY_AGENT_CHANNEL=1`）不受此问题影响。

**模型回答很慢（尤其 deepseek）：**
- Relay 会把你选的 thinking 档位（Pi 的 `thinking.budget_tokens`）映射成上游
  `effort`：≤2048 → `low`，≤8192 → `medium`，更大 → `high`；关闭则 `thinking=false`。
- 推理型模型对 `effort` 极其敏感：实测 `deepseek-v4.1-flash-1017` 在同一道题上
  `high` 单轮推理 1.4 万字符/38s，`low` 降到 2-5 千字符/8-11s，`thinking=false` 约 5s。
- 想让 deepseek 变快，在 Pi 里把 thinking level 调到 `low` 或关闭即可，不必改 relay。
- 日志里 `thinking=... effort=...` 可以看到本次请求实际用的档位；
  环境变量 `CATPAW_RELAY_EFFORT=low|medium|high` 可临时强制档位（调试用）。

## CLI: catpaw-switch

一个命令行工具，直接操作 CC Switch 的 SQLite 数据库，无需打开桌面应用即可切换 provider。

### 安装

```bash
# 直接使用（推荐）
npx catpaw-switch

# 或全局安装
npm install -g catpaw-switch
```

### 用法

```bash
# 查看当前各 app 的 provider
npx catpaw-switch
# → claude: 美团Claude [custom] ●
# → codex:  mc-codex [custom] ●

# 列出所有 provider
npx catpaw-switch list
npx catpaw-switch list --app codex

# 切换 provider
npx catpaw-switch use "CatPaw Relay"
npx catpaw-switch use "美团Claude" --app claude

# 查看当前 provider 详情（URL、Key、Model）
npx catpaw-switch current

# 添加自定义 provider
npx catpaw-switch add "My Provider" --url http://localhost:8789 --key my-api-key

# 删除 provider
npx catpaw-switch rm "My Provider"

# 代理开关
npx catpaw-switch proxy          # 查看代理状态
npx catpaw-switch proxy on       # 开启代理
npx catpaw-switch proxy off      # 关闭代理

# 健康检查
npx catpaw-switch health

# 帮助
npx catpaw-switch help
```

### 支持的 app

`claude` · `codex` · `gemini` · `grokbuild` · `claude-desktop` · `openclaw` · `hermes`

默认显示 `claude` 和 `codex`，其他 app 通过 `--app` 指定。

## 许可证

MIT
