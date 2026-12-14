---
title: "replace-device"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/disk/btrfs/filesystem/replace-device
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T18:37:00.097Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## disk/btrfs/filesystem/replace-device 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="device-to-remove" typ="enum">Disk slot of the device to replace in the Btrfs file system.</ArgTableRow>
<ArgTableRow arg="device-to-remove-id" typ="num">Numeric device ID of the device to replace; use this instead of `device-to-remove` when the device is missing from the system (the `I - MISSING-DEVS` flag), as the slot is then no longer available.</ArgTableRow>
<ArgTableRow arg="device-to-add" typ="enum">Disk slot of the new device that takes over the data of the removed device.</ArgTableRow>
</ArgTable>
