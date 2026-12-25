---
title: "security-rules"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/iot/modbus/security-rules
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## iot/modbus/security-rules
**软件包：** iot
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="ip-range" typ="ipRange" mandatory="1"></ArgTableRow>
<ArgTableRow arg="allowed-function-codes" typ="multi { array-id, value: num
 }" mandatory="1"></ArgTableRow>
</ArgTable>
