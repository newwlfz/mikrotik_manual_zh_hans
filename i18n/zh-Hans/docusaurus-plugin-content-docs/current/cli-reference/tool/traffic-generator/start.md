---
sidebar_key: "cli-reference/tool/traffic-generator/start"
sidebar_position: 7
title: "start"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/start
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/start 
**类型：** 命令
在后台启动流量生成器。所有参数都会覆盖 stream 和 packet template 中配置的值（与 quick command 中相同）。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="test-id" typ="num">Test session ID (see the general traffic-generator menu).</ArgTableRow>
<ArgTableRow arg="measure-out-of-order" typ="bool">Whether out-of-order received packets are measured and reported for this test.</ArgTableRow>
<ArgTableRow arg="cpu-core" typ="multi { array-id, array-id, cpu-core: range [0 .. 255]
 }">CPU core or range of cores (0-255) the streams are pinned to, for multi-core tests.</ArgTableRow>
<ArgTableRow arg="stream" typ="multi { stream: enum
 }">Names of the streams to start.</ArgTableRow>
<ArgTableRow arg="port" typ="multi { port: enum
 }">Ports to start transmitting from.</ArgTableRow>
<ArgTableRow arg="interface" typ="multi { port: iface_enum
 }">Interfaces to start transmitting from; a port is implied for each.</ArgTableRow>
<ArgTableRow arg="id" typ="multi { id: num [0 .. 255]
 }">Stream IDs to start.</ArgTableRow>
<ArgTableRow arg="packet-size" typ="multi { array-id, array-id, packet-size: range [1 .. 65535]
 }">Override the generated packet size (in bytes); a range generates random sizes.</ArgTableRow>
<ArgTableRow arg="pps" typ="multi { pps: num
 }">Override the packets-per-second rate.</ArgTableRow>
<ArgTableRow arg="mbps" typ="multi { mbps: num
 }">Override the megabits-per-second rate.</ArgTableRow>
<ArgTableRow arg="tx-template" typ="multi { tx-template: enum
 }">Override the packet templates used as the packet content source (up to 16).</ArgTableRow>
<ArgTableRow arg="packet-count" typ="multi { packet-count: num
 }">Override the number of packets to transmit.</ArgTableRow>
</ArgTable>
