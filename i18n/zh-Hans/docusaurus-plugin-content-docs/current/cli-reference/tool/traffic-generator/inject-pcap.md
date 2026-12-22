---
sidebar_key: "cli-reference/tool/traffic-generator/inject-pcap"
sidebar_position: 1
title: "inject-pcap"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/inject-pcap
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/inject-pcap 
**类型：** Command
在接口上重放来自 PCAP 或 PCAPNG 文件的数据包。PCAPNG 是[嗅探工具](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)保存捕获数据时使用的格式。

帧必须不超过接口 L2MTU 加上 14 字节以太网头的长度。重放在遇到超出该长度的帧时停止，命令将失败并显示 `inject failed at packet <n>, length <len>`。计数器记录的是该帧之前已发送的帧数。失败的帧以及其余的捕获内容都不会发送。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">重放捕获数据包所使用的接口。</ArgTableRow>
<ArgTableRow arg="pcap-file" typ="file">路由器上存储的 PCAP 或 PCAPNG 文件的名称。</ArgTableRow>
<ArgTableRow arg="speed-multiplier" typ="num">相对于捕获速率的重放速度倍率（1 表示实时重放）。</ArgTableRow>
<ArgTableRow arg="loop" typ="bool">是否循环重放捕获内容。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="iteration" typ="num">当前重放迭代编号（循环模式下）。</ArgTableRow>
<ArgTableRow arg="tx-packets" typ="num">目前已重放的数据包。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">目前已重放的字节数。</ArgTableRow>
</ArgTable>
