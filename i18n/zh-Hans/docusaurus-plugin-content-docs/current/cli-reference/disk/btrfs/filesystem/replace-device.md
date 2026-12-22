---
sidebar_key: "cli-reference/disk/btrfs/filesystem/replace-device"
sidebar_position: 6
title: "replace-device"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/filesystem/replace-device
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/btrfs/filesystem/replace-device 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="device-to-remove" typ="enum">要替换的 Btrfs 文件系统中的设备磁盘槽位。</ArgTableRow>
<ArgTableRow arg="device-to-remove-id" typ="num">要替换的设备的数字设备 ID；当设备从系统中缺失时（出现 `I - MISSING-DEVS` 标志），请使用该参数代替 `device-to-remove`，因为此时槽位已不可用。</ArgTableRow>
<ArgTableRow arg="device-to-add" typ="enum">接管被移除设备数据的新设备磁盘槽位。</ArgTableRow>
</ArgTable>
