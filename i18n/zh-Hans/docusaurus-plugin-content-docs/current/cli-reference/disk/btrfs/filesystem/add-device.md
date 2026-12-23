---
sidebar_key: "cli-reference/disk/btrfs/filesystem/add-device"
sidebar_position: 1
title: "add-device"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/filesystem/add-device
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## disk/btrfs/filesystem/add-device 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">要添加到 Btrfs 文件系统的磁盘槽位，例如 `nvme9`。添加设备后，使用所需配置文件（例如 `data-profile=raid1`）运行 [`balance-start`](./balance-start.md)，该设备才会实际用于存储冗余；否则该设备仅列在 `devs` 下。</ArgTableRow>
</ArgTable>
