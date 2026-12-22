---
sidebar_key: "cli-reference/tool/profile"
sidebar_position: 17
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/tool/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/profile
**类型：** 命令

按 RouterOS 进程类型显示 CPU 使用率，可汇总所有核心或按核心显示。请参阅 [Profiler](../../diagnostics-monitoring-and-troubleshooting/profiler.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="enum (all | total) { all:0xfffffffe, total:0xfffffffd }" syscap="smp">在多核系统上选择 CPU 视图：`total`（默认）汇总所有核心的使用率，`all` 为每个核心分别显示一行，而整数（`0` .. 核心数减一）仅显示该核心。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">进程分类器名称（例如 `wireless`、`console`）。按核心汇总的行命名为 `cpu0`、`cpu1`、…，汇总视图会增加一个 `total` 行。</ArgTableRow>
<ArgTableRow arg="cpu" typ="num" syscap="smp">该行使用率所属的 CPU 核心（仅限按核心视图）。</ArgTableRow>
<ArgTableRow arg="usage" typ="num">CPU 使用率占比（百分比），自上一个输出帧起测量。</ArgTableRow>
</ArgTable>
