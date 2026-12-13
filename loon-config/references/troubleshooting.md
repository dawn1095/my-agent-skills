# 排障：网络慢 / 不稳定 / 某些节点不通

> **macOS 客户端（Loon4Mac）不同**：TUN 由 NetworkExtension 承载，另见 `loon4mac-macos.md`（系统 DNS 指向 `198.19.0.3`、`ipv6-vif = off`、双 TUN 冲突）。本篇其余内容两端通用。

官方文档没有覆盖的部分，来自实战。按影响排序，从上往下查。

## 1. 出口链路里混进了裸节点（最常见，症状=整段断网）

`FINAL` 或规则指向一个 `select` 组，而这个组里直接放了节点名（或节点筛选器如 `香港节点`）：

```ini
# 错
FINAL,Proxy
Proxy = select,香港节点,台湾节点,DIRECT
```

后果：用户（或 Loon 自己）选中一个已经失效的节点，Loon **不会**自动跳走 → 表现为"网络突然全断，切一下就好"。

```ini
# 对：出口只经健康检测组，裸节点只出现在"手动排查"组
FINAL,策略选择
策略选择 = select,全球容错,香港自动,台湾自动,全球手动,DIRECT
香港自动 = url-test,香港节点,url=http://cp.cloudflare.com/generate_204,interval=300,tolerance=100
全球手动 = select,全球节点,DIRECT
```

## 2. test-timeout 太小

`test-timeout = 3` 时，跨境节点做一次 TCP 握手 + 204 响应 3 秒内完不成很常见，健康节点被反复误判为超时，组内选中项来回漂移。**用户主观感受是"时快时慢、忽好忽坏"**。

- `test-timeout` 建议 5（秒）。
- 想要更严格地剔除慢节点，用 `fallback` 的 `max-timeout`（毫秒），不要去压 `test-timeout`。

## 3. 测速 URL 用错了

`http://www.bing.com` 在国内会 302 到 `cn.bing.com`，测到的是"国内跳转延迟"，不是节点出海性能；比它更糟的还有直接写 `https://www.google.com`（被墙，永远超时或极慢）。

```ini
proxy-test-url = http://cp.cloudflare.com/generate_204
internet-test-url = http://wifi.vivo.com.cn/generate_204
```

策略组的 `url=` 用同一个 204 端点。`internet-test-url` 走的是**未经代理**的链路，别填被墙地址。

## 4. 策略组套娃 + 高频测速

三层结构 `fallback → select → url-test` 让每次切换要走两跳，切换瞬间必断；叠加 `interval = 60` 的全量测速，本身就在持续占带宽，还会被小机场判定为异常流量。

- 层级控制在两层：`select`（入口）→ `url-test`/`fallback`（出口）。
- `interval` 统一 300；只有真需要秒级发现节点死亡时才降到 120。

## 5. 关于"自动滤除无效节点"

**Loon 没有节点黑名单**，也不能通过脚本/插件实现：脚本 API 拿不到节点列表，`[Remote Filter]` 只有 NodeSelect / NameKeyword / NameRegex 三种筛选方式，没有按可用性筛选。

能用的只有两个原生机制：

| 机制 | 行为 | 参数限制 |
|------|------|---------|
| `url-test` | 测速失败的节点不会被选中 | 只支持 `url` / `interval` / `tolerance`，**不支持** `max-timeout` |
| `fallback` + `max-timeout` | 响应超过 `max-timeout` 毫秒即判为不可用并跳过，按顺序取第一个可用 | `max-timeout` 只在 `fallback` / `load-balance` 上有效 |

推荐组合：规则指向 `url-test`（要最快），另设一个跨全部订阅的 `fallback` + `max-timeout=2000` 作为兜底（某地区全挂时接手）。

## 6. DNS

`dns-server = system` 会继承系统（运营商）DNS，被污染或响应慢时表现为首包就要卡 1–3 秒：

```ini
dns-server = 223.5.5.5, 119.29.29.29, 8.8.8.8, 1.1.1.1
```

注意 `dns-server` 里混入境外 DNS 并不意味着境外域名会走它——Loon 按顺序并发查询，境外 DNS 只起补充作用，成本很低。

## 7. 规则顺序

拦截类置顶（命中即止），业务分流居中，`LAN_SPLITTER` / `REGION_SPLITTER`（国内直连）**置底**。国内流量越早命中越省事；把 `REJECT` 规则放在 CN 分流之后等于白写。

## 8. 插件数量的真实代价

每个请求都要过一遍插件的 rule / rewrite 匹配。80 个插件里若同一 App 装了 3–4 个不同作者的同类去广告插件，既耗 CPU 又会互相打架（改坏正常响应，表现为"某个 App 加载不出来"）。

去重原则：**同一功能只留一个作者版本**，优先留配置模板作者（如 kelee）维护的版本；只删功能完全重叠的，不要动用户明确要求保留的插件。

## 9. 不要写的语法

```ini
# 别名组（X = Y）不可靠
香港自动策略 = 香港自动
# 兼容旧名要写成真实的组
香港自动策略 = select,香港自动
```

```ini
# ip-mode 官方取值：v4-only / dual / prefer-v4 / prefer-v6 / v6-only
ip-mode = prefer-v4        # 可用
ip-mode = ipv4-preferred  # 旧写法，官方已不用
```
