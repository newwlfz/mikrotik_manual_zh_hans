---
sidebar_key: "cli-reference/tool/profile"
sidebar_position: 17
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/tool/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## tool/profile
**类型：** 命令

按 RouterOS 进程类型显示 CPU 使用率，可汇总所有核心或按核心显示。请参阅 [Profiler](../../diagnostics-monitoring-and-troubleshooting/profiler.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="enum (all | total) { all:0xfffffffe, total:0xfffffffd }" syscap="smp">Selects the CPU view on multi-core systems: `total` (default) sums the usage of all cores, `all` shows separate rows per core, and an integer (`0` .. number of cores minus one) shows only that core.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">The process classifier name (for example `wireless`, `console`). The per-core summary rows are named `cpu0`, `cpu1`, ..., and the summed view adds a `total` row.</ArgTableRow>
<ArgTableRow arg="cpu" typ="num" syscap="smp">The CPU core the row's usage belongs to (per-core view only).</ArgTableRow>
<ArgTableRow arg="usage" typ="num">Usage share of the CPU, in percent, measured since the previous output frame.</ArgTableRow>
</ArgTable>
