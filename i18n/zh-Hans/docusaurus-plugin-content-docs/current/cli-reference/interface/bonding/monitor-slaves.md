---
sidebar_key: "cli-reference/interface/bonding/monitor-slaves"
sidebar_position: 1
title: "monitor-slaves"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bonding/monitor-slaves
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/bonding/monitor-slaves 
**类型：** Command

命令用于监控各个 bonding 端口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">active</ArgTableRow>
<ArgTableRow arg="P" typ="partner">partner</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="bond" typ="iface_enum">要监控的绑定接口。</ArgTableRow>
<ArgTableRow arg="once" typ="bool">只显示一次监控输出，而不是持续显示。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="iface_enum">已使用的绑定端口。</ArgTableRow>
<ArgTableRow arg="key" typ="num">显示本地 LACP 聚合密钥。低 6 位根据各端口的链路速率和双工模式自动分配。高 10 位可通过 lacp-user-key 设置手动指定。</ArgTableRow>
<ArgTableRow arg="flags" typ="string">
显示本地 LACP 标志。
- A - 活动（链路处于活动状态）。
- T - 超时（链路使用短超时）。
- G - 聚合（链路可聚合）。
- S - 同步（链路已同步）。
- C - 收集（链路能够收集传入帧）。
- D - 分发（链路能够分发传出帧）。
- F - 默认（链路使用默认的对端信息）。
- E - 过期（链路处于过期状态）。
</ArgTableRow>
<ArgTableRow arg="partner-sys-id" typ="macAddr">显示对端 LACP 系统 ID。</ArgTableRow>
<ArgTableRow arg="partner-sys-priority" typ="num">显示对端 LACP 优先级。</ArgTableRow>
<ArgTableRow arg="partner-key" typ="num">显示对端 LACP 聚合键。</ArgTableRow>
<ArgTableRow arg="partner-flags" typ="string">显示对端 LACP 标志。</ArgTableRow>
</ArgTable>
