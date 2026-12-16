# my-agent-skills

面向 AI 编码 Agent 的个人 Skill 集合，采用常见的 `SKILL.md` + `references/` 目录结构。每个目录是一个可独立安装、按需加载的技能；入口 `SKILL.md` 给出触发条件与工作流，细节规则拆分在 `references/` 中按需读取。

## 技能目录

### 代理客户端配置

| Skill | 用途 |
| --- | --- |
| [`clashverge-config`](clashverge-config/SKILL.md) | Clash Verge Rev / Mihomo 订阅配置、扩展脚本、覆写合并、规则分流、链式代理与节点编辑 |
| [`egern-config`](egern-config/SKILL.md) | Egern（iOS/Apple TV）`Profile.yaml`、代理节点、策略组、规则、重写、MITM、脚本、模块、小组件与 DNS |
| [`loon-config`](loon-config/SKILL.md) | Loon（iOS/tvOS/macOS）INI 配置、规则分流、策略组、复写、脚本、插件、MITM，含 Loon4Mac 排障 |
| [`shadowrocket-config`](shadowrocket-config/SKILL.md) | Shadowrocket（小火箭）`*.conf` 配置、规则、策略组、重写、脚本、模块、HTTPS 解密与本地节点 |
| [`stash-config`](stash-config/SKILL.md) | Stash（Clash Premium for Apple）YAML 配置、协议节点、策略组、规则、覆写、DNS、HTTP 重写与脚本 |
| [`surge-config`](surge-config/SKILL.md) | Surge（macOS/iOS/Apple TV）Profile、代理节点、策略组、规则、DNS、重写、MITM、脚本与模块 |
| [`ios-tailscale-proxy`](ios-tailscale-proxy/SKILL.md) | 在 iPhone/iPad 上通过 Loon / Surge / Stash 内置 Tailscale 接入 Tailnet，外网访问 Rex / 内网服务 |
| [`proxy-routing-engineer`](proxy-routing-engineer/SKILL.md) | Clash Verge Rev、Surge macOS、Loon 4 Mac 的分流审计、策略组设计、节点筛选、DNS 与代理策略优化 |

### 工程与运维

| Skill | 用途 |
| --- | --- |
| [`codex-config`](codex-config/SKILL.md) | OpenAI Codex 配置、权限审批与沙箱、模型/provider、MCP、features、hooks 信任修复、插件与后台 daemon 管理 |
| [`github-gitee-repo-manager`](github-gitee-repo-manager/SKILL.md) | 管理本地 Git 项目与 GitHub 主仓库、Gitee 容灾镜像的双平台拓扑：remote、提交、推送、tag、Release 与镜像同步 |
| [`magpie-uvx-mcp`](magpie-uvx-mcp/SKILL.md) | 维护 magpie 中 fetch / git / time 三个 uvx 型 MCP 服务：诊断标红与超时、预热 uvx 缓存、验证恢复 |
| [`project-audit`](project-audit/SKILL.md) | 证据驱动的只读项目质量审查，覆盖功能、可靠性、性能、安全、架构、UX、兼容性、可维护性与测试等维度 |
| [`vscode-copilot-purge`](vscode-copilot-purge/SKILL.md) | VS Code 中 GitHub Copilot 的彻底清除与防复活：组件清单、配置与数据清理、更新禁用与验证 |

## 目录结构

```text
<skill-name>/
├── SKILL.md              # 技能入口：元数据、触发条件、工作流与核心规则
├── references/           # 按主题拆分的细则文档（可选）
└── templates/            # 报告模板等交付模板（可选）
```

当前仓库共 13 个 Skill，其中：

- `project-audit` 附带 `references/PYTHON.md`、`references/PYSIDE6.md`、`references/CLI.md` 与报告模板，详见 [`project-audit/README.md`](project-audit/README.md)。
- `clashverge-config`、`egern-config`、`loon-config`、`shadowrocket-config`、`stash-config`、`surge-config` 各含对应客户端的分主题参考文档。
- `github-gitee-repo-manager` 附带工作流速查参考。
- `codex-config` 附带配置键、权限模式、hooks/插件与 daemon/RPC 验证参考文档。

## 使用方式

1. 将需要的 Skill 目录复制或链接到所用 Agent 的 skills 目录，确认该 Agent 能自动发现目录下的 `SKILL.md`。
2. Agent 命中 `SKILL.md` frontmatter 中的触发条件后加载入口文档，再按其中的指引读取 `references/` 对应主题文件。
3. 不同 Agent 的 Skill 搜索路径与加载机制可能不同，以对应工具文档为准。

## 许可

本项目采用 GNU General Public License v3.0，详见 [`LICENSE`](LICENSE)。
