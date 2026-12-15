---
name: magpie-uvx-mcp
description: 维护 magpie 库中三个 uvx 型 MCP 服务（fetch、git、time）：诊断 Library→MCP 页面标红、hub 工具列表超时、会话启动 MCP 连接失败等问题，预热 uvx 缓存消除冷启动超时，验证服务恢复。当用户说"MCP 服务报错/标红""fetch/git/time MCP 挂了""MCP 连接超时""修复 magpie MCP""预热 uvx"或 magpie 应用启动后 MCP 异常时使用。
---

# magpie uvx 型 MCP 服务维护（fetch / git / time）

## 背景

magpie 库里有三个基于 uvx 的 stdio MCP 服务，配置由 magpie 统一管理：

| 服务名 | 启动命令 | 说明 |
| --- | --- | --- |
| fetch | `uvx mcp-server-fetch` | 网页抓取 |
| git | `uvx mcp-server-git` | Git 仓库操作 |
| time | `uvx mcp-server-time` | 时间/时区 |

magpie 以 hub 模式（`mcpHub: true`）给各 agent 统一提供 MCP：agent 只连 `http://127.0.0.1:3425/mcp/magpie/hub/<agent>`，由 magpie 进程拉起各子服务。三个服务的共同弱点：**uvx 冷启动**——包不在 uv 缓存时需现场下载安装（实测 `mcp-server-git` 曾需下载 pydantic-core 并安装 32 个包），超过检测/连接超时即被标红或判失败。此类报错是启动竞态，不是配置损坏。

关键路径：

- uvx：`/opt/homebrew/bin/uvx`（GUI 应用若报命令不存在，先查 PATH）
- uv 缓存：`~/.cache/uv`（预热即落盘于此，重启后无需再下载）
- magpie 数据目录：`~/.config/magpie/`（`library.json` 存 MCP 定义，**只读诊断用，禁止手改**，改动一律走 `magpie library mcp …` 命令）
- agent 侧 MCP 日志：`~/Library/Caches/claude-cli-nodejs/<工作目录编码>/mcp-logs-magpie/*.jsonl`
- magpie 各 agent 配置回写：`~/.claude.json`、`~/.pi/agent/mcp.json`、`~/.zcode/cli/config.json`

## 诊断流程（按序执行）

1. **确认 uvx 可用**：

   ```sh
   command -v uvx && uvx --version
   ```

   不存在时先修 PATH 或 `brew install uv`，再继续。

2. **逐个探测服务能否响应 initialize**（标准 MCP stdio 握手）：

   ```sh
   probe() {
     out=$( (echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"probe","version":"1.0"}}}'; sleep 8) | "$@" 2>&1 | head -c 300 )
     echo "### $* : ${out:-<无响应>}"
   }
   probe uvx mcp-server-fetch
   probe uvx mcp-server-git
   probe uvx mcp-server-time
   ```

   判读：返回含 `"result"` 且带 `serverInfo` 即健康；输出下载/安装日志后返回 result 属"冷启动成功"（说明此前缓存缺失）；超时无响应或报错才是真故障。
   注意：首次探测某服务时若触发下载，本身就在预热缓存。

3. **查 agent 侧日志定位超时**：读 `mcp-logs-magpie` 目录最新的 `*.jsonl`，检索 `"error"`。典型记录：`Failed to fetch tools: Request timed out`（30 秒超时）加一条 `Received a response for an unknown message ID`（响应迟到）——这是冷启动超时的指纹。

4. **验证 hub 在线**（magpie 网关 3425，需先 initialize 拿 `mcp-session-id` 再列工具）：

   ```sh
   HUB=http://127.0.0.1:3425/mcp/magpie/hub/zcode
   SID=$(curl -s -D - -o /dev/null --max-time 10 -X POST "$HUB" \
     -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
     -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"probe","version":"1.0"}}}' \
     | grep -i mcp-session-id | tr -d '\r' | awk '{print $2}')
   curl -s --max-time 15 -X POST "$HUB" -H 'Content-Type: application/json' \
     -H 'Accept: application/json, text/event-stream' -H "mcp-session-id: $SID" \
     -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' >/dev/null
   curl -s --max-time 15 -X POST "$HUB" -H 'Content-Type: application/json' \
     -H 'Accept: application/json, text/event-stream' -H "mcp-session-id: $SID" \
     -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
   ```

   响应的 `tools[].name` 前缀应含 `fetch__`、`git__`、`time__`。

## 修复手段（按根因选用）

- **冷启动超时（最常见）**：把三个服务各实跑一次，预热 `~/.cache/uv`：

  ```sh
  probe uvx mcp-server-fetch; probe uvx mcp-server-git; probe uvx mcp-server-time
  ```

  （probe 定义见诊断流程第 2 步。）跑通后缓存持久生效，下次 magpie 启动不再现报错。

- **uvx 不可用 / 版本过旧**：`brew install uv` 或 `brew upgrade uv`，随后重跑预热。

- **包损坏（探测直接报错而非慢）**：清掉对应缓存让其重装，清后必须重新预热：

  ```sh
  uv cache clean mcp-server-git   # 只清单个，避免全量重下
  ```

- **确认 magpie 侧定义未损坏**：`magpie library | grep -A1 -E 'fetch|git|time'`；定义异常时用 `magpie library mcp` 子命令修复，禁止直接编辑 `library.json`。

- **应用界面仍标红**：让用户在 Library→MCP 页面点一次刷新/检测；健康状态存于应用进程内存，预热修复后需界面复检才会转绿。

## 验证收尾

1. 三个服务 probe 均返回 `"result"`；
2. hub `tools/list` 含三个服务前缀的工具；
3. agent 侧（Claude Code / zcode）重启会话后 MCP 面板无报错——hub 连接超时属会话级故障，已建立的失败连接要靠新会话恢复，本轮会话内工具缺失不代表修复失败。

## 注意

- 探测产生的临时文件（cookie、日志摘录等）用 `_` 前缀命名并放 `/tmp`，交付前删除并核验。
- `magpie help` 输出的"Don't"清单同样适用：不跑 `provider rm`、不动账户登录。
- HTTP 型服务（context7/deepwiki/exa/qt-docs）与 npx 型（memory/sequential-thinking，magpie 预装于 `~/.config/magpie/mcp-npm/`）不在本 skill 范围；若它们报错，按对应传输方式另行诊断。
