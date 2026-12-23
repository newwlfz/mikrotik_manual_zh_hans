---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/settings"
sidebar_position: 7
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos/settings 
**系统能力：** rbswitch and crs_prestera
**类型：** Settings Directory

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="multicast-buffers" typ="num">多播流量的最大数据包缓冲区数量（占总缓冲区内存的百分比）。</ArgTableRow>
<ArgTableRow arg="mirror-buffers" typ="num" syscap="!switch-marvell">[镜像](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#mirroring)流量的最大数据包缓冲区数量（占总缓冲区内存的百分比）。</ArgTableRow>
<ArgTableRow arg="mirror-profile" typ="enum">要为[镜像](/docs/cli-reference/interface/ethernet/switch/qos/profile)数据包分配的 [QoS 配置文件](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#mirroring)名称。</ArgTableRow>
<ArgTableRow arg="shared-buffers" typ="num">
端口之间共享的最大数据包缓冲区数量（占总缓冲区内存的百分比）。将其设置为 0 会禁用缓冲区共享。剩余的缓冲区内存将在端口之间分配。
在使用**动态缓冲区**的新一代交换芯片上，所有缓冲区均被视为共享。交换芯片会根据当前拥塞程度自动调整端口和队列的缓冲区限制。使用 auto 值可使设备利用 100% 的可用缓冲区内存，在大多数场景下这是推荐的设置。在对延迟的要求高于避免丢包的特殊用例中，可以手动降低缓冲区限制。
</ArgTableRow>
<ArgTableRow arg="lossless-buffers" typ="num" syscap="!prestera-ac3">如果设备支持多个共享缓冲区池，此设置用于调整无损池的大小（占共享缓冲区内存的百分比，其中 100% 表示由 `shared-buffers` 设置分配的全部共享缓冲区）。例如，如果 shared-buffers=50 且 lossless-buffers=80，无损池获得总缓冲区内存的 40%（50% 的 80%，即“0.8 * 0.5 = 0.4”），有损池获得剩余 10% 的共享缓冲区。当使用无损流量类别时，`auto` 会在有损池和无损池之间平均分配共享缓冲区，因此无损池获得一半的共享缓冲区。显式设置该值可为无损池分配不同份额，例如 `lossless-buffers=100%` 可让其获得全部共享缓冲区。</ArgTableRow>
<ArgTableRow arg="lossless-traffic-class" typ="multi { array-id, tc: num [ .. 7]
 }" syscap="!prestera-ac3">无损流量类别列表。使用 `auto`（默认）时，已启用的 PFC 配置文件的流量类别为无损。流量类别适用于整个交换机：启用了 PFC 配置文件的类别为无损，并在每个端口上使用无损池，即使端口设置了 `pfc=disabled` 也是如此。要使此类类别变为有损，请禁用其 PFC 配置文件或显式设置此列表。</ArgTableRow>
<ArgTableRow arg="cut-through" typ="bool" syscap="switch-marvell">对符合条件的数据包使用直通处理模式</ArgTableRow>
<ArgTableRow arg="cut-through-pcp" typ="multi { array-id, pcp: num [ .. 7]
 }" syscap="switch-marvell">允许使用直通转发的外层 VLAN 标签的 PCP 值</ArgTableRow>
<ArgTableRow arg="wred-threshold" typ="enum (low | medium | high) { low:1, medium:2, high:3 }" syscap="!prestera-ac3">
用于设置填充队列何时开始随机尾部丢弃或 ECN 标记的余量：余量越大，开始得越早。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会按该余量降低其共享上限（`/interface/ethernet/switch/qos/port/print usage` 中的 `queueX-shared-packet-cap`、`queueX-shared-byte-cap`），丢弃或标记在超过降低后的上限时开始。在具有 Dynamic Buffers 的交换芯片上，该设置用于选择开始时的相对队列填充水平。该阈值适用于使用共享缓冲区的队列（`use-shared-buffers=yes`，或具有 **Dynamic Buffers** 的交换芯片上的每个队列），并且已启用 [Weighted Random Early Detection](/docs/bridging-and-switching/quality-of-service#weighted-random-early-detection-wred)（`wred=yes`）或 [ECN 标记](/docs/bridging-and-switching/quality-of-service#explicit-congestion-notification-ecn)（`ecn=yes`）。ECN 标记使用 WRED 机制：交换机会在 WRED 原本要丢弃的数据包上添加 CE 标记。它不需要 `wred=yes`。队列缓冲区填充水平越高，WRED 丢弃数据包或 ECN 标记数据包的概率就越高。
- `low` - 最小余量：丢弃和标记开始得较晚。
- `medium`（默认）
- `high` - 最大余量：丢弃和标记开始得较早。
在某些配置中，这些值会在同一位置开始丢弃或标记。在没有 Dynamic Buffers 的交换芯片上，共享上限不能低于某个最小值：当 `medium` 已经达到该值时，`high` 不会进一步降低上限，而更大的 `shared-buffers` 或 `lossless-buffers` 值会使它们再次产生差异。在具有 Dynamic Buffers 的交换芯片上，芯片仅支持少数几个填充水平，因此在较低的 PFC 暂停阈值下，所有值都可能映射到同一水平。
</ArgTableRow>
</ArgTable>
