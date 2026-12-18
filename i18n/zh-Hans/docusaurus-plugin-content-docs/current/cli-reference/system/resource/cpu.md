---
sidebar_key: "cli-reference/system/resource/cpu"
sidebar_position: 1
title: "cpu"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/cpu
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource/cpu
**类型：** Directory
系统资源计数器中各 CPU 的使用率明细。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="string">Identification number of the CPU whose usage is shown</ArgTableRow>
<ArgTableRow arg="load" typ="num">CPU usage in percent</ArgTableRow>
<ArgTableRow arg="irq" typ="num">IRQ usage in percent</ArgTableRow>
<ArgTableRow arg="disk" typ="num">Disk usage in percent</ArgTableRow>
</ArgTable>
