---
title: "uib-sg"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/pimsm/uib-sg
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/uib-sg {#routingpimsmuib-sg}
**条件：** !smips
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="K" typ="keepalive">keepalive</ArgTableRow>
<ArgTableRow arg="S" typ="spt-bit">SPT（最短路径树）位指示转发是基于 (S,G) 最短路径树还是基于 (*,G) 树进行的。在源特定树构建期间，路由器可能保持 (S,G) 状态，但仍在基于 (*,G) 状态转发。当 SPT 位为 false 时，仅使用 (*,G) 转发状态转发从 S 到 G 的数据包。当 SPT 位为 true 时，同时使用 (*,G) 和 (S,G) 转发状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">创建该组播组所在的 PIM 实例名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46i)">该组播组的地址。</ArgTableRow>
<ArgTableRow arg="source" typ="address (flags=46i)">该组播组的源 IP 地址。</ArgTableRow>
<ArgTableRow arg="rpf" typ="address (flags=46i)">The Reverse Path Forwarding (RPF) indicates the router address and outgoing interface that a Join message for that group is directed to.</ArgTableRow>
<ArgTableRow arg="register" typ="enum (join | join-pending | prune)"></ArgTableRow>
</ArgTable>
