---
sidebar_key: "cli-reference/cmr/upgrade/job"
title: "job"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/job
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/upgrade/job
**软件包：** cmr
**类型：** 目录

一个升级作业对应一次升级运行。作业由升级规则创建，其参数在创建时从规则复制，且为只读。计划作业仅在启动时解析其设备列表，因此对计划作业执行 `show-devices` 可能为空。删除排队中或处理中的作业即可取消它。作业状态将变为 `cancelled`。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">任务已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="rule">由升级规则创建的任务。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">任务覆盖的设备，按标签选择。对于由 `/cmr/device/upgrade` 按编号选择设备而启动的任务，该字段为空。</ArgTableRow>
<ArgTableRow arg="order" typ="object">标签组的执行顺序，与 `continue-order` 配合使用。</ArgTableRow>
<ArgTableRow arg="channel" typ="alt">作业安装的升级通道或固定版本。当每台设备按其自身的升级通道升级时，该项为空。</ArgTableRow>
<ArgTableRow arg="strategy" typ="enum ()" unset="1">作业升级设备的方式：`parallel` 为同时升级所有设备，`sequential` 为依次升级。使用 `continue-order` 时，设备按 `order` 给出的顺序，逐个标签组进行处理。</ArgTableRow>
<ArgTableRow arg="fail-policy" typ="enum ()" unset="1">设备失败时作业的行为：`continue`、`stop` 或 `continue-order`。`stop` 在首次失败时中止整个作业；`continue-order` 则按 `order` 继续处理下一个标签组。</ArgTableRow>
<ArgTableRow arg="schedule-time" typ="date" unset="1">作业计划运行的时间，格式与规则的 `schedule-time` 相同。</ArgTableRow>
<ArgTableRow arg="starts-in" typ="time" unset="1">距离任务开始剩余的时间。仅对已计划的任务显示。</ArgTableRow>
<ArgTableRow arg="start-time" typ="date" unset="1">任务开始运行的时间。</ArgTableRow>
<ArgTableRow arg="end-time" typ="date" unset="1">任务完成的时间。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (scheduled | queued | waiting devices | queued (busy) | version check | processing | done | cancelled)">当前任务状态：`scheduled`（等待运行）、`queued`（在另一个任务运行时创建，待其完成后开始）、`waiting devices`、`version check`（查找可用版本）、`processing`（升级中）、`done`（已完成）或 `cancelled`（已移除）。</ArgTableRow>
<ArgTableRow arg="success" typ="composite { success: num
, total: num
 }" unset="1">已升级/总数，例如 `3/10`。当设备已处于目标版本，或作业启动时受覆盖的设备无法访问，就会出现 `0/total`。</ArgTableRow>
<ArgTableRow arg="run-time" typ="time" unset="1">作业运行所花费的时间。</ArgTableRow>
<ArgTableRow arg="packages" typ="multi { package: string
 }" unset="1">作业要升级的软件包。</ArgTableRow>
</ArgTable>
