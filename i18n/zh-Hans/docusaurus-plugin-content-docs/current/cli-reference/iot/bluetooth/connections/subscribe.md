---
sidebar_key: "cli-reference/iot/bluetooth/connections/subscribe"
sidebar_position: 6
title: "subscribe"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/subscribe
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections/subscribe 
**软件包：** iot
**类型：** 命令

订阅已连接设备的某个特征值。设备随后发送的值列在 [`async-data`](./async-data.md) 中。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="uuid" typ="enum ()">特征的 UUID，如 [`characteristics`](./characteristics.md) 中所列。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (notification | indication) { notification:0x01, indication:0x02 }"></ArgTableRow>
<ArgTableRow arg="pdev" typ="enum ()">已连接设备：其地址或在 [`peripheral-devices`](../peripheral-devices.md) 中的名称。</ArgTableRow>
</ArgTable>
