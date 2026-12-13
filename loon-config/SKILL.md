---
name: loon-config
description: >
  编写、调试和优化 Loon（iOS/tvOS/macOS 网络工具）配置文件；macOS 客户端（**Loon4Mac** / Loon for Mac）的 TUN、DNS、双 TUN 冲突排障见 `references/loon4mac-macos.md`。当用户提到 Loon、loon 配置、INI 格式代理规则、分流策略、MitM、复写（Rewrite）、脚本（Script）、插件（Plugin）、节点筛选（Remote Filter）、策略组（Proxy Group）、DNS 配置、Scheme、或 iOS/tvOS/macOS 代理相关问题时触发。也包括排障类诉求：网络慢、不稳定、卡顿、某些节点不通/失效、自动切换、节点测速、订阅节点杂乱等。即使用户没有明确说"Loon"，只要涉及 iOS 代理配置或 Loon 格式文件，也应使用此技能。
---

# Loon 配置技能

Loon 是 iOS/tvOS/macOS 上的网络工具，支持基于域名、IP、URL、SSID 规则进行分流，强大的策略组组合满足任何网络分流需求，并可抓取、保存、修改 HTTP/HTTPS 流量。

**官方文档**：https://nsloon.app/docs/intro
**文档源码**：https://github.com/Loon0x00/Loon0x00.github.io
本技能内容基于 2026-12 官方文档（Loon 3.5.4 / Build 1017+）整理。

## 版本要点（决定语法选择）

- **Rewrite**：Loon 3.5.1 (978) 起支持新版语法；旧语法仅用于维护旧配置，不再扩展。
- **Script**：Loon 3.5.1 (983) 起支持新版语法；旧语法仅输入兼容，新建配置统一输出新语法。
- 新配置一律用新语法；改旧配置时可以保留旧语法（两者混用按配置顺序执行）。
- **节点传输层**：VLESS/VMess/Trojan 支持 gRPC；VLESS 另支持 XHTTP（含独立下行、XMUX、填充）与 VLESS Encryption；Hysteria 2 支持 Gecko 混淆；Tailscale 节点 3.5.4 (1016)+，Snell v4/v5 与 Mieru 3.5.4 (1017)+。
- **规则**：`DOMAIN-WILDCARD` Build 1008+；进程规则仅 macOS。
- **插件**：`#!source` 下载地址 SHA-256 校验；`[IP Rewrite]` 与 `include-tun` Build 1007+。
- 网页工具：[Rewrite 转换器](https://nsloon.app/rewrite-converter)、[Script 转换器](https://nsloon.app/script-converter)、[Rewrite 编辑器](https://nsloon.app/rewrite-builder)、[Script 编辑器](https://nsloon.app/script-builder)。

## 文档结构对照

| 主题 | 参考文件 | 官方链接 |
|-----|---------|---------|
| 节点（单节点/通用参数/订阅/筛选；传输层 gRPC/XHTTP/Tailscale） | `references/nodes.md` | https://nsloon.app/docs/Node/ |
| 规则（含 DOMAIN-WILDCARD、进程规则） | `references/rules.md` | https://nsloon.app/docs/Rule/ |
| 策略与策略组 | `references/policy.md` | https://nsloon.app/docs/Policy/ |
| 复写（新版语法，3.5.1+） | `references/rewrite.md` | https://nsloon.app/docs/Rewrite/rewrite_v2 |
| 复写（旧版语法，仅维护） | `references/rewrite_legacy.md` | https://nsloon.app/docs/Rewrite/ |
| 脚本（新版语法，3.5.1+） | `references/script.md` | https://nsloon.app/docs/Script/script_v2 |
| 脚本（旧版语法，仅维护） | `references/script_legacy.md` | https://nsloon.app/docs/Script/ |
| Script API（脚本运行时） | `references/script_api.md` | https://nsloon.app/docs/Script/script_api |
| 插件（含 [Argument]/[IP Rewrite]） | `references/plugin.md` | https://nsloon.app/docs/Plugin/ |
| DNS 与 Host 映射 | `references/dns.md` | https://nsloon.app/docs/DNS/ |
| MitM | `references/mitm.md` | https://nsloon.app/docs/MitM/ |
| 其他配置（[General]） | `references/general.md` | https://nsloon.app/docs/General/ |
| Scheme | `references/scheme.md` | https://nsloon.app/docs/Scheme/ |
| 排障（实战总结） | `references/troubleshooting.md` | 无官方文档，来自实战 |
| 排障（**Loon4Mac** / macOS 专属：TUN、DNS、双 TUN） | `references/loon4mac-macos.md` | 无官方文档，来自实战 |

## 配置文件模块结构

```ini
[General]          # 其他配置
[Proxy]            # 本地单节点
[Remote Proxy]     # 远程订阅节点
[Remote Filter]    # 节点筛选
[Host]             # DNS 映射（固定 IP / 别名 / 指定 DNS / IP 栈）
[Proxy Group]      # 策略组
[Remote Rule]      # 远程规则订阅
[Rule]             # 分流规则
[URL Rewrite]      # 复写（旧语法沿用此段名，新语法通用）
[Rewrite]          # 复写（新版语法段名）
[Remote Script]    # 远程脚本订阅
[Script]           # 脚本
[Plugin]           # 插件
[MitM]             # MitM 配置
```

插件独有模块：`[Argument]`（用户参数）、`[IP Rewrite]`（Build 1007+，仅插件）。

## 流量走向机制

```
收到请求 → 匹配规则 → 选择策略 → 确定节点
```

规则指向策略，策略决定使用的节点。复写在规则匹配前执行。

## 匹配优先级

- **规则**（Loon 3.0.3+）：目标为域名先匹配域名规则，未命中再解析 DNS 匹配 IP 规则；其他规则按配置顺序，越靠前优先级越高；来源优先级为本地规则 > 插件规则 > 订阅规则；全部未命中使用 `FINAL` 指定的策略
- **复写**：本地配置 > 插件；同侧同正则依次执行，前一条输出为后一条输入
- **脚本**：Request / Response 各自最多命中一条（按配置顺序取第一条完整命中的规则）

## 常见任务速查

### 创建基础配置
1. 配置 `[General]` 模块（skip-proxy、dns-server、ip-mode 等）
2. 添加节点或订阅（`[Proxy]` / `[Remote Proxy]`）
3. 配置节点筛选（`[Remote Filter]`）
4. 创建策略组（`[Proxy Group]`）
5. 编写分流规则（`[Rule]`）并设置 `FINAL`

### 添加新版复写 + 脚本
1. `[Rewrite]`：`request if ${url} ~= /正则/ then request.header.set("X", "1")`
2. `[Script]`：`response if ${url} ~= /正则/ then script("a.js") with requires_body=true`
3. `[MitM]`：`hostname` 填入需要解密的域名并安装证书

### 创建插件
1. 编写 `#!name`、`#!desc`、`#!type` 等注释参数
2. 声明 `[Argument]` 参数（input/select/switch + `type=` 值类型）
3. 添加 `[Rule]`、`[Rewrite]`、`[Script]` 模块，用 `${参数名}` 引用参数
4. 配置 `[MitM]`

### 排障：慢 / 不稳 / 节点不通
按顺序查，详见 `references/troubleshooting.md`：
1. 出口链路（FINAL / 规则指向的组）里是否混进了**裸节点**或节点筛选器 —— 选中死节点不会自动跳走，直接断网
2. `test-timeout` 是否小于 5（太小会让健康节点反复被判超时，组内来回漂移）
3. 测速 URL 是否用了会被 302 的 `bing.com` 或墙外的 google —— 用 `http://cp.cloudflare.com/generate_204`
4. 策略组是否三层套娃、`interval` 是否 60 秒
5. 要"自动滤除失效节点"：Loon **没有**节点黑名单，只有 `url-test`（跳过测速失败节点）和 `fallback` 的 `max-timeout`

### 排障：macOS 客户端（**Loon4Mac**）
macOS 版结构不同（NE 的 utun + `198.19.0.3` 的 Fake-IP DNS + “Loon for Mac” VPN 服务 DNS），按 `references/loon4mac-macos.md` 先做分层判定：
1. 端口代理 `-x http://127.0.0.1:7222` 通、TUN 直连 10s 超时 ⇒ **系统 DNS 被污染**，TUN 只能按 IP 代理；把 `Loon for Mac` 服务 DNS 设为 `198.19.0.3`
2. 默认超时、`curl -4` 秒通 ⇒ **IPv6 死路**，`ipv6-vif = off`
3. 全断/国内也慢 ⇒ 同机有第二个 TUN（Clash Verge / Tailscale）抢路由，只留一个

### 使用 Scheme 控制 Loon
- 开启/关闭 VPN：`loon://on`、`loon://off`
- 切换模式：`loon://flowmodel=direct|filter|proxy`
- 导入配置：`loon://import?sub=encode(url)`

## 配置质量检查清单

- 配置项是否与目标一一对应
- 是否避免一次性引入过多复杂规则（DOMAIN-KEYWORD/USER-AGENT/URL-REGEX 随数量变慢，优先用 DOMAIN/DOMAIN-SUFFIX/IP-CIDR 等）
- 是否提供可直接复制的配置片段
- 是否给出验证与回滚路径
- 是否提醒证书、隐私、性能影响

## 风险边界（给出配置时必须说明）

- 性能：规则数量与正则复杂度对匹配开销的影响；`DOMAIN-WILDCARD` 耗时受表达式复杂度影响
- 兼容性：`#!loon_version` 与客户端版本的对应关系；新版 Rewrite/Script 语法要求 Loon 3.5.1+，部分参数（如 `server-dns`、`include-tun`）有明确最低 Build 要求
- 证书与隐私：开启 `[MitM]` 会解密 HTTPS，需说明范围与撤销方式；`ca-p12` 含私钥，禁止公开分享
- 回滚：改动前保留原配置片段，并给出恢复步骤

> 输出结构遵循全局 AGENTS.md（`[原因]/[方案]/[风险]`），本技能不另行规定固定模板。
