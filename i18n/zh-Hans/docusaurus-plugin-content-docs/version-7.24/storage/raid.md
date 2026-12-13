---
title: "RAID"
description: 'RAID technology in RouterOS enables data storage across multiple drives with improved performance and protection, supporting RAID levels 0,1,4,5,6, linear, and nested configurations. The page details properties like RAID type, chunk size, device count, and configuration examples for setting up RAID6.'
tags:
  - 'raid'
  - 'storage'
  - 'configuration'
source: https://manual.mikrotik.com/docs/7.24/storage/raid
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T21:38:06.969Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs) 软件包。
:::

RAID（独立磁盘冗余阵列）技术允许将数据存储在多个驱动器上，通过将它们组合成逻辑单元来提升数据传输性能、增强数据保护，或同时实现两者。

如果 RAID 磁盘发生故障，则在更换故障驱动器后会自动开始重建。

RouterOS 支持软件 RAID 级别 0、1、4、5、6、linear 和嵌套 RAID。

<DocCardList />

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **raid-type** | 使用的 RAID 类型（级别 0、1、4、5、6、linear 和嵌套 RAID。） |
| **raid-chunk-size** | RAID 阵列中使用的块或条带的大小。 |
| **raid-device-count** | RAID 阵列中包含的设备（磁盘）数量。 |
| **raid-master** | 创建的 RAID 主块设备，磁盘将添加到其中。 |
| **raid-max-component-size** | RAID 阵列中单个组件或磁盘的最大大小。 |
| **raid-member-failed** | 将 RAID 阵列中的驱动器设置为故障状态。用于需要更换未发生故障的驱动器时 |
| **raid-role** | 定义 RAID 阵列中每个设备的角色。 |
| **raid-scrub** | 校验并修复整个 RAID 阵列中的数据完整性。 |

### 配置示例（RAID6） {#configuration-example-raid6}

以下是如何配置 RAID 的示例。大多数 RAID 类型的操作步骤相同

创建 RAID 块设备（本示例中为 RAID 6）

```ros
add raid-device-count=20 raid-type=6 slot=raid1 type=raid
```

向此 RAID 添加磁盘

```ros
set nvme1 raid-master=raid1 raid-role=0
set nvme2 raid-master=raid1 raid-role=1
set nvme3 raid-master=raid1 raid-role=2
set nvme4 raid-master=raid1 raid-role=3
set nvme5 raid-master=raid1 raid-role=4
set nvme6 raid-master=raid1 raid-role=5
set nvme7 raid-master=raid1 raid-role=6
set nvme8 raid-master=raid1 raid-role=7
set nvme9 raid-master=raid1 raid-role=8
set nvme10 raid-master=raid1 raid-role=9
set nvme11 raid-master=raid1 raid-role=10
set nvme12 raid-master=raid1 raid-role=11
set nvme13 raid-master=raid1 raid-role=12
set nvme14 raid-master=raid1 raid-role=13
set nvme15 raid-master=raid1 raid-role=14
set nvme16 raid-master=raid1 raid-role=15
set nvme17 raid-master=raid1 raid-role=16
set nvme18 raid-master=raid1 raid-role=17
set nvme19 raid-master=raid1 raid-role=18
set nvme20 raid-master=raid1 raid-role=19

```

格式化 RAID 块设备

```ros
/disk> format raid1 file-system=ext4 
```

结果应类似于以下内容

```ros
21 BM        type=raid slot="raid1" slot-default="" parent=none uuid="f457bc79-7408-489b-8850-85923e900452" fs=ext4 model="RAID6 2-parity-disks" 
             size=17 283 541 893 120 free=17 283 538 190 336 raid-type=6 raid-device-count=20 raid-max-component-size=none raid-chunk-size=1M raid-master=none 
             raid-state="clean" nvme-tcp-export=no iscsi-export=no nfs-sharing=no smb-sharing=no media-sharing=no media-interface=none 

```

:::warning
避免将单个物理磁盘上的多个分区用于多个 RAID 阵列。同一物理磁盘用于多个 RAID 阵列可能导致性能降低。
:::

### 示例：RAID 检查 {#example-raid-check}

监控 RAID 阵列是否发生故障极其重要。有多种方法可以做到这一点，但最简单的方法是创建一个脚本，在某个 RAID 成员发生故障时发送电子邮件。可将以下脚本作为可用示例：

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

## RAID 类型 {#raid-types}

### RAID 0

所有数据均匀写入该 RAID 中的所有磁盘，此配置不提供任何容错能力，但可提供最佳性能。

![](/img/648d1b1a7e9ac005.webp)

### RAID 1

相同数据写入所有驱动器（数据镜像），此配置提供最佳容错能力，但就性能而言，写入速度将等同于阵列中所用最慢的磁盘。

![](/img/749039f2245fe4a2.webp)

### RAID 4

块级数据以条带方式分布在各数据磁盘上，奇偶校验位存储在专用磁盘上。性能将受限于奇偶校验写入速度。

![](/img/710561e575e1fdcb.webp)

### RAID 5

Block-level data is striped evenly over the available disks. It can be recovered from 1 disk failure.

![](/img/46c04c532fbe4a91.webp)

### RAID 6

Block-level data is striped evenly over the available disks. It can be recovered from 2 disk failures.

![](/img/f2a0c2f8196c22bb.webp)

### RAID Linear

Data is appended over multiple disks combining them into a single large disk. Provides no redundancy and is limited to the single disk read/write speed.

![](/img/41c81336094120e1.webp)

### Nested RAID

Combination of multiple RAID configurations into another RAID. For example RAID 10 (RAID 1+0) combines disk mirroring (RAID 1) and disk striping (RAID 0)

![](/img/62c05c74537f6e74.webp)

#### Configuration example

In this example I'm using 10 SSD drives and configuring in RAID (RAID 1+0)

Create a RAID 0 block

```ros
add raid-device-count=5 raid-type=0 slot=raid10 type=raid
```

Create five RAID 1 blocks, each containing 2 devices and add them to set the master-raid to the previously created RAID 0 block (name=raid10)

```ros
add raid-device-count=2 raid-master=raid10 raid-role=0 raid-type=1 slot=raid0 type=raid
add raid-device-count=2 raid-master=raid10 raid-role=1 raid-type=1 slot=raid1 type=raid
add raid-device-count=2 raid-master=raid10 raid-role=2 raid-type=1 slot=raid2 type=raid
add raid-device-count=2 raid-master=raid10 raid-role=3 raid-type=1 slot=raid3 type=raid
add raid-device-count=2 raid-master=raid10 raid-role=4 raid-type=1 slot=raid4 type=raid
```

Add drives to each RAID block

```ros
set nvme1 raid-master=raid0 raid-role=0
set nvme3 raid-master=raid1 raid-role=0
set nvme5 raid-master=raid2 raid-role=0
set nvme7 raid-master=raid3 raid-role=0
set nvme9 raid-master=raid4 raid-role=0

set nvme2 raid-master=raid0 raid-role=1
set nvme4 raid-master=raid1 raid-role=1
set nvme6 raid-master=raid2 raid-role=1
set nvme8 raid-master=raid3 raid-role=1
set nvme10 raid-master=raid4 raid-role=1

```

After this format, the raid10 block

```ros
format raid10 file-system=ext4 
```

After formatting you should see the free space and use the block

```ros
23 BM        type=raid slot="raid10" slot-default="" parent=none uuid="ec3344f4-1662-49ab-b899-db1aaa217b0f" fs=ext4 model="RAID0 striped" size=9 601 967 652 864 
             free=9 597 901 369 344 raid-type=0 raid-device-count=5 raid-max-component-size=none raid-master=none raid-state="clean" nvme-tcp-export=no 
             iscsi-export=no nfs-sharing=no smb-sharing=no media-sharing=no media-interface=none 
```

Based on this configuration you can modify the RAID 10 configuration to fit as many storage devices as you require.

Similarly it is possible to create other nested RAID configurations, keeping the same principle as showcased in the example.
