---
sidebar_key: "cli-reference/iot/bluetooth/connections/async-data"
title: "async-data"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/async-data
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## iot/bluetooth/connections/async-data 
**软件包：** iot
**类型：** 目录

数据来自路由器通过 [`subscribe`](./subscribe.md) 订阅的特征。[`clear`](./async-data/clear.md) 会清空该列表。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="pdev" typ="string"></ArgTableRow>
<ArgTableRow arg="uuid" typ="string"></ArgTableRow>
<ArgTableRow arg="data-text" typ="string"></ArgTableRow>
<ArgTableRow arg="data-hex" typ="string"></ArgTableRow>
<ArgTableRow arg="data-bytes" typ="multi { array-id, value: num
 }"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (notification | indication) { notification:0x01, indication:0x02 }"></ArgTableRow>
<ArgTableRow arg="time" typ="date"></ArgTableRow>
</ArgTable>
