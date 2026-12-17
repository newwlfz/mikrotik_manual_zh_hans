---
title: "index"
description: "Btrfs 是一种稳定的写时复制文件系统，具备数据位衰减（bitrot）防护、子卷和快照等特性。它随 Storage 软件包提供，支持 RAID 配置、子卷管理和快照传输。"
tags:
  - 'btrfs'
  - 'storage'
  - 'file-system'
source: https://manual.mikrotik.com/docs/7.25/storage/btrfs
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:14:39.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs) 软件包。
:::

# Btrfs

Btrfs 是一种功能丰富的写时复制文件系统。它是某些流行 Linux 发行版（例如 [Fedora](https://en.wikipedia.org/wiki/Fedora_Linux)）的默认文件系统，并被许多大型公司使用。多年来，它已证明自身比其他流行文件系统更稳定、更灵活。最重要的特性包括：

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

格式化后，该磁盘会作为新的 Btrfs 文件系统条目出现在 `/disk/btrfs/filesystem/print` 下，默认标签为 `<disk-name>-fs`（可通过 `/disk/btrfs/filesystem/set <label> label=MyLabel` 更改标签）。该磁盘像其他任何驱动器一样挂载，并可在 `/file` 中访问。在这里，你可以为文件系统设置标签、创建[子卷和快照](/docs/storage/btrfs/snapshots)、将多块磁盘组合为 [Btrfs RAID](/docs/storage/raid)，或设置例行[维护](/docs/storage/btrfs/maintenance)。

Btrfs 功能分布在以下三个菜单中：

- [`/disk/btrfs/filesystem`](/docs/cli-reference/disk/btrfs/filesystem) - 每个已格式化的 Btrfs 文件系统对应一个条目：标签、设备成员关系（[`add-device`](/docs/cli-reference/disk/btrfs/filesystem/add-device)、[`remove-device`](/docs/cli-reference/disk/btrfs/filesystem/remove-device)、[`replace-device`](/docs/cli-reference/disk/btrfs/filesystem/replace-device)）、RAID 配置文件和维护任务（[`balance-start`](/docs/cli-reference/disk/btrfs/filesystem/balance-start)、[`scrub-start`](/docs/cli-reference/disk/btrfs/filesystem/scrub-start)、[`reset-counters`](/docs/cli-reference/disk/btrfs/filesystem/reset-counters)）。
- [`/disk/btrfs/subvolume`](/docs/cli-reference/disk/btrfs/subvolume) - 文件系统的子卷和快照。
- [`/disk/btrfs/transfer`](/docs/cli-reference/disk/btrfs/transfer) - 向其他设备发送快照及从其他设备接收快照。

## 另请参阅 {#see-also}

- [Btrfs RAID](/docs/storage/raid)：RAID1 和 RAID10 配置、磁盘更换以及 BraidHealthCheck 脚本。
- [Btrfs 子卷和快照](/docs/storage/btrfs/snapshots)：创建子卷、拍摄快照、在设备之间传输快照。
- [Btrfs 维护](/docs/storage/btrfs/maintenance)：定期校验、平衡、自动快照轮换以及可用空间管理。
