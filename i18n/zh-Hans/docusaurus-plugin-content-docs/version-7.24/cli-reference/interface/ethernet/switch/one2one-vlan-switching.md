---
title: "one2one-vlan-switching"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ethernet/switch/one2one-vlan-switching
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/ethernet/switch/one2one-vlan-switching 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="dst-port" typ="alt { port: enum
, trunk: enum
 }" mandatory="1"></ArgTableRow>
<ArgTableRow arg="service-vid" typ="num"></ArgTableRow>
<ArgTableRow arg="customer-vid" typ="num"></ArgTableRow>
</ArgTable>
