---
sidebar_key: "cli-reference/iot/bluetooth/connections/write"
sidebar_position: 9
title: "write"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/write
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections/write {#iotbluetoothconnectionswrite}
**软件包：** iot
**类型：** 命令

写入已连接设备的特征值。参见 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="uuid" typ="enum ()">要写入的特征的 UUID，如 [`characteristics`](./characteristics.md) 中所列。</ArgTableRow>
<ArgTableRow arg="data-hex" typ="string"></ArgTableRow>
<ArgTableRow arg="data-str" typ="string"></ArgTableRow>
<ArgTableRow arg="data-bytes" typ="multi { array-id, value: num
 }"></ArgTableRow>
<ArgTableRow arg="pdev" typ="enum ()">已连接设备：其在 [`peripheral-devices`](../peripheral-devices.md) 中的地址或名称。</ArgTableRow>
</ArgTable>
