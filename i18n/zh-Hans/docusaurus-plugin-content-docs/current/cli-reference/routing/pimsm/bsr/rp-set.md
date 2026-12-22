---
sidebar_key: "cli-reference/routing/pimsm/bsr/rp-set"
sidebar_position: 3
title: "rp-set"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr/rp-set
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/bsr/rp-set
**条件：** !smips
**类型：** 目录

RP 集合：引导路由器（BSR）按组范围分发的候选 RP。只读。请参阅 [PIM-SM](../../../../user-guides/routing-and-networking-protocols/multicast/pim-sm.md) 页面。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">PIM 实例。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46/v)">组播组范围。</ArgTableRow>
<ArgTableRow arg="rp.address" typ="object { address: address (flags=46)
 }">该组范围的候选 RP 地址。</ArgTableRow>
<ArgTableRow arg="rp.priority" typ="object { priority: num
 }">每个候选 RP 的优先级，顺序与 `rp.address` 相同。数值越低越优先。</ArgTableRow>
<ArgTableRow arg="rp.timeout" typ="object { timeout: time
 }">每个候选 RP 从集合中被移除前的剩余时间，除非 BSR 收到来自该 RP 的新通告。</ArgTableRow>
</ArgTable>
