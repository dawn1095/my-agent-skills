# Codex 配置参考

## 文件位置与分层

- 用户配置：`$CODEX_HOME/config.toml`，`CODEX_HOME` 默认 `~/.codex`。
- 受管配置：`/etc/codex/managed_config.toml`（不存在时日志会记录 `managed_config.toml not found`，属正常）。
- Profile v2：`codex -p <name> …` 会叠加 `$CODEX_HOME/<name>.config.toml` 到基础用户配置之上（来自 `codex --help`：`Layer $CODEX_HOME/<name>.config.toml on top of the base user config`）。
- 项目信任：`[projects."/abs/path"] trust_level = "trusted"`。
- 插件与 marketplace：`[marketplaces.<name>]`、`[plugins."<id>"]`。
- hooks：独立文件 `$CODEX_HOME/hooks.json`；插件 hooks 位于插件目录 `.codex-plugin/hooks.json`，信任状态存于 `config.toml` 的 `[hooks.state]`。

## TOML 结构硬约束

- 顶层键必须写在所有 `[table]` 之前。把 `approval_policy` 加到 `[features.async_compaction]` 之后会变成该 table 的成员而非全局键。
- 新增顶层键建议放在文件头部（`model_reasoning_effort` 附近），保留 magpie 注释块与原有行。
- 不让未经验证的 TOML 语法进入请求；改完先解析校验（见 `daemon-and-verification.md`），否则 Codex 启动加载配置失败。

## 常用顶层键

| 键 | 取值示例 | 说明 |
| --- | --- | --- |
| `model` | `"group/layered-routing"` | 默认模型或路由组 |
| `model_provider` | `"magpie"` | 选择的 provider id |
| `model_reasoning_effort` | `"none"` / `"low"` / `"medium"` / `"high"` / `"xhigh"` | 推理强度 |
| `approval_policy` | `"on-request"` / `"never"` | 审批策略；`never` 不再请求人工批准 |
| `sandbox_mode` | `"read-only"` / `"workspace-write"` / `"danger-full-access"` | 命令沙箱模式 |
| `suppress_unstable_features_warning` | `true` | 抑制 `Under-development features enabled: …` 警告 |
| `model_catalog_json` | 绝对路径 | 外部模型目录（magpie 写入） |
| `openai_base_url` | URL | 自定义网关地址（magpie 写入） |

`model_reasoning_effort` 的桌面端允许更广的取值以 `[desktop] enabled-reasoning-efforts` 为准，修改前用 `codex features list` / `codex doctor` 核验当前版本可用项。

## Features 试验开关

- 查看：`codex features list`（列出 stage 与 effective 状态，如 `async_compaction  under development  true`）。
- 启用/禁用：`codex features enable <name>` / `codex features disable <name>`。
- `config.toml` 中形式为：

```toml
[features.async_compaction]
enabled = true
```

- 启用 under-development 特性后若出现不稳定警告，按用户意愿设置顶层 `suppress_unstable_features_warning = true`（仅抑制提示，不改变特性行为）。
- 用 `codex features list` 核验修改后的 effective 值；`removed` 状态勿重新启用。

## 模型提供商（model_providers）

```toml
[model_providers.magpie]
name = "<显示名>"
base_url = "http://127.0.0.1:3425/v1"
wire_api = "responses"
http_headers = { "x-openai-actor-authorization" = "magpie" }
capabilities = { "remote_compaction" = "v2" }
```

- 密钥/令牌优先通过环境变量或本地网关提供，不要把真实 API key 写入 git 跟踪文件；magpie 托管行保持原样。
- 修改 provider 后确认 `model_provider`、`model` 与之匹配。

## MCP 服务器

```toml
[mcp_servers.<name>]
command = "/absolute/path/to/bin"
args = ["mcp"]
# 或远程：
# url = "http://127.0.0.1:3425/mcp/<name>"
# tool_timeout_sec = 620
# startup_timeout_sec = 50
```

- `command`、`url` 二选一；超时单独调大时注意整体启动时间。
- 修改后用新会话验证 MCP 工具是否加载成功；连接失败时检查服务是否在运行与超时值。
- 常用诊断：`codex mcp --help`、`codex mcp list`（以当前版本子命令为准）。

## 插件与 marketplace

```toml
[marketplaces.context-mode]
source_type = "git"
source = "https://github.com/mksglu/context-mode.git"

[plugins."context-mode@context-mode"]
enabled = true
```

- 插件钩子与脚本更新后需重新核验 hook 信任状态（见 `hooks-and-plugins.md`）。
- 不要手改 `$CODEX_HOME/plugins/cache/` 下的插件内容来“修配置”；以官方更新/重装为准。

## CLI 覆盖与一次性运行

已在本机 `codex --help` 验证的常用参数：

- `-a, --ask-for-approval <on-request|never>`：本次运行审批策略。
- `-s, --sandbox <read-only|workspace-write|danger-full-access>`：本次运行沙箱。
- `--dangerously-bypass-approvals-and-sandbox`：跳过全部确认且无沙箱，仅限外部已隔离环境。
- `--approve-for-me`：通过自动审查处理审批请求（初始会话使用 workspace-write 沙箱）。
- `--dangerously-bypass-hook-trust`：本次运行跳过 hook 信任校验，仅限已人工审查来源的自动化。
- `-p, --profile <name>`：叠加 profile 配置文件。
- `-c, --config <key=value>`：已标记 Deprecated，优先写 `config.toml`。
- `--no-daemon`：不连接共享后台 app-server。

固定值与当前 `codex --help` 输出为准，尤其是审批策略枚举随版本变化。

## TUI / 其他配置

- `[tui]`：`status_line`、`screen_reader_detection_done` 等界面行为。
- `[analytics] enabled = false` 关闭分析。
- `[sandbox_workspace_write] writable_roots = [...]` 额外可写目录（另有 `network_access`、`exclude_tmpdir_env_var`、`exclude_slash_tmp` 等键）。
