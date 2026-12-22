---
sidebar_key: "cli-reference/system/resource/irq"
title: "irq"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/irq
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource/irq 
**类型：** Directory
按中断源统计的 IRQ 计数器。使用 `cpu=auto` 时，IRQ 处理按中断计数进行均衡（NAPI 辅助）；仅在需要时将 IRQ 绑定到固定核心。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="o" typ="read-only">只读（CPU 分配由硬件固定）</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="num">IRQ 绑定到的 CPU；`auto` 允许调度程序根据中断计数进行均衡</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="irq" typ="num">IRQ 标识号</ArgTableRow>
<ArgTableRow arg="users" typ="object { user: alt { interface: iface_enum
, other: string
 }
 }">绑定到该 IRQ 的进程/驱动程序</ArgTableRow>
<ArgTableRow arg="active-cpu" typ="num">多核系统上当前正在处理 IRQ 的 CPU</ArgTableRow>
<ArgTableRow arg="count" typ="num">已处理的中断数（在以太网接口上，一次中断 = 一个数据包）</ArgTableRow>
<ArgTableRow arg="per-cpu-count" typ="multi { count: num
 }">按 CPU 列出的中断计数列表</ArgTableRow>
</ArgTable>
