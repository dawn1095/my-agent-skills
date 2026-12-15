# project-audit

通用软件项目质量审查 Skill，采用 Agent Skills 常见的 `SKILL.md` 目录结构。

## 文件结构

- `SKILL.md`：审查原则、流程、12 个质量维度、严重程度、质量门槛及报告要求。
- `references/PYTHON.md`：Python 语言、类型、并发、异步、安全、性能、测试与打包专项规则。
- `references/PYSIDE6.md`：PySide6 / Qt 对象生命周期、线程、事件循环、Model/View、交互、设备通信及部署专项规则。
- `references/CLI.md`：CLI 参数契约、退出码、标准流、TTY、自动化、安全、可组合性和跨平台专项规则。
- `templates/PROJECT_AUDIT_REPORT.md`：标准 Markdown 审查报告模板。

## 专项规则加载

- Python 项目：必须同时应用 `SKILL.md` 和 `references/PYTHON.md`。
- PySide6 项目：必须同时应用 `SKILL.md`、`references/PYTHON.md` 和 `references/PYSIDE6.md`。
- CLI 项目：必须同时应用 `SKILL.md` 和 `references/CLI.md`；若 CLI 使用 Python 实现，还必须应用 `references/PYTHON.md`。
- 同时具备多种形态的项目，叠加所有适用专项规则，不得只选其中一个。

## 使用

将整个 `project-audit` 目录放入所用 Agent 支持的 skills 目录，并确认该 Agent 会自动发现该目录下的 `SKILL.md`。专项规则位于 `references/`，Agent 应在审查对应项目时读取它们。

也可以直接将 `SKILL.md` 的内容纳入 Agent 的项目审查规则，但若要获得完整专项检查能力，必须同时保留并加载 `references/` 下对应文件。不同 Agent 的 Skill 搜索路径和加载方式可能不同，应以对应工具文档为准。

## 默认行为

- 只读优先，不擅自修复。
- 不执行有破坏性或未经授权的操作。
- 检查结果必须有证据。
- 未执行的测试不得标记为通过。
- 适用性按项目类型动态判断。
- 质量评分不能覆盖 P0/P1 等硬性门槛。
- 默认报告名：`PROJECT_AUDIT_REPORT.md`。
