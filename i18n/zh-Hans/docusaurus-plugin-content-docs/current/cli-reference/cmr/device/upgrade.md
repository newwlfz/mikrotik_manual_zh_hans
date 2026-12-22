---
sidebar_key: "cli-reference/cmr/device/upgrade"
sidebar_position: 6
title: "upgrade"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/upgrade
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/device/upgrade 
**软件包：** cmr
**类型：** 命令

为所选设备启动升级（作业）。升级将作为作业在 [`/cmr/upgrade/job`](../upgrade/job.md) 中运行，并具有相同的作业状态和结果计数器。在控制台上，该命令会显示作业中的设备及其状态，直到按下 <kbd>Control</kbd>+<kbd>C</kbd> 或 `duration` 指定的时间结束；作业会在服务器上继续运行。使用 `order` 时，标签组会依次升级；请将其他设备通过其连接的设备（如交换机和网关）列在最后。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="L" typ="controller">包含 CMR 服务器本身（自客户端）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择要升级的设备。支持 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。</ArgTableRow>
<ArgTableRow arg="order" typ="object" unset="1">执行顺序（按标签）。</ArgTableRow>
<ArgTableRow arg="channel" typ="alt" unset="1">升级通道（`long-term`、`stable`、`testing` 或 `development`）或固定版本，例如 `channel=7.24.4`。未设置时，每台设备按照自身的升级通道升级，即 `/cmr/device` 中显示的 `channel` 值。</ArgTableRow>
<ArgTableRow arg="schedule-time" typ="super { time: date
, [day] [ @enum (sun | mon | tue | wed | thu | fri | sat) { sun:1, mon:2, tue:3, wed:4, thu:5, fri:6, sat:7 }]
 }" unset="1">升级启动时间：一个时间，可在 `@` 后指定可选的星期，例如 `14:00:00` 或 `00:00:00@sat`。作业将处于 `scheduled` 状态，直到下一次到达该时间。</ArgTableRow>
<ArgTableRow arg="strategy" typ="enum (parallel | sequential)" unset="1">设备升级方式：`parallel` 同时升级所有覆盖的设备；`sequential` 依次升级设备并等待每台设备完成。使用 `continue-order` 时，设备按 `order` 指定的顺序按标签组处理：在 `parallel` 下，每个组的设备一起升级；在 `sequential` 下，一次升级一台。默认：`parallel`。</ArgTableRow>
<ArgTableRow arg="fail-policy" typ="enum (continue | stop | continue-order)" unset="1">设备失败时的行为：`continue` 跳过失败的设备并继续处理其余设备；`stop` 在首次失败时停止整个升级，不继续处理剩余设备或下一个标签组；`continue-order` 跳过失败的设备并继续处理下一个标签组，按 `order` 指定的顺序逐个处理标签组。使用 `sequential` 时，跳过失败设备所在组的其余设备；使用 `parallel` 时，仅放弃失败的设备，组内已在进行中的设备仍会完成。默认：`stop`。</ArgTableRow>
<ArgTableRow arg="packages" typ="multi { package: string
 }" unset="1">要升级的软件包。</ArgTableRow>
</ArgTable>
