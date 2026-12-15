# 仓库工作流速查

## Remote 映射

| Remote | 主机 | 角色 |
|---|---|---|
| `origin` | `github.com/dawn1095/<repo>` | 主仓库；常规 fetch/pull/push/Release |
| `gitee` | `gitee.com/dawn1095/<repo>` | 备份；仅 push 与 Release 发布 |

## 常用命令

```sh
# 检查
git status --short --branch
git remote -v
git branch --show-current

# 常规更新：仅 GitHub
git fetch origin --prune
git pull --ff-only origin <branch>

# 常规推送
git push -u origin <branch>

# 镜像备份
git push gitee <branch>
git push gitee --tags

# 查看 tag 历史
git tag --list --sort=-version:refname
git log <previous-tag>..HEAD --oneline
```

常规备份禁止 `git push --mirror`。未经明确授权的容灾操作，不得从 Gitee fetch/pull。

## 镜像审计（账户级扫描）

```sh
# GitHub 仓库清单
gh repo list dawn1095 --limit 100 --json name,visibility,isArchived

# Gitee 仓库清单：已认证 Gitee API v5 GET /user/repos（分页）

# 本地 remote 映射（逐项目）
git remote -v

# 关联对的分支/tag 同步比对
git ls-remote <github-url>
git ls-remote <gitee-url>
```

扫描只读；修复（补建 Gitee 仓库、添加 `gitee` remote、推送缺失 ref）仅在明确请求时执行。新建仓库在两个平台一律默认私有，仅用户明确要求时才公开。已存在同名仓库原样链接，禁止重建。分歧的分支/tag 只报告，禁止覆盖。
