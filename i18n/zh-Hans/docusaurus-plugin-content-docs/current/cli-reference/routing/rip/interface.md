---
sidebar_key: "cli-reference/routing/rip/interface"
sidebar_position: 3
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/interface
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T18:50:55.895Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/rip/interface
**类型：** 目录

运行 RIP 的接口，由接口模板创建。只读。请参阅 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">RIP instance of the interface.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">Name of the interface.</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">Address RIP uses on the interface: the IPv4 address, or the link-local address for RIPng.</ArgTableRow>
<ArgTableRow arg="bfd" typ="bool">Whether BFD is used for the neighbors on the interface (`use-bfd` of the template).</ArgTableRow>
</ArgTable>
