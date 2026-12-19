---
sidebar_key: "storage/raid/moving-array"
sidebar_position: 2
title: "将 RAID 阵列迁移到其他设备"
description: "本页介绍如何将 RAID 5 阵列从旧设备迁移到新设备：先在新设备上创建 RAID，再从旧设备弹出磁盘，然后将磁盘转移到新设备，RouterOS 会自动识别并挂载该阵列。"
source: https://manual.mikrotik.com/docs/storage/raid/moving-array
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "将 RAID 阵列迁移到其他设备"
---

可以将 RAID 阵列从一台设备迁移到另一台设备。

本示例使用 RDS2216 上由 4 个成员组成的 RAID 5 阵列。

首先，在“新”设备上创建一个成员数量相同的 RAID 阵列，并分配成员槽位：

```ros
# New device
/disk/add raid-device-count=4 raid-type=5 type=raid slot=raid5
```

```ros
# New device - assign roles to the (currently empty) slots
/disk/set raid-master=raid5 raid-role=0 nvme1
/disk/set raid-master=raid5 raid-role=1 nvme2
/disk/set raid-master=raid5 raid-role=2 nvme3
/disk/set raid-master=raid5 raid-role=3 nvme4
```

在“旧”设备上，弹出要切换到“新”设备的磁盘：

```ros
# Old device
/disk/eject nvme1
/disk/eject nvme2
/disk/eject nvme3
/disk/eject nvme4
```

从“旧”设备中取出磁盘，并将其插入“新”设备中已分配的槽位。RouterOS 会自动检测 RAID 超级块并挂载阵列，无需任何额外输入。
