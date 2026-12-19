---
sidebar_key: "storage/ramdisk"
sidebar_position: 8
title: "Ramdisk"
description: "Ramdisk 是位于 RAM 中的块设备。使用前请先格式化，或将其用作 RAID 成员。它需要 rose-storage 软件包，并且每次重启后都是空的。"
tags:
  - 'storage'
  - 'ramdisk'
source: https://manual.mikrotik.com/docs/storage/ramdisk
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

Ramdisk 是位于 RAM 中的块设备。与磁盘类似，它需要文件系统才能存放文件，并且可以作为 RAID 的成员，也可用于任何需要设备的地方。而 [tmpfs](/docs/storage/tmpfs) 则是 RAM 中的文件夹：无需格式化即可存放文件，但它不是设备，不能格式化，也不能作为 RAID 成员。

:::info
Ramdisk 需要 `rose-storage` 软件包（请参阅 [存储](/docs/storage)）。当路由器上提供该软件包时，要安装它，请启用该软件包并应用更改。应用更改会重启路由器：

```ros
/system/package/enable rose-storage
/system/package/apply-changes
```

有关软件包的更多信息，请参阅 [Packages](/docs/getting-started/installation-and-upgrade/packages)。
:::

## 创建并格式化 ramdisk {#create-and-format-a-ramdisk}

添加一个 500 MB 的 ramdisk：

```ros
/disk/add type=ramdisk ramdisk-size=500M
```

第一个 ramdisk 的槽位名称为 `ramdisk1`，后续依次为 `ramdisk2`、`ramdisk3`，依此类推。大小会向上取整为 16 KiB 的倍数。添加 ramdisk 时，路由器不会预留 RAM。

使用前请先格式化 ramdisk：

```ros
/disk/format ramdisk1 file-system=ext4
```

格式化后的 Ramdisk 会挂载到其插槽名称下，因此文件会写入类似 `ramdisk1/capture.pcap` 的路径。

:::warning
路由器重启或断电时，Ramdisk 中的内容会丢失。重启后，Ramdisk 会重新出现，但为空且没有文件系统，因此使用前请重新格式化。
:::

## 在 RAID 中使用 Ramdisk {#use-ramdisks-in-a-raid}

Ramdisk 可以作为 RAID 成员，例如用于在没有磁盘的路由器上试验 RAID 配置。要使用两个 Ramdisk 构建 RAID 1，请添加 RAID 并将两个 Ramdisk 都分配到其中：

```ros
/disk/add type=raid raid-type=1 raid-device-count=2 slot=raid1
/disk/set ramdisk1 raid-master=raid1 raid-role=0
/disk/set ramdisk2 raid-master=raid1 raid-role=1
```

`/disk/print` 随后会显示 `raid1`，其型号为 `RAID1 mirrored`、状态为 `clean`，并将两个 ramdisk 显示为 RAID 成员，成员状态为 `in_sync`。路由器重启后会从空的 ramdisk 重新组装 RAID。有关 RAID 的更多信息，请参阅 [RAID](/docs/storage/docs/storage/raid)。

## 移除 ramdisk {#remove-a-ramdisk}

请先移除使用 ramdisk 的 RAID，再移除 ramdisk：

```ros
/disk/remove raid1
/disk/remove ramdisk1
/disk/remove ramdisk2
```

所有参数的说明请参阅 [`/disk`](/docs/cli-reference/disk) CLI 参考。
