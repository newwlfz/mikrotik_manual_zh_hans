---
sidebar_key: "cli-reference/iot/modbus/security-rules"
sidebar_position: 2
title: "security-rules"
source: https://manual.mikrotik.com/docs/cli-reference/iot/modbus/security-rules
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/modbus/security-rules
**软件包：** iot
**类型：** 目录

用于限制哪些地址可以通过 Modbus TCP 发送哪些功能码的规则。请参阅 [Modbus](../../../internet-of-things.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip-range" typ="ipRange" mandatory="1">允许发送此规则功能码的 IP 地址或网络。</ArgTableRow>
<ArgTableRow arg="allowed-function-codes" typ="multi { array-id, value: num
 }" mandatory="1">`ip-range` 中的地址可以发送的功能码。</ArgTableRow>
</ArgTable>
