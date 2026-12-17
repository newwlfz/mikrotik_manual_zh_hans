---
sidebar_key: "cli-reference/disk/btrfs/filesystem/remove-device"
sidebar_position: 4
title: "remove-device"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/filesystem/remove-device
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T19:10:16.741Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## disk/btrfs/filesystem/remove-device
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">Disk slot of the device to remove from the file system, for example `nvme9`. The data on the device is first migrated to the remaining devices; removal fails if the current profiles cannot be kept with fewer devices (for example `data,raid1` cannot be kept when the device count drops below two).</ArgTableRow>
<ArgTableRow arg="device-id" typ="num">Numeric device ID of the device to remove (see `dev-ids` in [`filesystem`](/docs/cli-reference/disk/btrfs/filesystem)); needed when the device is missing and has no slot anymore.</ArgTableRow>
</ArgTable>
