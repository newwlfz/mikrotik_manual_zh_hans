---
title: "gmp"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/gmp
captured_at: '2026-12-12T06:33:11.813Z'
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
 }">接口名称，支持多个接口和接口列表。</ArgTableRow>
<ArgTableRow arg="groups" typ="object { group: address (flags=46)
 }">接口要使用的组播组地址，支持多个组地址。</ArgTableRow>
<ArgTableRow arg="exclude" typ="switch">当设置 `exclude` 时，接口会拒绝来自所配置 `sources` 的组播数据。未使用该选项时，接口将为所配置的 `sources` 发出源特定加入。</ArgTableRow>
<ArgTableRow arg="sources" typ="object { source: address (flags=46)
 }" unset="1">接口使用的源地址列表，支持多个源地址。该设置仅在 IGMPv3 或 MLDv2 协议激活时生效。</ArgTableRow>
</ArgTable>
