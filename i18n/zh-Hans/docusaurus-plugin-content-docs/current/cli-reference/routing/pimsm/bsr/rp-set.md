---
sidebar_key: "cli-reference/routing/pimsm/bsr/rp-set"
sidebar_position: 3
title: "rp-set"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr/rp-set
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T17:15:38.839Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/pimsm/bsr/rp-set
**条件：** !smips
**类型：** 目录

RP 集合：引导路由器（BSR）按组范围分发的候选 RP。只读。请参阅 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 页面。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">The PIM instance.</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46/v)">The multicast group range.</ArgTableRow>
<ArgTableRow arg="rp.address" typ="object { address: address (flags=46)
 }">The addresses of the candidate RPs for the group range.</ArgTableRow>
<ArgTableRow arg="rp.priority" typ="object { priority: num
 }">The priority of each candidate RP, in the order of `rp.address`. The lowest value is preferred.</ArgTableRow>
<ArgTableRow arg="rp.timeout" typ="object { timeout: time
 }">The time left until each candidate RP is removed from the set, unless the BSR receives a new announcement from it.</ArgTableRow>
</ArgTable>
