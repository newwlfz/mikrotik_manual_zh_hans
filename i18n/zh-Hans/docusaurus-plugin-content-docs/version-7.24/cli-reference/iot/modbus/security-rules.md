---
title: "security-rules"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/iot/modbus/security-rules
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T20:35:22.190Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/modbus/security-rules
**软件包：** iot
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip-range" typ="ipRange" mandatory="1"></ArgTableRow>
<ArgTableRow arg="allowed-function-codes" typ="multi { array-id, value: num
 }" mandatory="1"></ArgTableRow>
</ArgTable>
