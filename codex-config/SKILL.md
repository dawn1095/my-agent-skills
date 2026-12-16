---
name: codex-config
description: >-
  配置、排查和验证 OpenAI Codex CLI / TUI / Desktop（~/.codex/config.toml、hooks.json、
  插件、后台 app-server）。当用户提到 Codex 配置、config.toml、权限审批
  （approval_policy）、沙箱（sandbox_mode）、Full Access、自动运行、取消权限弹窗、
  模型提供商/model_catalog_json、MCP 服务器、hooks 报错或信任状态、插件更新后 hook 失效、
  后台 daemon 版本不一致、features 试验开关、suppress_unstable_features_warning、
  codex update / doctor 时使用。涵盖：配置定位与分层、TOML 编辑与校验、权限模式、
  模型与 provider、MCP、hooks 结构与 trusted_hash/trusted_content_hash 修复、
  插件与 marketplace、后台 daemon 管理、app-server RPC 验证（config/read、hooks/list）。
---

# Codex 配置管理

## 适用与边界

**适用**：通过 `~/.codex/config.toml` 及其配套文件管理 Codex 行为，包括：

- 自动运行/免审批与沙箱模式（Full Access、`approval_policy`、`sandbox_mode`）
- 模型、provider、模型目录、推理强度
- MCP 服务器、插件与 marketplace
- hooks（`~/.codex/hooks.json`、插件 hooks）及其信任状态
- 试验特性（`[features]` / `codex features`）与警告抑制
- 后台 app-server daemon 版本与诊断

**不做**：不代替用户做高风险授权决定；不把模型供应商密钥写入配置文件或对话；不修改 `~/.codex/packages/` 下受管安装二进制。

## 核心原则

1. **先读后改**：每次先定位 `$CODEX_HOME`（默认 `~/.codex`），读取 `config.toml`、`hooks.json` 与插件现状，禁止凭记忆覆盖。
2. **保留托管行**：`config.toml` 中 `# magpie:` 注释块、`model_provider = "magpie"` 等由 magpie 管理的行不得误删或改写到 table 之后。
3. **顶层键顺序**：TOML 中顶层键必须位于任何 `[table]` 之前；新增全局键（如 `approval_policy`）放在文件头部区域。
4. **改后必验**：TOML 语法校验 + app-server RPC 读取生效值（`config/read`）；hooks 修改后用 `hooks/list` 核验 `trustStatus`；daemon 修改后核验进程版本。
5. **区分生效范围**：界面里的 Full Access 或 TUI 临时切换可能只作用于当前会话；要持久生效必须写入 `config.toml` 顶层键。配置默认对所有项目生效，必要时用 `-p/--profile` 分层。
6. **安全提示**：`approval_policy = "never"` + `sandbox_mode = "danger-full-access"` 会让命令无确认、无沙箱执行，且影响所有项目；写入前告知用户风险与回滚方式。
7. **临时产物清理**：RPC 验证脚本、生成的 schema 等用 `_`/`tmp_` 前缀并放 `/tmp`，交付前删除并实际核验。

## 标准流程

```
定位 CODEX_HOME → 读 config.toml / hooks.json / 相关插件 → 备份 config.toml
→ 按主题编辑（顶层键在 table 之前）→ TOML 校验
→ app-server RPC 验证 config/read 或 hooks/list
→（按需）codex doctor / daemon 版本核验 → 清理临时文件并报告
```

### 1. 定位与备份

```sh
CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
cp "$CODEX_HOME/config.toml" "$CODEX_HOME/config.toml.bak.$(date +%Y%m%d-%H%M%S)"
```

### 2. 按主题编辑

| 需求 | 参考文档 |
| --- | --- |
| 配置分层、顶层键、模型/provider、MCP、插件、features、CLI 覆盖 | `references/configuration.md` |
| 免权限弹窗、Full Access、自动运行、沙箱与 workspace 权限 | `references/permissions-and-modes.md` |
| hooks 结构、hook 报错、`trusted_hash` / `trusted_content_hash` 修复、插件更新 | `references/hooks-and-plugins.md` |
| app-server daemon 版本、诊断日志、RPC 验证片段 | `references/daemon-and-verification.md` |

### 3. 校验与生效验证

- 配置语法与生效值：通过 `codex app-server --listen stdio://` 调用 `config/read`（见 `references/daemon-and-verification.md` 的 Node 片段），确认目标键（如 `approval_policy`、`sandbox_mode`）为预期值。
- hooks：调用 `hooks/list`，确认所有目标 hook 为 `trusted`，`warnings`、`errors` 为空。
- 综合健康：`codex doctor`。
- 变更一般对新会话生效；对运行中的 TUI/daemon 如需立即重载，提示用户新开会话或按 `/daemon` 管理。

### 4. 交付说明

报告：改了哪个文件/键、验证命令与实测结果、生效范围与风险（尤其免审批/无沙箱）、回滚方式（恢复备份或改回安全值）。
