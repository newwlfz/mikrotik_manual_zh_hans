---
sidebar_key: "cli-reference/tool/traffic-generator/inject-pcap"
sidebar_position: 1
title: "inject-pcap"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/inject-pcap
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:22:55.830Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## tool/traffic-generator/inject-pcap 
**类型：** Command
在接口上重放来自 PCAP 或 PCAPNG 文件的数据包。PCAPNG 是[嗅探工具](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)保存捕获数据时使用的格式。

帧必须不超过接口 L2MTU 加上 14 字节以太网头的长度。重放在遇到超出该长度的帧时停止，命令将失败并显示 `inject failed at packet <n>, length <len>`。计数器记录的是该帧之前已发送的帧数。失败的帧以及其余的捕获内容都不会发送。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface the captured packets are replayed on.</ArgTableRow>
<ArgTableRow arg="pcap-file" typ="file">Name of a PCAP or PCAPNG file stored on the router.</ArgTableRow>
<ArgTableRow arg="speed-multiplier" typ="num">Replay speed multiplier relative to the capture rate (1 replays in real time).</ArgTableRow>
<ArgTableRow arg="loop" typ="bool">Whether the capture is replayed in a loop.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="iteration" typ="num">Current replay iteration number (in loop mode).</ArgTableRow>
<ArgTableRow arg="tx-packets" typ="num">Packets replayed so far.</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">Bytes replayed so far.</ArgTableRow>
</ArgTable>
