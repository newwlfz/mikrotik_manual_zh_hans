---
sidebar_key: "cli-reference/iot/bluetooth/connections/unsubscribe"
sidebar_position: 7
title: "unsubscribe"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/unsubscribe
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections/unsubscribe
**软件包：** iot
**类型：** 命令

取消订阅已连接设备的特征值。参见 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="uuid" typ="enum ()">特征的 UUID，如 [`characteristics`](./characteristics.md) 中所列。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (notification | indication) { notification:0x01, indication:0x02 }"></ArgTableRow>
<ArgTableRow arg="pdev" typ="enum ()">已连接的设备：其地址，或其在 [`peripheral-devices`](../peripheral-devices.md) 中的名称。</ArgTableRow>
</ArgTable>
