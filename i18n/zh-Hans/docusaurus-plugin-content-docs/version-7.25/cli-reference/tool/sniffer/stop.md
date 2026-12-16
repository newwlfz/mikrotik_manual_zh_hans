---
title: "stop"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/sniffer/stop
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T00:41:59.131Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## tool/sniffer/stop
**类型：** 命令

停止嗅探器。捕获的数据包在内存中保留 10 分钟，或保留至下一次执行 [`start`](/docs/cli-reference/tool/sniffer/start)：在 [`packet`](/docs/cli-reference/tool/sniffer/packet)、[`protocol`](/docs/cli-reference/tool/sniffer/protocol)、[`host`](/docs/cli-reference/tool/sniffer/host) 和 [`connection`](/docs/cli-reference/tool/sniffer/connection) 中列出数据包，或使用 [`save`](/docs/cli-reference/tool/sniffer/save) 将数据包写入文件。
