---
sidebar_key: "cli-reference/system/scheduler"
sidebar_position: 27
title: "scheduler"
source: https://manual.mikrotik.com/docs/cli-reference/system/scheduler
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/scheduler 
**类型：** Directory

Scheduler 条目在设定的日期和时间、按设定的间隔重复、系统启动时或选定的工作日运行 RouterOS 命令或 `/system/script` 条目。示例及下次运行时间的计算方法，请参阅 [Scheduler](/docs/cli-reference/system/scheduler) 指南。`reset` 命令会清除 `on-event`，并将 `interval` 设置为 `0s`；该命令不会重置 `run-count`。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">已禁用的条目；启用前不会运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">条目名称。其运行时产生的日志消息将其称为 `scheduler:<name>`。</ArgTableRow>
<ArgTableRow arg="start-date" typ="date">首次运行日期，格式为 `YYYY-MM-DD`（年份范围 1970..2106）。默认值：添加条目时的日期。</ArgTableRow>
<ArgTableRow arg="start-time" typ="alt { startup: enum (startup) { startup:0xffffffff }
, time: date
 }">
首次运行时间：
- `HH:MM:SS` - 首次运行在 `start-date` 的该时间进行。
- `startup` - 在系统启动期间运行。当 `interval=0s` 时，该条目在每次启动时运行一次。当 `interval` 非零时，首次运行在启动后经过一个间隔进行（或在路由器运行期间添加条目后经过一个间隔进行），并非在启动时立即进行。
启动运行发生在接口就绪之前，也发生在 DHCP Client 获取地址之前。默认：添加条目时的时间。
</ArgTableRow>
<ArgTableRow arg="days" typ="alt { day: enum (never | always) { never:0, always:127 }
, day: ubit (sun, mon, tue, wed, thu, fri, sat)
 }" unset="1">
条目运行的星期几：
- 未设置（默认）- 不考虑星期。运行会按 `start-time` 加 `interval` 连续跨越午夜。
- `always` - 每天，采用按天调度：每天在 `start-time` 重新开始。
- `never` - 条目从不运行。
- `sun`、`mon`、`tue`、`wed`、`thu`、`fri`、`sat` - 仅在列出的日期运行（以逗号分隔）。每个匹配的日期在 `start-time` 开始，并每隔 `interval` 重复一次，直到当天结束。当 `interval=0s` 时，条目在每个匹配的日期运行一次。
当设置了 `days` 时，不支持 `interval` 为 `1d` 或更长；此时条目会显示提示 `multi-day intervals are not supported with active day scheduling`。
</ArgTableRow>
<ArgTableRow arg="interval" typ="time">运行间隔时间。运行发生在 `start-date` 和 `start-time` 加上间隔的整数倍时刻，因此起始时间设为过去时会对齐计划：`start-time=00:00:00 interval=1h` 在每个整点运行。`0s` 表示该条目仅在 `start-date` 和 `start-time` 运行一次（设置 `days` 时，在每个匹配的日期运行一次）。默认值：0s。</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">要运行的 RouterOS 命令，或 `/system/script` 条目的名称。按名称调用的脚本会使用该条目的 `policy` 运行；如果脚本自身的策略具有该条目策略所缺少的权限，则会以 `not enough permissions` 拒绝执行。默认：空。</ArgTableRow>
<ArgTableRow arg="policy" typ="multi { array-id, policy: enum
 }">这些命令运行时使用的策略。如果缺少某个策略，命令会在日志中失败并显示 `not enough permissions (9)`。详情请参阅 [脚本权限](/docs/developer-guides/scripting#script-permissions)。默认值：添加该条目的用户的策略，限于 `ftp`、`reboot`、`read`、`write`、`policy`、`test`、`password`、`sniff`、`sensitive` 和 `romon`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="owner" typ="string">添加该条目的用户。</ArgTableRow>
<ArgTableRow arg="run-count" typ="num">自上次启动以来的运行次数。重启后重置为 0。</ArgTableRow>
<ArgTableRow arg="next-run" typ="date">下次运行的日期和时间。没有待运行的任务时为空：运行后的 `interval=0s` 条目、`interval=0s` 的 `startup` 条目，或带有 `days=never` 的条目。</ArgTableRow>
</ArgTable>
