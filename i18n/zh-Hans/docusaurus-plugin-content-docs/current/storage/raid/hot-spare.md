---
sidebar_key: "storage/raid/hot-spare"
sidebar_position: 1
title: "设置热备用磁盘"
description: "本页说明如何在 RouterOS 中为 RAID 阵列配置热备磁盘：通过向 RAID 配置分配备用磁盘，使磁盘故障时能够自动重建。"
tags:
  - 'raid'
  - 'storage'
  - 'backup'
source: https://manual.mikrotik.com/docs/storage/raid/hot-spare
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "设置热备用磁盘"
---

热备盘是在阵列中待命、等待成员故障的磁盘。成员故障后，重建会立即在热备盘上开始。热备盘是阵列的成员，其 `raid-role=spare`。

使用所需数量的磁盘添加 RAID 阵列：

```ros
/disk/add raid-device-count=4 raid-type=5 type=raid slot=raid5
```

将磁盘和备用盘添加到阵列中。在本示例中，`nvme5` 是备用盘：

```ros
/disk/set raid-master=raid5 raid-role=0 nvme1
/disk/set raid-master=raid5 raid-role=1 nvme2
/disk/set raid-master=raid5 raid-role=2 nvme3
/disk/set raid-master=raid5 raid-role=3 nvme4

/disk/set raid-master=raid5 raid-role=spare nvme5
```

当成员发生故障时，备用盘会接管其 `raid-role`，故障磁盘会获得 `f`（`raid-member-failed`）标志，并取得角色 `spare`。重建期间，阵列的 `state` 会显示进度，例如 `degraded by 1, clean, sync:recover, recovery = 97.4%`；重建完成后则显示 `clean`。要使用新磁盘替换故障磁盘，请参阅[替换故障磁盘](/docs/storage/raid/docs/storage/raid#replace-a-failed-disk)。
