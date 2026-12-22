---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/tx-manager"
title: "tx-manager"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/tx-manager
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos/tx-manager 
**系统能力：** rbswitch 和 crs_prestera
**类型：** Directory

Tx Manager 控制发送时的数据包入队以及数据包的发送顺序。不同的交换机端口可以分配到不同的 Tx Manager。硬件 Tx Manager 的最大数量取决于交换机芯片型号。

:::info
端口状态对已分配的资源没有影响。如果所有端口都分配到同一个 Tx Manager，则运行中的端口与断开连接或已禁用的端口获得的队列缓冲区数量相同。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Tx Manager 名称。</ArgTableRow>
<ArgTableRow arg="queue-buffers" typ="alt { queue-buffers-pct: num [ .. 100]
, queue-buffers-byte: num [1536 .. 67108864]
 }">分配给与此 Tx Manager 关联的所有端口的硬件 Tx 缓冲区总数。除 **auto** 外的任何值都不会按端口数量进行缩放。例如，如果 queue-buffers=30%，且有 3 个端口使用此 Tx Manager，则每个端口分别获得可用资源总量的 10%。向该 Tx Manager 再添加两个端口后，每个端口的缓冲区将降至 6%（30/5）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-id" typ="num"></ArgTableRow>
</ArgTable>
