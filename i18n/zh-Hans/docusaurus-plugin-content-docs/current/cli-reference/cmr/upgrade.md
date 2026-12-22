---
sidebar_key: "cli-reference/cmr/upgrade"
title: "upgrade"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/upgrade 
**软件包：** cmr
**类型：** 目录

升级规则描述选定设备（按标签）何时升级以及升级到哪个通道。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">规则已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">规则为动态规则。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1">升级规则的名称。</ArgTableRow>
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择该规则涵盖的设备。支持用 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。如果省略，则该规则涵盖所有已连接的设备。默认值：`all`。</ArgTableRow>
<ArgTableRow arg="order" typ="object">执行顺序（按标签）。当 `fail-policy=continue-order` 时为必填项。</ArgTableRow>
<ArgTableRow arg="channel" typ="alt" mandatory="1">升级通道：`long-term`、`stable`、`testing` 或 `development`。也可以直接指定版本号以固定到特定版本，例如 `channel=7.24.4`。</ArgTableRow>
<ArgTableRow arg="schedule-time" typ="multi { array-id, array-id, time: super { time: date
, [day] [ @enum (sun | mon | tue | wed | thu | fri | sat) { sun:1, mon:2, tue:3, wed:4, thu:5, fri:6, sat:7 }]
 }
 }" unset="1">升级开始时间：一个时间，可在 `@` 后附加可选的星期。例如，`14:00:00` 表示每天 14:00 开始，`00:00:00@sat` 表示每周六午夜开始。多个条目用逗号分隔，例如 `00:00:00@sat,00:00:00@sun`。</ArgTableRow>
<ArgTableRow arg="strategy" typ="enum ()" unset="1">设备升级方式：`parallel` 同时升级所有覆盖的设备；`sequential` 依次升级设备并等待每台设备完成。使用 `continue-order` 时，设备按 `order` 指定的顺序按标签组处理：在 `parallel` 下，每个组的设备一起升级；在 `sequential` 下，一次升级一台。默认：`parallel`。</ArgTableRow>
<ArgTableRow arg="fail-policy" typ="enum ()" unset="1">设备失败时的行为：`continue` 跳过失败的设备并继续处理其余设备；`stop` 在首次失败时停止整个升级，不继续处理剩余设备或下一个标签组；`continue-order` 跳过失败的设备并继续处理下一个标签组，按 `order` 指定的顺序逐个处理标签组。使用 `sequential` 时，跳过失败设备所在组的其余设备；使用 `parallel` 时，仅放弃失败的设备，组内已在进行中的设备仍会完成。默认：`stop`。</ArgTableRow>
</ArgTable>
