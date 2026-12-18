---
sidebar_key: "cli-reference/mpls/interface"
sidebar_position: 2
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/interface
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:18:08.401Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## mpls/interface 
**条件：** !smips
**类型：** 目录

接口的 MPLS 设置。每条记录设置接口的 MPLS MTU，即路由器在该接口上发送的最大带标签数据包。示例请参阅 [Control word](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled.</ArgTableRow>
<ArgTableRow arg="*" typ="builtin"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="enum ()" mandatory="1">Interface or interface list the entry applies to.</ArgTableRow>
<ArgTableRow arg="mpls-mtu" typ="num" unset="1">Largest MPLS packet, labels included, that the router sends on the interface. VPLS frames that do not fit are fragmented when the pseudowire uses the control word, and dropped when it does not.</ArgTableRow>
<ArgTableRow arg="input" typ="bool" unset="1"></ArgTableRow>
</ArgTable>
