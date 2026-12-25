---
title: "设置热备磁盘"
description: "本页说明如何在 RouterOS 中为 RAID 阵列配置热备磁盘：通过向 RAID 配置分配备用磁盘，使磁盘故障时能够自动重建。"
tags:
  - 'raid'
  - 'storage'
  - 'backup'
source: https://manual.mikrotik.com/docs/7.25/storage/raid/hot-spare
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "设置热备磁盘"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

可以为 RAID 阵列分配热备磁盘。磁盘发生故障时，重建会立即在已分配的热备磁盘上开始。热备磁盘是阵列的成员，并在其上配置了 `raid-role=spare`。

使用所需数量的磁盘添加 RAID 阵列：

```ros
/disk/add raid-device-count=4 raid-type=5 type=raid slot=raid5
```

然后将磁盘以及备用磁盘添加到 RAID 中。本例中将添加 `nvme5` 作为备用磁盘：

```ros
/disk/set raid-master=raid5 raid-role=0 nvme1
/disk/set raid-master=raid5 raid-role=1 nvme2
/disk/set raid-master=raid5 raid-role=2 nvme3
/disk/set raid-master=raid5 raid-role=3 nvme4

/disk/set raid-master=raid5 raid-role=spare nvme5
```
