---
sidebar_key: "cli-reference/tool/graphing/queue"
sidebar_position: 2
title: "queue"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing/queue
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/graphing/queue 
**类型：** Directory

选择哪些简单队列绘制图表，以及哪些客户端可在路由器的 `/graphs/` 网页上查看其流量图的规则（`/graphs/queue/<queue>/`，名称为 URL 编码形式）。未添加规则前，不绘制任何图表。当队列规则允许客户端地址，或在 `allow-target=yes` 时其地址位于队列的 `target` 中，客户端即可查看该队列的图表。队列规则不开放接口或资源图表。图表以 `In` 显示流向目标的流量（下载），以 `Out` 显示来自目标的流量（上传），并显示占队列 `max-limit` 的比例。详情请参阅 [绘制图表](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">禁用规则：不显示其图表。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="simple-queue" typ="enum (all) { all:0 }">要绘制成图的简单队列，按名称指定。`all` 会绘制所有简单队列的图，也包括之后添加的队列以及 PPP 用户的动态队列。无法更改现有规则的队列（`Can't change queue, please create new config`）：请删除该规则并添加新规则。默认值：all。</ArgTableRow>
<ArgTableRow arg="allow-address" typ="alt { ip-prefix: ipPrefix
, ipv6-prefix: ip6Prefix
 }">可在路由器的 `/graphs/` 网页上查看此规则所对应队列图的客户端的 IPv4 或 IPv6 前缀。这些页面无需登录。更改立即生效。要允许多个前缀，请为每个前缀添加一条规则。默认值：0.0.0.0/0（所有 IPv4 地址）。</ArgTableRow>
<ArgTableRow arg="store-on-disk" typ="bool">
- `yes`（默认） - 将收集的数据保存在系统存储中：重启后图表仍然存在。数据每隔 [`store-every`](/docs/cli-reference/tool/graphing/docs/cli-reference/tool/graphing) 写入一次。
- `no` - 仅将数据保存在 RAM 中：重启后图表从空数据开始。
</ArgTableRow>
<ArgTableRow arg="allow-target" typ="bool">
检查队列 `target` 中的地址是否也能查看该队列的图表，以便简单队列的每个客户都能查看自己的流量。只要任一规则允许，客户端就能查看图表，因此另一条设置为 `no` 的规则不会隐藏此规则所显示的图表。
- `yes`（默认）- `target` 中的每个地址除了 `allow-address` 之外，也都能查看图表。以子网为目标的队列会向整个子网显示其图表；目标为 0.0.0.0/0 或接口的队列（例如 PPP 用户的动态队列）会向所有能够访问 Web 服务器的客户端显示其图表。
- `no` - 只有 `allow-address` 中的地址可以查看图表。
</ArgTableRow>
</ArgTable>
