---
sidebar_key: "cli-reference/interface/mesh"
title: "mesh"
source: https://manual.mikrotik.com/docs/cli-reference/interface/mesh
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/mesh 
**类型：** 目录

HWMP+ mesh 接口。请参阅 [HWMP+ 网状网络](../../wireless/abgn/hwmpplus-mesh.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">最大传输单元大小。默认：`1500`。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">地址解析协议设置。默认：`enabled`。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }"></ArgTableRow>
<ArgTableRow arg="auto-mac" typ="bool">如果禁用，则使用 **admin-mac** 中的值作为 mesh 接口的 MAC 地址；否则，如果存在端口，将使用某个端口的地址。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="admin-mac" typ="macAddr">管理上分配的 MAC 地址，在禁用 **auto-mac** 设置时使用。</ArgTableRow>
<ArgTableRow arg="mesh-portal" typ="bool">该接口是否为网状网络中的门户。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="hwmp-default-hoplimit" typ="num">生成的 routing 协议数据包的最大跳数；HWMP+ 数据包被转发 "hoplimit" 次后即被丢弃。默认值：`32`。</ArgTableRow>
<ArgTableRow arg="hwmp-preq-waiting-time" typ="time">等待第一个 PREQ 消息响应的时间。注意，后续 PREQ 的等待时间按指数增长。默认值：`4s`。</ArgTableRow>
<ArgTableRow arg="hwmp-preq-retries" typ="num">在将某个 MAC 地址视为不可达之前，重试路由发现到该地址的次数。默认值：`2`。</ArgTableRow>
<ArgTableRow arg="hwmp-preq-destination-only" typ="bool">仅当唯一目标可以响应 HWMP+ PREQ 消息时。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="hwmp-preq-reply-and-forward" typ="bool">中间节点在响应 HWMP+ PREQ 消息后是否应转发该消息。仅在禁用 **hwmp-preq-destination-only** 时有用。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="hwmp-prep-lifetime" typ="time">根据收到的 PREP 或 PREQ 消息创建的路由的生存时间。默认值：`5m`。</ArgTableRow>
<ArgTableRow arg="hwmp-rann-interval" typ="time">发送 HWMP+ RANN 消息的频率。默认值：`10s`。</ArgTableRow>
<ArgTableRow arg="hwmp-rann-propagation-delay" typ="num">传播 RANN 消息前等待的时间。单位为秒。默认：`0.5`。</ArgTableRow>
<ArgTableRow arg="hwmp-rann-lifetime" typ="time">由收到的 RANN 消息创建的路由的生存时间。默认：`22s`。</ArgTableRow>
<ArgTableRow arg="reoptimize-paths" typ="bool">是否定期发送 PREQ 消息以询问已知 MAC 地址。如果网络拓扑经常变化，开启此设置很有用。注意，如果重新优化的 PREQ 未收到回复，现有路径仍会保留（直到超时）。默认：`no`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr"></ArgTableRow>
</ArgTable>
