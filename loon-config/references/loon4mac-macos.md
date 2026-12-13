# Loon4Mac（macOS 版）排障实战

> 本文只针对 **Loon4Mac**（Loon for Mac，macOS 客户端），不是 iOS/tvOS。
> macOS 版与移动端的结构差异很大：TUN 由 NetworkExtension 的 utun 承载，Loon 另起一个 DNS 代理（`198.19.0.3`）在 `198.19.0.0/16` 返回 Fake-IP，系统 DNS 则挂在名为 **“Loon for Mac”** 的 VPN 网络服务上。排障入口、状态文件、失效模式都不同。
> 本文结论来自 2026-12 一次“网络很慢 / 被墙站点打不开”的完整定位（Loon 0.5.0 Build 1023，macOS 27.3）。

---

## 0. 30 秒判定：问题出在哪一层

同时跑三条命令，先分层，再进对应章节：

```bash
# A. 走 Loon 的 HTTP 端口（局域网代理端口，默认 7222）
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 8 -x http://127.0.0.1:7222 https://www.google.com/generate_204
# B. 走 TUN（系统默认路由）
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 8 https://www.google.com/generate_204
# C. 走 TUN + 强制 IPv4
curl -4 -s -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 8 https://www.google.com/generate_204
```

| A 端口代理 | B TUN | C TUN+v4 | 结论 |
|---|---|---|---|
| 通 | 通 | 通 | 链路正常，慢在节点/带宽 |
| 通 | 000 / 10s | 通 | **IPv6 死路** → §2 |
| 通 | 部分站 10s、部分站正常 | 同左 | **DNS 被污染，TUN 只能按 IP 代理** → §3 |
| 通 | 全 000，国内站也慢 | 同左 | **TUN 没接管或被别的 TUN 抢路由** → §4 |

关键判据：**端口代理通、TUN 不通** ⇒ 不是节点/规则/订阅的问题，是 TUN 拿到的请求信息丢了域名。端口代理走 HTTP CONNECT，自带主机名；TUN 只有 IP，域名只能靠 DNS 映射或 SNI 嗅探。

---

## 1. Loon4Mac 文件与状态地图

| 路径（`/Library/Application Support/com.loon.Loon/` 下） | 作用 |
|---|---|
| `config/Loon4Mac.conf` | 用户配置主文件（fmz200 等模板通常就叫这个名字） |
| `config/.tunnelConf/default.lcf` | Loon 重载时生成的激活副本；改完主配置要核对这里是否同步 |
| `tunnelLog/YYYY-MM-DD HH:MM:SS.log` | 隧道日志（每次启动一个文件，追加写） |
| `Cache/L_Preference/Config_Preference` | plist 偏好：`kLoonProxyModeKey`、`kSaveSessionKey`、`kLogLevelKey`、`kEnableMitmKey`… |
| `record/loon_node.db` | `policyGroups`（策略组成员）、`remoteProxyResources`、`remoteProxys` |
| `record/loon_db.db` | **编译后的规则库**：`domainSearch(searchKey, policyName)`，可直接查某域名最终命中哪条策略 |
| `record/loon_record.db` | `fakeIpPool`（域名↔Fake-IP）、`dnsCaches`、`sessionRecords`（仅 `kSaveSessionKey=true` 时写入） |
| `Gateway/gatewayconf.json`、`dhcpconf.json` | **局域网网关/DHCP 服务**开关（`startWithNE`），**不是 TUN 开关** |

常开/关闭与重载：

```bash
scutil --nc list | grep -i loon                       # 看 NE 是否 Connected
scutil --nc stop "Loon for Mac"; scutil --nc start "Loon for Mac"   # 只重连 NE
osascript -e 'quit app "Loon"'; open -a Loon          # 整体重启（会重读配置）
```

> 误区：把 `gatewayconf.json` 的 `startWithNE` 改成 `true` 并不会修好 TUN，只会让 DHCP 服务报
> `enabled-requires-explicit-valid-network-fields`、VMNET 报 `gateway-auto-interface-unavailable`。
> 这两个 JSON 是给“允许 Wi-Fi 网络下其它设备访问”的 LAN 网关用的，不是本机 TUN。TUN 由 NE provider 创建，`utunX` 上有 `198.19.0.1/24` 就说明它在工作。

---

## 2. 症状：网页转圈好几秒（IPv6 死路）

**机理**：`ipv6-vif` 生效值为 `always`，而当前网络没有可用 IPv6（日志 `RUNTIME_STATUS … ipv6=unavailable`）。每个新连接先做 AAAA 解析并尝试 IPv6，等超时才回落 IPv4 —— 主观感受就是“点开网页要等好几秒”。

**证据**：

```bash
curl -4 -s -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 10 https://twitter.com/   # 0.5s 通
curl    -s -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 10 https://twitter.com/   # 10s 超时
```

**修复**：

```ini
[General]
ipv6-vif = off
```

**坑**：

- `ipv6-vif = auto` 是 Surge 写法，Loon Mac 会把它规范化成 `always`（配置文件被 Loon 改写，`auto` 消失）。
- `ip-mode` 是官方键（3.2.3 (754)+，取值 `v4-only/dual/prefer-v4/prefer-v6/v6-only`）；旧键 `ipv6 = true|false` 已被官方弃用。关 IPv6 用 `ipv6-vif = off` 即可，不必动 `ip-mode`。
- `ipv6-vif = off` 实测被 Loon 接受且在重启后保留。

**验证**：不带 `-4` 的 `curl` 应 < 1s；`ifconfig` 里 Loon 的 utun 仍正常。

---

## 3. 症状：被墙站点 10s 超时，端口代理 0.5s 就通（DNS 污染 → 按 IP 代理）

**这是 Loon4Mac 上最容易踩、也最难找的一个**：规则全是域名规则、订阅节点也健康，但 TUN 下 x.com / twitter.com / instagram.com 全部 10s 超时，而 `-x http://127.0.0.1:7222` 同一个站 0.5s 返回 301。

**机理链**：

1. 系统 DNS 的 resolver #1 是 **“Loon for Mac”** 这个 VPN 网络服务，而它的 DNS 被设成了运营商 DNS `114.114.114.114`。
2. 运营商 DNS 对被墙域名返回**投毒 IP**（GFW 伪造应答）。
3. App 拿到投毒 IP → 连接进入 TUN → Loon 只有 IP、没有域名（Fake-IP 映射不成立）。
4. 节点按 IP 去连，连的是投毒地址 → SYN 无响应 → 10s 超时。
5. 端口代理路径 curl 自己发了 `CONNECT host:443`，Loon 有域名 → 节点端远程解析 → 正常。

**证据链（照抄可复现）**：

```bash
networksetup -getdnsservers "Loon for Mac"     # 114.114.114.114  ← 问题在此
scutil --dns | head -6                         # resolver #1 就是它
dig +short twitter.com @114.114.114.114        # 投毒的真实 IP
dig +short twitter.com @198.19.0.3             # Loon DNS 返回另一个值（198.19.x 的 Fake-IP）
curl -sv --max-time 5 https://twitter.com/ 2>&1 | grep -E 'resolved|IPv4|Trying'
```

判读技巧：工具输出里同一 IP 的掩码 token 是稳定的，所以「`dig @114` 的 token ≠ `dig @198.19.0.3` 的 token」就证明系统解析被污染、Loon 的 Fake-IP 没被用上。

**修复**：

```bash
# Loon 自己的 DNS（Fake-IP 服务），Loon 在跑时才是活的
networksetup -setdnsservers "Loon for Mac" 198.19.0.3
# Loon 关闭时的兜底，避免 DNS 全挂
networksetup -setdnsservers "Wi-Fi" 223.5.5.5 119.29.29.29
```

**验证**：

```bash
scutil --dns | sed -n '1,6p'        # resolver #1 必须是 198.19.0.3
for u in https://twitter.com/ https://x.com/ https://www.instagram.com/ https://www.google.com/generate_204; do
  curl -s -o /dev/null -w "%{http_code} %{time_total}s $u\n" --max-time 10 "$u"
done                                 # 0.5–1.7s，全部非 000
osascript -e 'quit app "Loon"'; sleep 3; open -a Loon; sleep 9   # 重启后仍需保持
```

本次实测：修复前 twitter/x.com/instagram 全部 `000 10s`，修复后 `301/200/200`，0.54–1.7s；重启 Loon 后设置保持。

> 判定口诀：**Loon4Mac 的正确形态是「系统 DNS = Loon 自带 DNS（198.19.0.3）」**。它返回 `198.19.0.0/16` 的 Fake-IP 并保留域名映射，域名规则和远程解析才能成立。系统 DNS 指向任何运营商/公共 DNS 时，被墙域名必然退化成“按 IP 代理”。

---

## 4. 症状：整段不通 / 双 TUN 抢路由

macOS 上很容易同时开着多个 TUN 代理与组网工具：

```bash
netstat -rn -f inet | grep -E 'default|198\.18|100\.64'
ps ax -o pid,command | grep -iE 'clash|mihomo|verge|tailscale|Loon'
ifconfig | grep -E '^utun|inet 19[0-9]'
```

识别特征：

| 进程/路由 | 特征 |
|---|---|
| Clash Verge（`verge-mihomo`） | utun 上装 `0.0.0.0/1`、`128.0.0.0/1` 等拆分路由，网关 `198.18.0.1`，Fake-IP 段 `198.18.0.0/16` |
| Tailscale | `default link#N utunX` + `100.64.0.0/10` + `100.100.100.100/32` |
| Loon4Mac | utun 上 `198.19.0.1/24`，DNS `198.19.0.3`，Fake-IP 段 `198.19.0.0/16` |

处理原则：**同机只留一个 TUN**。

```bash
osascript -e 'quit app "Clash Verge"'      # 退掉 Clash
tailscale down                             # 退掉 Tailscale 的默认路由（恢复用 tailscale up）
```

配置侧防御（不解决冲突本身，但避免把别人的段抢进 TUN）：

```ini
skip-proxy = 192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,100.64.0.0/10,localhost,*.local
bypass-tun = 10.0.0.0/8,100.64.0.0/10,127.0.0.0/8,169.254.0.0/16,172.16.0.0/12,192.168.0.0/16,…
```

- `100.64.0.0/10` 是 Tailscale 的 CGNAT 段，Tailscale 在跑就必须排除。
- 若确认 Clash Verge 长驻（常见于“两个都想开”），再加 `198.18.0.0/16`；否则不必。

---

## 5. 配置项里的无效项与常见误配（Loon4Mac 视角）

| 配置 | 结论 |
|---|---|
| `hijack-dns = */:53` | 官方文档里没有这个键（来自其他工具），实测被静默忽略。DNS 归属靠系统服务 DNS 指向 `198.19.0.3` |
| `dns-server = system,…` | `system` 会把问题引回系统解析器；多 DNS 并存时污染更容易生效。境内直接用 `223.5.5.5,119.29.29.29` |
| `dns-server = …,8.8.8.8` | 境内 UDP 53 到 8.8.8.8 常年超时，只在其他服务器全挂时拖慢回退，不提供收益 |
| `sni-sniffing` | 保持 `true`。Fake-IP 模式下域名由 DNS 映射提供，调试中关闭它并不能修复死链 |
| `test-timeout = 5` | 保持；压小会让健康节点被误判超时，表现为“忽快忽慢” |
| `udp-fallback-mode = REJECT` + 节点 `block-quic=true` | 正常组合：封 QUIC 迫使回退 TCP，一般不作为“慢”的主因 |

日志里反复出现 `TLS read data error: … decryption failed or bad record mac` 时，**不要**据此去改 MITM/SNI——本次它在死链场景下大量出现，但根因是 §3 的 DNS 污染，改 `sni-sniffing` 无效。

---

## 6. 别把模板里的“怪 token”当垃圾删掉

fmz200 / 黑矩阵等模板里会出现看起来像占位符的条目：

```ini
bypass-tun = …,<上游的某公网段>/24,…
[Host]
mtalk.google.com = <上游写死的真实 IP>
```

它们是**真实的 IP / CIDR**，只是被某些输出管道（日志、终端回显）掩码成比较怪的 token。判断方法：与上游原文逐字 diff，磁盘上的文件才是真相；只凭回显删除会破坏模板语义。

---

## 7. 基线配置（[General] 片段）

一次干净的 Loon4Mac 起步值：

```ini
[General]
ipv6-vif = off
dns-reject-mode = LoopbackIP
domain-reject-mode = DNS
udp-fallback-mode = REJECT
sni-sniffing = true
disconnect-on-policy-change = false
skip-proxy = 192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,100.64.0.0/10,localhost,*.local
bypass-tun = 10.0.0.0/8,100.64.0.0/10,127.0.0.0/8,169.254.0.0/16,172.16.0.0/12,192.168.0.0/16,224.0.0.0/4,255.255.255.255/32
dns-server = 223.5.5.5,119.29.29.29
interface-mode = auto
proxy-test-url = http://www.google.com/generate_204
internet-test-url = http://connectivitycheck.platform.hicloud.com/generate_204
test-timeout = 5
```

---

## 8. 收尾检查清单

1. `scutil --dns` 的 resolver #1 = `198.19.0.3`（Loon 在跑）。
2. `netstat -rn -f inet | grep default` 只有一个 TUN 默认路由（或没有，纯端口模式）。
3. `curl` 不带 `-4` 时 Google/YouTube < 2s，`000` 只允许出现在确实被服务端拒绝的站点。
4. `curl -x http://127.0.0.1:7222` 与直连耗时接近（差距 > 3 倍说明 TUN 拿不到域名）。
5. 重启 Loon（`quit` + `open -a`）后 1–4 仍成立。
6. 临时改动（调试规则、`kSaveSessionKey`、`kLogLevelKey`）已恢复，网关 JSON 未被误改。
