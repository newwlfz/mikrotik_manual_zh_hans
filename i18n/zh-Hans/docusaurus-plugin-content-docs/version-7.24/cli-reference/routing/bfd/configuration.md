---
title: "configuration"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/bfd/configuration
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bfd/configuration
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum" unset="1">此配置适用的 Virtual Routing and Forwarding 实例。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">应启用 BFD 配置的接口列表。</ArgTableRow>
<ArgTableRow arg="addresses" typ="object { address: alt { ipv6: ip6Prefix
, ip: ipPrefix
 }
 }" unset="1">此配置条目仅适用于与这些特定远程邻居建立的 BFD 会话。</ArgTableRow>
<ArgTableRow arg="address-list" typ="enum" unset="1">防火墙地址列表名称。如果远程 IP 地址位于指定列表中，则应用 BFD 配置。</ArgTableRow>
<ArgTableRow arg="min-tx" typ="time" unset="1">本地路由器向邻居发送 BFD 数据包时希望使用的期望发送间隔。</ArgTableRow>
<ArgTableRow arg="min-rx" typ="time" unset="1">本地路由器要求接收 BFD 数据包之间的最小接收间隔。</ArgTableRow>
<ArgTableRow arg="multiplier" typ="num" unset="1">该值乘以协商后的发送间隔，用于确定 **Hold Time**；如果在 Hold Time 内未收到数据包，则判定邻居不可达。`Hold Time = negotiated interval × multiplier`</ArgTableRow>
<ArgTableRow arg="forbid-bfd" typ="bool" unset="1">如果为 **yes**：将禁止符合匹配条件的 BFD 会话。</ArgTableRow>
<ArgTableRow arg="keyring" typ="enum" mandatory="1"></ArgTableRow>
</ArgTable>
