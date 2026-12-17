---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/priority-flow-control"
sidebar_position: 4
title: "priority-flow-control"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/priority-flow-control
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:07:38.462Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos/priority-flow-control
**系统能力：** rbswitch and crs_prestera and !prestera-ac3
**类型：** 目录

[PFC](/docs/bridging-and-switching/quality-of-service#priority-based-flow-control-pfc) 配置按配置文件组织。不同交换机端口可分配至不同的 PFC 配置文件。硬件 Tx 管理器的最大数量取决于交换机芯片型号。名为“**disabled**”的内置配置文件无法更改。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">The user-defined name of the PFC profile.</ArgTableRow>
<ArgTableRow arg="traffic-class" typ="multi { array-id, tc: num [ .. 7]
 }" mandatory="1">The list of PFC-enabled traffic classes.</ArgTableRow>
<ArgTableRow arg="rx" typ="bool">Enables receiving of PFC frames. The received PFC frame pauses the specific priority queues on the port that received the PFC frame for the duration specified by the PFC frame. Disabling rx disables queue pausing.</ArgTableRow>
<ArgTableRow arg="tx" typ="bool">Enables transmission of PFC frames.</ArgTableRow>
<ArgTableRow arg="pause-threshold" typ="alt { pause-threshold-pct: num [ .. 100]
, pause-threshold-byte: num [1536 .. ]
 }">Transmits a pause frame (XOFF) when the total size of enqueued packets reaches this threshold. Enqueued packets are counted per ingress port. Applies only when **tx=yes**. The value can be given either explicitly in bytes or in percent of the lossless pool (`lossless-pool-byte-cap` in `/interface/ethernet/switch/qos/monitor`). With `auto` (default), RouterOS chooses a threshold that works in most configurations. The switch pauses only the ingress ports that reach the threshold, as long as the whole lossless pool stays below its global limit. At that limit, the switch pauses all ports at the same time (global XOFF) to prevent packet drops. On switch chips without dynamic buffer allocation, such as the one in the CRS504, the global limit is conservative: keep the threshold below 50%, preferably at 25% or less. The buffer use of ports that congest at the same time adds up, so lower the threshold when several ports with high thresholds can congest together. On switch chips with dynamic buffer allocation, such as the one in the CRS804, the switch applies the closest available share of the free lossless pool (a byte value divided by `lossless-pool-byte-cap` of `/interface/ethernet/switch/qos/monitor`), so the threshold shrinks as the pool fills. These chips support only a few shares, so close values give the same threshold.</ArgTableRow>
<ArgTableRow arg="resume-threshold" typ="alt { resume-threshold-pct: num [ .. 100]
, resume-threshold-byte: num [256 .. ]
 }">Transmits a resume frame (XON) when the total size of enqueued packets drops this far below **pause-threshold**. For example, with `pause-threshold=128KiB` and `resume-threshold=32KiB`, the resume frame is sent at 96 KiB. Enqueued packets are counted per ingress port. Applies only when **tx=yes**. The value cannot exceed **pause-threshold**. The value can be given either explicitly in bytes or in percent of the lossless pool (`lossless-pool-byte-cap` in `/interface/ethernet/switch/qos/monitor`).</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-id" typ="num"></ArgTableRow>
</ArgTable>
