# 节点

官方文档：https://nsloon.app/docs/Node/ （单节点）、https://nsloon.app/docs/Node/subscription （订阅）、https://nsloon.app/docs/Node/nodefilter （筛选）

单节点写在主配置 `[Proxy]` 段，每行一个：

```ini
[Proxy]
节点名称 = 协议,服务器,端口,协议必填参数,可选参数
```

参数用英文逗号分隔；密码、路径或参数值含英文逗号时用双引号包裹。Loon 不提供节点，服务器、密码等由服务商提供。

## 通用参数（适用于支持它们的协议）

| 参数 | 说明 |
|---|---|
| `server-dns` | 解析节点服务器域名的 DNS（不替换全局 DNS），多个用英文逗号并整体加双引号。Loon 3.5.2 (996)+ |
| `ip-mode` | 节点服务器域名的 IP 栈策略：`v4-only`、`dual`、`prefer-v4`、`prefer-v6`、`v6-only` |
| `fast-open` | TCP Fast Open |
| `udp` | 是否允许转发 UDP |
| `block-quic` | 是否阻止 QUIC；需节点转发 QUIC 时设 `false` |
| `skip-cert-verify` | 跳过 TLS 证书验证 |
| `sni` | TLS 握手服务器名称 |
| `tls-profile` | TLS ClientHello 指纹：`global`、`default`、`safari-ios18`、`safari-ios-26`、`chrome`、`chrome147` |
| `tls-cert-sha256` | 服务器证书 SHA-256 指纹 |
| `tls-pubkey-sha256` | 证书公钥 SHA-256 指纹；与上一项同时配置时优先使用 |

### 节点 DNS（server-dns）

支持格式：普通 DNS（DoU，如 `223.5.5.5`、`system`、`[2001:4860:4860::8888]:53`）、DoH（`https://…/dns-query`）、DoQ（`quic://…`）、DoH3（`h3://…/dns-query`）。多个服务器并发查询取最先返回的有效结果：

```ini
server-dns="223.5.5.5,https://dns.example.com/dns-query,quic://dns.example.com"
```

节点服务器域名解析顺序：Host Map 匹配 → 节点 `server-dns` → SSID DNS → 全局 DNS；命中节点 DNS 后查询失败不再回落。即使单个服务器也建议加双引号。

## 协议格式

### Shadowsocks

```ini
SS = Shadowsocks,ss.example.com,443,aes-128-gcm,"password",obfs-name=http,obfs-host=www.example.com,fast-open=true,udp=true,udp-over-tcp=true
# ShadowTLS（与 Simple Obfs 是不同传输方式）
SS-STLS = Shadowsocks,ss.example.com,443,2022-blake3-aes-128-gcm,"base64-password",shadow-tls-password="pw",shadow-tls-sni=sni,shadow-tls-version=3,udp-port=8443
```

- 混淆参数：`obfs-name`（`none`/`http`/`tls`）、`obfs-host`、`obfs-uri`
- ShadowTLS：`shadow-tls-password`、`shadow-tls-sni`、`shadow-tls-version`（2/3）、`udp-port`；`udp-over-tcp` 走 TCP 承载 UDP
- 加密方式：`2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`aes-128/192/256-gcm`、`chacha20-ietf-poly1305`、`xchacha20-ietf-poly1305`、`rc4`、`rc4-md5`、`aes-128/192/256-cfb`、`aes-128/192/256-ctr`、`bf-cfb`、`camellia-128/192/256-cfb`、`cast5-cfb`、`des-cfb`、`idea-cfb`、`rc2-cfb`、`seed-cfb`、`salsa20`、`chacha20`、`chacha20-ietf`

### ShadowsocksR

```ini
SSR = ShadowsocksR,ssr.example.com,443,aes-256-cfb,"password",protocol=auth_aes128_md5,protocol-param=9555:loon,obfs=tls1.2_ticket_auth,obfs-param=download.example.com
```

- 协议：`origin`、`auth_chain_a`、`auth_chain_b`、`auth_aes128_md5`、`auth_aes128_sha1`、`auth_sha1_v4`、`auth_sha1_v2`、`auth_sha1`
- 混淆：`plain`、`tls1.2_ticket_auth`、`http_simple`、`http_post`
- 加密：`none`、`rc4`、`rc4-md5-6`、`rc4-md5`、`aes-128/192/256-cfb`、`aes-128/192/256-ctr`、`bf-cfb`、`camellia-128/192/256-cfb`、`salsa20`、`chacha20`、`chacha20-ietf`
- 同样支持 ShadowTLS 参数

### HTTP / HTTPS

```ini
HTTPS = https,proxy.example.com,443,"user,name","password",sni=proxy.example.com,always-use-connect=true
HTTP-STLS = http,proxy.example.com,80,username,"password",shadow-tls-password=pw,shadow-tls-version=3
```

用户名/密码可省略，含英文逗号必须双引号。`always-use-connect=true` 始终用 HTTP CONNECT 转发；HTTP 也支持 ShadowTLS。

### SOCKS5

```ini
SOCKS5-TLS = socks5,socks.example.com,443,"user,name","password",over-tls=true,sni=socks.example.com,udp=true
SOCKS5-STLS = socks5,socks.example.com,443,username,"password",over-tls=false,shadow-tls-password=pw,shadow-tls-version=3,udp-port=8443
```

ShadowTLS 与 `over-tls=true` 不同时使用。

### VMess

```ini
VMess = VMess,vmess.example.com,443,aes-128-gcm,"uuid",transport=ws,alterId=0,path=/websocket,host=cdn.example.com,over-tls=true,sni=vmess.example.com
# Reality
VMess-Reality = VMess,vmess.example.com,443,auto,"uuid",transport=tcp,alterId=0,public-key="key",short-id=id,over-tls=true,sni=www.example.com
```

- `transport`：`tcp`、`ws`、`http`；`host`/`path` 用于 WS 或 HTTP 传输
- 加密：`none`、`auto`、`aes-128-cfb`、`aes-128-gcm`、`chacha20-ietf-poly1305`
- Reality：`public-key`、`short-id`

### VLESS

```ini
VLESS = VLESS,vless.example.com,443,"uuid",transport=ws,path=/websocket,host=cdn.example.com,over-tls=true,sni=vless.example.com
# XTLS Vision + Reality
VLESS-Reality = VLESS,vless.example.com,443,"uuid",transport=tcp,flow=xtls-rprx-vision,public-key="key",short-id=id,over-tls=true,sni=www.example.com
```

`transport`：`tcp`、`ws`、`http`；`flow` 支持 `xtls-rprx-vision` 与 `xtls-rprx-vision-udp443`（后者允许 UDP/443 数据报；转发 QUIC 还需 `udp=true` + `block-quic=false`）。支持 ShadowTLS 参数。

#### VLESS Encryption（仅 VLESS）

可用于 TCP、WebSocket、HTTP 混淆、gRPC 和 XHTTP，可独立使用或叠加在普通 TLS / REALITY 内；服务端也须开启：

| 参数 | 默认 | 说明 |
|---|---|---|
| `encryption-mode` | `none` | `none` 关闭；`native` 基础加密；`xorpub` 额外掩码握手中公钥相关数据；`random` 再掩码加密记录长度字段。节点编辑页开启时默认 `native` |
| `encryption-rtt` | `0rtt` | 有有效票据时恢复会话；`1rtt` 每次新建会话都完整握手 |
| `encryption-public-keys` | 未设置 | 开启时必填；服务端 Base64URL 公钥（X25519 和 ML-KEM-768），多个按服务端顺序用 `.` 分隔；REALITY 公钥仍填 `public-key` |
| `encryption-padding` | `100-111-1111.75-0-111.50-0-3333` | 完整握手自定义填充：多个 `概率-最小-最大` 三元组用 `.` 分隔，从第一组起交替表示填充字节数与分段间隔毫秒；第一组概率填 100，两个长度值均至少 35；留空沿用默认 |

### Trojan

```ini
Trojan = Trojan,trojan.example.com,443,"password",transport=ws,path=/websocket,host=cdn.example.com,alpn="h2,http/1.1",sni=trojan.example.com
# Reality
Trojan-Reality = Trojan,trojan.example.com,443,"password",transport=tcp,public-key="key",short-id=id,sni=www.example.com,alpn=h2
```

`transport`：`tcp`、`ws`；兼容写法 `transport=http` 按 WebSocket 处理。旧参数 `ws=true`、`ws-path`、`ws-headers=Host:域名` 分别对应 `transport=ws`、`path`、`host`。

### gRPC 传输（VLESS / VMess / Trojan）

在 HTTP/2 上转发 TCP 和 UDP；gRPC 固定使用 HTTP/2，`alpn` 可省略，显式填写时仅单值 `h2` 有效。VMess 使用 AEAD 请求头，填 `alterId=0`。

```ini
VLESS-gRPC = VLESS,vless.example.com,443,"uuid",transport=grpc,grpc-service-name="vless-grpc",over-tls=true,sni=vless.example.com,udp=true
Trojan-gRPC = Trojan,trojan.example.com,443,"password",transport=grpc,grpc-service-name="trojan-grpc",grpc-mode=multi,grpc-mux-max-streams=8,host=grpc.example.com,udp=true
```

| 参数 | 说明 |
|---|---|
| `grpc-service-name` | 对应 Xray 服务端的 serviceName，按服务端原值填写；可写自定义方法路径如 `/edge/BridgeMulti`，或 `/edge/Bridge|BridgeMulti` 分别为 gun/multi 指定方法名 |
| `grpc-mode` | 默认 `gun`，可设 `multi`；普通服务名两种模式下分别生成 `/服务名/Tun` 与 `/服务名/TunMulti` |
| `grpc-mux-max-streams` | 每条 H2 连接最大并发 gRPC 调用数，1–16，默认 1（每调用独占连接）；实际并发取配置值与服务器通告值中较小者 |
| `host` | HTTP/2 请求的 `:authority`；普通 TLS 省略时优先 `sni` 再用节点域名 |

安全设置：普通 TLS 用 `over-tls=true`（Trojan 省略时默认 TLS）；明文 h2c 显式 `over-tls=false`（服务端也需明文 H2）；REALITY 填 `public-key`/`sni`（按需 `short-id`、`tls-profile`）并 `over-tls=true`。`udp=true` 时每个 UDP 会话占用一个 gRPC 流，TCP/UDP 可共享同一条 H2 连接；VLESS 可叠加 VLESS Encryption（使用 XTLS Vision 时必须开启）。当前 gRPC 节点适用于单节点和普通策略组，暂不支持代理链。

### XHTTP（VLESS / VMess / Trojan）

`transport=xhttp`：协议的服务器地址、端口、认证参数沿用各协议原写法。

```ini
VLESS-XHTTP = VLESS,vless.example.com,443,"uuid",transport=xhttp,path="/xhttp",host="vless.example.com",alpn="h2",xhttp-mode=stream-up,over-tls=true,sni=vless.example.com,udp=true
```

基础参数：

| 参数 | 说明 |
|---|---|
| `path` / `host` | 请求基础路径（默认 `/`，可含查询参数，须与服务端一致）/ HTTP Host（H2、H3 中对应 `:authority`；省略时优先 `sni` 再用服务器地址） |
| `over-tls` | VLESS/VMess：`true` 普通 TLS，`false` 明文 HTTP/1.1；Trojan 默认 TLS，配置 REALITY 公钥时用 REALITY |
| `alpn` | 主端点 ALPN，单值或逗号列表 |
| `xhttp-mode` | `auto`（默认）、`packet-up`、`stream-up`、`stream-one`，须与服务端一致 |
| `public-key` / `short-id` / `sni` | REALITY：实际固定使用 H2 |
| `udp` | `true` 后允许经 XHTTP 转发业务 UDP |

**ALPN 与 HTTP 版本**：明文 → HTTP/1.1；普通 TLS 只填 `http/1.1` → HTTP/1.1，只填 `h3` → HTTP/3，省略、只填 `h2` 或多值 → HTTP/2（顺序不影响，要 HTTP/3 须启用普通 TLS 并只填 `h3`）；REALITY → HTTP/2。独立下行 `xhttp-download-alpn` 同规则。

**传输模式**：`packet-up` = 下行持续 GET、上行拆成多个带序号的 HTTP 请求；`stream-up` = 下行持续 GET + 上行一个持续请求（同一会话 ID）；`stream-one` = 单个持续请求的请求体/响应体分别承载上传与下载；`auto` 在普通 TLS 或明文时选 `packet-up`，REALITY 无独立下行时选 `stream-one`、有则 `stream-up`。

**上传与分包**（区间字段可填单值或 `100-300` 闭区间）：`xhttp-uplink-method`（三种模式的上传请求，默认 `POST`，也可 `PUT` 等；GET 仅 packet-up；独立下行固定 GET）、`xhttp-min-post-interval-ms`（仅 packet-up 相邻上传请求间隔，默认 30）、`xhttp-max-post-bytes`（仅 packet-up 单个上传请求体字节数，默认 524288）、`xhttp-uplink-data-placement`（默认 `body`；`header`/`cookie` 仅 packet-up）、`xhttp-uplink-data-key`（header 默认 `X-Data`、Cookie 默认 `x_data`）、`xhttp-uplink-chunk-size`（Base64URL 每片字符数，请求头默认 3000-4000、Cookie 默认 2048-3072）。

**填充**（三种模式每个请求都会加填充；自定义填充的位置、字段名须与服务端一致）：`xhttp-padding-bytes`（默认 100-1000，0 用默认）、`xhttp-padding-obfs-mode`（默认 `false`；关闭时仍在 Referer 所含 URL 的查询参数中填充）、`xhttp-padding-placement`（`queryInHeader` 默认 / `query` / `header` / `cookie`）、`xhttp-padding-key`（默认 `x_padding`）、`xhttp-padding-header`（默认 `X-Padding`）、`xhttp-padding-method`（默认 `repeat-x`，重复的 X；`tokenish` 随机字母数字，长度按 HPACK Huffman 编码后字节计）。

**请求头**：`xhttp-header="名称: 值"` 可重复写（Host 用 `host` 设置）；`xhttp-no-grpc-header=true`（仅 stream-up 持续上传与 stream-one 双向请求）省略自动添加的 `Content-Type: application/grpc`。

**会话 ID 与序号**（自定义位置、字段名须与服务端一致）：`xhttp-session-id-placement`（`path` 默认 / `query` / `header` / `cookie`）、`xhttp-session-id-key`（默认查询参数/Cookie 为 `x_session`、请求头为 `X-Session`）、`xhttp-session-id-table` + `xhttp-session-id-length`（自定义字符表如 Base62/hex/number 与长度；缺省用 36 字符 UUID）；序号仅随 packet-up 上传发送：`xhttp-seq-placement`（默认 `path`）、`xhttp-seq-key`（默认 `x_seq` / `X-Seq`）。

**XMUX**（连接复用；H2/H3 可复用到已有连接，H1.1 仅复用 packet-up 短上传）：

| 参数 | 说明 |
|---|---|
| `xhttp-xmux-max-concurrency` | 一个连接池条目可同时分配的会话数；H2 省略或 0 取 250，其他版本 0 表示不指定 |
| `xhttp-xmux-max-connections` | 池内可复用条目数；H2 省略取 5 |
| `xhttp-xmux-max-reuse-times` | 一个条目累计可分配的会话数；0 不限 |
| `xhttp-xmux-http-max-requests` | 一个条目累计请求数；0 不限 |
| `xhttp-xmux-http-max-reusable-secs` | 条目可继续分配的时限（秒）；0 不限 |
| `xhttp-xmux-http-keepalive-secs` | 保活间隔；省略/0 时 H2 为 45s、H3 为 10s；-1 关闭 |

整组省略或均为 0 时，每个连接请求额度 600-900、复用时限 1800-3000 秒；设置任一非零项后省略项均为不限。HTTP/1.1 与 H3 的 XMUX 中 `max-concurrency` 与 `max-connections` 至多一项为正值，整组省略或均为 0 时默认连接数 3。

**独立下行**（仅 `packet-up` / `stream-up`）：让持续下载 GET 走单独的地址、端口和 HTTP 版本，上传与下载仍用同一会话 ID（两端服务必须能识别该会话）。端点与请求：`xhttp-download-server`、`xhttp-download-port`（配置独立下行时必填）、`xhttp-download-host`、`xhttp-download-path`、`xhttp-download-header`（可重复写）、`xhttp-download-alpn`。安全：`xhttp-download-over-tls`（省略默认明文；填写有效下行 REALITY 公钥后省略等同开启，不可显式 `false`）、`xhttp-download-sni`、`xhttp-download-skip-cert-verify`、`xhttp-download-tls-profile`、`xhttp-download-tls-cert-sha256`、`xhttp-download-tls-pubkey-sha256`（两指纹同填时优先 pubkey）、`xhttp-download-public-key`（填后下行用 REALITY + H2）、`xhttp-download-short-id`。独立下行有同名前缀 `xhttp-download-xmux-*`、`xhttp-download-padding-*`、`xhttp-download-session-id-*` 参数组；整组不填时继承主节点对应设置，设置任一字段后独立采用该组设置。

`tls-profile` 适用于走 TCP 的 TLS/REALITY 握手（HTTP/1.1 或 H2）；上下行 HTTP 版本可不同，如上行 `alpn="h3"` 选 H3、下行 `xhttp-download-alpn="h3,h2"` 选 H2。

### WireGuard

```ini
WireGuard = WireGuard,interface-ip=192.168.2.2,interface-ipv6=2001:db8:1::2,private-key="key",mtu=1280,dns=192.168.2.1,dnsv6=2001:db8:1::1,keepalive=45,peers=[{public-key="pk",preshared-key="psk",reserved=[1,2,3],allowed-ips="0.0.0.0/0,::/0",endpoint=wg.example.com:51820}],udp=true,server-dns="223.5.5.5"
```

| 参数 | 说明 |
|---|---|
| `interface-ip` / `interface-ipv6` | 接口 IPv4 / IPv6 地址 |
| `private-key` | 本地私钥 |
| `mtu` | 默认 `1280` |
| `dns` / `dnsv6` | 隧道内使用的 DNS |
| `keepalive` | 默认 `45` 秒 |
| `peers` | Peer 数组：`public-key`、`preshared-key`、`reserved`、`allowed-ips`、`endpoint` |
| `server-dns` | 解析 endpoint 域名的 DNS（与隧道内 `dns` 含义不同），Loon 3.5.2 (996)+ |

IPv6 Endpoint 写成 `[IPv6地址]:端口`。

### Tailscale（3.5.4 (1016)+）

Tailscale 节点加入 tailnet，通过其中设备转发 TCP/UDP；设备地址与对端资料由控制服务器下发，不需手填服务器地址、端口或 WireGuard Peer。

```ini
# 不填 auth-key：首次使用时通过网页授权（iOS/macOS 点通知进浏览器完成登录，或节点页面「登录」入口）
Tailscale = tailscale,hostname=loon-iphone
# Auth Key + 指定出口设备
Tailscale-Exit = tailscale,auth-key="tskey-auth-xxx",hostname=loon-iphone,exit-node=100.101.102.103
# 本机作为服务/互联网出口：
Tailscale-Home = tailscale,hostname=loon-home,allow-inbound=true,advertise-exit-node=true,exit-fake-ip=true
# 发布子网路由（多个 CIDR 用逗号分隔并整体加双引号）
Tailscale-Home-Subnet = tailscale,hostname=loon-home,advertise-routes="192.168.2.0/24,fd12:3456:789a:1::/64"
```

| 参数 | 默认 | 说明 |
|---|---|---|
| `auth-key` | 不填 | 注册设备的 Auth Key；省略时使用网页授权。这里填密钥，不填授权 URL |
| `control-url` | `https://controlplane.tailscale.com` | 自定义控制服务器时填写 |
| `hostname` | 自动生成 | 组网设备名；首次按平台生成 `loon-iOS-xxxxxx` / `loon-MacOS-xxxxxx` / `loon-tvOS-xxxxxx` |
| `exit-node` | `none` | 互联网出口设备：`none` 不用；`auto` 随机选可用出口（可用则刷新后沿用）；也可填设备名、完整 MagicDNS 名或 Tailscale IP |
| `accept-routes` | `true` | 使用其他设备已获批的子网路由（由访问方设置） |
| `accept-dns` | `true` | 接受下发的 DNS 服务器、分流和搜索域；关闭后公网域名走 Loon 原有 DNS，MagicDNS 仍可解析 |
| `magic-dns` | `true` | 自动添加完整 MagicDNS 域名与设备 IP 的分流规则；与 `accept-dns` 独立 |
| `allow-inbound` | `false` | 允许有权限的组网设备通过本机 Tailscale 地址访问本机 TCP/UDP 服务 |
| `advertise-exit-node` | `false` | 将本机发布为出口节点（需控制后台批准） |
| `advertise-routes` | 不填 | 发布本机可访问的 IPv4/IPv6 子网（获批后其他设备可访问）；发 IPv6 子网时 `mtu` 必须 1280；发 `0.0.0.0/0` 用 `advertise-exit-node` |
| `exit-fake-ip` | `true` | 本机作为出口处理客户端 DNS 时对符合条件的 A/AAAA 返回 Fake IP；`false` 返回真实 IP |
| `path-mode` | `auto` | `auto` 尝试 P2P 直连、需要时用 DERP；`derp` 仅用 DERP 中继 |
| `mtu` | `1280` | 576～1280；小于 1280 时必须 `ip-mode=v4-only` 且只能发布 IPv4 子网 |
| `idle-session-timeout` | `300` | 会话空闲关闭秒数，0 不因空闲关闭；开启入站/发布出口/发布子网时 VPN 启动后主动连接并置 0 |

iOS 上的 Loon Tailscale 接入细节见 `ios-tailscale-proxy` 技能。

### Hysteria 2

```ini
Hysteria2 = Hysteria2,hy2.example.com,443,"password",sni=hy2.example.com,alpn="h3",salamander-password=obfs,server-ports="20000:20100",hop-interval=30,download-bandwidth=100
```

`download-bandwidth` 单位 Mbps；`server-ports` 端口跳跃范围，`hop-interval` 切换间隔秒数。

#### Gecko 混淆（Hysteria 2）

在 Salamander 基础上把 QUIC 握手数据报拆成多个带随机填充的 UDP 数据报，减少握手包固定长度特征；混淆方式与密码须与服务端一致：

| 参数 | 说明 |
|---|---|
| `gecko-password` | 启用 Gecko 并设置混淆密码；节点格式中端口后的密码用于 Hysteria 2 认证，混淆密码由此参数单独设置 |
| `gecko-password-base64` | 密码含双引号或控制字符时，填密码原始 UTF-8 字节的 Base64；与 `gecko-password` 二选一 |
| `salamander-password` | 服务端用 Salamander 时填写；每个节点只配一种混淆方式 |

```ini
Hy2-Gecko = Hysteria2,hy2.example.com,443,"auth-password",sni=hy2.example.com,gecko-password="obfs-password",udp=true
```

URI 导入时在查询参数中填 `obfs=gecko` 与 `obfs-password`（密码含特殊字符按 URL 规则编码）。

### AnyTLS

```ini
AnyTLS = AnyTLS,anytls.example.com,443,"password",sni=anytls.example.com,public-key="key",short-id=id,idle-session-timeout=30,max-stream-count=8
```

`idle-session-timeout` 空闲会话超时秒数；`max-stream-count` 单会话并发 Stream 数；`public-key`/`short-id` 用于 Reality。

### Snell（3.5.4 (1017)+）

支持 Snell v4 与 v5 的 TCP 转发及普通 UDP 转发（UDP 数据报通过 Snell 的 TCP 连接传输）；尚未接入 Snell v5 的 QUIC Proxy Mode。

```ini
Snell-v4 = Snell,snell.example.com,6160,"your-psk",version=4
Snell-v5 = Snell,snell.example.com,6161,"your-psk",version=5,udp=true
Snell-HTTP = Snell,snell.example.com,6162,"your-psk",version=4,obfs=http,obfs-host=www.example.com,obfs-uri=/,udp=true
```

- `version`：`4`（默认）/ `5`；手动添加时默认 v4，需 v5 在 `[Proxy]` 段写 `version=5`
- `udp`：默认 `false`，服务端也需支持 UDP 转发；`block-quic` 默认 `true`，需转发 QUIC 时设 `false`（走普通 UDP）
- `obfs`：`none`（默认）/ `http`（也可写 `obfs-name`）；`obfs-host` 默认取节点服务器地址；`obfs-uri` 必须以 `/` 开头，默认 `/`
- PSK 也可写成 `psk="your-psk"`

### Mieru

Loon 使用 Mieru 的 TCP 传输；服务器、端口填 Mieru 服务端（mita）的 TCP 监听地址；启用 UDP 后业务 UDP 数据报也经这条 TCP 转发。

```ini
Mieru-TCP = mieru,mieru.example.com,8443,"alice","your-password"
Mieru-UDP = mieru,mieru.example.com,8443,"alice","your-password",udp=true,block-quic=false
```

- 服务器/端口必填（IPv6 可写 `[2001:db8::1]`）；用户名、密码按此顺序填，各 1–64 个 UTF-8 字节，含逗号或首尾空格用双引号
- `udp` 默认 `false`；`block-quic` 默认 `true`，需转发 QUIC 时设 `false`
- **流量模式**：可在「代理选项 → 流量模式」粘贴节点提供方的 Base64 值（或用官方 Mieru 客户端 `mieru export traffic-pattern` 导出），复制时保留末尾 `=` 填充；`mierus://` 导入链接也会读取该参数并校验格式

### Custom by JavaScript

```ini
Custom = Custom,custom.example.com,443,aes-128-gcm,"password",script-path=https://example.com/custom-proxy.js,sni=custom.example.com
```

`script-path` 可为本地文件名或远程 URL；协议是否用加密/密码/TLS 由脚本实现决定（示例见 LoonExampleConfig 仓库 `Script/http.js`）。

## TLS 证书指纹

`skip-cert-verify=false` 时校验信任链、有效期和主机名；自签名证书建议安装信任或配置指纹：

```bash
openssl x509 -noout -fingerprint -sha256 -inform pem -in your-cert.pem
# 公钥指纹
openssl x509 -pubkey -noout -in your-cert.pem > server_pubkey.pem
openssl pkey -pubin -in server_pubkey.pem -outform DER | openssl dgst -sha256
```

---

# 订阅节点

官方文档：https://nsloon.app/docs/Node/subscription

订阅写在 `[Remote Proxy]` 段：

```ini
[Remote Proxy]
机场订阅 = https://example.com/subscription,parser-enabled=true,udp=default,block-quic=default,fast-open=default,vmess-aead=true,skip-cert-verify=default,flexible-sni=false,enabled=true,img-url=https://example.com/icon.png,parser-plugin=订阅解析器,argument="key=value",server-dns="223.5.5.5"
```

| 参数 | 说明 |
|---|---|
| `parser-enabled` | 是否使用资源解析器（兼容 `parser-enable`） |
| `udp` / `block-quic` / `fast-open` / `skip-cert-verify` | 覆盖订阅内节点对应设置：`true`/`false`/`default` |
| `vmess-aead` | 是否要求 VMess AEAD：`true`/`false`/`default` |
| `flexible-sni` | 节点未指定 SNI 且服务器为 IP、传输层配置了 Host 时，是否用 Host 作 SNI |
| `enabled` | 是否启用此订阅 |
| `img-url` | 订阅图标 |
| `parser-plugin` | 解析订阅的插件名称、标签或 URL |
| `argument` | 传给资源解析器的参数（兼容 `arguments`） |
| `server-dns` | 订阅内所有节点解析服务器域名的 DNS，整体加双引号，Loon 3.5.2 (996)+ |

`default` 表示保留节点自身设置。

## 订阅响应内容

支持：UTF-8 文本、整体 Base64、Loon 标准节点每行一个、`ss://`/`ssr://`/`vmess://`/`vless://`/`trojan://`/`hysteria2://`/`hy2://`/`anytls://` URI 每行一个、带 Section 的订阅文件。空行与 `#` 注释行忽略。

## Section 格式（新订阅建议）

```ini
[DNS]
dns-server = system,223.5.5.5
doh-server = https://dns.alidns.com/dns-query
doq-server = quic://dns.adguard-dns.com
doh3-server = h3://dns.example.com/dns-query

[Host]
hk-node.example.com = 192.0.2.10          # 域名到 IP
sg-node.example.com = edge-node.example.com  # 域名别名
*.jp-node.example.com = server:https://dns.alidns.com/dns-query  # 指定 DNS
dual-node.example.com = ip-mode:prefer-v4 # 指定 IP 栈
ssid:Office-WiFi = server:system          # SSID 指定 DNS
198.51.100.10 = 192.0.2.20                # IP 到 IP
proxy-origin.example.com = 192.0.2.30,use-in-proxy=true  # 代理内继续使用映射

[Proxy]
HK-SS = Shadowsocks,hk-node.example.com,443,aes-128-gcm,"password",udp=true
```

`[Host]` 支持 `*`、`?` 通配域名，加载后合并进当前 Host Map 并优先于主配置。节点行可单独加 `server-dns`。

**订阅节点服务器域名解析顺序**：订阅 `[Host]` 固定配置 → 主配置 Host Map → 订阅项 `server-dns` → 节点行 `server-dns` → 订阅 `[DNS]` → SSID/全局 DNS；命中指定 DNS 后失败不回落。

## 流量与到期时间

服务端通过 `Subscription-Userinfo` Header 下发（字段名不区分大小写，分号分隔）：

```http
Subscription-Userinfo: upload=1073741824; download=2147483648; total=107374182400; expire=1798761600
```

`upload`/`download`/`total` 单位字节；`expire` 为 Unix 时间戳秒。已用流量 = `upload + download`。

---

# 节点筛选

官方文档：https://nsloon.app/docs/Node/nodefilter

从本地节点和订阅节点中快速建立分类，配置在 `[Remote Filter]` 模块，或 App 内：配置页面 → 筛选节点 → 右上角添加（默认筛选全部节点）。

- `NodeSelect`：手动选择节点
- `NameKeyword`：按节点名称关键词筛选
- `NameRegex`：正则筛选节点名称

常用正则：

```text
^.*(A|B)      包含 A 或 B
(A.*B|B.*A)  同时包含 A 和 B
^(?!.*A)     不包含 A
^(?!.*?B).*A 包含 A，但不包含 B
```
