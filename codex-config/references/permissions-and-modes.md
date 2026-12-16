# 权限、审批与沙箱

## 为什么设了 Full Access 仍弹窗

常见原因：

1. 界面选择的 Full Access 只作用于当前会话/临时运行时，没有写入 `config.toml`。
2. 会话日志仍显示 `approval_policy=OnRequest sandbox_policy=workspace-write`，说明持久配置是默认值。
3. 仍需要审批的操作来自 hook、MCP 或模型主动请求，而非沙箱内普通命令；需同时把 `approval_policy` 设为 `never`。

核验方式：从会话日志或 app-server `config/read` 读取实际 `approval_policy` 与 `sandbox_mode`，以实际生效值为准，不靠界面记忆。

## 自动运行（免审批 + 无沙箱）

在 `~/.codex/config.toml` 顶层（任何 `[table]` 之前）写入：

```toml
approval_policy = "never"
sandbox_mode = "danger-full-access"
```

效果：模型生成命令不再请求人工批准，也不受沙箱限制；可写任意路径、访问网络、执行删除等操作。配置对所有项目与子会话生效。

验证（app-server `config/read`）：

```json
{
  "approval_policy": "never",
  "sandbox_mode": "danger-full-access"
}
```

回滚：删除这两行，或改回安全值：

```toml
approval_policy = "on-request"
sandbox_mode = "workspace-write"
```

## 审批策略取值

以当前 CLI `codex --help` 为准（本机 0.178.0 的 `-a/--ask-for-approval` 列出）：

- `on-request`：模型决定何时请求用户批准（默认常见值）。
- `never`：从不请求用户批准；执行失败直接返回模型。

配置文件解析层可能兼容历史值（如 `untrusted`、`on-failure`），不要凭旧文档写入；先以 `codex --help` 或 `config/read` 验证。

## 沙箱模式取值

`-s/--sandbox` 支持：

- `read-only`：只读。
- `workspace-write`：工作区可写，其他受限。
- `danger-full-access`：无沙箱限制。

## 替代方案与一次性参数

- 自动审查而非完全无沙箱：`codex --approve-for-me`（初始会话走自动审查 + workspace-write）。
- 单次完全跳过：`codex --dangerously-bypass-approvals-and-sandbox`，仅建议在外部已隔离环境使用。
- 仅本次会话调整：`codex -a never -s danger-full-access`。

## workspace-write 细项

```toml
[sandbox_workspace_write]
writable_roots = ["/absolute/extra/dir"]
# network_access = true
# exclude_tmpdir_env_var = true
# exclude_slash_tmp = true
```

仅在 `sandbox_mode = "workspace-write"` 时相关；设为 `danger-full-access` 后这些限制不再约束命令。

## 交付安全说明

- 明确告知 `approval_policy = "never"` 与 `danger-full-access` 的风险：不可逆删除、任意文件改写、凭证读取与外发、网络操作都无需确认。
- 建议仅用户本机可信环境启用；涉及生产、共享仓库或不可逆操作前先在回复中说明风险及回滚步骤。
- 不静默把用户的账户/项目扩大到更高权限；需求已明确要求自动运行则直接配置并报告。
