---
sidebar_key: "cli-reference/routing/isis/interface-template"
sidebar_position: 2
title: "interface-template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/isis/interface-template
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/isis/interface-template
**类型：** 目录

接口模板用于将接口添加到 IS-IS 实例，并设置链路类型、级别以及各级别的计时器和度量值。每个匹配的接口都会显示在 [`/routing/isis/interface`](./interface.md) 中。请参阅 [IS-IS](../../../user-guides/routing-and-networking-protocols/unicast/is-is.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">接口所加入的实例。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">模板适用的接口。多个接口以逗号分隔，例如 `lo,bridge`。</ArgTableRow>
<ArgTableRow arg="levels" typ="ubit (l1, l2)">在接口上运行的级别：`l1`、`l2` 或 `l1,l2`。必填：缺少该项的模板会被拒绝，并返回 `levels must be configured`。只有两端都运行的级别才会形成邻接关系。</ArgTableRow>
<ArgTableRow arg="ptp" typ="switch" unset="1">点对点链路：不进行 DIS 选举，也不产生伪节点 LSP。两端需要相同的链路类型。不设置时，接口为广播链路。开关：写入 `ptp` 开启，写入 `!ptp` 关闭。</ArgTableRow>
<ArgTableRow arg="passive" typ="switch" unset="1">通告接口的前缀，而不发送 Hello 报文或建立邻接关系。用于没有 IS-IS 路由器的环回接口和 LAN。开关：写入 `passive` 启用，写入 `!passive` 关闭。</ArgTableRow>
<ArgTableRow arg="ptp.hello-interval" typ="num" unset="1">点对点链路上 Hello 报文之间的间隔，单位为秒。默认值：3。</ArgTableRow>
<ArgTableRow arg="ptp.hello-multiplier" typ="num" unset="1">在 Hello 报文中通告的保持时间，以 Hello 间隔的倍数表示。默认值：10（30 秒）。</ArgTableRow>
<ArgTableRow arg="ptp.hello-3way" typ="switch" unset="1">在点对点链路上使用 RFC 5303 的三向握手。两端都启用时，`/routing/isis/interface` 显示 `3way-state=up`。默认值：关闭。开关：写入 `ptp.hello-3way` 启用，写入 `!ptp.hello-3way` 关闭。</ArgTableRow>
<ArgTableRow arg="ptp.l1.csnp-interval" typ="num" unset="1">点对点链路上 Level 1 的完整序列号 PDU（CSNP）间隔。未设置时，链路仅在邻接关系建立时发送 CSNP。</ArgTableRow>
<ArgTableRow arg="ptp.l1.psnp-interval" typ="num" unset="1">点对点链路上 Level 1 的部分序列号 PDU（PSNP）间隔，单位为秒。默认：2。</ArgTableRow>
<ArgTableRow arg="ptp.l1.metric" typ="num" unset="1">点对点链路的 Level 1 度量值。默认：20。</ArgTableRow>
<ArgTableRow arg="ptp.l2.csnp-interval" typ="num" unset="1">点对点链路上 Level 2 的完整序列号 PDU（CSNP）间隔。未设置时，链路仅在邻接关系建立时发送 CSNP。</ArgTableRow>
<ArgTableRow arg="ptp.l2.psnp-interval" typ="num" unset="1">点对点链路上 Level 2 的部分序列号 PDU（PSNP）间隔，单位为秒。默认值：2。</ArgTableRow>
<ArgTableRow arg="ptp.l2.metric" typ="num" unset="1">点对点链路的 Level 2 度量值。默认值：20。</ArgTableRow>
<ArgTableRow arg="bcast.l1.hello-interval" typ="num" unset="1">广播链路上 Level 1 Hello 的间隔，单位为秒。默认值：3。</ArgTableRow>
<ArgTableRow arg="bcast.l1.hello-interval-dr" typ="num" unset="1">当此路由器是该链路的 DIS 时，Level 1 Hello 的间隔，单位为秒。默认值：1。</ArgTableRow>
<ArgTableRow arg="bcast.l1.hello-multiplier" typ="num" unset="1">在 Hello 中通告的 Level 1 hold time，以 Hello 间隔的倍数表示。默认值：10。</ArgTableRow>
<ArgTableRow arg="bcast.l1.priority" typ="num" unset="1">Level 1 DIS 优先级。链路上优先级最高的接口成为 DIS。默认值：64。</ArgTableRow>
<ArgTableRow arg="bcast.l1.csnp-interval" typ="num" unset="1">Level 1 DIS 发送的完整序列号 PDU（CSNP）的间隔时间，单位为秒。默认值：10。</ArgTableRow>
<ArgTableRow arg="bcast.l1.psnp-interval" typ="num" unset="1">广播链路上 Level 1 部分序列号 PDU（PSNP）的间隔时间，单位为秒。默认值：2。</ArgTableRow>
<ArgTableRow arg="bcast.l1.metric" typ="num" unset="1">广播链路的 Level 1 度量值。默认值：20。</ArgTableRow>
<ArgTableRow arg="bcast.l2.hello-interval" typ="num" unset="1">广播链路上 Level 2 Hello 的发送间隔，单位为秒。默认值：3。</ArgTableRow>
<ArgTableRow arg="bcast.l2.hello-interval-dr" typ="num" unset="1">当此路由器是该链路的 DIS 时，Level 2 Hello 的发送间隔，单位为秒。默认值：1。</ArgTableRow>
<ArgTableRow arg="bcast.l2.hello-multiplier" typ="num" unset="1">在 Hello 中通告的 Level 2 保持时间，以 Hello 间隔的倍数表示。默认值：10。</ArgTableRow>
<ArgTableRow arg="bcast.l2.priority" typ="num" unset="1">Level 2 DIS 优先级。链路上优先级最高的接口将成为 DIS。默认：64。</ArgTableRow>
<ArgTableRow arg="bcast.l2.csnp-interval" typ="num" unset="1">Level 2 DIS 发送的完全序列号 PDU（CSNP）间隔时间，单位为秒。默认：10。</ArgTableRow>
<ArgTableRow arg="bcast.l2.psnp-interval" typ="num" unset="1">广播链路上 Level 2 部分序列号 PDU（PSNP）的间隔时间，单位为秒。默认：2。</ArgTableRow>
<ArgTableRow arg="bcast.l2.metric" typ="num" unset="1">广播链路的 Level 2 度量值。默认：20。</ArgTableRow>
</ArgTable>
