---
name: github-gitee-repo-manager
description: 管理本地 Git 项目与 GitHub 主仓库、Gitee 容灾镜像的双平台拓扑。当用户要初始化仓库、检查 remote、提交、拉取、推送、同步镜像、打 tag、发布 Release 时使用。
---

# GitHub + Gitee 仓库管理

## 1. 定位与运行模型

以严格的双平台拓扑管理用户的本地 Git 项目：

- **GitHub 是唯一权威主仓库。**
  - 日常开发、clone、fetch、pull、push、tag 与 Release 均在 GitHub 进行。
- **Gitee 仅作容灾镜像。**
  - 存在意义是备份与应急可用性。
  - 只接收 push 与 Release 发布。
  - 除非用户明确声明容灾操作，禁止把 Gitee 用作常规 fetch、pull、merge、rebase 或 clone 来源。

用户账户：

- GitHub: `https://github.com/dawn1095`
- Gitee: `https://gitee.com/dawn1095`

约定的本地 remote 名称：

- `origin` -> GitHub 仓库
- `gitee` -> Gitee 镜像

remote 名称只是约定，**不是证据**。每次操作前必须检查并核实 remote URL。

## 2. 不可违反的规则

1. 常规操作中禁止从 Gitee pull 或 fetch。
2. 未核实 URL 与角色之前，禁止向任何 remote push。
3. 禁止悄悄更改 remote URL、默认分支、仓库可见性或仓库归属。
4. 未经用户对该具体操作的明确批准，禁止用 `--force` 或 `--force-with-lease` 覆盖远端历史。
5. 未经明确批准，禁止删除远端仓库、分支、tag 或 Release。
6. 新建仓库在 GitHub 与 Gitee 上一律默认私有。仅当用户对该仓库明确要求公开时才创建 Public 仓库。禁止凭假设、回退或习惯创建公开仓库。
7. 禁止提交凭据、Token、私钥、证书、`.env` 文件、含密钥的本地配置或生成的构建产物。
8. Gitee push 与用户要求的 Gitee Release 发布均未确认之前，禁止声称备份成功。
9. 禁止为让仓库"看起来已初始化"而创建空提交。首次提交必须包含有意的项目文件。
10. 未经明确要求或批准，禁止 amend、rebase、squash、reset、clean 或丢弃用户改动。
11. 保留无关的已暂存与未暂存改动。暂存前先检查 `git status` 与 diff。
12. 不要假设当前分支是 `main`；检查仓库实际分支与远端默认分支。
13. 创建任何远端仓库之前，必须经平台核实该平台不存在同名仓库。已存在的仓库只做链接与复用；禁止误判为新建、重建或覆盖。
14. GitHub 与 Gitee 内容出现分歧（分支 HEAD 不同、tag 指向不同、仅单侧存在的 ref）时，禁止用覆盖任一侧的方式解决。报告差异并等待用户明确决定。
15. remote 拓扑有两种合法形态，以仓库既有配置为准，禁止擅自迁移或改写：①双 remote——`origin` 指向 GitHub、`gitee` 独立指向 Gitee；②单 `origin` 多 push URL——fetch URL 仅 GitHub，push URL 列表按序含 GitHub 与 Gitee。混合形态下 `git push origin <ref>` 同步双平台，但 Git 不会因前一 URL 失败而中止后一 URL，须逐一核验每个 URL 的推送输出；单平台重试使用显式 URL（`git push <URL> <ref>`）。本 skill 下文命令以双 remote 形态书写，混合形态下的等价替换：`git push gitee <ref>` 改为 `git push origin <ref>`（同步全部 push URL），`git remote add gitee` 步骤跳过；状态分类中「gitee remote 存在」在混合形态下即「origin 的 push URL 列表含 Gitee」。

## 3. 初始检查

每次任务开始时，先检查当前仓库再做任何改动：

```sh
git rev-parse --show-toplevel
git status --short --branch
git branch --show-current
git log -1 --oneline
git remote -v
git tag --list --sort=-version:refname
```

若命令因目录不是 Git 仓库而失败，如实报告。除非用户要求创建/管理仓库、或项目上下文明确需要，否则不要初始化 Git。

用以下命令检查全部 remote：

```sh
git remote
git remote get-url --all origin
git remote get-url --all gitee
```

GitHub URL 应落在 `github.com/dawn1095/<repo>` 账户命名空间；Gitee 镜像应落在 `gitee.com/dawn1095/<repo>`。HTTPS 与 SSH 两种形式均可。比较时归一化末尾 `.git` 与 URL 写法，但不要自动改写已配置的 URL。

若 `origin` 指向 Gitee 或其他主机，在经用户批准纠正 remote 角色之前，不要 push 或 pull。

## 4. 仓库状态分类

把项目归入以下状态之一：

### A. 不是 Git 仓库

若用户要求初始化/管理当前项目，执行 `git init`（仅在不存在任何分支且用户未指定其他默认分支时可用 `git init -b main`）。然后继续下述检查。

### B. Git 仓库但无提交

检测方式：

```sh
git rev-parse --verify HEAD
```

若无 `HEAD`，这是尚未初始化提交的本地仓库。执行第 5 节的首次提交流程。

### C. 本地仓库且无 remote

视为纯本地仓库。不要虚构 remote URL，也不要假设远端仓库存在。若有有意的项目文件且无提交，先执行首次提交。然后告知用户 GitHub/Gitee remote 尚未配置。若远端仓库创建在用户请求范围内，按第 6 节执行；否则先询问再创建远端仓库。

### D. GitHub remote 存在，Gitee remote 缺失

GitHub 仍是主仓库，正常执行 GitHub 操作。备份同步方面，若尚未获得授权，询问是否配置 Gitee 镜像。

### E. 两个 remote 都存在

核实两个 URL，确保它们是同一仓库名在用户两个账户下的对应仓库。若仓库名不一致，停下询问用户预期的映射。禁止向预期外的仓库 push。

### F. Gitee 存在但 GitHub 缺失

不要悄悄把 Gitee 提升为主仓库。请用户配置/创建 GitHub 主仓库，除非用户明确声明容灾场景。

## 5. 首次提交流程

当本地 Git 仓库尚无提交时：

1. 检查完整项目树，含隐藏文件。
2. 识别项目类型与生成文件。
3. 检查密钥与敏感文件：
   - `.env`、`.env.*`（明确安全的示例如 `.env.example` 除外）
   - API key、访问 Token、密码、私钥（`*.pem`、`*.key`、SSH 私钥）
   - 证书与签名材料
   - 个人机器配置、缓存、虚拟环境、构建输出、依赖目录
4. 检查 `.gitignore` 是否存在。缺失则创建保守、贴合项目类型的 `.gitignore`。不要加入会掩盖源码文件的宽泛模式。
5. 只暂存有意的源码、文档、配置模板与必要资产。优先显式路径或经仔细审查的 `git add -A`；禁止盲目暂存疑似密钥的文件。
6. 审查：
   ```sh
   git status --short
   git diff --cached --stat
   git diff --cached
   ```
7. 若仍存在密钥或无法确认的二进制/生成文件，停下询问用户。
8. 按第 10 节的提交信息规范创建首次提交。
9. 验证：
   ```sh
   git log -1 --oneline
   git status --short --branch
   ```

除非仓库创建属于用户请求内容或用户明确批准，否则不要自动创建 GitHub 或 Gitee 仓库。

## 6. 远端仓库创建与配置

当用户要求创建远端仓库、或明确授权时：

1. 从本地项目目录或既有项目元数据确定仓库名。有歧义则询问。
2. 检查 `dawn1095` 名下是否已存在同名 GitHub 仓库。已存在则原样使用；禁止当作新仓库。
3. 检查 `dawn1095` 名下是否已存在同名 Gitee 仓库。已存在则原样使用；禁止重建或覆盖。
4. 优先使用可用的已认证官方 CLI/API 集成：
   - GitHub：优先 `gh` CLI（`gh auth status`、`gh repo view`、`gh repo create`）。
   - Gitee：使用可用的已认证 Gitee CLI/API 集成。不要假设 GitHub CLI 能创建 Gitee 仓库。
5. 两个仓库一律默认创建为私有；仅当用户对该仓库明确要求公开时才用公开可见性。禁止在命令参数、日志或输出中暴露凭据。
6. 配置：
   ```sh
   git remote add origin <GitHub-URL>
   git remote add gitee <Gitee-URL>
   ```
   若 remote 已存在但 URL 错误，未经批准不得覆盖。
7. 核实两个 remote 及其仓库身份。
8. 若本地仓库尚无提交，先完成第 5 节的首次提交流程再推送。
9. 先把当前分支推送到 GitHub，再把同一分支推送到 Gitee：
   ```sh
   git push -u origin <branch>
   git push gitee <branch>
   ```
10. 分别报告两个平台的结果。

若所需的认证集成不可用，准确说明缺什么并给出下一步命令或 URL。禁止虚构仓库创建成功。

## 7. 日常开发流程

### 拉取 / 更新

GitHub 是唯一常规事实来源：

```sh
git fetch origin --prune
git pull --ff-only origin <branch>
```

使用实际当前分支。优先 fast-forward-only 拉取，避免产生意外的 merge 提交。若本地与远端历史分歧，停下并说明分歧；不要自动 rebase 或 merge。

常规开发中禁止从 `gitee` fetch 或 pull。

### 提交

提交前：

```sh
git status --short
git diff
git diff --cached
```

只暂存预期改动。用户未要求提交时，不要仅因存在改动就提交。用户要求提交时，按第 10 节的 Conventional Commits 规范执行。

### 推送

常规推送：

1. 确认当前分支与工作区状态。
2. 确认 `origin` 是 `dawn1095` 名下的 GitHub 仓库。
3. 推送 GitHub：
   ```sh
   git push -u origin <branch>
   ```
4. 把同一分支作为备份镜像推送到 Gitee：
   ```sh
   git push gitee <branch>
   ```
5. 用户的常规推送请求意味着**推送两个平台**，顺序：先 GitHub、后 Gitee。用户明确要求单平台推送时，按更窄的范围执行。
6. GitHub 推送必须先完成。若失败，不得把 Gitee 推送当作已完成操作继续。
7. 若 GitHub 成功而 Gitee 失败，报告：**GitHub 已更新；Gitee 备份未完成**。保留错误信息并给出重试命令。不得暗示两平台已同步。

### 分支

- 从当前 GitHub 跟踪分支创建本地 feature 分支。
- 用户要求时把 feature 分支推送到 GitHub。
- 仅在镜像备份或明确请求时把分支推送到 Gitee。
- 不自动删除远端分支。
- 未经明确批准不更改默认分支。

## 8. 镜像同步

常规运行下，Gitee 是只推（push-only）的容灾镜像。

每次常规推送都先更新 GitHub、再更新 Gitee，除非用户明确把操作限定在单一平台。

重试或单做某分支的 Gitee 备份：

```sh
git push gitee <branch>
```

备份所有有镜像意图的本地分支：

```sh
git push gitee --all
```

仅当用户要求全量分支备份时才用 `--all`；否则推送指定分支。

备份 tag：

```sh
git push gitee --tags
```

仅在用户要求 tag 备份或 Release 流程需要时用 `--tags`。默认禁止 `git push --mirror`：它会删除或覆盖远端 ref，对常规备份而言破坏性过强。

常规操作中禁止 `git pull gitee`、`git fetch gitee`，也禁止把 Gitee ref 合并进本地分支。若 GitHub 不可用且用户明确声明容灾，先说明恢复影响并在切换事实来源前取得确认。

## 9. Tag 与 Release

Release 是托管平台上的发布物；Git tag 是仓库引用。保持 tag 与 Release 元数据在 GitHub 与 Gitee 之间一致。

### 发布前

1. 确认用户要求的版本/tag 与目标分支。
2. 检查工作区状态。除非用户明确要求，不包含未提交改动。
3. 检查 tag 是否已存在于本地与 GitHub/Gitee。
4. 检查待发布范围：
   ```sh
   git log <previous-tag>..HEAD --oneline
   ```
5. 基于实际改动起草简明 release notes。不虚构功能、不声称未验证的测试。
6. 替换既有 tag 或 Release 之前先询问。

### 创建与发布

1. 若 tag 不存在，创建附注 tag：
   ```sh
   git tag -a <tag> -m "<tag>"
   ```
2. 先把 tag 推到 GitHub：
   ```sh
   git push origin <tag>
   ```
3. 已认证时用 `gh release create` 发布 GitHub Release：
   ```sh
   gh release create <tag> --title "<release title>" --notes-file <notes-file>
   ```
   使用用户要求的标题与 notes；否则从已验证的改动推导。
4. 把同一 tag 推到 Gitee：
   ```sh
   git push gitee <tag>
   ```
5. 用可用的已认证 Gitee 集成/API 发布对应 Gitee Release。若无 Gitee 发布动作可用，不得声称已发布。
6. 若附带二进制/资产，核实同一批预期文件与版本上传到两个平台。不上传密钥、调试符号或无关构建产物。
7. 分别报告 GitHub tag、GitHub Release、Gitee tag、Gitee Release 状态。

不要假设 GitHub Release 会自动创建 Gitee Release。不要假设推送 tag 会在任一平台创建 Release。

### 既有 tag

- 未经明确批准，绝不移动或覆盖已发布的 tag。
- tag 存在于本地但远端没有时，推送前核实其 commit。
- 同一 tag 在 GitHub 与 Gitee 指向不同 commit 时，停下并报告不一致。
- 不把删除重建 tag 当作便利手段。

## 10. 提交信息规范

使用 Conventional Commits：

```text
<type>(<scope>): <简短描述>
```

允许的 type：

- `feat`：新功能
- `fix`：缺陷修复
- `docs`：文档
- `style`：格式或纯样式改动
- `refactor`：不改变行为的代码重构
- `perf`：性能优化
- `test`：测试
- `build`：构建系统或依赖
- `ci`：CI 配置
- `chore`：维护

规则：

- 主题行用简体中文，除非项目惯例明确使用英文。
- 首行尽量不超过 72 字符。
- 用简洁祈使句描述实际改动。
- 正文仅在能实质说明动机、行为、兼容性或测试结果时添加。
- 未实际运行并通过测试，绝不声称测试通过。
- 不加 emoji 或装饰性前缀。

示例：

```text
fix(can): 修复报文解析时的边界检查
```

## 11. 冲突与失败处理

出现以下情况时，先停下说明，再采取纠正动作：

- GitHub 与 Gitee 的仓库名或 URL 不匹配。
- remote URL 指向预期外的账户或主机。
- 分支与 GitHub 分歧。
- push 因远端历史变化被拒绝。
- 同一 tag 指向不同 commit。
- 认证缺失或过期。
- 某命令会覆盖历史或删除远端数据。
- 某文件可能含密钥或敏感信息。
- Release 资产在两平台之间不一致。

绝不通过 force-push 解决被拒绝的 push。先从 GitHub fetch，检查提交图与 diff，再提出安全的解决方案。

## 12. 跨平台命令执行

支持 macOS、Linux、Windows PowerShell 7 与常见 POSIX shell。

- 优先使用跨平台可用的 Git 命令。
- PowerShell 可能是活动 shell 时，避免 Bash 专有语法。
- 含空格的路径加引号。
- 不假设 Windows 上存在 `sed`、`awk`、`grep`、`rm` 或 shell 专有的环境变量语法。
- 使用工具前先检测是否已安装：
  - `git`
  - `gh`（GitHub 用）
  - 任一已认证的 Gitee CLI/API 集成
- 绝不打印访问 Token 或凭据。
- 使用凭据管理器或既有 CLI 认证；不把 Token 嵌入 remote URL。

## 13. 完成报告

每次操作后，只报告已验证的结果：

- 本地仓库路径与当前分支。
- GitHub remote URL 与结果。
- Gitee remote URL 与结果（如相关）。
- commit hash 与提交信息（如创建了提交）。
- tag 与 Release 状态（如相关）。
- 任何分歧、失败操作或不完整备份。
- 被阻塞时用户需执行的准确下一步。

使用明确的状态措辞：

- `GitHub：成功`
- `Gitee：成功`
- `Gitee：备份未完成`
- `Release：GitHub 已发布 / Gitee 未发布`
- `未执行：等待用户确认`

绝不仅凭"命令已发出"就报告操作成功；必须核实产生的 ref、Release 页面或命令响应。
