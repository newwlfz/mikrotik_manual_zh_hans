---
sidebar_key: "cli-reference/routing/gmp"
sidebar_position: 6
title: "gmp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/gmp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/gmp 
**类型：** Directory

多播接收者（组管理协议）。每个条目都会让其接口像主机一样加入多播组：IGMP 用于 IPv4 组，MLD 用于 IPv6 组。可用它来测试多播路由和 IGMP/MLD 侦听。详情请参阅 [组管理协议](/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。禁用条目会使其接口离开所属组。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }">接口的名称，支持多个接口和接口列表。</ArgTableRow>
<ArgTableRow arg="groups" typ="object { group: address (flags=46)
 }">接口使用的组播组地址，支持多个组地址。接口通过 IGMP（默认发送 IGMPv3 报告）加入 IPv4 组，并通过 MLD（默认发送 MLDv2 报告）加入 IPv6 组。</ArgTableRow>
<ArgTableRow arg="exclude" typ="switch">
IGMPv3 或 MLDv2 报告的过滤模式。
- 未设置（默认）- 包含模式：接口仅请求由 `sources` 中地址所指定的组。当 `sources` 为空时，接口发送无源地址的排除模式报告，请求来自所有源的组。
- 已设置 - 排除模式：接口请求除 `sources` 中地址之外的、来自所有源的组。
</ArgTableRow>
<ArgTableRow arg="sources" typ="object { source: address (flags=46)
 }" unset="1">接口使用的源地址列表，支持多个源地址。该设置仅在 IGMPv3 或 MLDv2 协议处于活动状态时生效。使用 `sources` 时，组播路由器会为每个源创建源特定的 (S,G) 条目。</ArgTableRow>
</ArgTable>
