---
sidebar_key: "cli-reference/iot/bluetooth/connections/connect"
sidebar_position: 3
title: "connect"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/connect
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections/connect
**软件包：** iot
**类型：** 命令

连接到处于可连接状态的 Bluetooth 设备。如果无法建立连接，该命令会以 `Connection failed` 结束。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="pdev" typ="enum">要连接的设备：地址或 [`peripheral-devices`](../peripheral-devices.md) 中某个条目的名称。扫描器必须先收到该设备：不在该列表中的地址会被拒绝。</ArgTableRow>
</ArgTable>
