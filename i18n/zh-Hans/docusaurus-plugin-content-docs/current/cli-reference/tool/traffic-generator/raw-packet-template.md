---
sidebar_key: "cli-reference/tool/traffic-generator/raw-packet-template"
sidebar_position: 6
title: "raw-packet-template"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/raw-packet-template
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/raw-packet-template 
**类型：** 目录
从原始头部字符串构建数据包内容。当需要 packet-template 构建器无法表达的底层数据包时，可使用本功能。请参阅 [Traffic Generator](../../../diagnostics-monitoring-and-troubleshooting.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">RAW 数据包模板的描述性名称。</ArgTableRow>
<ArgTableRow arg="port" typ="enum">数据包发出时经过的端口（来自 port 菜单）的名称。</ArgTableRow>
<ArgTableRow arg="header" typ="string">以十六进制字符串表示的 RAW 数据包头；它完整定义头部栈。</ArgTableRow>
<ArgTableRow arg="data" typ="enum (uninitialized | random | specific-byte | incrementing) { uninitialized:0, random:1, specific-byte:2, incrementing:3 }">数据包有效载荷（头部之后的部分）的填充方式：uninitialized（不进行零填充；速度最快）、specific-byte（配合 data-byte）、incrementing（字节依次为 00 01 02 ...）、random（随机字节；速度最慢）。</ArgTableRow>
<ArgTableRow arg="data-byte" typ="num">当 data=specific-byte 时，用于填充载荷的字节。</ArgTableRow>
<ArgTableRow arg="random-byte-offsets-and-masks" typ="multi { array-id, array-id, offset-and-mask: composite { offset: num [ .. 256]
, mask: num [ .. 255]
 }
 }">数据包中的字节偏移，每个都带有一个位掩码，在这些字节偏移处填充随机值。</ArgTableRow>
<ArgTableRow arg="random-ranges" typ="object { random-range: super { offset: num [ .. 256]
, [width] :enum (8 | 16 | 32) { 8:8, 16:16, 32:32 }
, [range] :range
 }
 }">给定字节偏移处的字段用随机值填充：`width` 设置字段大小（8、16 或 32 位），`range` 设置值的范围。</ArgTableRow>
<ArgTableRow arg="ip-header-offset" typ="multi { ip-header-offset: num [ .. 65535]
 }">IPv4 头部在数据包中的字节偏移，以便生成器能够定位并解析它。</ArgTableRow>
<ArgTableRow arg="ipv6-header-offset" typ="multi { ipv6-header-offset: num [ .. 65535]
 }">数据包内 IPv6 头的字节偏移量。</ArgTableRow>
<ArgTableRow arg="udp-header-offset" typ="multi { udp-header-offset: num [ .. 65535]
 }">数据包内 UDP 头的字节偏移量。</ArgTableRow>
<ArgTableRow arg="udp-compute-checksum" typ="multi { udp-compute-checksum: bool
 }">是否由生成器计算 UDP 校验和。</ArgTableRow>
<ArgTableRow arg="tcp-header-offset" typ="multi { tcp-header-offset: num [ .. 65535]
 }">数据包内 TCP 头的字节偏移量。</ArgTableRow>
<ArgTableRow arg="special-footer" typ="bool">是否在生成的数据包后附加特殊尾部。</ArgTableRow>
<ArgTableRow arg="compute-checksum-from-offset" typ="num">计算 2 字节校验和的起始字节偏移量；例如 14 表示跳过以太网头。no-checksum 用于禁用校验和。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="header-length" typ="num">数据包头部的总长度，单位为字节。</ArgTableRow>
</ArgTable>
