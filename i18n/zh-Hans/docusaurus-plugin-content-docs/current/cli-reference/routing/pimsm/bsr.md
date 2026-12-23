---
sidebar_key: "cli-reference/routing/pimsm/bsr"
title: "bsr"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/pimsm/bsr 
**Conditions:** !smips
**类型：** Directory

此路由器针对每个作用域所知的引导路由器（BSR）：当自身为当选 BSR 时，即为自身；否则为从引导消息中学习到的 BSR。只读。请在 [`candidate`](/docs/cli-reference/routing/pimsm/bsr/candidate) 和 [`rp-candidate`](/docs/cli-reference/routing/pimsm/bsr/rp-candidate) 中配置候选。详情请参阅 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">该条目为动态。此菜单中的所有条目均为动态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">PIM 实例。</ArgTableRow>
<ArgTableRow arg="scope4" typ="address (flags=4/)" unset="1">BSR 服务的 IPv4 组播地址范围，例如 `224.0.0.0/4`。</ArgTableRow>
<ArgTableRow arg="scope6" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">BSR 的地址。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">BSR 优先级。在候选者中，优先级最高的成为 BSR。</ArgTableRow>
<ArgTableRow arg="hash-mask-length" typ="num">BSR 分发的哈希掩码长度。路由器使用该长度将组映射到 RP 集合中的 RP。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (accept-any | accept-preferred | candidate | pending | elected)">
此路由器上 BSR 选举的状态。
- `elected` - 此路由器是 BSR。
- `candidate` - 此路由器是候选 BSR，另一个候选者是 BSR。
- `accept-preferred` - 此路由器不是候选者，它接受首选 BSR 的引导消息。
- `pending` - RFC 5059 中候选 BSR 状态机的 Pending 状态。
- `accept-any` - RFC 5059 中非候选 BSR 状态机的 Accept Any 状态。
</ArgTableRow>
</ArgTable>
