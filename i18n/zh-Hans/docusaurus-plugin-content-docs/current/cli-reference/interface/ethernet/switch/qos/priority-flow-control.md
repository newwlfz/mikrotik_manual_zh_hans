---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/priority-flow-control"
sidebar_position: 4
title: "priority-flow-control"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/priority-flow-control
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/priority-flow-control
**系统能力：** rbswitch and crs_prestera and !prestera-ac3
**类型：** 目录

[PFC](../../../../../bridging-and-switching/quality-of-service.md#priority-based-flow-control-pfc) 配置按配置文件组织。不同交换机端口可分配至不同的 PFC 配置文件。硬件 Tx 管理器的最大数量取决于交换机芯片型号。名为“**disabled**”的内置配置文件无法更改。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="*" typ="default">内置默认条目。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">该条目已卸载到交换芯片。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1">PFC 配置文件的用户自定义名称。</ArgTableRow>
<ArgTableRow arg="traffic-class" typ="multi { array-id, tc: num [ .. 7]
 }" mandatory="1">已启用 PFC 的流量类别列表。</ArgTableRow>
<ArgTableRow arg="rx" typ="bool">启用接收 PFC 帧。收到的 PFC 帧会使接收该 PFC 帧的端口上的特定优先级队列暂停，暂停时长为该 PFC 帧指定的持续时间。禁用 rx 将禁用队列暂停。</ArgTableRow>
<ArgTableRow arg="tx" typ="bool">启用发送 PFC 帧。</ArgTableRow>
<ArgTableRow arg="pause-threshold" typ="alt { pause-threshold-pct: num [ .. 100]
, pause-threshold-byte: num [1536 .. ]
 }">当已入队数据包的总大小达到此阈值时，发送暂停帧（XOFF）。已入队数据包按入口端口计数。仅在 **tx=yes** 时生效。该值可以以字节为单位显式指定，也可以表示为无损池的百分比（无量纲时使用 `/interface/ethernet/switch/qos/monitor` 中的 `lossless-pool-byte-cap` 作为基准）。当值为 `auto`（默认）时，RouterOS 会选择在大多数配置下都能正常工作的阈值。交换机仅暂停达到阈值的入口端口，前提是整个无损池仍低于其全局上限。达到该上限时，交换机会同时暂停所有端口（全局 XOFF），以防止数据包丢弃。在采用动态缓冲区分配的交换芯片上（例如 CRS504 上的芯片），全局上限较为保守：请将阈值保持在 50% 以下，最好为 25% 或更低。同时发生拥塞的端口的缓冲区占用量会累加，因此当多个配置了高阈值的端口可能同时拥塞时，请降低阈值。在采用动态缓冲区分配的交换芯片上（例如 CRS804 上的芯片），交换机会使用空闲无损池中最接近的可用份额（即字节值除以 `/interface/ethernet/switch/qos/monitor` 中的 `lossless-pool-byte-cap`），因此阈值会随着无损池被填满而缩小。这类芯片仅支持少量份额，因此相近的值会得到相同的阈值。</ArgTableRow>
<ArgTableRow arg="resume-threshold" typ="alt { resume-threshold-pct: num [ .. 100]
, resume-threshold-byte: num [256 .. ]
 }">当已入队数据包的总大小降至低于 **pause-threshold** 此数值时，发送恢复帧（XON）。例如，当 `pause-threshold=128KiB` 且 `resume-threshold=32KiB` 时，恢复帧会在 96 KiB 时发送。已入队数据包按入口端口计数。仅在 **tx=yes** 时生效。该值不能超过 **pause-threshold**。该值可以以字节为单位显式指定，也可以表示为无损池的百分比（以 `/interface/ethernet/switch/qos/monitor` 中的 `lossless-pool-byte-cap` 为基准）。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="hw-id" typ="num">交换芯片中该条目的 ID。</ArgTableRow>
</ArgTable>
