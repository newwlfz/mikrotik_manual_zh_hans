---
sidebar_key: "cli-reference/cmr/device/run-script"
sidebar_position: 5
title: "run-script"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/run-script
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:41:13.860Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/device/run-script 
**软件包：** cmr
**类型：** Command

在每台所选设备上运行单行 RouterOS 脚本，并显示每台设备的状态和输出。使用 `numbers` 或 `labels` 选择设备。未选择设备时，命令会失败并提示“numbers and/or labels required”。如果标签未匹配任何设备，则命令会失败并提示“no devices selected”。脚本在每台设备上以固定的一组策略运行，其中包括 `policy` 和 `sensitive`。[CMR](/docs/management-tools) 页面的 run-script 权限部分列出了这些策略，以及脚本可利用它们执行的操作。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="script" typ="alt { script: string
 }">The script to run on the selected devices.</ArgTableRow>
<ArgTableRow arg="labels" typ="object" unset="1">Select the devices to run the script on using labels. Supports + and - signs as AND and AND NOT operators, respectively; if no sign is provided, the OR operator is used.</ArgTableRow>
<ArgTableRow arg="order" typ="object">Execution order (by labels).</ArgTableRow>
<ArgTableRow arg="strategy" typ="enum ()" unset="1">How devices are processed: `parallel` or `sequential`.</ArgTableRow>
<ArgTableRow arg="fail-policy" typ="enum ()" unset="1">Behaviour if a device fails: `continue`, `stop`, or `continue-order`.</ArgTableRow>
<ArgTableRow arg="timeout" typ="time" unset="1">Script execution timeout.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">Device the script is running on.</ArgTableRow>
<ArgTableRow arg="status" typ="string">Execution status.</ArgTableRow>
<ArgTableRow arg="output" typ="string">Script output.</ArgTableRow>
</ArgTable>
