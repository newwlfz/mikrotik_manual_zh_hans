---
title: "Btrfs"
description: "Btrfs 是一种稳定的写时复制文件系统，具有位衰减保护、子卷和快照等特性。它随 Storage 软件包在 RouterOS v7.18beta2+ 中提供，并支持 RAID 配置、子卷管理和快照传输。"
tags:
  - 'btrfs'
  - 'storage'
  - 'file-system'
source: https://manual.mikrotik.com/docs/7.24/storage/btrfs
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T21:38:06.969Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
Btrfs 页面上描述的功能从 RouterOS v7.18beta2 开始提供，并且需要 [Storage](/docs) 软件包。
:::

Btrfs 是一种功能丰富的写时复制文件系统，自 2007 年起便已存在。它是某些流行 Linux 发行版（如 [Fedora](https://en.wikipedia.org/wiki/Fedora_Linux)）的默认文件系统，并被许多大型公司（如 [Meta](https://en.wikipedia.org/wiki/Meta_Platforms)）用于其数据中心。多年来，它已证明自身比其他流行文件系统更稳定、更灵活。最重要的功能包括：

- 位衰减防护（在 Btrfs-RAID 模式下使用时）。
- 子卷。
- 快照。
- 传输。

## 快速入门：将磁盘格式化为 Btrfs {#quickstart-format-a-disk-as-btrfs}

将单块磁盘格式化为 Btrfs，并在默认挂载点下访问：

```routeros
/disk/print
/disk/format <disk-name> file-system=btrfs
/disk/btrfs/filesystem/print
```

格式化完成后，磁盘会以 Btrfs 文件系统条目的形式出现在 `/disk/btrfs/filesystem/print` 下。在此处，可以为其设置标签、配置子卷/快照，或将多块磁盘组合成一个 Btrfs RAID。

## 另请参阅 {#see-also}

- [Btrfs RAID](/docs/storage/raid) —— RAID1 和 RAID10 配置、磁盘更换以及 BraidHealthCheck 脚本。
- [Btrfs 子卷和快照](/docs/storage/btrfs/snapshots) —— 创建子卷、创建快照以及在设备之间传输快照。
- [Btrfs 维护](/docs/storage/btrfs/maintenance) —— 定期执行 scrub 和 balance、自动轮换快照以及管理可用空间。
