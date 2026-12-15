# Sub-Store Configuration Engineer

用于 AI Agent 的 Sub-Store 配置、订阅处理、脚本开发、配置生成和故障排查技能。

## 安装

将 `sub-store-configuration-engineer` 目录放入 Agent 支持的 skills 目录，并确保目录结构如下：

```text
sub-store-configuration-engineer/
├── SKILL.md
└── references/
    ├── core-concepts.md
    └── official-docs.md
```

如果 Agent 支持从 ZIP 导入，也可以直接导入压缩包。

## 设计原则

- 官方文档优先，版本敏感内容先核对。
- 先识别后端部署形态和目标客户端。
- 优先使用内置处理器，必要时再编写脚本。
- 保留源订阅，避免破坏性修改。
- 输出完整、可验证、可回滚的配置。
