---
sidebar_key: "cli-reference/routing/pimsm/bsr"
title: "bsr"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T17:15:38.839Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/pimsm/bsr 
**条件:** !smips
**类型:** 目录

此路由器针对每个作用域所知的引导路由器（BSR）：当自身为当选 BSR 时，即为自身；否则为从引导消息中学习到的 BSR。只读。请在 [`candidate`](/docs/cli-reference/routing/pimsm/bsr/candidate) 和 [`rp-candidate`](/docs/cli-reference/routing/pimsm/bsr/rp-candidate) 中配置候选。详情请参阅 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">The entry is dynamic. All entries in this menu are dynamic.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">The PIM instance.</ArgTableRow>
<ArgTableRow arg="scope4" typ="address (flags=4/)" unset="1">The IPv4 multicast range the BSR serves, for example `224.0.0.0/4`.</ArgTableRow>
<ArgTableRow arg="scope6" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">The address of the BSR.</ArgTableRow>
<ArgTableRow arg="priority" typ="num">The BSR priority. Among the candidates, the one with the highest priority becomes the BSR.</ArgTableRow>
<ArgTableRow arg="hash-mask-length" typ="num">The hash mask length the BSR distributes. The routers use it to map groups to the RPs of the RP set.</ArgTableRow>
<ArgTableRow arg="state" typ="enum (accept-any | accept-preferred | candidate | pending | elected)">
State of the BSR election on this router.
- `elected` - This router is the BSR.
- `candidate` - This router is a candidate BSR, and another candidate is the BSR.
- `accept-preferred` - This router is not a candidate, and it accepts the bootstrap messages of the preferred BSR.
- `pending` - The Pending state of the candidate BSR state machine of RFC 5059.
- `accept-any` - The Accept Any state of the non-candidate BSR state machine of RFC 5059.
</ArgTableRow>
</ArgTable>
