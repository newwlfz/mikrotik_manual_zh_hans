---
title: "gmp"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/gmp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/gmp
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }">接口的名称，支持多个接口和接口列表。</ArgTableRow>
<ArgTableRow arg="groups" typ="object { group: address (flags=46)
 }">The multicast group address to be used by the interface, multiple group addresses are supported.</ArgTableRow>
<ArgTableRow arg="exclude" typ="switch">设置 `exclude` 时，接口将拒绝来自已配置 `sources` 的组播数据。未使用该选项时，接口会为已配置的 `sources` 发出源特定加入。</ArgTableRow>
<ArgTableRow arg="sources" typ="object { source: address (flags=46)
 }" unset="1">接口使用的源地址列表，支持多个源地址。该设置在 IGMPv3 或 MLDv2 协议处于活动状态时生效。</ArgTableRow>
</ArgTable>
