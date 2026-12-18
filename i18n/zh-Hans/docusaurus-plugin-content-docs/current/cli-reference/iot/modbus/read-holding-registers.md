---
sidebar_key: "cli-reference/iot/modbus/read-holding-registers"
sidebar_position: 1
title: "read-holding-registers"
source: https://manual.mikrotik.com/docs/cli-reference/iot/modbus/read-holding-registers
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T06:18:24.154Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## iot/modbus/read-holding-registers 
**软件包：** iot
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="port" typ="num"></ArgTableRow>
<ArgTableRow arg="timeout" typ="num"></ArgTableRow>
<ArgTableRow arg="slave-id" typ="num"></ArgTableRow>
<ArgTableRow arg="reg-addr" typ="num"></ArgTableRow>
<ArgTableRow arg="num-regs" typ="num"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="values" typ="multi { array-id, value: num
 }"></ArgTableRow>
</ArgTable>
