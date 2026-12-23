---
sidebar_key: "cli-reference/iot/bluetooth/connections"
title: "connections"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections
**软件包：** iot
**类型：** 目录

路由器的蓝牙连接。路由器以中心角色连接到其他设备：不支持外围角色、配对和加密。使用 [`connect`](./connections/connect.md) 打开连接，并使用 [`disconnect`](./connections/disconnect.md) 关闭连接。[`characteristics`](./connections/characteristics.md) 列出已连接设备的特征，[`read`](./connections/read.md)、[`write`](./connections/write.md) 和 [`write-no-resp`](./connections/write-no-resp.md) 访问这些特征的值，[`subscribe`](./connections/subscribe.md) 和 [`unsubscribe`](./connections/unsubscribe.md) 控制到达 [`async-data`](./connections/async-data.md) 的通知。请参阅 [Bluetooth](../../../internet-of-things.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">连接所属外围设备的名称，如 [`peripheral-devices`](./peripheral-devices.md) 所示。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (incoming | outgoing) { incoming:0x01, outgoing:0x02 }">谁打开了连接：如果连接是路由器使用 `connect` 打开的，则为 `outgoing`；否则为 `incoming`。</ArgTableRow>
</ArgTable>
