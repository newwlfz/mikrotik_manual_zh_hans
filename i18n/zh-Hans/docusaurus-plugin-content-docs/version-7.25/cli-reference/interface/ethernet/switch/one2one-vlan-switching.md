---
title: "one2one-vlan-switching"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/one2one-vlan-switching
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T01:01:40.064Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/one2one-vlan-switching
**系统能力：** musicswitch
**类型:** 目录

1:1 VLAN 交换可用于替代匹配数据包的传统 L2 桥接。当数据包命中 1:1 VLAN 交换表项时，该表项中的目标端口信息会分配给该数据包。UFDB 和 MFDB 表项中匹配的目标信息不再应用于该数据包。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dst-port" typ="alt { port: enum
, trunk: enum
 }" mandatory="1">Destination port for matched 1:1 VLAN switching packets.</ArgTableRow>
<ArgTableRow arg="service-vid" typ="num">Matching service VLAN id for 1:1 VLAN switching.</ArgTableRow>
<ArgTableRow arg="customer-vid" typ="num">Matching customer VLAN id for 1:1 VLAN switching.</ArgTableRow>
</ArgTable>
