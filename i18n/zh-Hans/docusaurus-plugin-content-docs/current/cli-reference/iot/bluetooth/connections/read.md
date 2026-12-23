---
sidebar_key: "cli-reference/iot/bluetooth/connections/read"
sidebar_position: 5
title: "read"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/read
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections/read
**软件包：** iot
**类型：** 命令

读取已连接设备的某个特征的值。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="uuid" typ="enum ()">要读取的特征的 UUID，如 [`characteristics`](./characteristics.md) 中所列。</ArgTableRow>
<ArgTableRow arg="pdev" typ="enum ()">已连接设备：其地址，或其在 [`peripheral-devices`](../peripheral-devices.md) 中的名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="value" typ="string"></ArgTableRow>
<ArgTableRow arg="hex" typ="string"></ArgTableRow>
<ArgTableRow arg="bytes" typ="multi { array-id, value: num
 }"></ArgTableRow>
</ArgTable>
