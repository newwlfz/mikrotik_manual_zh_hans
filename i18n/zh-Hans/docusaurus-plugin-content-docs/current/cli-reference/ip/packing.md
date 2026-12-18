---
sidebar_key: "cli-reference/ip/packing"
sidebar_position: 15
title: "packing"
source: https://manual.mikrotik.com/docs/cli-reference/ip/packing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:49:45.496Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/packing 
**类型：** 目录

打包规则将接口的出站数据包聚合为更大的数据包，可选压缩，并在接收端解包。两台路由器都需要在该接口上启用邻居发现。路由器通过打包链路发起的 TCP 连接会失败，详情请参阅 [IP Packing](/docs/system-information-and-utilities/ip-packing)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Packing rule is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">Interface on which to aggregate or compress outgoing packets and unpack incoming ones. The router packs only toward a neighbor that announces unpacking through neighbor discovery, so discovery must run on this interface on both routers. Both routers must be configured symmetrically.</ArgTableRow>
<ArgTableRow arg="packing" typ="enum (none | simple | compress-headers | compress-all) { none:0x00, simple:0x01, compress-headers:0x03, compress-all:0x07 }">
Action to perform on outgoing packets:
- `none` (default) - Send packets as they are.
- `simple` - Aggregate packets only.
- `compress-headers` - Aggregate packets and compress their headers; leave the payload unchanged.
- `compress-all` - Aggregate packets and compress headers and payload.
</ArgTableRow>
<ArgTableRow arg="unpacking" typ="enum (none | simple | compress-headers | compress-all) { none:0x00, simple:0x01, compress-headers:0x03, compress-all:0x07 }">
Action to perform on incoming packets. The router announces this setting to its neighbors (the `unpack` field in `/ip/neighbor`):
- `none` (default) - Do nothing with received packets.
- `simple` - Unpack aggregated packets.
- `compress-headers` - Unpack aggregated packets and decompress headers.
- `compress-all` - Unpack aggregated packets and decompress headers and payload.
</ArgTableRow>
<ArgTableRow arg="aggregated-size" typ="num">Size in bytes that packing tries to reach before it sends an aggregated packet. Packing waits to fill packets, so it adds delay on the link. Range: 20..16384. Default: 1500.</ArgTableRow>
</ArgTable>
