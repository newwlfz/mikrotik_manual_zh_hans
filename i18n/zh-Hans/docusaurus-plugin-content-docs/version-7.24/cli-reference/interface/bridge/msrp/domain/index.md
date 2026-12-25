---
sidebar_position: 999
title: "domain"
sidebar_label: 'domain'
captured_at: '2026-12-12T06:36:03.410Z'
pagination_prev: "cli-reference/interface/bridge/msrp/attributes"
pagination_next: "cli-reference/interface/bridge/msrp/domain/attributes"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

## interface/bridge/msrp/domain 
**条件：** MSRP_ENABLE
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="id" typ="num" mandatory="1"></ArgTableRow>
<ArgTableRow arg="priority" typ="num"></ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num"></ArgTableRow>
</ArgTable>
