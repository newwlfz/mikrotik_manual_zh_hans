---
sidebar_key: "cli-reference/system/resource/irq/rps"
sidebar_position: 1
title: "rps"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/irq/rps
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource/irq/rps 
**系统能力：** rps
**类型：** Directory
Receive Packet Steering (RPS) 条目：每个条目为其接口启用 RPS（该接口接收路径的数据包处理工作由软件分摊到各 CPU 核心）。有关 RPS 何时能带来收益，请参阅[资源指南](../../../../diagnostics-monitoring-and-troubleshooting.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">禁用条目（此接口的 RPS 转向已关闭）</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">接收路径已转向的接口</ArgTableRow>
</ArgTable>
