---
title: "sms"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/sms
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/sms
**条件：** !smips
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="receive-enabled" typ="bool"></ArgTableRow>
<ArgTableRow arg="port" typ="alt { serial: enum
, interface: iface_enum { none }
 }"></ArgTableRow>
<ArgTableRow arg="channel" typ="num"></ArgTableRow>
<ArgTableRow arg="secret" typ="string"></ArgTableRow>
<ArgTableRow arg="allowed-number" typ="multi { array-id, number: string
 }"></ArgTableRow>
<ArgTableRow arg="sim-pin" typ="string"></ArgTableRow>
<ArgTableRow arg="sms-storage" typ="enum (modem | sim)">用于读取、写入、发送和接收操作的存储器（在 ETSI TS 127 005 中为 `<mem1>`、`<mem2>` 和 `<mem3>`）将用于后续的 +CPMS 命令（该设置仅在使用 AT 命令时生效）</ArgTableRow>
<ArgTableRow arg="polling" typ="bool">每 5 秒轮询一次新 SMS。建议仅在接收新 SMS 出现问题时才启用轮询，否则不要启用。</ArgTableRow>
<ArgTableRow arg="remove-sent-sms-after-send" typ="bool">当调制解调器自动存储已发送的 SMS 时适用</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (off | running)"></ArgTableRow>
<ArgTableRow arg="last-ussd" typ="string"></ArgTableRow>
</ArgTable>
