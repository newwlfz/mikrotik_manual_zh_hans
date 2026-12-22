---
sidebar_key: "cli-reference/routing/rip/interface"
sidebar_position: 3
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/rip/interface
**类型：** 目录

运行 RIP 的接口，由接口模板创建。只读。请参阅 [RIP](../../../user-guides/routing-and-networking-protocols/unicast.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">接口的 RIP 实例。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">接口的名称。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">RIP 在接口上使用的地址：IPv4 地址，或用于 RIPng 的链路本地地址。</ArgTableRow>
<ArgTableRow arg="bfd" typ="bool">接口上的邻居是否使用 BFD（模板的 `use-bfd`）。</ArgTableRow>
</ArgTable>
