---
sidebar_key: "cli-reference/tool/graphing/interface"
sidebar_position: 1
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/graphing/interface 
**类型：** Directory

在路由器的 `/graphs/` 网页（`/graphs/iface/<interface>/`）中，规则用于选择要绘制图形的接口，以及可以查看自身流量图的客户端。未添加规则前不会绘制任何图形。可以为单个接口添加多条规则，每条规则各自带有 `allow-address`；只要任意一条规则允许客户端的地址，该客户端即可查看该图形。接口规则不会启用资源图形或队列图形。图形显示 `In` 表示接口接收的流量，`Out` 表示发送的流量，单位为比特每秒。参阅 [Graphing](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">禁用规则：不显示其图表。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all:0 }">要绘制图表的接口。`all` 为所有接口绘制图表，包括已禁用的接口、环回接口 `lo` 以及 PPPoE 用户等动态接口（在其存在期间）。针对某个动态接口的规则会在该接口重新创建时失效，例如 PPPoE 用户重新连接时（此时规则会显示类似 `*F00000` 的 ID）；请改为对静态 PPPoE 服务器绑定绘制图表。现有规则的接口无法更改（`Can't change interface, please create new config`）：请删除该规则并添加新规则。默认：all。</ArgTableRow>
<ArgTableRow arg="allow-address" typ="alt { ip-prefix: ipPrefix
, ipv6-prefix: ip6Prefix
 }">可在路由器的 `/graphs/` 网页查看此接口图表的客户端 IPv4 或 IPv6 前缀。这些页面无需登录。更改立即生效。要允许使用多个前缀，请为每个前缀添加一条规则。默认：0.0.0.0/0（所有 IPv4 地址）。</ArgTableRow>
<ArgTableRow arg="store-on-disk" typ="bool">
- `yes`（默认） - 将收集的数据保存在系统存储中：重启后图表仍然存在。数据每隔 [`store-every`](/docs/cli-reference/tool/graphing/docs/cli-reference/tool/graphing) 写入一次。
- `no` - 仅将数据保存在 RAM 中：重启后图表从空数据开始。
</ArgTableRow>
</ArgTable>
