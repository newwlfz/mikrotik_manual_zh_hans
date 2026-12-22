---
sidebar_key: "cli-reference/mpls/ldp/interface"
sidebar_position: 3
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/ldp/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/ldp/interface
**条件：** !smips
**类型：** 目录

LDP 发送 Hello 报文并发现邻居的接口。在连接到其他 LDP 路由器的链路上启用 LDP，不要在连接到客户网络的链路上启用。请参阅 [LDP](../../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="enum ()" mandatory="1">LDP 将在其中侦听数据的接口或接口列表名称。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time" unset="1">路由器在指定接口上发送的 hello 数据包之间的时间间隔。默认值为 5s。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="time" unset="1">指定在接口上发现邻居后，将其声明为不可达之前的时间间隔。默认值为 15s。</ArgTableRow>
<ArgTableRow arg="transport-addresses" typ="multi { array-id, transport-address: address (flags=46)
 }" unset="1">当传输地址与 LDP Instance 设置不同时使用的传输地址。</ArgTableRow>
<ArgTableRow arg="accept-dynamic-neighbors" typ="bool" unset="1">定义是动态发现邻居，还是仅使用在 LDP neighbors 菜单中静态配置的邻居。</ArgTableRow>
<ArgTableRow arg="afi" typ="ubit (ip, ipv6)" unset="1">接口的地址族。只有实例支持的 AFI 才有效。未设置时，接口使用实例的 AFI。如果链路上的邻居偏好某个 AFI，而接口不为其发送 hello，则该邻居在延迟后使用其收到 hello 的 AFI 建立会话，并且路由器仅针对该 AFI 交换标签。</ArgTableRow>
</ArgTable>
