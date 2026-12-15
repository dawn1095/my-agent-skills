---
name: vscode-copilot-purge
description: >-
  VS Code 中 GitHub Copilot 的彻底清除与防复活。当用户要求移除/清除/卸载 VS Code 里的
  Copilot（含 1.104+ 内置 copilot-chat 扩展与核心 agent host 运行时）、删除 Copilot
  聊天记录、BYOK 模型配置与 agent 会话数据、清理 Copilot CLI 残留（~/.copilot、
  %LOCALAPPDATA%\copilot）、排查"VS Code 更新后 Copilot 又回来了"、或要求 Copilot
  永久禁用不再自动恢复时使用。涵盖：安装根定位、分层组件清单（安装目录/用户数据/配置/
  扩展层/CLI）、settings.json（JSONC）成员级键清理、state.vscdb 与 storage.json 清理、
  防复活双保险（chat.disableAIFeatures + extensionsIdentifiers/disabled）、
  移除已下载的 VS Code 更新安装包并禁止其检测/下载自动更新（update.mode: none，保留
  插件市场/登录/同步）、
  临时 profile 启动验证、Electron 缓存清理与常见误报排除。
---

# VS Code Copilot 彻底清除与防复活

## 适用与边界

**适用**：Windows / macOS 桌面版 VS Code（stable，≥1.104 起 Copilot Chat 为内置扩展，扩展管理界面无法卸载，只能文件级清除或禁用）。目标分三档，先与用户对齐：

1. **彻底清除**（默认档，用户明说"清除/移除/不惜一切代价"）：文件级删除 + 数据清理 + 防复活双保险。
2. **仅禁用**：不删文件，只写 `chat.disableAIFeatures: true` + 禁用列表（可逆，更新后依然有效）。
3. **仅清数据**：删聊天记录 / 会话 / 缓存，保留功能。

**不做**（超出 Copilot 范围，除非用户点名）：

- 不删 `github-authentication` 内建扩展与 GitHub 登录态（git / GitHub 集成共用）。
- 不删 `User/mcp.json`、`User/prompts/`（用户自撰内容，非 Copilot 专属，删除后无法再生）。
- 不动第三方 LLM 工具（commitSage / commitAssistant / m1n 提交生成器等）。

## 核心原则

1. **先定位，后删除**：一切路径从 `product.json` 实际位置推导，禁止按记忆路径硬删（新版安装布局带哈希子目录）。
2. **先备份，后动手**：settings / state.vscdb / storage.json / extensions.json / .obsolete / sync 缓存先拷贝到**仓库外**备份目录。
3. **先退进程**：`Code.exe` / `copilot.exe` 在跑时禁止改 `state.vscdb` 与删安装目录文件。
4. **每步反向核验**：删除后立即 `ls` / `find` / SQL 计数归零；交付前跑终检表。
5. **更新会回填**：VS Code 升级会重装内置 `extensions/copilot` 与 `node_modules.asar.unpacked` 运行时；交付说明必须写明"更新后需复跑本技能"，防复活依赖不随更新丢失的设置层开关。根治手段是"移除已下载更新包 + `update.mode: none` 禁更"（见「VS Code 自身更新」节）。

## 标准流程

```
定位安装根 → 退出进程 → 备份 → 清 settings.json → 清 state.vscdb / storage.json
→ 删文件目录 → 清缓存 → 临时 profile 启动验证 → 终检
```

### 1. 定位安装根

```bash
# [PowerShell/通用 bash] CLI 路径 → 安装根
where.exe code
reg.exe query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\code.exe"
```

- 安装根 = `code.exe` 所在目录的上级（如 `C:\Program Files\Microsoft VS Code`）。
- app 目录两种布局，以实际存在为准：`<根>\resources\app`（旧）或 `<根>\<hash>\resources\app`（新，hash 形如 `661626d0e7`）。用 `find "<根>" -maxdepth 4 -name product.json` 定位。
- macOS：`/Applications/Visual Studio Code.app/Contents/Resources/app`（未实测，按同构推导）。

### 2. 退出进程

```bash
tasklist.exe 2>/dev/null | grep -iE '^(Code|Code - Insiders)\.exe|copilot\.exe'
```

非空则请用户退出 GUI 后复核归零；带 VS Code 窗口运行时禁止改 `state.vscdb`。

### 3. 备份（删除前必须完成）

| 备份对象 | 位置 |
| --- | --- |
| `settings.json`、`chatLanguageModels.json` | `%APPDATA%\Code\User\` |
| `state.vscdb`、`storage.json` | `%APPDATA%\Code\User\globalStorage\` |
| `extensions.json`、`.obsolete` | `~\.vscode\extensions\` |
| `sync\extensions\lastSyncextensions.json` | `%APPDATA%\Code\User\sync\extensions\` |

备份目录放桌面等仓库外位置并告知用户；不含聊天记录本身（那是被清除的对象）。

### 4. 清 settings.json（JSONC，禁止裸 JSON.parse）

`settings.json` 含 `//` 注释与尾逗号，是 JSONC。要点：

1. **成员级删除**：按顶层成员 key 的 span 整段删除（含多行对象），模式：

   ```
   ^(github\.copilot\.|chat\.|chat\/|inlineChat\.|C_Cpp\.copilot)
   ```

2. 同步删除正文中提及 Copilot 的独立注释行（`/^\s*\/\/.*copilot/i`）。
3. **插入核心开关**（置于根对象首行）：`"chat.disableAIFeatures": true`。
4. 保留 `settingsSync.ignoredExtensions` 原值——内置扩展同步标记为 `isApplicationScoped`，sync 只记录不重装，无需填 ID。
5. **校验后再落盘**：stripJsonc（状态机处理字符串/行注释/块注释）→ 去尾逗号 → `JSON.parse` → 复查结果无 `copilot` 文本、`chat.disableAIFeatures` 为 true。

### 5. 清 state.vscdb 与 storage.json（node:sqlite 读写）

**全局库** `%APPDATA%\Code\User\globalStorage\state.vscdb`（表 `ItemTable(key,value)`），事务内执行：

- 删除 key 命中以下模式之一的行：

  ```
  /copilot/i ｜ ^chat[./] ｜ ^workbench\.(panel|view)\.chat ｜ ^agentHost\.
  ｜ ^agentSessions\. ｜ ^agentPlugins\. ｜ ^localAgentHost\.
  ｜ ^builtinChatExtensionEnablementMigration$ ｜ ^extensionsAssignmentFilterProvider\.copilot
  ```

- 向 `extensionsIdentifiers/disabled`（JSON 数组）追加 `{"id":"GitHub.copilot-chat"}`（不存在时才追加）——更新回填扩展目录后仍保持禁用。
- **禁止**匹配 `interactive.*`：Jupyter 交互窗口与 chat 共用前缀空间，误删会破坏 Python 交互功能。
- 删除 `state.vscdb.backup`（含旧键副本）。

**storage.json**（纯 JSON）：清 `profileAssociations.workspaces` 中 URL 含 `.copilot` 的条目。

**工作区库** `User\workspaceStorage\<hash>\state.vscdb`：同法删除 `copilot | ^chat[./] | ^agentHost\. | ^agentSessions\. | ^agentPlugins\.` 键；并删除工作区目录下 `chatSessions` / `chatEditingSessions` / `agentSessions` 目录。

### 6. 删文件与目录

**安装目录（需管理员）**

| 路径（相对 app 目录） | 说明 |
| --- | --- |
| `extensions/copilot` | 内置 Copilot Chat 扩展本体 |
| `node_modules.asar.unpacked/@microsoft/copilot-sdk-win32-x64` | 核心 agent host 的 Copilot 运行时（`copilot-runtime.exe`）；实测删除后 agent host 不再启动 CopilotClient |
| `<安装根>\bin\copilot-shim` | Copilot CLI shim（仅新版本有） |

**用户数据（`%APPDATA%\Code`；macOS 为 `~/Library/Application Support/Code`，未实测）**

| 路径 | 说明 |
| --- | --- |
| `User\globalStorage\github.copilot-chat` | 聊天记录、embeddings（常为数十 MB） |
| `User\globalStorage\agent-host.db`、`agent-host-config.json`、`agent-host-storage.json` | agent host 状态与权限配置 |
| `User\chatLanguageModels.json` | BYOK 模型与 **API key**；删除前向用户确认 |
| `User\profiles\*\agents` | agent 配置（含其 state.vscdb、chatLanguageModels.json） |
| `agentSessionData\`、`agentPlugins\`、`agent-host\` | agent 会话 / 插件 / 宿主数据 |
| `CachedExtensionVSIXs\github.copilot-chat-*` 及 Copilot 相关第三方 VSIX | 下载缓存 |
| `logs\` | 整目录删除（可再生） |

**扩展层（`~\.vscode\extensions`）**：删除第三方 Copilot 扩展目录（如 `andrewbutson.github-copilot-llm-gateway-*`），并同步清理 `extensions.json` 与 `.obsolete` 中对应条目。

**Copilot CLI**：`~\.copilot`（两平台同名）与 `%LOCALAPPDATA%\copilot`（managed-settings、tgrep、sandbox）。删除前扫一眼——`agents/` 与自定义指令可能含用户内容。

**Electron 缓存（可再生，整目录删）**：`Cache`、`Code Cache`、`CachedData`、`GPUCache`、`DawnGraphiteCache`、`DawnWebGPUCache`、`Service Worker`、`SharedStorage`、`DIPS`、`DIPS-wal`。

### 7. 临时 profile 启动验证

```bash
Code.exe --user-data-dir <tmp>/user --extensions-dir <tmp>/ext \
  --disable-gpu --skip-welcome --skip-release-notes --new-window <tmp>/ws
```

1. **先把用户清理后的 `settings.json` 预置到 `<tmp>/user/User/settings.json`**：裸启动（无开关）会拉起 agent host 并重新生成 `~/.copilot`，不能作为通过判据。
2. PASS 判据：`<tmp>/user/logs/<ts>/` 下**无** `agenthost.log`；进程命令行无 `copilot|agent-host`；`~/.copilot` 未重新生成。
3. 收尾：按 CommandLine 含临时目录名精确 kill（勿误杀其他实例）→ 删临时目录 → **再清一次 `~/.copilot`**（首轮无开关测试的生成物）。

### 8. 终检表

| 检查 | 命令/方法 | 期望 |
| --- | --- | --- |
| 扩展清单 | `code --list-extensions` | 无 copilot |
| 设置文本 | grep `copilot`（大小写不敏感） | 0 命中；`chat.disableAIFeatures` = true |
| 全局库 | SQL 按 §5 模式计数 | 0 行 |
| 文件扫描 | `find <安装根> %APPDATA%\Code ~\.vscode -iname '*copilot*'` | 仅剩"常见误报"白名单项 |
| CLI 数据 | `ls ~/.copilot %LOCALAPPDATA%\copilot` | 不存在 |
| 启动 | §7 临时 profile | 无 agenthost.log、无 copilot 进程 |

## 防复活机制（四道闸）

1. **文件删除**：当次生效，但 VS Code 更新会回填内置目录与运行时——必须告知用户。
2. **`chat.disableAIFeatures: true`**：核心设置（写在 settings.json，不随更新丢失）；实测能阻止 core agent host 启动与 `~/.copilot` 再生成。
3. **`extensionsIdentifiers/disabled` 注入**：更新回填目录后扩展仍处禁用态。
4. **Settings Sync**：内置扩展 `isApplicationScoped:true`，同步只记账不重装；本地删除随 sync 上传。第三方 Copilot 扩展若仍在 sync 服务器列表中，可加 `settingsSync.ignoredExtensions` 阻断。

## VS Code 自身更新：移除已下载更新包与禁更

排查"更新后 Copilot 又回来了"时，根治手段是移除已下载的更新包并禁更。`update.mode: none` 只断产品自身更新通道，不影响 Marketplace / 扩展安装 / 账号登录 / Settings Sync，可按需保留联网功能。

### 1. 判形态，定位已下载更新包

```powershell
Test-Path "$env:LOCALAPPDATA\Programs\Microsoft VS Code"
(Get-Process Code -EA SilentlyContinue)[0].Path
```

| 形态 | 判据 | 已下载更新包位置 | 说明 |
| --- | --- | --- | --- |
| 系统安装（实测 1.148.0） | 上句 Test-Path 为 False，`Code.exe` 在 `C:\Program Files\Microsoft VS Code` | `%TEMP%\vscode-stable-system-x64\`：`CodeSetup-stable-<commit>.exe`（约 283 MB）+ `update-metadata.json`（含 url / productVersion / hash） | VS Code 检测到新版后静默下载至此，"重启并更新"即执行该安装包 |
| 用户安装（推导，未实测） | Test-Path 为 True | `%LOCALAPPDATA%\squirrel-temp\`（Squirrel 下载缓存）；顺带查 `%LOCALAPPDATA%\code-updates\` | Squirrel 体系，删除缓存即可 |
| macOS（推导，未实测） | `/Applications/Visual Studio Code.app` 存在 | `~/Library/Caches/com.microsoft.VSCode.ShipIt/` | Squirrel.Mac 暂存 |

删除更新包目录后 `Test-Path` 归零即为核验通过。同批残留顺手清理：`%TEMP%\vscode-inno-updater-*.log`（更新器日志，可再生）。**勿删** `%TEMP%\vscode-typescript`——那是 TS 语言服务器的工作目录，与更新无关。

### 2. 禁更设置

`settings.json`（JSONC）插入 `"update.mode": "none"`，成员级插入与落盘前校验同 §4：

1. 效果：同时关闭检查更新、自动下载与更新提示；已下载更新包失去执行入口，升级需用户手动下载安装包进行。
2. 交付告知（必须）：只作用于产品自身更新通道；插件市场、扩展安装/更新、账号登录、Settings Sync 走独立端点，不受影响。已用 `ConvertFrom-Json` 校验设置文件解析与键值生效后再交付。
3. 判据变化：禁更后自动更新不再发生；但用户**手动**升级仍会回填内置 Copilot 目录，"更新后复跑本技能"的告知照旧。

### 3. 与防复活的关系

防复活闸 1（更新回填）的触发源是产品自动更新，禁更从源头切断：文件删除 + 设置层开关 + 禁更三管齐下后，仅在手动升级后才需复跑本技能。

## 常见误报与勿删清单

- Pylance 的 `dist/copilot-*.bundle.js`、`ms-python.vscode-python-envs` 的 `files/templates/copilot-instructions-text/`：Python 扩展**内嵌**的 Copilot 说明资源，与 Copilot 安装无关联，勿删。
- `product.json` 中 `extensionEnabledApiProposals` / `exeBasedExtensionTips` 等 Copilot 键：静态元数据，不加载任何组件，随更新回填，无需处理。
- `sync/extensions/lastSyncextensions.json` 中的 copilot 条目：同步簿记，非功能数据。
- 仅 `keywords` 含 "copilot" 的第三方扩展（如 m1n 提交生成器）：非依赖，保留。

## 风险与交付告知（必须随结果说明）

- 修改 Program Files 需管理员；**更新会回填**，防复活靠设置层开关，彻底清除需更新后复跑。
- `state.vscdb` 与 settings 清理不可逆（指向备份目录）。
- `update.mode: none` 后产品升级需用户手动下载安装包进行；删除的已下载更新包（数百 MB）无保留价值，删除不可逆。
- `~/.copilot` 内 `agents/`、自定义指令可能含用户内容，删除前扫一眼。
