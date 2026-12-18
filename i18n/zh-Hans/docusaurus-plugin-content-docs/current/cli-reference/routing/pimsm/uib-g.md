---
sidebar_key: "cli-reference/routing/pimsm/uib-g"
sidebar_position: 8
title: "uib-g"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/uib-g
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T18:50:55.895Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/pimsm/uib-g
**条件：** !smips
**类型：** 目录

上游信息库：(*,G) 表项，每个接收者加入的组对应一个，并包含该组的汇聚点（RP）。(S,G) 表项位于 [`uib-sg`](/docs/cli-reference/routing/pimsm/uib-sg) 中。这些菜单仅包含只读表项。请参阅 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="rp-local">The router itself is the Rendezvous Point (RP) for this group.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">Name of the PIM instance the multicast group is created on.</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46i)">The multicast group address.</ArgTableRow>
<ArgTableRow arg="rp" typ="address (flags=46i)">The address of the Rendezvous Point for this group.</ArgTableRow>
<ArgTableRow arg="rpf" typ="address (flags=46i)">The Reverse Path Forwarding (RPF) neighbor towards the RP, as `address%interface`: the router that this router sends its Join messages for the group to, and the interface that leads to it.</ArgTableRow>
</ArgTable>
