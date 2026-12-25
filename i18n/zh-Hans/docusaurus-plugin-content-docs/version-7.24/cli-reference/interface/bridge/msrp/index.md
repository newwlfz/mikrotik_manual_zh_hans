---
sidebar_position: 999
title: "msrp"
sidebar_label: 'msrp'
captured_at: '2026-12-12T06:36:03.410Z'
pagination_prev: "cli-reference/interface/bridge/monitor"
pagination_next: "cli-reference/interface/bridge/msrp/attributes"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

## interface/bridge/msrp 
**条件：** MSRP_ENABLE
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="rank" typ="num"></ArgTableRow>
<ArgTableRow arg="stream-id" typ="composite { mac: macAddr
, address: num
 }"></ArgTableRow>
<ArgTableRow arg="talker" typ="iface_enum { none }"></ArgTableRow>
<ArgTableRow arg="listener" typ="iface_enum { none }"></ArgTableRow>
<ArgTableRow arg="dst-mac" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="vid" typ="num"></ArgTableRow>
<ArgTableRow arg="max-frame-size" typ="num"></ArgTableRow>
<ArgTableRow arg="max-interval-frames" typ="num"></ArgTableRow>
<ArgTableRow arg="priority" typ="num"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="age" typ="time"></ArgTableRow>
<ArgTableRow arg="active-talker" typ="iface_enum { none }"></ArgTableRow>
<ArgTableRow arg="active-listener" typ="iface_enum { none }"></ArgTableRow>
<ArgTableRow arg="debug-info" typ="string"></ArgTableRow>
</ArgTable>
