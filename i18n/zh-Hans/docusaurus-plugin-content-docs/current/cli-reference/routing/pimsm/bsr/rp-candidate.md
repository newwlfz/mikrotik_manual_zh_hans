---
sidebar_key: "cli-reference/routing/pimsm/bsr/rp-candidate"
sidebar_position: 2
title: "rp-candidate"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr/rp-candidate
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## routing/pimsm/bsr/rp-candidate 
**条件：** !smips
**类型：** 目录

候选 rendezvous point（RP）设置。候选 RP 会向 bootstrap router（BSR）通告自身，BSR 将其加入 RP 集合，并发送给所有 PIM 路由器。请参阅 [PIM-SM](../../../../user-guides/routing-and-networking-protocols/multicast/pim-sm.md) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The candidate is disabled.</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">The candidate is inactive.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">The PIM instance.</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46/)">The multicast group range the candidate serves as RP. Default: `224.0.0.0/4`.</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">Address of the candidate RP, with its interface, for example `10.0.0.1%lo`. The address must name the interface.</ArgTableRow>
<ArgTableRow arg="priority" typ="num">RP priority. For the same group range, the routers use the candidate with the lowest priority value. Default: 192.</ArgTableRow>
<ArgTableRow arg="holdtime" typ="num">How long the BSR keeps the candidate in the RP set without a new announcement, in seconds. The `rp.timeout` in [`rp-set`](./rp-set.md) counts it down. Range: 150..65535.</ArgTableRow>
</ArgTable>
