---
sidebar_key: "storage/btrfs"
title: "Btrfs"
description: "Btrfs 是一种稳定的写时复制文件系统，具备数据位衰减（bitrot）防护、子卷和快照等特性。它随 Storage 软件包提供，支持 RAID 配置、子卷管理和快照传输。"
tags:
  - 'btrfs'
  - 'storage'
  - 'file-system'
source: https://manual.mikrotik.com/docs/storage/btrfs
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [存储](../storage.md)。
:::

Btrfs 是一种功能丰富的写时复制文件系统。它是部分主流 Linux 发行版（例如 [Fedora](https://en.wikipedia.org/wiki/Fedora_Linux)）的默认文件系统。其主要特性包括：

- 防止位腐坏（在 Btrfs-RAID 模式下使用时）。
- 子卷。
- 快照。
- 设备之间的快照传输。

## 快速入门：将磁盘格式化为 Btrfs {#quickstart-format-a-disk-as-btrfs}

将单块磁盘格式化为 Btrfs，并在默认挂载点下使用：

```routeros
/disk/print
/disk/format <disk-name> file-system=btrfs
/disk/btrfs/filesystem/print
```

格式化后，该磁盘会作为新的 Btrfs 文件系统条目出现在 `/disk/btrfs/filesystem/print` 下，默认标签为 `<disk-name>-fs`（可通过 `/disk/btrfs/filesystem/set <label> label=MyLabel` 更改标签）。该磁盘像其他任何驱动器一样挂载，并可在 `/file` 中访问。在这里，你可以为文件系统设置标签、创建[子卷和快照](./btrfs/snapshots.md)、将多块磁盘组合为 [Btrfs RAID](./btrfs/raid.md)，或设置例行[维护](./btrfs/maintenance.md)。

Btrfs 功能分布在以下三个菜单中：

- [`/disk/btrfs/filesystem`](../cli-reference/disk/btrfs/filesystem.md) - 每个已格式化的 Btrfs 文件系统对应一个条目：标签、设备成员关系（[`add-device`](../cli-reference/disk/btrfs/filesystem/add-device.md)、[`remove-device`](../cli-reference/disk/btrfs/filesystem/remove-device.md)、[`replace-device`](../cli-reference/disk/btrfs/filesystem/replace-device.md)）、RAID 配置文件和维护任务（[`balance-start`](../cli-reference/disk/btrfs/filesystem/balance-start.md)、[`scrub-start`](../cli-reference/disk/btrfs/filesystem/scrub-start.md)、[`reset-counters`](../cli-reference/disk/btrfs/filesystem/reset-counters.md)）。
- [`/disk/btrfs/subvolume`](../cli-reference/disk/btrfs/subvolume.md) - 文件系统的子卷和快照。
- [`/disk/btrfs/transfer`](../cli-reference/disk/btrfs/transfer.md) - 向其他设备发送快照及从其他设备接收快照。

## 另请参阅 {#see-also}

- [Btrfs RAID](./btrfs/raid.md) - RAID1 和 RAID10 配置、磁盘更换以及 Braid 检查脚本。
- [Btrfs 子卷和快照](./btrfs/snapshots.md) - 创建子卷、创建快照、在设备之间传输快照。
- [Btrfs 维护](./btrfs/maintenance.md) - 定期清理、均衡、自动快照轮换和可用空间管理。
