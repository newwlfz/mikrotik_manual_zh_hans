---
title: "port"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/romon/port
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T23:41:14.504Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## tool/romon/port
**类型：** 目录

参与 [RoMON 网络](/docs/management-tools/romon#configuration) 的端口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">default</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all }" mandatory="1">Interface name or interface-list used for RoMON.</ArgTableRow>
<ArgTableRow arg="forbid" typ="bool">Whether the matched interface is allowed or forbidden to participate in the RoMON network.</ArgTableRow>
<ArgTableRow arg="cost" typ="num">The port's cost. All specific port entries have higher priority than the wildcard entry with `interface=all`.</ArgTableRow>
<ArgTableRow arg="secrets" typ="multi { array-id, name: string
 }">List of individual port secrets used for RoMON message hashing.</ArgTableRow>
</ArgTable>
