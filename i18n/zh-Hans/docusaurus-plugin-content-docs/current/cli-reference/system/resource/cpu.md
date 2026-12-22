---
sidebar_key: "cli-reference/system/resource/cpu"
sidebar_position: 1
title: "cpu"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/cpu
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource/cpu
**类型：** Directory
系统资源计数器中各 CPU 的使用率明细。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="string">显示其使用率的 CPU 的标识号</ArgTableRow>
<ArgTableRow arg="load" typ="num">CPU 使用率（百分比）</ArgTableRow>
<ArgTableRow arg="irq" typ="num">IRQ 使用率（百分比）</ArgTableRow>
<ArgTableRow arg="disk" typ="num">磁盘使用率（百分比）</ArgTableRow>
</ArgTable>
