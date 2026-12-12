---
title: "one2one-vlan-switching"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ethernet/switch/one2one-vlan-switching
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T17:38:38.221Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/one2one-vlan-switching 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dst-port" typ="alt { port: enum
, trunk: enum
 }" mandatory="1"></ArgTableRow>
<ArgTableRow arg="service-vid" typ="num"></ArgTableRow>
<ArgTableRow arg="customer-vid" typ="num"></ArgTableRow>
</ArgTable>
