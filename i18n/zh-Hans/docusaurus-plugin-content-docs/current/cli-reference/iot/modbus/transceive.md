---
sidebar_key: "cli-reference/iot/modbus/transceive"
sidebar_position: 3
title: "transceive"
source: https://manual.mikrotik.com/docs/cli-reference/iot/modbus/transceive
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/modbus/transceive 
**包：** iot
**类型：** 命令

通过 Modbus RTU 向设备发送功能码命令并显示回复。若无回复，命令将以 `failure: Timeout` 结束。参见 [Modbus](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="num">设备地址或单元 ID。范围：0..255。</ArgTableRow>
<ArgTableRow arg="function" typ="num">功能码，例如 `3`（Read Holding Registers）或 `6`（Write Single Holding Register）。范围：0..255。</ArgTableRow>
<ArgTableRow arg="data" typ="string">以十六进制字符串形式发送的数据，通常为寄存器地址和数据，例如 `20000001`。最大长度：504。</ArgTableRow>
<ArgTableRow arg="values" typ="multi { array-id, value: num
 }">相同的数据，以十进制字节值列表表示，例如 `data=20000001` 对应 `32,0,0,1`。</ArgTableRow>
<ArgTableRow arg="rx-switch-offset" typ="num"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="num"></ArgTableRow>
<ArgTableRow arg="function" typ="num"></ArgTableRow>
<ArgTableRow arg="data" typ="string"></ArgTableRow>
<ArgTableRow arg="values" typ="multi { array-id, value: num
 }"></ArgTableRow>
<ArgTableRow arg="time" typ="date"></ArgTableRow>
<ArgTableRow arg="status" typ="enum (ok | error) { ok:0, error:1 }"></ArgTableRow>
<ArgTableRow arg="error" typ="num"></ArgTableRow>
<ArgTableRow arg="error-description" typ="string"></ArgTableRow>
</ArgTable>
