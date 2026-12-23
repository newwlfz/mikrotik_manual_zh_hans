---
sidebar_key: "cli-reference/routing/ospf/neighbor"
sidebar_position: 6
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/neighbor 
**类型：** Directory

当前活动的 OSPF 邻居列表。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="V" typ="virtual">邻居通过虚链路到达。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">该邻居所属的 OSPF 实例。</ArgTableRow>
<ArgTableRow arg="area" typ="enum">该邻居所属的 OSPF 区域。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">发现该邻居的接口名称。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">OSPF 邻居路由器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">邻居的 Hello 数据包中通告的路由器优先级。</ArgTableRow>
<ArgTableRow arg="router-id" typ="ipAddr">邻居路由器的 **RouterID**</ArgTableRow>
<ArgTableRow arg="dr" typ="ipAddr">邻居 Hello 数据包中通告的指定路由器：OSPFv2 为其接口地址，OSPFv3 为其 Router ID。</ArgTableRow>
<ArgTableRow arg="bdr" typ="ipAddr">邻居 Hello 数据包中通告的备份指定路由器：OSPFv2 为其接口地址，OSPFv3 为其 Router ID。</ArgTableRow>
<ArgTableRow arg="state" typ="string">
- `Down` - 尚未从邻居收到 Hello 数据包。
- `Attempt` - 仅适用于 NBMA 云。该状态表示最近未从邻居收到信息。
- `Init` - 已从邻居收到 Hello 数据包，但尚未建立双向通信（其自身的 RouterID 未列在 Hello 数据包中）。
- `2-way` - 该状态表示已建立双向通信。DR 和 BDR 选举在此状态下进行。路由器根据该路由器是 DR 还是 BDR，以及链路是点对点链路还是虚拟链路来建立邻接关系。
- `ExStart` - 路由器尝试建立用于数据包信息交换的初始序列号。ID 较高的路由器成为主路由器并启动交换。
- `Exchange` - 路由器交换数据库描述（DD）数据包。
- `Loading` - 在此状态下，交换实际的链路状态信息。向邻居发送 Link State Request 数据包，以请求在 Exchange 状态期间发现的任何新 LSA。
- `Full` - 邻接关系已完成，邻居路由器完全邻接。相邻路由器之间同步 LSA 信息。路由器仅与其 DR 和 BDR 达到 Full 状态。P2P 链路除外。
</ArgTableRow>
<ArgTableRow arg="state-changes" typ="num">该邻居的状态变化次数。</ArgTableRow>
<ArgTableRow arg="ls-retransmits" typ="num"></ArgTableRow>
<ArgTableRow arg="ls-requests" typ="num"></ArgTableRow>
<ArgTableRow arg="db-summaries" typ="num"></ArgTableRow>
<ArgTableRow arg="adjacency" typ="time">自邻居进入 `Full` 状态以来经过的时间。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">距离邻居被判定为 down 的剩余时间。该值从 `dead-interval` 开始倒计时。</ArgTableRow>
</ArgTable>
