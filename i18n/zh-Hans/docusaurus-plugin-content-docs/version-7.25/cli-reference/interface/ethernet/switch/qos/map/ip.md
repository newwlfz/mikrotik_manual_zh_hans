---
title: "ip"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/qos/map/ip
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/map/ip 
**系统能力：** rbswitch 和 crs_prestera
**类型：** 目录

将 DSCP 值与 QoS 配置文件进行匹配。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="map" typ="enum">映射表的名称。如果未设置，将修改标准（内置）映射表。</ArgTableRow>
<ArgTableRow arg="dscp" typ="multi { dscp-range: range [0 .. 63]
 }" mandatory="1">用于查找的 DSCP 值。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum" mandatory="1">要分配给匹配数据包的 QoS 配置文件的名称。</ArgTableRow>
</ArgTable>
