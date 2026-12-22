---
sidebar_key: "cli-reference/cmr/device/run-script"
sidebar_position: 5
title: "run-script"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/run-script
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/device/run-script 
**软件包：** cmr
**类型：** Command

在每台所选设备上运行单行 RouterOS 脚本，并显示每台设备的状态和输出。使用 `numbers` 或 `labels` 选择设备。未选择设备时，命令会失败并提示“numbers and/or labels required”。如果标签未匹配任何设备，则命令会失败并提示“no devices selected”。脚本在每台设备上以固定的一组策略运行，其中包括 `policy` 和 `sensitive`。[CMR](../../../management-tools.md) 页面的 run-script 权限部分列出了这些策略，以及脚本可利用它们执行的操作。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="script" typ="alt { script: string
 }">在所选设备上运行的脚本。</ArgTableRow>
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择要运行脚本的设备。支持 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。</ArgTableRow>
<ArgTableRow arg="order" typ="object">执行顺序（按标签）。</ArgTableRow>
<ArgTableRow arg="strategy" typ="enum ()" unset="1">设备处理方式：`parallel` 或 `sequential`。</ArgTableRow>
<ArgTableRow arg="fail-policy" typ="enum ()" unset="1">设备失败时的行为：`continue`、`stop` 或 `continue-order`。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time" unset="1">脚本执行超时。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">脚本运行所在的设备。</ArgTableRow>
<ArgTableRow arg="status" typ="string">执行状态。</ArgTableRow>
<ArgTableRow arg="output" typ="string">脚本输出。</ArgTableRow>
</ArgTable>
