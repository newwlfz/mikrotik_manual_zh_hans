---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/map/vlan"
sidebar_position: 2
title: "vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/map/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/map/vlan 
**系统能力：** rbswitch 和 crs_prestera
**类型：** Directory

将 VLAN 优先级（802.1p PCP/DEI 字段）匹配到 QoS 配置文件。默认情况下，所有值都匹配到默认 QoS 配置文件。带有 `automap=yes` 的配置文件会为其 PCP 值添加一条动态条目（`D` 标志）；相同值的静态条目会替换该条目。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="map" typ="enum">映射表的名称。</ArgTableRow>
<ArgTableRow arg="pcp" typ="multi { pcp-range: range [0 .. 7]
 }" mandatory="1">用于查找的 VLAN 优先级（PCP）值。</ArgTableRow>
<ArgTableRow arg="dei-only" typ="bool">仅映射 VLAN 头中设置了 DEI（原 CFI）位的数据包。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum" mandatory="1">要分配给匹配数据包的 QoS 配置文件的名称。</ArgTableRow>
</ArgTable>
