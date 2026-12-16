# Hooks、插件与信任状态

## 文件与结构

- 用户 hooks：`$CODEX_HOME/hooks.json`。
- 插件 hooks：`$CODEX_HOME/plugins/cache/<marketplace>/<plugin>/<version>/.codex-plugin/hooks.json`（由 `plugin.json` 的 `"hooks"` 字段指向）。
- 事件为 `PreToolUse`、`PostToolUse`、`SessionStart`、`UserPromptSubmit`、`PreCompact` 等（完整枚举以当前版本生成的 `HookEventName` 为准）。

示例用户 hooks：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "rtk hook codex" }
        ]
      }
    ]
  }
}
```

插件 hook 命令常用 `${PLUGIN_ROOT}` 占位符（Codex 会替换为插件根目录）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Bash|apply_patch|mcp__context_mode__ctx_.*)$",
        "hooks": [
          {
            "type": "command",
            "command": "node \"${PLUGIN_ROOT}/hook.mjs\" --agent codex",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

## 信任机制

`config.toml` 的 `[hooks.state]` 保存已审查 hook 的哈希：

```toml
[hooks.state."<key>"]
trusted_hash = "sha256:<handler_hash>"
trusted_content_hash = "sha256:<content_hash>"
```

- key 形如：
  - 用户 hook：`/Users/<user>/.codex/hooks.json:pre_tool_use:0:0`
  - 插件 hook：`context-mode@context-mode:.codex-plugin/hooks.json:pre_tool_use:0:0`
- `hooks/list` 返回每个 hook 的 `trustStatus`：
  - `trusted`：已信任，可执行。
  - `modified`：内容哈希与 `trusted_content_hash` 不一致（常见于插件升级，例如 2.2.20 → 2.2.21）。
  - `untrusted`：未信任。
  - `managed`：受管 hook。
- `currentHash` 一般显示为 `<handler_hash>/<content_hash>` 两段，分别对应 `trusted_hash` 与 `trusted_content_hash`。

## 插件更新后 hook 反复报错的修复

机理：插件升级改写 `.codex-plugin/hooks.json` 与插件目录内容，旧 `trusted_content_hash` 失效，Codex 将 hook 判为 `modified`，界面/会话持续报 hook 信任错误。

修复步骤：

1. 用 app-server 调用 `hooks/list`（片段见 `daemon-and-verification.md`），记录每个 `modified` hook 的 `key`、`currentHash`、`trustStatus`、`warnings`、`errors`。
2. 确认新插件 hook 脚本存在且可执行：查看实际 `command` 中的 `hook.mjs`/脚本路径，手动喂典型 JSON payload 运行，确认退出码 0。
3. 更新 `config.toml` 中对应 `[hooks.state."<key>"]`：
   - `trusted_hash` 保持第一段（若 handler 未变则与原来相同）。
   - `trusted_content_hash` 改为 `currentHash` 第二段（含 `sha256:` 前缀）。
4. 重新调用 `hooks/list`，确认所有目标 hook `trustStatus = "trusted"`，`warnings`/`errors` 为空。
5. 清理诊断临时文件。

仅当明确用于自动化且已人工审查来源时，才用 `--dangerously-bypass-hook-trust` 绕过；不要用该参数掩盖哈希不匹配。

## 用户 hooks 校验

- `hooks/list` 中用户 hook 的 `currentHash` 若与 `trusted_hash` 不一致，按同一方式同步或删除失效 `[hooks.state]` 条目后通过 TUI `/hooks` 重新审查。
- 手动测试 hook 命令：从 stdin 传入类似 `{"tool_name":"Bash","tool_input":{"command":"ls"}}` 的 JSON，检查 stdout JSON 与退出码；正常无改写时可为空且退出码 0。
- hook 失败不要靠删除/放宽校验掩盖；先定位脚本缺失、依赖缺失、超时（5 秒级 timeout）或 PATH 问题。

## 插件与 marketplace 排查

- 查看已安装与启用状态：`codex plugin --help`（`list` 等子命令）。
- 插件配置：`[plugins."<id>"] enabled = true`，marketplace：`[marketplaces.<name>] source_type = "git"` + `source`。
- 插件缓存位于 `$CODEX_HOME/plugins/cache/...`；不要手工改缓存内文件，更新后用 `hooks/list` 验证信任并更新哈希。
- 临时 marketplace 目录（`$CODEX_HOME/.tmp/marketplaces/...`）可能与插件缓存版本内容不同；以 `hooks/list` 中 `sourcePath` 指向的实际生效文件为准。
