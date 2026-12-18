---
sidebar_key: "cli-reference/routing/rip/static-neighbor"
sidebar_position: 6
title: "static-neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/static-neighbor
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T18:50:55.895Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/rip/static-neighbor {#routingripstatic-neighbor}
**类型：** 目录

对于组播无法到达邻居的链路，由以单播方式接收更新的邻居处理。未设置 `mode` 时，接口也会发送组播更新。`mode=strict` 的接口仅向静态邻居发送更新。被动接口不发送任何内容。请参阅 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">RIP instance that sends the updates.</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">Address of the neighbor.</ArgTableRow>
</ArgTable>
