---
sidebar_key: "cli-reference/interface/wifi/sniffer"
sidebar_position: 25
title: "sniffer"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/sniffer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/sniffer
**类型：** 命令

在 Wi-Fi 接口的信道上捕获 802.11 帧，并显示、保存到 pcap 文件，或通过 TZSP 流式传输这些帧。第一个参数为接口，`duration` 用于在指定时间后停止。无线射频需要 `sniffer` 硬件能力。请参阅 [WiFi](../wireless.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="stream-address" typ="address (flags=46v)">使用 TZSP 协议将捕获的帧流式传输到的目标地址。默认：none（不进行流式传输）。</ArgTableRow>
<ArgTableRow arg="stream-rate" typ="num">TZSP 流的速率上限（每秒帧数）。</ArgTableRow>
<ArgTableRow arg="stream-port" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="pcap-file" typ="string" unset="1">用于保存捕获帧的文件名。默认：none（不保存文件）。</ArgTableRow>
<ArgTableRow arg="pcap-size-limit" typ="num" unset="1">捕获文件的大小上限，单位为字节。文件达到该上限后，不再添加帧。默认：none。</ArgTableRow>
<ArgTableRow arg="filter" typ="string" unset="1">过滤表达式：仅显示、保存或流式传输匹配的帧，类似于 libpcap 过滤器。它匹配地址字段（`addr1`、`addr2`、`addr3`）、帧类型和子类型，以及 `beacon`（`type == 0 && subtype == 8`）等快捷方式，还有 `to-ds`、`from-ds`、`retry`、`power` 和 `protected` 标志。运算符：`==`、`!=`、`&&`、`||`，以及用于分组的圆括号。</ArgTableRow>
<ArgTableRow arg="show-frame" typ="enum (no | yes | radiotap)" unset="1"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="num" typ="num"></ArgTableRow>
<ArgTableRow arg="wlan.addr1" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="wlan.addr2" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="wlan.addr3" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="size" typ="num"></ArgTableRow>
<ArgTableRow arg="type" typ="string"></ArgTableRow>
<ArgTableRow arg="ssid" typ="string"></ArgTableRow>
<ArgTableRow arg="raw" typ="string"></ArgTableRow>
</ArgTable>
