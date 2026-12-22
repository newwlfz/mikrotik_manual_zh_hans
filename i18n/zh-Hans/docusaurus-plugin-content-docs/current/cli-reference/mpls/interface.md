---
sidebar_key: "cli-reference/mpls/interface"
sidebar_position: 2
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## mpls/interface 
**条件：** !smips
**类型：** 目录

接口的 MPLS 设置。每条记录设置接口的 MPLS MTU，即路由器在该接口上发送的最大带标签数据包。示例请参阅 [Control word](../../user-guides/routing-and-networking-protocols/mpls/vpls/control-word.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled.</ArgTableRow>
<ArgTableRow arg="*" typ="builtin"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="enum ()" mandatory="1">Interface or interface list the entry applies to.</ArgTableRow>
<ArgTableRow arg="mpls-mtu" typ="num" unset="1">Largest MPLS packet, labels included, that the router sends on the interface. VPLS frames that do not fit are fragmented when the pseudowire uses the control word, and dropped when it does not.</ArgTableRow>
<ArgTableRow arg="input" typ="bool" unset="1"></ArgTableRow>
</ArgTable>
