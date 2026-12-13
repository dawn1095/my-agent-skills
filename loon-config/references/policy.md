# 策略

官方文档：https://nsloon.app/docs/Policy/ 、https://nsloon.app/docs/Policy/policygroup

Loon 的流量走向机制：

```
收到请求 → 匹配规则 → 选择策略 → 确定节点
```

规则指定策略，策略决定最终使用的节点。策略可以是节点、内置策略或策略组。

## 节点类型策略

规则可以直接指定节点：

```ini
# 节点名称为"香港01"
DOMAIN,google.com,香港01
```

## 内置策略

### DIRECT

不经过代理，直接连接目标地址。

```ini
DOMAIN,apple.com,DIRECT
```

### 拒绝策略

通常用于拦截广告或无效请求。Loon 能处理该 HTTP 请求时，返回下表的 HTTP 响应：

| 普通策略 | NO-DROP 版本 | HTTP 响应 |
|---|---|---|
| `REJECT` | `REJECT-NO-DROP` | 404，空响应体 |
| `REJECT-IMG` | `REJECT-IMG-NO-DROP` | 200，1×1 GIF |
| `REJECT-VIDEO` | `REJECT-VIDEO-NO-DROP` | 200，空白 MP4 视频 |
| `REJECT-DICT` | `REJECT-DICT-NO-DROP` | 200，空 JSON 对象 `{}` |
| `REJECT-ARRAY` | `REJECT-ARRAY-NO-DROP` | 200，空 JSON 数组 `[]` |
| `REJECT-DROP` | — | 静默丢弃，不返回响应 |

非 HTTP 场景的行为：

- **TCP**：无法返回 HTTP 响应时用 TCP RST 复位连接；`REJECT-DROP` 静默丢弃
- **QUIC**：`REJECT` 对可回包的 IPv4 首包返回 ICMP 端口不可达，同一流的后续包直接丢弃
- **普通 UDP**：静默丢弃报文并关闭该流转发

短时间内反复命中同一条规则时，普通拒绝策略可能被自动按 `REJECT-DROP` 处理；对应的 `-NO-DROP` 版本保留原有拒绝行为，不会自动变成静默丢弃。

与 `domain-reject-mode` / `dns-reject-mode` 的联动：域名规则在 DNS 阶段拒绝时返回方式由 `dns-reject-mode` 决定；需要返回上表 HTTP 响应时把 `domain-reject-mode` 设为 `Request`（见 `general.md`）。部分应用连接失败后会立即重试，遇到请求风暴时谨慎使用 `REJECT-DROP`。

---

## 策略组

官方文档：https://nsloon.app/docs/Policy/policygroup

策略组由节点或其他策略组组成，可手动或自动选择其中的策略；在 `[Proxy Group]` 中声明，支持嵌套。

### select
手动选择要使用的策略。

```ini
Proxy = select, auto, ss1, ss2, DIRECT
```

### url-test
定期测试所有节点，选择延迟最低的节点。

```ini
auto = url-test, ss1, ss2, vmess, url=http://www.apple.com, interval=600, tolerance=100
```

| 参数 | 说明 |
|---|---|
| `url` | 测速 URL（发送 Header 请求） |
| `interval` | 测速间隔（秒） |
| `tolerance` | 新旧最优节点延迟差小于该值（毫秒）时不切换 |

### fallback
定期测试，选择列表中第一个可用节点。

```ini
fallback-auto = fallback, ss1, ss2, vmess, url=http://www.apple.com, interval=600, max-timeout=5000
```

| 参数 | 说明 |
|---|---|
| `url` / `interval` | 同上 |
| `max-timeout` | 超过该时间（毫秒）视为不可用 |

### load-balance
按指定算法在子策略间分配请求。

```ini
load-balance = load-balance, ss1, ss2, vmess, url=http://www.apple.com, interval=600, algorithm=Round-Robin
```

| 参数 | 说明 |
|---|---|
| `url` / `interval` / `max-timeout` | 同上 |
| `algorithm` | `Random` 随机；`PCC` 相同主机名固定同一节点；`Round-Robin` 顺序轮询 |

---

## 完整策略配置示例

```ini
[Proxy Group]
# 自动选择最快节点
auto = url-test, ss1, ss2, vmess, url=http://www.apple.com, interval=600, tolerance=100

# 手动选择
Proxy = select, auto, ss1, ss2, DIRECT

# 按顺序选可用
fallback = fallback, ss1, ss2, vmess, url=http://www.apple.com, interval=600

# 负载均衡
load = load-balance, ss1, ss2, vmess, url=http://www.apple.com, algorithm=Round-Robin
```

策略列表可以包含节点名称、其他策略组名称、内置策略（`DIRECT`、`REJECT` 等）。

---

## 易错点（实战）

### 出口组里不要直接放节点
`select` 组里若直接写节点名/节点筛选器，一旦选中失效节点，Loon **不会**自动切走，表现为整段断网。出口链路应只经过 `url-test` / `fallback` 这类健康检测组，裸节点只放在"手动排查"组。

### url-test 不支持 max-timeout
```ini
# 无效参数，会被忽略
auto = url-test, ss1, ss2, max-timeout=2000
```
`url-test` 只认 `url` / `interval` / `tolerance`，它靠"测速失败即不选用"来过滤死节点；`max-timeout`（超过即判不可用）只在 `fallback`、`load-balance` 上有效。想要严格的"剔除超时节点"，用：

```ini
guard = fallback, 全部节点, url=http://cp.cloudflare.com/generate_204, interval=300, max-timeout=2000
```

### interval 别设太小
60 秒全量测速会持续占带宽，且易被机场判定异常流量。统一 300 秒；需要快速发现节点死亡时最低 120。

### 策略组不能用裸别名
```ini
香港自动策略 = 香港自动          # 不可靠
香港自动策略 = select,香港自动   # 兼容旧名时这样写
```

### select 组默认项 = 第一个子项
想让默认走"最稳的兜底"，把 `fallback` 组放第一位；`select` 会记住用户手动选择，顺序只影响首次。
