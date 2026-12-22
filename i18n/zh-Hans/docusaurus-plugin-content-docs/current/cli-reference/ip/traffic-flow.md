---
sidebar_key: "cli-reference/ip/traffic-flow"
title: "traffic-flow"
source: https://manual.mikrotik.com/docs/cli-reference/ip/traffic-flow
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/traffic-flow
**类型：** 设置目录
Traffic-Flow（兼容 NetFlow/IPFIX）配置。使用 `enabled=yes` 启用它，并在 [`target`](./traffic-flow/target.md) 下添加导出目标。流仅经过路由器的 CPU 路径，因此无法导出 HW-offloaded 流量。请参阅 [Traffic Flow](./traffic-flow.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用或禁用 Traffic-Flow 服务</ArgTableRow>
<ArgTableRow arg="interfaces" typ="multi { array-id, interface-or-list: alt { interface: iface_enum { local:0, all:0xFFFFFFFF }
, interface-list: enum
 }
 }">以逗号分隔的接口名称（或 `all`），用于统计经这些接口转发的流量</ArgTableRow>
<ArgTableRow arg="cache-entries" typ="enum (1k | 2k | 4k | 8k | 16k | 32k | 64k | 128k | 256k | 512k | 1M | 2M | 4M | 8M | 16M | 32M) { 1k:0x400, 2k:0x800, 4k:0x1000, 8k:0x2000, 16k:0x4000, 32k:0x8000, 64k:0x10000, 128k:0x20000, 256k:0x40000, 512k:0x80000, 1M:0x100000, 2M:0x200000, 4M:0x400000, 8M:0x800000, 16M:0x1000000, 32M:0x2000000 }">同时保存在内存中的流记录数量（默认值取决于设备内存：较大规格的设备为 256k，最小规格的设备最低为 4k）</ArgTableRow>
<ArgTableRow arg="active-flow-timeout" typ="time">流的最大生存时间，即使数据包持续匹配该流也是如此；超过此时间后，该流将过期并被导出。默认值：30m</ArgTableRow>
<ArgTableRow arg="inactive-flow-timeout" typ="time">流在此时间内未收到数据包即过期并导出；下一个数据包将启动新流。如果超时设置过小，可能创建大量流并导致缓冲区溢出。默认：15s</ArgTableRow>
<ArgTableRow arg="packet-sampling" typ="bool">启用数据包采样：仅根据 `sampling-interval` 和 `sampling-space` 统计数据包</ArgTableRow>
<ArgTableRow arg="sampling-interval" typ="num">每个采样周期中采样的连续数据包数量</ArgTableRow>
<ArgTableRow arg="sampling-space" typ="num">每个采样周期中省略的连续数据包数量</ArgTableRow>
</ArgTable>
