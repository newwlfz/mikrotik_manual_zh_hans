---
sidebar_key: "cli-reference/mpls/interface"
sidebar_position: 2
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/interface
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## mpls/interface 
**条件：** !smips
**类型：** 目录

接口的 MPLS 设置。每条记录设置接口的 MPLS MTU，即路由器在该接口上发送的最大带标签数据包。示例请参阅 [Control word](../../user-guides/routing-and-networking-protocols/mpls/vpls/control-word.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">Disabled.</ArgTableRow>
<ArgTableRow arg="*" typ="builtin"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="interface" typ="enum ()" mandatory="1">条目适用的接口或接口列表。</ArgTableRow>
<ArgTableRow arg="mpls-mtu" typ="num" unset="1">路由器在接口上发送的最大 MPLS 数据包大小（包含标签）。无法容纳的 VPLS 帧在伪线路使用 Control Word 时会被分片，不使用 Control Word 时则被丢弃。</ArgTableRow>
<ArgTableRow arg="input" typ="bool" unset="1"></ArgTableRow>
</ArgTable>
