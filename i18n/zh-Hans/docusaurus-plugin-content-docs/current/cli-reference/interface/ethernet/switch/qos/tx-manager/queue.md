---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/tx-manager/queue"
sidebar_position: 1
title: "queue"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/tx-manager/queue
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos/tx-manager/queue 
**系统能力：** rbswitch and crs_prestera
**类型：** Directory

每个端口有八个 Tx 队列。指定的 Tx Manager 控制数据包入队并调度发送顺序。每个队列可设为严格优先级（流量类别最高的数据包始终优先发送），也可与其他队列组合，采用加权轮询 Tx 调度。

创建 Tx Manager 会自动创建全部八个对应的队列调度器。

:::danger
在 offload 过程中，更改 Tx Manager 或队列的任何属性都会完全停止流量入队和发送。设备转发流量期间预计会出现临时丢包。
:::

:::danger
在某些设备型号上，受硬件限制，在一个队列上启用 ECN 会同时打开所有队列上支持 ECN 的数据包的 CE 标记。此时，尽管 `ecn=no`，仍为 `ecn-actual=yes`。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="schedule" typ="enum (strict-priority | low-priority-group | high-priority-group) { strict-priority:0, low-priority-group:1, high-priority-group:2 }">
按流量类别的严格优先级调度 tx，或在组内以轮询方式调度。
- strict-priority - 相应队列中的数据包始终先于优先级更低的流量类别被调度。在当前队列清空之前，不会发送优先级更低的流量类别中的数据包。
- high-priority-group - 组内所有队列采用加权轮询原则一起调度。例如，如果 TC5 的权重为 4、TC4 为 3、TC3 为 2，那么调度器在一个轮次中从 queue5 发送 4 个数据包、从 Q4 发送 3 个数据包、从 Q3 发送 2 个数据包。为降低延迟，每个轮次会在组内所有队列之间进行“切片”。换言之，上述示例中每个轮次的数据包顺序为“Q5, Q4, Q3, Q5, Q4, Q3, Q5, Q4, Q5”。
- low-priority-group - 逻辑与 high-priority-group 类似，但只有在 high-priority-group 中的所有队列均为空时，才会调度 low-priority-group。
</ArgTableRow>
<ArgTableRow arg="weight" typ="num">当流量类别是某个调度组的成员时，该字段表示其权重值。在严格优先级调度下不使用该字段。</ArgTableRow>
<ArgTableRow arg="queue-buffers" typ="alt { queue-buffers-pct: num [ .. 100]
, queue-buffers-byte: num [1536 .. 67108864]
 }" syscap="!switch-marvell">分配给该队列的硬件 Tx 缓冲区数量。除 **auto** 之外的任何值都不按端口数量进行缩放，即该值会在与 Tx Manager 关联的端口之间拆分。以百分比给出时，表示 tx-manager 的 queue-buffers 值的百分比。</ArgTableRow>
<ArgTableRow arg="use-shared-buffers" typ="bool" syscap="!switch-marvell">允许队列在 **queue-buffers** 已满时使用共享缓冲池。如果队列已满且共享缓冲区已禁用，数据包将被丢弃。如果共享缓冲区已启用，队列最多可从共享池使用 **shared-packet-cap** 个数据包，或使用池容量（`lossy-pool-packet-cap`、`lossless-pool-packet-cap`，参见 [QoS 监视器](/docs/cli-reference/interface/ethernet/switch/qos/monitor)）。</ArgTableRow>
<ArgTableRow arg="wred" typ="bool" syscap="!prestera-ac3">启用或禁用指定队列的[加权随机早期检测](/docs/bridging-and-switching/quality-of-service#weighted-random-early-detection-wred)。对于不支持 Dynamic Buffers 的交换芯片，启用该功能会按 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中 `wred-threshold` 设定的余量降低队列的共享上限（`/interface/ethernet/switch/qos/port/print usage` 中的 `queueX-shared-byte-cap`）。</ArgTableRow>
<ArgTableRow arg="ecn" typ="bool" syscap="!prestera-ac3">启用或禁用对发送数据包的 ECN 标记。交换机会将该队列中的非 ECT 数据包视为有损，即使在无损流量类别中也是如此，并在拥塞时于 PFC 暂停发送方之前将其丢弃。ECN 标记使用 WRED 机制和 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`：交换机会在 WRED 本应丢弃数据包的位置对其进行标记。该功能不需要 `wred=yes`。对于不支持 Dynamic Buffers 的交换芯片，启用该功能会像 WRED 一样降低队列的共享上限。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="tx-manager" typ="enum">关联的 Tx Manager</ArgTableRow>
<ArgTableRow arg="traffic-class" typ="num">调度器控制的流量类别（tc0..tc7）及相应的端口队列（queue0..queue7）。</ArgTableRow>
<ArgTableRow arg="wred-actual" typ="bool" syscap="!prestera-ac3">队列的 WRED 机制是否处于活动状态。在没有 Dynamic Buffers 的交换机芯片上，当仅设置 `ecn=yes` 时，该值也为 `yes`，因为 ECN 标记使用 WRED 机制。</ArgTableRow>
<ArgTableRow arg="ecn-actual" typ="bool" syscap="!prestera-ac3">实际 ECN 值</ArgTableRow>
</ArgTable>
