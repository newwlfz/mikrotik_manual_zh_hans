---
sidebar_key: "cli-reference/cmr/device/reboot"
sidebar_position: 4
title: "reboot"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/reboot
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:41:13.860Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/device/reboot 
**包：** cmr
**类型：** 命令

重启选定的设备。该命令会立即返回。设备重启完成后，`rebooted` 示例告警规则会记录 `<device> rebooted`，其中 `<device>` 为 `identity@address`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">Select the devices to reboot using labels. Supports + and - signs as AND and AND NOT operators, respectively; if no sign is provided, the OR operator is used.</ArgTableRow>
</ArgTable>
