---
sidebar_key: "cli-reference/cmr/device/reboot"
sidebar_position: 4
title: "reboot"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/reboot
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/device/reboot 
**包：** cmr
**类型：** 命令

重启选定的设备。该命令会立即返回。设备重启完成后，`rebooted` 示例告警规则会记录 `<device> rebooted`，其中 `<device>` 为 `identity@address`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择要重启的设备。支持使用 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。</ArgTableRow>
</ArgTable>
