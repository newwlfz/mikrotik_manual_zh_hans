---
title: "save"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/sniffer/save
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T00:41:59.131Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

请提供需要翻译的 RouterOS 文档内容（可包含标题、段落、列表、表格、代码块等），我会按照原有块结构将其翻译为简体中文，并保留所有命令、参数名、路径、锚点和产品名不变。

将内存中的数据包写入文件。自 RouterOS 7.20 起，该文件始终为 pcapng 格式，即使扩展名为 `.pcap`；其中包含每个数据包的接口名称、方向和纳秒时间戳。参阅 [数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">Name of the file to write, for example `capture.pcap`.</ArgTableRow>
</ArgTable>
