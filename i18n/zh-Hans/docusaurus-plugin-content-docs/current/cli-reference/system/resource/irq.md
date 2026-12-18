---
sidebar_key: "cli-reference/system/resource/irq"
title: "irq"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/irq
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource/irq 
**类型：** Directory
按中断源统计的 IRQ 计数器。使用 `cpu=auto` 时，IRQ 处理按中断计数进行均衡（NAPI 辅助）；仅在需要时将 IRQ 绑定到固定核心。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="o" typ="read-only">read-only (the CPU assignment is fixed by the hardware)</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="num">The CPU the IRQ is pinned to; `auto` lets the scheduler balance by interrupt counts</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="irq" typ="num">IRQ identification number</ArgTableRow>
<ArgTableRow arg="users" typ="object { user: alt { interface: iface_enum
, other: string
 }
 }">Process/driver bound to the IRQ</ArgTableRow>
<ArgTableRow arg="active-cpu" typ="num">The CPU currently serving the IRQ on multicore systems</ArgTableRow>
<ArgTableRow arg="count" typ="num">The number of interrupts handled (on ethernet interfaces interrupt = packet)</ArgTableRow>
<ArgTableRow arg="per-cpu-count" typ="multi { count: num
 }">Per-CPU interrupt counts as a list</ArgTableRow>
</ArgTable>
