# Daemon 管理与 RPC 验证

## 后台 daemon 版本不一致

现象：`A background Codex service is running vX, older than your Codex CLI vY. Use /daemon to manage the local background server.`

- 查看 CLI 与进程：

```sh
which -a codex
codex --version
pgrep -fl 'app-server.*managed-daemon|pid-update-loop'
```

- 更新受管后台 daemon（会重启，可能中断活动/排队任务）：

```sh
codex app-server daemon update
```

成功输出包含 `installedVersion`、`runningVersion`、`managedCodexPath`，两者应等于当前 CLI 版本。

- 复验：`pgrep -fl` 中 `managed-daemon` 与 `pid-update-loop` 路径应指向 `$CODEX_HOME/packages/app-server-daemon/releases/<version>-.../bin/codex`。
- 交互界面内也可用 `/daemon` 管理。
- 更新 CLI 本身：`codex update`；版本不一致时优先更新 daemon 到 CLI 版本，避免只升级一端。

## 健康检查与日志

```sh
codex doctor
```

- 报告环境、runtime 版本、配置与数据库健康；`21 ok · 0 warn · 0 fail` 为正常示例。
- 日志数据库：`$CODEX_HOME/logs_2.sqlite`，表 `logs(ts, level, target, feedback_log_body, ...)`。
  查询近期错误：

```sh
sqlite3 -readonly "$HOME/.codex/logs_2.sqlite" \
  "SELECT datetime(ts,'unixepoch','localtime'), level, target, substr(feedback_log_body,1,300)
   FROM logs WHERE level IN ('ERROR','WARN') ORDER BY id DESC LIMIT 20;"
```

- daemon stderr：`$CODEX_HOME/app-server-daemon/daemon.stderr.log` 与 `.previous`。
- 不把日志全文直接贴到外部平台；先脱敏本机路径、用户名与令牌。

## RPC 验证：config/read 与 hooks/list

用临时 stdio app-server 读取**实际生效配置**，不依赖猜测。把以下内容存为 `/tmp/_codex_rpc.mjs`（交付前删除）：

```js
import { spawn } from 'node:child_process';

const [method, paramsJson] = process.argv.slice(2);
const params = JSON.parse(paramsJson ?? '{}');
const p = spawn('codex', ['app-server', '--listen', 'stdio://', '--analytics-default-enabled'], {
  stdio: ['pipe', 'pipe', 'pipe'],
});
let buf = '';
p.stdout.on('data', (d) => {
  buf += d.toString();
  let i;
  while ((i = buf.indexOf('\n')) >= 0) {
    const line = buf.slice(0, i);
    buf = buf.slice(i + 1);
    if (!line.trim()) continue;
    try {
      const m = JSON.parse(line);
      if (m.id === 1) {
        p.stdin.write(JSON.stringify({ jsonrpc: '2.0', id: 2, method, params }) + '\n');
      } else if (m.id === 2) {
        console.log(JSON.stringify(m.result ?? m.error, null, 2));
        p.kill();
        process.exit(0);
      }
    } catch {}
  }
});
p.stdin.write(
  JSON.stringify({
    jsonrpc: '2.0',
    id: 1,
    method: 'initialize',
    params: { clientInfo: { name: 'config-check', title: 'Config Check', version: '0.1.0' }, capabilities: null },
  }) + '\n',
);
setTimeout(() => { console.error('timeout'); p.kill(); process.exit(2); }, 15000);
```

调用示例：

```sh
node /tmp/_codex_rpc.mjs config/read '{"includeLayers":false,"cwd":"/tmp"}' | jq '{approval_policy:.config.approval_policy, sandbox_mode:.config.sandbox_mode}'
node /tmp/_codex_rpc.mjs hooks/list '{"cwds":["/tmp"]}' | jq '.data[] | {cwd, warnings, errors, hooks: [.hooks[] | {key, eventName, trustStatus, currentHash, enabled}]}'
```

- `config/read` 返回有效配置；若 TOML 语法错误会在此失败，可同时作为配置校验。
- `hooks/list` 的 `trustStatus` 必须为 `trusted` 或 `managed`，`warnings`/`errors` 为空数组。
- 运行时已存在的 daemon 可能仍持有旧配置/旧钩子；需要时新开会话或重启 daemon/TUI 后再核验。
- 备选 TOML 语法校验（无 uv 时不强求）：`uv run --quiet --no-project python -c "import tomllib; tomllib.load(open('$HOME/.codex/config.toml','rb')); print('TOML OK')"`。

## 常见症状速查

| 症状 | 根因 | 处理 |
| --- | --- | --- |
| `Under-development features enabled: async_compaction` | 启用了试验特性 | 顶层 `suppress_unstable_features_warning = true` 或 `codex features disable async_compaction` |
| 已设 Full Access 仍弹权限请求 | 仅会话生效或审批策略仍 `on-request` | 顶层写 `approval_policy = "never"` + `sandbox_mode = "danger-full-access"`，用 `config/read` 验证 |
| hooks 反复报错 | 插件升级后 `trusted_content_hash` 失效 | `hooks/list` 读取新 `currentHash`，更新 `[hooks.state]` 的 `trusted_content_hash` 并复验 `trusted` |
| 后台服务版本旧 | 受管 daemon 未随 CLI 升级 | `codex app-server daemon update`，检查进程路径版本 |
| 配置改了不生效 | 改在 table 之后、profile 覆盖或运行中会话未重载 | 修正顶层位置，检查 profile/受管配置，新开会话或重载后再验证 |
