# 插件

官方文档：https://nsloon.app/docs/Plugin/

插件是一份可复用的子配置，可包含 General、IP Rewrite、规则、Rewrite、脚本、Host 和 MitM 等模块。

## 完整示例

```ini
#!name = 示例插件
#!desc = 展示插件信息和用户参数
#!author = Loon
#!homepage = https://example.com
#!icon = https://example.com/icon.png
#!system = iOS,iPadOS,tvOS,macOS
#!system_version = 15
#!loon_version = 3.5.1(983)
#!date = 2026-10-10
#!tag = 示例,工具
#!type = normal

[Argument]
name = input,"Loon",type=string,tag=名称,desc=输入一个名称
region = select,"CN","US","JP",type=string,tag=地区
price = input,9.99,type=number,tag=价格
enabled = switch,true,type=boolean,tag=启用

[General]
bypass-tun =
skip-proxy =
real-ip =
dns-server =

[Rule]

[Rewrite]

[Host]

[Script]
response if ${url} ~= /^https?:\/\/example\.com\/conf\/server-mapping/ then script("remove_ads.js", {${name}, ${region}, ${price}, ${enabled}}) with enable=${enabled}, requires_body=true, tag="移除广告"

[MitM]
hostname = example.com
```

## 插件信息（#! 注释参数）

| 字段 | 说明 |
|---|---|
| `#!name` / `#!desc` / `#!author` / `#!homepage` / `#!icon` | 名称 / 说明 / 作者 / 主页 / 图标 |
| `#!source` | 插件作者指定下载地址的 SHA-256；多个值用英文逗号分隔，任意一项匹配即通过 |
| `#!system` | 支持的系统（`iOS,iPadOS,tvOS,macOS`），不区分大小写；不填表示全部支持 |
| `#!system_version` | 最低系统版本，如 `15.0` |
| `#!loon_version` | 最低 Loon 版本，如 `3.5.1(978)` |
| `#!date` | 插件版本日期（如 `2026-10-09`），按原样显示 |
| `#!tag` | 分类标签 |
| `#!type` | `normal`（普通）或 `parser`（资源解析器，Loon 3.5.0 (969)+，可在节点/规则/配置订阅页面选择）；默认 `normal` |

### #!source 下载地址校验

声明插件作者指定下载地址的 SHA-256。Loon 首次联网安装插件时，对用户实际填写并保存的完整 URL 字符串计算 SHA-256 并与之比较（普通插件与加密插件规则相同）：

```bash
printf '%s' 'https://example.com/plugin.lpx' | shasum -a 256
```

- 协议、域名、端口、路径、查询参数都参与计算：`?raw=true` 与不带参数的 URL 哈希不同；不使用 HTTP 重定向后的地址，也不会增删查询参数
- 插件有多个指定下载地址时分别计算 SHA-256，用英文逗号分隔；Loon 逐项忽略首尾空格，任一匹配即通过
- `#!source` 用于帮用户发现下载地址是否被替换，**不是数字签名**，不能单独证明作者身份或插件内容未被修改

## [General]

插件可声明：`bypass-tun`、`include-tun`（Build 1007+）、`skip-proxy`、`real-ip`（兼容 `always-real-ip`）、`dns-server`、`doh-server`、`doq-server`、`doh3-server`、`ipv6-vif`（插件设置 Build 1007+ 生效）。列表参数英文逗号分隔，启用插件的条目**追加**到主配置并合并去重，不替换主配置；未列出的 General 参数不会通过插件应用。

- `dns-server` 中的 `system` 是否启用由主配置决定；插件用于追加具体服务器
- `ipv6-vif`：任一启用插件显式声明 `off` 则最终关闭 IPv6 VIF；声明 `auto`/`always` 或未声明沿用主配置
- `include-tun` 与 `bypass-tun` 分别合并，不因来源互相覆盖；冲突时**网络地址和掩码完全相同则 include-tun 优先，掩码不同则范围更小的路由优先**（`/32` 比 `/24`、`/8` 具体）
- `include-tun` 只接受带明确前缀长度的 IPv4 CIDR，不接受域名、裸 IP、IPv6，也不支持参数绑定（`${参数名}`、`{参数名}`、`%INSERT%`）

## [IP Rewrite]（Build 1007+，仅插件）

只允许在插件中声明，主配置不支持。格式：`目的 IPv4 地址 = 动作`：

```ini
[IP Rewrite]
10.7.0.1 = reflect
10.7.0.2 = reject
10.7.0.3 = drop
```

| 动作 | 行为 |
|---|---|
| `reflect` | 交换源、目的 IP 并回注本机协议栈，端口与载荷保持原样 |
| `reject` | TCP 回复 RST；其他协议回复 ICMP 管理性禁止（Type 3 / Code 13） |
| `drop` | 静默丢弃，不回复 |

要点：

- 只接受单个 IPv4（不接受 CIDR、域名、IPv6）；地址和动作不支持 `[Argument]` 参数绑定
- 优先级：先由系统路由决定是否进入 TUN（`include-tun`/`bypass-tun` 规则）→ 进入后 IP Rewrite 先于规则匹配、Rewrite、脚本、MitM → 同一插件同地址取第一条 → 多插件同地址取主配置 `[Plugin]` 列表中靠前的启用插件
- 存在非法项或重复声明模块时，整个模块不发布任何动作

## [Argument]

适用于 Build 733+；声明用户填写或选择的参数，Loon 按控件类型生成界面。

```text
参数名 = 控件类型,默认值或可选值,type=值类型,tag=标题,desc=说明
```

| 控件 | 用途 | 支持的值类型 | 省略 `type=` 时 |
|---|---|---|---|
| `input` | 输入，默认值可省略 | `string`、`number` | `string` |
| `select` | 单选，第一个候选值为默认值 | `string`、`number` | `string` |
| `switch` | 开关，默认值 `true`/`false` | `boolean` | `boolean` |

- `type=` 指定传给 Script/Rewrite 的值类型；`input,123` 仍是字符串，数值参数必须 `type=number`
- 不根据内容自动推断类型；`integer`、`float`、`bool` 等别名不能解析
- 在脚本中：`script("a.js", {${参数}, ...})` 让 `$argument` 成为对象；`with enable=${enabled}`、`timeout=${t}`、`cron ${cronExpression}` 支持动态绑定（详见 `script.md`）
- 在复写中：`${参数名}` 直接引用，类型保留（详见 `rewrite.md`）

## 插件规则可用策略

插件中的规则只能使用：`DIRECT`、`REJECT` 系列、`PROXY`（由用户选择策略组）。未指定策略时默认 `DIRECT`。

## 插件资源

[Loon Gallery](https://github.com/Peng-YM/Loon-Gallery) 收录社区维护的插件。
