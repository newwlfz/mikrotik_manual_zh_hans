---
title: "将 RAID 阵列迁移到其他设备"
description: "本页说明如何将 RAID 5 阵列从旧设备迁移到新设备：在新设备上创建 RAID、分配成员槽位、从旧设备弹出磁盘，最后将磁盘转移到新设备，RouterOS 会在新设备上自动挂载该 RAID。"
source: https://manual.mikrotik.com/docs/7.24/storage/raid/moving-array
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "将 RAID 阵列迁移到其他设备"
translated_at: "2026-12-13T21:38:06.969Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

可以将 RAID 阵列从一台设备迁移到另一台设备。

本示例使用 RDS2216 上由 4 个成员组成的 RAID 5 阵列。

首先，在“新”设备上创建 RAID 并分配成员槽位。

```ros
# New device
/disk/add raid-device-count=4 raid-type=5 type=raid slot=raid5
```

然后，将当前为空的槽位添加到新建的 RAID 中

```ros
# New device
/disk/set raid-master=raid5 raid-role=0 nvme1
/disk/set raid-master=raid5 raid-role=1 nvme2
/disk/set raid-master=raid5 raid-role=2 nvme3
/disk/set raid-master=raid5 raid-role=3 nvme4
```

创建 RAID 并为 RAID 分配插槽后，在“旧”设备上取出要迁移到“新”设备的磁盘

```ros
# Old device
/disk/eject nvme1
/disk/eject nvme2
/disk/eject nvme3
/disk/eject nvme4
```

最后，可以从“旧”设备中移除磁盘，并将其插入“新”设备中已分配的插槽。RouterOS 会自动检测 RAID 超级块并挂载阵列，无需任何额外操作。
