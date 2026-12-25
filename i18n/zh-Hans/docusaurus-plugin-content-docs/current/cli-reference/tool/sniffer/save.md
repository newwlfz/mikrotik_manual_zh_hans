---
sidebar_key: "cli-reference/tool/sniffer/save"
sidebar_position: 6
title: "save"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/save
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T04:00:30.262Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "llm"
---

-----------

## tool/sniffer/save 
**类型：** 命令

将内存中的数据包写入文件。自 RouterOS 7.20 起，该文件始终为 pcapng 格式，即使扩展名为 `.pcap`；其中包含每个数据包的接口名称、方向和纳秒时间戳。参阅 [数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="file-name" typ="file">要写入的文件名，例如 `capture.pcap`。</ArgTableRow>
</ArgTable>
