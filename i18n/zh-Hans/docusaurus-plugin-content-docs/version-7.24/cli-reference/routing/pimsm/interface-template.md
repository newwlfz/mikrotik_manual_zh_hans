---
title: "interface-template"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/pimsm/interface-template
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/interface-template
**条件：** !smips
**类型：** 目录

接口模板菜单用于定义哪些接口将参与 PIM，以及每个接口将使用什么配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum" mandatory="1">此接口模板所属的 PIM 实例名称。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">将参与 PIM 的接口列表。</ArgTableRow>
<ArgTableRow arg="hello-period" typ="time">Hello 消息的周期性发送间隔。</ArgTableRow>
<ArgTableRow arg="hello-delay" typ="time">接口启动或检测到新邻居时，初始 Hello 消息的随机化间隔。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">指定路由器（DR）优先级。每个网络选举一个指定路由器。仅当所有邻居都通告了优先级选项时，才使用该优先级。数值最大的优先级优先。若出现平局或未使用优先级，则优先选择数值最大的 IP 地址。</ArgTableRow>
<ArgTableRow arg="join-prune-period" typ="time"></ArgTableRow>
<ArgTableRow arg="propagation-delay" typ="time">设置 prune pending 定时器的值。上游路由器用它来确定：在修剪启用了 join suppression 的接口之前，应等待 Join override 消息多久。</ArgTableRow>
<ArgTableRow arg="override-interval" typ="time">设置启用 join suppression 的网络在调度延迟 Join override 消息时用于随机化的最大时间范围。</ArgTableRow>
<ArgTableRow arg="join-tracking-support" typ="bool">设置 Hello 消息中 LAN Prune Delay 选项内 Tracking (T) 位的值。启用后，路由器会通告其愿意禁用 Join suppression。如果禁用了 Join suppression，上游路由器可以显式跟踪各个下游路由器的加入成员关系。除非链路上的所有 PIM 路由器都协商此能力，否则无法进行显式跟踪，也无法禁用 Join suppression 机制。</ArgTableRow>
<ArgTableRow arg="source-addresses" typ="object { address: address (flags=46)
 }" unset="1"></ArgTableRow>
</ArgTable>
