# 其他配置（[General]）

官方文档：https://nsloon.app/docs/General/

## 流量绕过

### bypass-tun
让指定 IP 段或域名绕过 Loon 的 TUN，由系统直接处理。
```ini
bypass-tun = 192.168.0.0/16,localhost,*.local
```

### include-tun（Build 1007+）
与 `bypass-tun` 相反：让指定 IPv4 网段进入 Loon 的 TUN。支持主配置和插件。
```ini
include-tun = 10.7.0.1/32,10.8.0.0/24
```
- 必须是带明确前缀长度的 IPv4 CIDR；不接受域名、裸 IP、IPv6，不支持参数绑定
- 网络地址会规范化（`10.8.0.9/24` 按 `10.8.0.0/24` 处理）；在原有包含路由上追加
- 只控制是否进入 TUN；需要本机回环时还需在插件中声明 `[IP Rewrite]`（见 `plugin.md`）

### include-tun 与 bypass-tun 冲突
网络地址和掩码完全相同时 `include-tun` 优先；掩码不同时范围更小的路由优先。与配置来自主配置还是插件无关。

| include-tun | bypass-tun | 访问 10.7.0.1 的结果 |
|---|---|---|
| `10.7.0.1/32` | `10.7.0.1/32` | 进入 TUN |
| `10.7.0.1/32` | `10.0.0.0/8` | 进入 TUN（`/32` 更具体） |
| `10.7.0.0/24` | `10.7.0.1/32` | 绕过 TUN（bypass 的 `/32` 更具体） |

### skip-proxy
让指定 IP 段或域名绕过 HTTP Proxy。
```ini
skip-proxy = 192.168.0.0/16
```

## DNS

```ini
dns-server = system,1.1.1.1                               # 普通 UDP DNS；system 表示系统 DNS
doh-server = https://doh.dns.apple.com/dns-query          # DoH
doq-server = quic://example.com,quic://example2.com       # DoQ，默认端口 784
doh3-server = h3://223.6.6.6/dns-query                    # DoH3
```

### hijack-dns（Loon 3.2.5 (789)+）
劫持指定目标的 UDP DNS 查询并返回 Fake IP：`*:53` 所有目标的 53 端口；`*:0` 所有目标和端口；`8.8.8.8` 该 IP 的所有查询。
```ini
hijack-dns = *:53,8.8.8.8
```

## IP 模式

### ip-mode（Loon 3.2.3 (754)+）

| 值 | 行为 |
|---|---|
| `v4-only` | 仅 IPv4：不查询 AAAA，并拒绝 IPv6 连接 |
| `dual` | 并发查询 A 和 AAAA，使用最先返回的结果 |
| `prefer-v4` | 优先 IPv4，没有 A 记录时使用 IPv6 |
| `prefer-v6` | 优先 IPv6，没有 AAAA 记录时使用 IPv4 |
| `v6-only` | 仅 IPv6：不查询 A，并拒绝 IPv4 连接 |

### ipv6-vif
控制 TUN 是否配置 IPv6 地址：`off`（关闭）、`auto`（按网络环境）、`always`（始终启用）。Build 1007+ 起插件可声明 `off`（任一启用插件声明即生效，见 `plugin.md`）。

## 局域网访问

```ini
allow-wifi-access = true          # 允许局域网设备使用 Loon 代理
wifi-access-http-port = 8899      # 局域网 HTTP 代理端口
wifi-access-socks5-port = 8898    # 局域网 SOCKS5 代理端口
```

## 测试

```ini
proxy-test-url = http://cp.cloudflare.com/generate_204   # 节点测速地址（策略组未单独指定时使用）
internet-test-url = http://wifi.vivo.com.cn/generate_204 # 网络可用性检测地址，建议可直连
test-timeout = 5                                         # 节点测速超时（秒）
```

## 资源解析

```ini
resource-parser = https://github.com/sub-store-org/Sub-Store/releases/latest/download/sub-store-parser.loon.min.js
```

## 网络切换

### ssid-trigger
根据 Wi-Fi 或蜂窝网络切换 Loon 模式（`cellular` 蜂窝网络、`default` 其他网络）：
```ini
ssid-trigger = "loon-wifi5g":DIRECT,"cellular":PROXY,"default":RULE
```

### interface-mode
指定流量使用的网络接口：

| 值 | 行为 |
|---|---|
| `auto` | 由系统自动选择 |
| `cellular` | Wi-Fi 和蜂窝网络同时可用时使用蜂窝网络 |
| `performance` | 使用当前表现最好的网络接口 |
| `balance` | 均衡使用可用网络接口 |

```ini
interface-mode = performance
```

## Fake IP

### real-ip
让指定域名返回真实 IP，不使用 Fake IP（适用于系统服务或会缓存 Fake IP 的域名）：
```ini
real-ip = *.apple.com,*.icloud.com
```

## UDP 与 STUN

```ini
disable-udp-ports = 443,80      # 禁止指定端口使用 UDP
disable-stun = true             # 禁止 STUN UDP 流量，减少 WebRTC IP 泄漏
udp-fallback-mode = REJECT      # 节点不支持 UDP 时的策略：DIRECT / REJECT（3.2.0 (702)+）
```

## 数据库

```ini
geoip-url = https://example.com/geoip.db   # 自定义 GeoIP 数据库地址
ipasn-url = https://example.com/ipasn.db   # 自定义 ASN 数据库地址（3.2.3 (754)+）
```

## 域名拒绝

### domain-reject-mode（3.2.0 (702)+）
域名拒绝规则的执行阶段：`DNS`（DNS 阶段用 Loopback IP/No Answer/NXDomain 拒绝）或 `Request`（请求转发阶段拒绝）。HTTP Proxy 与 TUN 模式下能拦截的系统 DNS 较少，部分请求仍会在转发阶段被拒绝。

### dns-reject-mode
DNS 阶段的拒绝方式：`LOOPBACKIP`（回环 IP）、`NOANSWER`（空响应）、`NXDOMAIN`（错误码 3）。

## 已弃用参数（仅用于识别旧配置，新配置不应使用）

| 参数 | 说明 |
|---|---|
| `ipv6` | 由 `ip-mode` 替代（3.2.3 (754)+） |
| `switch-node-after-failure-times` | Loon 已自动检测节点可用性 |
| `force-http-engine-hosts` | 3.2.3 (787) 起弃用 |
| `skip-first-packet` | 由 Loon 自动识别相关服务（3.5.0 (968)+） |

## 完整 General 配置示例

```ini
[General]
skip-proxy = 192.168.0.0/16,localhost,*.local
bypass-tun = 192.168.0.0/16,localhost,*.local
dns-server = system,1.1.1.1
doh-server = https://doh.dns.apple.com/dns-query
ip-mode = dual
proxy-test-url = http://cp.cloudflare.com/generate_204
internet-test-url = http://wifi.vivo.com.cn/generate_204
test-timeout = 5
real-ip = *.apple.com,*.icloud.com
resource-parser = https://github.com/sub-store-org/Sub-Store/releases/latest/download/sub-store-parser.loon.min.js
allow-wifi-access = true
wifi-access-http-port = 8899
wifi-access-socks5-port = 8898
disable-stun = true
ssid-trigger = "default":RULE,"cellular":PROXY
```
