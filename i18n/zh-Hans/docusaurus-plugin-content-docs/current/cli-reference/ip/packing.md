---
sidebar_key: "cli-reference/ip/packing"
sidebar_position: 15
title: "packing"
source: https://manual.mikrotik.com/docs/cli-reference/ip/packing
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/packing 
**类型：** Directory

打包规则将接口的出站数据包聚合为更大的数据包，可选压缩，并在接收端解包。两台路由器都需要在该接口上启用邻居发现。路由器通过打包链路发起的 TCP 连接会失败，详情请参阅 [IP Packing](/docs/system-information-and-utilities/ip-packing)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">打包规则已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">用于聚合或压缩出站数据包以及解包入站数据包的接口。路由器仅向通过邻居发现通告支持解包的邻居进行打包，因此两台路由器上的此接口都必须运行邻居发现。两台路由器必须进行对称配置。</ArgTableRow>
<ArgTableRow arg="packing" typ="enum (none | simple | compress-headers | compress-all) { none:0x00, simple:0x01, compress-headers:0x03, compress-all:0x07 }">
对出站数据包执行的操作：
- `none`（默认）- 按原样发送数据包。
- `simple` - 仅聚合数据包。
- `compress-headers` - 聚合数据包并压缩其报头；有效载荷保持不变。
- `compress-all` - 聚合数据包并压缩报头和有效载荷。
</ArgTableRow>
<ArgTableRow arg="unpacking" typ="enum (none | simple | compress-headers | compress-all) { none:0x00, simple:0x01, compress-headers:0x03, compress-all:0x07 }">
对入站数据包执行的操作。路由器将此设置通告给其邻居（`/ip/neighbor` 中的 `unpack` 字段）：
- `none`（默认）- 对接收到的数据包不执行任何操作。
- `simple` - 解包聚合后的数据包。
- `compress-headers` - 解包聚合后的数据包并解压报头。
- `compress-all` - 解包聚合后的数据包并解压报头和有效载荷。
</ArgTableRow>
<ArgTableRow arg="aggregated-size" typ="num">打包在发送聚合数据包之前尝试达到的字节大小。打包会等待数据包填满，因此会增加链路延迟。范围：20..16384。默认值：1500。</ArgTableRow>
</ArgTable>
