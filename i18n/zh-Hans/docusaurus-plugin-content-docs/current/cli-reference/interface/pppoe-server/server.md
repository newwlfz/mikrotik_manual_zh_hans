---
sidebar_key: "cli-reference/interface/pppoe-server/server"
sidebar_position: 2
title: "server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-server/server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/pppoe-server/server 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">服务器配置是否无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="service-name" typ="string">PPPoE 服务名称。服务器接受发送 PADI 消息且其中的服务名称与此设置匹配的客户端，或者 PADI 消息中的 service-name 字段未设置的客户端。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum { <l2tp>:0xfffffffe }" mandatory="1">客户端所连接的接口。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元。最佳值为隧道所运行接口的 MTU 减去 20（因此，对于 1500 字节的 Ethernet 链路，将 MTU 设置为 1480，以避免数据包分片）。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元。最佳值为隧道所运行接口的 MTU 减去 20（因此，对于 1500 字节的以太网链路，将 MTU 设置为 1480 以避免数据包分片）。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会将其拆分为多个数据包，从而支持通过隧道发送全尺寸 IP 或以太网数据包。</ArgTableRow>
<ArgTableRow arg="authentication" typ="ubit (pap, chap, mschap1, mschap2)">服务器接受的身份验证方法。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">定义时间段（以秒为单位），在该时间段之后，路由器开始每秒发送 keepalive 数据包。如果在两倍 `keepalive-timeout` 时间内没有流量且未收到 keepalive 响应，则断开无响应的客户端。设置为 `disabled` 可关闭 echo 数据包。</ArgTableRow>
<ArgTableRow arg="one-session-per-host" typ="bool">每个主机仅允许一个会话（由 MAC 地址确定）。如果主机尝试建立新会话，则关闭旧会话。</ArgTableRow>
<ArgTableRow arg="max-sessions" typ="num">AC 可服务的最大客户端数量。`0` 表示无限制。</ArgTableRow>
<ArgTableRow arg="pado-delay" typ="num">发送 PADO 响应前的延迟，以毫秒为单位。</ArgTableRow>
<ArgTableRow arg="default-profile" typ="enum">指定建立隧道时使用的 PPP 配置文件。</ArgTableRow>
<ArgTableRow arg="accept-empty-service" typ="bool">如果无匹配的 PPPoE 服务可用，则接受服务名为空的 PADI。</ArgTableRow>
<ArgTableRow arg="pppoe-over-vlan-range" typ="multi { vlan-range: range [1 .. 4094]
 }">此设置允许 PPPoE 服务器通过 802.1Q VLAN 运行。支持指定一系列 VLAN ID 和单个 VLAN，多个值以逗号分隔，例如：`100-115,120,122,128-130`。
指定 VLAN ID 后，PPPoE 服务器将接受来自客户端的 802.1Q 带标签数据包，并使用相同的 VLAN 回复。然后，可使用 `accept-untagged` 属性选择接受或丢弃同一接口上的未标记 PPPoE 客户端。  
即使配置在 VLAN 接口上，也可使用 `pppoe-over-vlan-range` 设置配置 PPPoE 服务器，从而启用 QinQ 配置。但请注意，内部 VLAN 标签应为 802.1Q。</ArgTableRow>
<ArgTableRow arg="accept-untagged" typ="bool">当指定 `pppoe-over-vlan-range` 时，是否接受接口上未标记（非 VLAN）的 PPPoE 数据包。</ArgTableRow>
</ArgTable>
