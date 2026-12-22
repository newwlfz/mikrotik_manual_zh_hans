---
sidebar_key: "cli-reference/routing/pimsm/interface-template"
sidebar_position: 4
title: "interface-template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/interface-template
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/interface-template
**条件：** !smips
**类型：** 目录

接口模板菜单定义哪些接口将参与 PIM，以及每个接口将使用何种配置。它仅启用 PIM；如需在接口上同时运行 IGMP/MLD 查询器，请将该接口添加到 [`igmp-interface-template`](./igmp-interface-template.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum" mandatory="1">此接口模板所属的 PIM 实例名称。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">将参与 PIM 的接口列表。</ArgTableRow>
<ArgTableRow arg="hello-period" typ="time">Hello 消息的周期性间隔。RFC 7761 将 Hello 的默认保持时间设置为 hello 周期的 3.5 倍。默认值：30s。</ArgTableRow>
<ArgTableRow arg="hello-delay" typ="time">接口启动或检测到新邻居时，初始 Hello 消息的随机化间隔。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">指定路由器（DR）优先级。每个网络选举一个指定路由器。仅当所有邻居都通告了优先级选项时才使用该优先级。优先选择数值最大的优先级。若优先级相同或未使用优先级，则优先选择数值最大的 IP 地址。默认值：1。</ArgTableRow>
<ArgTableRow arg="join-prune-period" typ="time"></ArgTableRow>
<ArgTableRow arg="propagation-delay" typ="time">路由器在其 Hello 消息的 LAN Prune Delay 选项中通告的传播延迟（RFC 7761）。与覆盖间隔一起，它决定了网络上的上游路由器在修剪接口之前等待覆盖 Prune 的 Join 的时间。默认值：500ms。</ArgTableRow>
<ArgTableRow arg="override-interval" typ="time">路由器在其 Hello 消息的 LAN Prune Delay 选项中通告的覆盖间隔（RFC 7761）：路由器发送 Join 以覆盖网络上其他路由器的 Prune 之前的最长随机延迟。默认值：2s500ms。</ArgTableRow>
<ArgTableRow arg="join-tracking-support" typ="bool">设置 Hello 消息中 LAN Prune Delay 选项内 Tracking (T) 位的值。启用后，路由器会通告其愿意禁用 Join suppression。如果禁用了 Join suppression，上游路由器可以显式跟踪各个下游路由器的加入成员关系。除非链路上的所有 PIM 路由器都协商此能力，否则无法进行显式跟踪，也无法禁用 Join suppression 机制。</ArgTableRow>
<ArgTableRow arg="source-addresses" typ="object { address: address (flags=46)
 }" unset="1"></ArgTableRow>
</ArgTable>
