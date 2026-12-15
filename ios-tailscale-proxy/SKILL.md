---
name: ios-tailscale-proxy
description: >-
  在 iPhone/iPad 上用 Loon、Surge、Stash 等代理软件的「内置 Tailscale」接入 Tailnet，从而不安装
  独立 Tailscale App 也能从外网（数据网络）访问家里/办公室的设备与内网服务：Rex 终端、NAS、
  SSH、内网站点等。当用户需要"用代理软件内置的 Tailscale 连接"、"不装 Tailscale App 访问
  tailnet"、"iOS 同时用代理和 Tailscale"、"Rex 远程访问 / 外网连 Rex"、把 Tailscale 接入
  Loon/Surge/Stash、配置 Tailscale auth-key / MagicDNS / DERP、排查 iOS 单 VPN 槽位冲突或
  bypass-tun 排除 100.64.0.0/10 导致连接失败时使用。涵盖：通用前提（auth-key 生成、同账号、
  非 tagged key、控制面直连）、Loon / Surge / Stash 三套配置语法与版本要求、服务端 Rex tsnet
  与 Mac 端 Clash Verge 放行、关键坑位、验证命令与排障清单。
---

# iOS 代理软件内置 Tailscale 接入（外网访问 Rex / 内网）

## 适用与边界

**适用**：

- iPhone/iPad 用 Loon（3.5.4 / Build 1016+）、Surge（6.8+）、Stash（iOS 3.4+，3.6+ 自动 MagicDNS 路由）内置 Tailscale，加入已有 Tailnet。
- 目标设备已在 Tailnet 中（如 Rex 服务自带的 tsnet 节点、NAS、树莓派、Linux 主机），需要从外网访问。
- 代理翻墙与 Tailnet 组网在**同一条 VPN 隧道**内共存，避免 iOS 单 VPN 槽位来回切换。

**不适用**：

- 目标设备不在 Tailnet、也不想用 Tailscale → 改用 StashLink、frp、ZeroTier、Tailscale Funnel 等。
- 需要 Tailscale 完整生态（子网路由管理、ACL 精细编排、多 exit node）且不愿在代理软件里维护 → 仍装独立 Tailscale App。
- Android 端 FlClash / Mihomo 的 `type: tailscale` 出站、Surge Mac 的 `[Tailscale]` 段语法与本技能同构，但触发词为 Android 时另见对应软件文档。

## 背景原理（为什么这样配）

1. **iOS 单 VPN 槽位**：系统同一时刻只允许一个 NEPacketTunnel 生效。代理软件常驻时，独立 Tailscale App 无法同时在线——这是"外网连不上、家里能连"的首要成因。
2. **内置 Tailscale = 一个代理出站**：代理软件在引擎内跑一个完整 Tailscale 节点，以出站（proxy/outbound）形式参与分流，与普通节点平级。
3. **数据面与控制面分离**：
   - 数据面 `100.64.0.0/10`（Tailnet CGNAT 网段）与 `*.ts.net`（MagicDNS 域名）走内置 Tailscale 节点。
   - 控制面 `controlplane.tailscale.com`、`derp*.tailscale.com` 等必须 **DIRECT**，否则内置节点连控制服务器会递归进自己的出站，反复掉线。
4. **Rex 场景**：Rex 服务端自带 tsnet 节点（如 `macbookair-rex`，URL `https://macbookair-rex.tailc2841d.ts.net`，监听 443）。Rex App 里仍填该域名；代理软件内置节点把流量转发给它。TLS 证书按域名签发，**必须用域名访问**，用 100.x IP 访问会证书不匹配。

## 通用前提（三个软件一致）

1. 生成 auth key：`https://login.tailscale.com/admin/settings/keys`。
2. **同账号**：与目标 Tailnet 使用同一 Tailscale 账号登录。
3. **非 tagged key**：Rex 服务端 `allow_tailnet_members=false` 只认节点 owner；带 `tag:` 的 key 其 owner 变为 tag，会被拒。若目标服务端开启 `--tailnet-allow-identified` 则另当别论。
4. **Disable key expiry**：后台 Machines → 该内置节点 → Disable key expiry（否则 180 天后静默失效）。
5. 内置节点 `hostname` 取唯一名（如 `loon-rex` / `surge-rex` / `stash-rex`），它会在 tailnet 里出现为一台新设备。
6. Rex App 内仍填 `https://<host>.tail<xxxx>.ts.net`（服务端 `rex server status --json | jq '.tailscale.dns_name'` 可查）。

## 各软件配置

### Loon（3.5.4 / Build 1016+）

```ini
[Proxy]
Rex-TS = tailscale,auth-key="tskey-auth-xxxxxxxx",hostname=loon-rex
```

- 省略 `auth-key`：首次启用后点节点页「登录」，或 VPN 已连时依系统通知走浏览器授权（需允许 Loon 通知）。
- `magic-dns=true`（默认）自动把 MagicDNS 域名与 tailnet 设备地址路由到该节点，**无需写规则**。
- `accept-routes=true`、`accept-dns=true` 默认；完整参数（`control-url`、`exit-node`、`advertise-routes`、`mtu`、`udp` 等）见官方 Node 文档 Tailscale 节。

### Stash（iOS 3.4+；3.6+ 自动 MagicDNS）

```yaml
proxies:
  - name: ts-rex
    type: tailscale
    auth-key: tskey-auth-xxxxxxxx
```

- iOS/tvOS 3.6+、macOS 4.3+ 自动把当前 Tailnet 的 MagicDNS 后缀与设备地址路由到该节点，**零规则、零 DNS 改动**。
- 不填 `auth-key` 可在应用内交互登录；自建控制面（Headscale）加 `control-url`。

### Surge（6.8+）

```ini
[Tailscale personal]
auth-key = tskey-auth-xxxxxxxx
hostname = surge-rex

[Proxy]
🛰️ Tailnet = tailscale, section-name=personal, test-timeout=8

[Rule]
# 控制面直连，避免递归
DOMAIN-SUFFIX,tailscale.com,DIRECT
DOMAIN-SUFFIX,tailscale.io,DIRECT
DOMAIN-SUFFIX,ipn.dev,DIRECT
# 数据面走内置 Tailnet，务必放在 LAN / GEOIP / FINAL 之前
DOMAIN-SUFFIX,tailc2841d.ts.net,"🛰️ Tailnet"
IP-CIDR,100.64.0.0/10,"🛰️ Tailnet",no-resolve
IP-CIDR6,fd7a:115c:a1e0::/48,"🛰️ Tailnet",no-resolve
```

- `section-name=personal` 必须与 `[Tailscale personal]` 段名一致。
- Surge **不自动**加数据面路由，三条数据面规则必须手写且放最前；`tailc2841d.ts.net` 换成实际 tailnet 后缀，`fd7a:115c:a1e0::/48` 为 Tailscale 默认 IPv6 ULA 前缀。

## 服务端就绪（Mac 侧）

### Rex 服务端 tsnet

```sh
rex server tailscale on                    # 运行时开启 tailnet 服务
rex server tailscale pair                  # 出二维码；只含地址、不含凭据
rex server status --json | jq '.tailscale' # 查 state / dns_name / https.url
```

- **固化（关键）**：若服务启动参数不含 `--tailscale`（`rex server status --json` 的 launchd 参数可见），`tailscale on` 只活到服务停止，重启后外网访问静默失效。固化：

  ```sh
  rex server stop && rex server start --tailscale
  ```

  会中断现有会话、运行中进程退出；`--restore` 默认恢复会话壳。
- `allow_tailnet_members=false` 默认只认同账号 owner，跨账号或 tagged key 会被拒。

### Clash Verge 放行 Rex/Tailscale 直连

Mac 上若跑 Clash Verge TUN，会把 Rex 的 tsnet 流量一并代理，导致 DERP 选区漂移到代理出口（如 sin），形成跨区中继、直连失败。在**全局扩展脚本** `profiles/Script.js` 的 `main(config)` 里把规则插到最前（对所有订阅生效、订阅更新不丢）：

```js
const rexRules = [
  "PROCESS-NAME,rex,DIRECT",
  "PROCESS-NAME,Rex,DIRECT",
  "DOMAIN-SUFFIX,tailscale.com,DIRECT",
  "DOMAIN-SUFFIX,ts.net,DIRECT",
  "IP-CIDR,100.64.0.0/10,DIRECT,no-resolve",
  "DST-PORT,41641,DIRECT"
];
config.rules = rexRules.concat(/* 原规则数组 */, config.rules);
```

- v1.7+ 全局扩展配置（Merge）已不支持 `prepend-rules`，必须用**全局扩展脚本**。
- 改完重启 Clash Verge GUI 触发重新生成：内核是独立 root 服务，重启 GUI 不中断网络。验证 `clash-verge.yaml` 的 `rules:` 后第 1 条即 `PROCESS-NAME,rex,DIRECT`。

## 关键坑位

| 坑 | 现象 | 处置 |
|---|---|---|
| `bypass-tun` / `skip-proxy` 含 `100.64.0.0/10` 或 `*.ts.net` | 数据面绕过内置 Tailscale，直连物理网必然失败 | 从排除清单移除这两项（用内置 Tailscale 后不再需要排除） |
| 控制面被内置节点代理 | 内置 Tailscale 反复登录失败 / 掉线 | `tailscale.com`、`tailscale.io` 等控制面域名 DIRECT |
| 使用 tagged auth key | 服务端 `allow_tailnet_members=false` 拒绝 | 改用非 tag key |
| 用 `100.x.x.x` IP 访问 Rex | TLS 证书不匹配 | 一律用 `*.ts.net` 域名 |
| key 180 天过期 | 某天起突然连不上 | 后台 Disable key expiry |
| Surge 数据面规则放在 GEOIP/FINAL 之后 | 数据面被代理走，无法到达 tailnet | 三条数据面规则放最前 |
| Mac Clash 代理 tsnet 流量 | DERP 选区漂移、无直连、跨区高延迟 | `PROCESS-NAME,rex,DIRECT` 等直连规则 |

## 验证

```sh
# 手机端（代理 VPN 已连、内置 Tailscale 节点在线）
# Safari 打开 https://<host>.tail<xxxx>.ts.net → 404 页面即链路通（Rex 对 / 返回 404 是正常）

# Mac 端
rex client ls --json | jq '.clients[].info'          # 出现手机客户端
tailscale ping <手机内置节点名>                        # direct 还是 via DERP(xxx)
tailscale status --json | jq '.Peer[] | select(.HostName=="<节点>") | .Relay'  # 观察 DERP home
```

## 排障

1. **完全连不上**：先确认代理软件 VPN 已连、内置 Tailscale 节点已上线（Tailscale 后台 Machines 显示该 hostname）。再查 `bypass-tun`/`skip-proxy` 是否排除了 `100.64.0.0/10`。
2. **能连但极慢/断**：`tailscale ping` 显示 `via DERP(xxx)` 且秒级延迟 = 仅中继、无直连。检查两端是否都放行直连（Mac 侧 PROCESS-NAME 直连、手机侧控制面 DIRECT），以及手机运营商对 DERP 的连通性。
3. **节点反复掉线**：控制面域名被代理（递归），补 DIRECT 规则。
4. **服务重启后连不上**：Rex 服务未带 `--tailscale` 启动，重新 `rex server start --tailscale` 固化。
