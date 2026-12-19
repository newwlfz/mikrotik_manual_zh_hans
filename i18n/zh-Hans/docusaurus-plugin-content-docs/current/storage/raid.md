---
sidebar_key: "storage/raid"
title: "RAID"
description: 'RAID technology in RouterOS enables data storage across multiple drives with improved performance and protection, supporting RAID levels 0,1,4,5,6, linear, and nested configurations. Includes configuration examples for RAID6 and nested RAID10, plus a health-check script.'
tags:
  - 'raid'
  - 'storage'
  - 'configuration'
source: https://manual.mikrotik.com/docs/storage/raid
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

RAID（独立磁盘冗余阵列）将数据存储在多个驱动器上，并将它们合并为一个逻辑磁盘，以获得更好的性能、更好的磁盘故障保护，或两者兼得。

RouterOS 支持软件 RAID 级别 0、1、4、5、6、linear 和嵌套 RAID（由其他 RAID 阵列组成的 RAID 阵列）。当冗余阵列中的成员发生故障时，阵列会以降级状态继续工作。配置了[热备盘](/docs/storage/raid/hot-spare)后，重建会立即在热备盘上开始；否则，请[更换故障磁盘](/docs/storage/docs/storage/raid#replace-a-failed-disk)。

<DocCardList />

## 创建 RAID 6 阵列 {#create-a-raid-6-array}

其他 RAID 类型的操作步骤相同。本示例使用六块磁盘（`nvme1` 至 `nvme6`）创建 RAID 6 阵列。磁盘上的所有数据都将丢失。

创建 RAID 块设备：

```routeros
/disk/add type=raid slot=raid6 raid-type=6 raid-device-count=6
```

将磁盘添加到阵列中。`raid-role` 是每个磁盘在阵列中的位置，从 0 开始：

```routeros
/disk/set nvme1 raid-master=raid6 raid-role=0
/disk/set nvme2 raid-master=raid6 raid-role=1
/disk/set nvme3 raid-master=raid6 raid-role=2
/disk/set nvme4 raid-master=raid6 raid-role=3
/disk/set nvme5 raid-master=raid6 raid-role=4
/disk/set nvme6 raid-master=raid6 raid-role=5
```

格式化 RAID 块设备：

```routeros
/disk/format raid6 file-system=ext4
```

使用 `/disk/print detail where slot=raid6` 检查阵列：

```text
7 BM type=raid slot="raid6" slot-default="" parent="" fs-label="raid6-fs"
     fs-uuid="3ffda391-66ff-40f1-8837-e716898d8a45" fs=ext4
     model="RAID6 2-parity-disks" size=8 585 740 288 free=8 346 079 232
     total-inodes=524 288 free-inodes=524 277 use=0% mount-point="raid6"
     mount-filesystem=yes mount-read-only=no compress=no sector-size=512
     raid-type=6 raid-device-count=6 raid-max-component-size=none
     raid-chunk-size=1M raid-master=none state="active"
     raid-uuid="9aea18da-07061d4e-fbd0175e-7ab46c87" nvme-tcp-export=no
     iscsi-export=no nfs-sharing=no smb-sharing=no media-sharing=no
     media-interface=none swap=no
```

`state` 显示阵列的状态，例如 `active` 或 `clean`，成员缺失时显示 `degraded by 1`，以及重建进度（`sync:recover, recovery = 76.6%`）。

:::warning
避免将单个物理磁盘上的多个分区用于多个 RAID 阵列。同一物理磁盘用于多个 RAID 阵列可能导致性能降低。
:::

## 更换故障磁盘 {#replace-a-failed-disk}

故障成员在 `/disk/print` 中带有 `f`（`raid-member-failed`）标志。要更换尚未故障的成员（例如报告错误的磁盘），请先将其标记为故障：

```routeros
/disk/set nvme3 raid-member-failed=yes
```

从阵列中移除故障磁盘，并使用相同的 `raid-role` 添加新磁盘：

```routeros
/disk/set nvme3 raid-master=none
/disk/set nvme7 raid-master=raid6 raid-role=2
```

重建会立即开始；`state` 显示其进度，并在完成后返回 `clean`。故障磁盘仍占用的角色不能分配给另一块磁盘：`failure: already have device with raid-role=2 in this raid`。

## 监控阵列 {#monitor-the-array}

监控阵列是否出现故障。该脚本每 30 秒检查一次带有 `raid-member-failed` 标志的成员，将 `ERROR: RAID has failed!` 写入日志并发送电子邮件：

```routeros
/system/scheduler
add interval=30s name=MRaidHealthCheckCall on-event=MraidHealthCheck policy=ftp,read,write,policy,test,sniff start-time=startup
/system/script
add dont-require-permissions=no name=MraidHealthCheck owner=admin policy=ftp,read,write,policy,test,sniff source=":global CheckRAID;\
    \n:local sysadmin; \
    \n\
    \n:set  \$sysadmin \"<servername@domain.tld>\";\
    \n\
    \n:local temp [/disk/print count-only where raid-member-failed];\
    \n:if ( \$temp > 0 ) do={\
    \n   :if ( \$CheckRAID < 1 ) do={\
    \n      /log/info message=\"ERROR: RAID has failed!\";\
    \n      /tool/e-mail/send to= \$sysadmin subject=([/system/identity/get name].\" RAID failed\") body=(\"Go check it! Value: \".\$temp);\
    \n      :set \$CheckRAID 7;\
    \n      :delay 5s;\
    \n    }\
    \n   }       \
    \n   :if ( \$CheckRAID > 0 ) do={\
    \n      :set \$CheckRAID ( \$CheckRAID -1 );\
    \n   }\
    \n"
```

还需要配置 RouterOS 设备的电子邮件服务器设置：

```routeros
/tool/e-mail
set from=<raidcheck@domain.tld> port=587 server=smtp.domain.com tls=starttls
```

:::warning

请务必在 `/tool/e-mail` 下配置电子邮件服务器设置，并将上述脚本中的电子邮件地址更改为与你的电子邮件服务器设置相匹配的值。
:::

## RAID types

### RAID 0

所有数据均匀写入该 RAID 中的所有磁盘，此配置不提供任何容错能力，但可提供最佳性能。

![RAID 0 diagram: data striped across disks](/img/648d1b1a7e9ac005.webp)

### RAID 1

相同数据写入所有驱动器（数据镜像），此配置提供最佳容错能力，但就性能而言，写入速度将等同于阵列中所用最慢的磁盘。

![RAID 1 diagram: data mirrored between disks](/img/749039f2245fe4a2.webp)

### RAID 4

块级数据以条带方式分布在各数据磁盘上，奇偶校验位存储在专用磁盘上。性能将受限于奇偶校验写入速度。

![RAID 4 diagram: block-level striping with dedicated parity disk](/img/710561e575e1fdcb.webp)

### RAID 5

块级数据均匀条带化分布在可用磁盘上。可从 1 块磁盘故障中恢复。

![RAID 5 diagram: block-level striping with distributed parity](/img/46c04c532fbe4a91.webp)

### RAID 6

块级数据均匀条带化分布在可用磁盘上。可从 2 块磁盘故障中恢复。

![RAID 6 diagram: block-level striping with double distributed parity](/img/f2a0c2f8196c22bb.webp)

### RAID linear

数据跨多块磁盘追加存储，合并为一块大磁盘。不提供冗余，且速度受限于单块磁盘的读写速度。

![RAID linear diagram: data appended across disks](/img/41c81336094120e1.webp)

### Nested RAID

将多种 RAID 配置组合为另一种 RAID。例如，RAID 10（RAID 1+0）将磁盘镜像（RAID 1）和磁盘条带化（RAID 0）组合在一起。

![Nested RAID diagram: RAID 1+0 combining mirroring and striping](/img/62c05c74537f6e74.webp)

### Create a nested RAID 10 array

RAID 10 is a RAID 0 array made of RAID 1 arrays. This example uses four disks, `nvme1` to `nvme4`, in two mirrors.

Create the RAID 0 array, and the two RAID 1 arrays as its members:

```routeros
/disk/add type=raid slot=raid10 raid-type=0 raid-device-count=2
/disk/add type=raid slot=mirror1 raid-type=1 raid-device-count=2 \
    raid-master=raid10 raid-role=0
/disk/add type=raid slot=mirror2 raid-type=1 raid-device-count=2 \
    raid-master=raid10 raid-role=1
```

Add the disks to the mirrors:

```routeros
/disk/set nvme1 raid-master=mirror1 raid-role=0
/disk/set nvme2 raid-master=mirror1 raid-role=1
/disk/set nvme3 raid-master=mirror2 raid-role=0
/disk/set nvme4 raid-master=mirror2 raid-role=1
```

Format the RAID 10 array:

```routeros
/disk/format raid10 file-system=ext4
```

The array has the size of two disks (`/disk/print detail where slot=raid10`):

```text
6 BM type=raid slot="raid10" slot-default="" parent="" fs-label="raid10-fs"
     fs-uuid="9efc2ffb-bd5e-4020-bf9d-0fdd23cf1147" fs=ext4
     model="RAID0 striped" size=4 290 772 992 free=4 139 458 560
     total-inodes=262 144 free-inodes=262 133 use=0% mount-point="raid10"
     mount-filesystem=yes mount-read-only=no compress=no sector-size=512
     raid-type=0 raid-device-count=2 raid-max-component-size=none
     raid-chunk-size=1M raid-master=none state="clean"
     raid-uuid="04cbbdec-baab5216-8ad762b2-2b74d214" nvme-tcp-export=no
     iscsi-export=no nfs-sharing=no smb-sharing=no media-sharing=no
     media-interface=none swap=no
```

For more disks, add more mirrors to the RAID 0 array. Other nested RAID types are built in the same way.
