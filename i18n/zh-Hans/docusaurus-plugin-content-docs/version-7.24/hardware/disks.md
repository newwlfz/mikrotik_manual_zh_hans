---
title: "磁盘"
description: "本页介绍 MikroTik RouterOS 中的磁盘管理，涵盖存储设备检测、格式化、交换空间和 S.M.A.R.T. 监控。文档说明如何添加外部驱动器、管理挂载点、使用多种文件系统格式化磁盘以及使用 RAID 功能。同时强调安全弹出磁盘以防止数据丢失。"
tags:
  - 'disks'
  - 'storage'
  - 'filesystem'
source: https://manual.mikrotik.com/docs/7.24/hardware/disks
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "磁盘"
translated_at: "2026-12-13T13:57:13.981Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 RouterOS 上的物理磁盘处理，包括磁盘检测、格式化、交换分区和 S.M.A.R.T.。有关网络存储协议（iSCSI、NFS、SMB、NVMe over TCP）、RAID、文件系统（Btrfs）以及 ROSE 软件包添加的其他功能，请参阅[存储](/docs/storage)部分。

## 摘要 {#summary}

**子菜单：** `/disk`

该菜单列出所有已连接的存储设备，前提是这些设备受支持且工作正常。对于带有 SD/CF/USB/SATA/NVMe 插槽的 RouterBOARD 设备以及配有额外专用存储驱动器的 x86 系统，这尤其有用，因为内置存储空间相当小。当路由器上需要较大的 User Manager 数据库、代理缓存，或者可能需要 SMB 共享时，外接驱动器会很方便。

可按需添加任意数量的外部或辅助驱动器，并为上述每项功能用途选择任意数量的驱动器。例如，User Manager 可用于三个磁盘设备，其中一个作为活动数据库，其余作为备份。随后可以添加第四块磁盘，将活动数据复制到该磁盘，卸载并拔出它，然后将其移至另一台服务器，以继续使用实际数据库。这样可轻松完成迁移和备份。

磁盘根据物理连接位置命名。

:::info
**[Storage](/docs/storage)** 软件包增加了磁盘监控、高级文件系统、RAID、rsync、iSCSI、NVMe over TCP、NFS 和 SMB 客户端。详情请参阅 [Storage](/docs/storage) 部分。
:::

:::danger
**从 RouterOS 设备上物理移除任何磁盘之前，务必先使用 `/disk/eject`，以防数据丢失！**
:::

## 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **eject**| 使用分配给所选驱动器的“slot”安全卸载（弹出）驱动器。执行该命令后，即可将其从主机设备上移除。 |
| **format** | 用于启动磁盘格式化过程的命令。它自身还包含附加属性，例如“file-system”和“label”。<ul><li>选择需要格式化的磁盘（slot）</li><li><em>file-system</em>（'exfat'、'ext4'、'fat32'、'xfs'、'btrfs'、'discard'、'discard-secure'、'wipe'）- 应用其中一种可用的文件系统类型；也可用于丢弃存储块（等效于 blkdiscard）或安全擦除（覆盖）数据。</li><li>mbr-partition-table - 创建 mbr 分区表</li></ul> |
| **trim** | 为提升性能而丢弃未使用的数据块（等效于 fstrim）。部分 NVMe 硬盘盒可能不支持磁盘 trim。 |
| **reset-counters** | 重置磁盘（slot）统计信息 |
| **monitor-traffic** | 实时查看磁盘性能与健康状态统计信息 |
| **test** | 允许对所选设备执行性能测试（自 RouterOS 7.16 起可用） <br/><ul><li><em>disk - </em>用于测试的设备</li><li><em>direction </em>- ('read','write') </li><li>duration - (int) </li><li>pattern - ('random', 'sequential')</li><li>thread-count - (int)</li><li>block-size - 用于测试的块大小</li><li>type - ('device', 'filesystem')</li></ul> |
| **mount-read-only** | 设置为 *yes* 时，将已挂载的磁盘设为只读模式。 |
| **mount-point-template** | 设置文件系统的挂载点。可根据磁盘将挂载点设置为以下参数： <br/><ul><li>[slot] <em>（默认）</em> - 将挂载点设置为 slot 名称。</li><li>[model] - 将挂载点设置为设备的型号名称。</li><li>[serial] - 将挂载点设置为设备序列号。</li><li>[fw-version] - 将挂载点设置为设备的固件版本。</li><li>[fs-label] - 将挂载点设置为设备的文件系统标签。</li><li>[fs-uuid] - 将挂载点设置为设备的 UUID</li><li>[fs] - 将挂载点设置为设备的文件系统</li></ul><code>/disk/set nvme1 mount-point-template="[model]"</code> 此外，还可以组合多个变量来创建单个挂载点： <br/><code>/disk/set nvme1 mount-point-template="[model]-[fs]"</code><br/> |

## Flags

| 属性 | 描述 |
| :-- | :-- |
| **X - disabled** | 已禁用的设备 |
| **E - empty** | 空插槽 |
| **B - BLOCK-DEVICE** | “B - BLOCK-DEVICE”标志表示该设备以块为单位执行输入/输出操作。在 RouterOS 的语境中，这一区分至关重要，因为它有助于判断设备是作为数据载体工作，还是仅提供磁盘布局结构的信息。当考虑带有下游设备的扩展器时，这一差异就变得重要了。如果设备带有字母“B”标记，说明它可用作存储或内存。相反，不带“B”标记的设备主要用于识别磁盘结构。 <br/> 这样便可快速识别是否存在 PCIe 或 SAS 扩展器，以及第一个扩展器中是否存在硬盘。此外，还可以估计每个设备所连接链路的速度。 <br/> 不过，“B”标志最显著的优势在于，它能即时表明设备是否可被格式化或用于 RAID 用途。 |
| **M - mounted** | 已挂载的分区 |
| **F - formatting** | 设备当前正在格式化 |
| **p - partition** | 设备具有分区 |
| **f - raid-member-failed** | 这些选项与 [ROSE](/docs/storage) 软件包配合使用。 |
| **r - raid-member** |  |
| **c - encrypted** |  |
| **g - guid-partition-table** |  |
| **t - nvme-tcp-export** |  |
| **i - iscsi-export** |  |
| **s - smb-sharing** |  |
| **n - nfs-sharing** |  |
| **O - tcg-opal-self-encryption-enabled** |  |
| **o - tcg-opal-self-encryption-supported** |  |

## 设置 {#settings}

| 属性 | 说明 |
| :-- | :-- |
| **auto-smb-sharing** (yes \| no；默认：) | 当在 "/disk" 中新增磁盘/分区项时，启用动态 SMB 共享 |
| **auto-smb-user** (字符串列表；默认：) | 当在 "/disk" 中新增磁盘/分区项时，smb-sharing/smb-user 设置的默认值 |
| **auto-media-sharing** (yes \| no；默认：) | 当在 "/disk" 中新增磁盘/分区项时，动态启用 DLNA |
| **auto-media-interface** (字符串列表；默认：) | 当在 "/disk" 中新增磁盘/分区项时，用于 `/ip/media` 动态实例的接口 |
| **default-mount-point-template** (字符串；默认：) | 为 "/disk" 中新增的每个项设置默认挂载点模板 |

:::note

### 备注配置 “auto-smb-sharing=yes” 和 “/ip/smb/share enabled=auto” 后，物理插入存储设备时 SMB 服务器即会启用。 {#notes}

## 示例 {#examples}

### 格式化已连接的存储设备 - 简单 {#formatting-attached-storage-unit---simple}

1. 磁盘已连接，并已由系统自动挂载。

```ros
[admin@MikroTik] > disk print
Flags: B - BLOCK-DEVICE; M, F - FORMATTING
Columns: SLOT, MODEL, SERIAL, INTERFACE, SIZE, FREE, FS
#    SLOT  MODEL           SERIAL            INTERFACE                  SIZE           FREE  FS
0 BM usb1  USB Flash Disk  FBA0911260071572  USB 2.00 480Mbps  2 004 877 312  1 921 835 008  ext4
```

```ros
[admin@MikroTik] > /file/print
 # NAME                        TYPE          SIZE CREATION-TIME
 0 skins                       directory          1970-01-01 03:00:01
 1 pub                         directory          1970-02-04 21:31:40
 2 usb1                        disk               2022-03-07 14:05:16
```

1. Formatting the disk, in either of the supported file-systems (ext4, fat32, exfat, xfs, btrfs).

```ros
[admin@MikroTik] > /disk/format usb1 file-system=ext4 mbr-partition-table=no
  formatted: 100%
```

1. 操作完成！驱动器已格式化，格式化过程结束后应会自动挂载。

### 格式化外接存储设备 - 详细说明 {#formatting-attached-storage-unit---detailed}

在开始手动格式化之前，请确保存储设备已正确连接到 RouterOS 设备。如果存储设备包含受支持的文件系统和分区表，系统会自动尝试挂载。挂载完成后，设备在接入后不久即可出现在 `/file` 菜单中。

如果存储设备未被自动检测或挂载，请按以下步骤操作：

1. 通过 disk 菜单确认路由器能够识别外接存储设备：

```ros
[admin@MikroTik] > disk print
Flags: B - BLOCK-DEVICE; M, F - FORMATTING
Columns: SLOT, MODEL, SERIAL, INTERFACE, SIZE, FREE, FS
#    SLOT  MODEL           SERIAL            INTERFACE                  SIZE           FREE  FS
0 BM usb1  USB Flash Disk  FBA0911260071572  USB 2.00 480Mbps  2 004 877 312  1 921 835 008  ext4
```

此输出确认系统已检测到存储驱动器，并显示其当前的文件系统类型。

1. 在 file 菜单中确认磁盘已挂载：

```ros
[admin@MikroTik] > /file/print
 # NAME     TYPE    SIZE CREATION-TIME
 0 usb1     disk         2022-03-07 14:05:16
 1 skins    directory    1970-01-01 03:00:01
 2 pub      directory    1970-02-04 21:31:40
```

1. 要格式化驱动器，请使用磁盘槽位名称或 ID，以及所需的文件系统（ext4、fat32、exfat、xfs 或 btrfs）。也可以为设备分配卷标，并指定是否创建 MBR 分区表：

```ros
[admin@MikroTik] > /disk/format usb1 file-system=ext4 label=usb-flash mbr-partition-table=yes
  formatted: 100%
```

:::note
**注意：** 格式化过程会显示进度百分比指示。存储驱动器容量越大，完成所需的时间可能越长。请等待过程结束后再移除设备。
:::

### 创建多个磁盘分区 {#creating-multiple-disk-partitions}

要创建多个 GPT 分区，请在不创建分区表的情况下格式化驱动器，然后手动添加分区：

```ros
[admin@MikroTik] > /disk/format usb1 file-system=ext4 label=usb-flash mbr-partition-table=no
  formatted: 100%
```

```ros
[admin@MikroTik] > /disk/add type=partition parent=usb1 partition-size=200M
[admin@MikroTik] > /disk/add type=partition parent=usb1 partition-size=500M
[admin@MikroTik] > /disk/add type=partition parent=usb1 slot=usb1-last-partition
```

:::info
**Notes:**

- slot 名称（分区或磁盘）会自动分配，但可使用 `slot` 参数手动指定。
- 未指定分区大小时，最后一个分区将使用剩余的可用空间。
- 要调整分区的起始位置，请使用 `partition-offset` 参数。
:::

### Web-Proxy 缓存配置示例 {#web-proxy-cache-configuration-example}

在 IP -> Proxy 菜单下输入代理缓存路径，Web Proxy 存储会自动创建在 files 菜单中。如果使用不存在的目录路径，也会自动创建一个额外的子目录。

```ros
[admin@MikroTik] >  /ip/proxy/set cache-path=usb1/cache-n-db/proxy/

...

[admin@MikroTik] >  /file/print
 # NAME                                              TYPE                             SIZE CREATION-TIME       
 0 skins                                             directory                             2015-03-02 18:56:23
 1 sys-note.txt                                      .txt file                        23   2015-07-03 11:40:48
 2 usb1                                             disk                                  2015-07-03 11:35:05
 3 usb1/lost+found                                  directory                             2015-07-03 11:34:56
 4 usb1/cache-n-db                                  directory                             2015-07-03 11:41:54
  5 usb1/cache-n-db/proxy                            web-proxy store                       2015-07-03 11:42:09
```

### 日志写入磁盘配置示例 {#log-on-disk-configuration-example}

配置将日志写入磁盘时，请务必手动创建用于存放日志文件的目录，因为在这种情况下，不存在的目录并不会被自动创建。

```ros
[admin@MikroTik] >  /system/logging/action/set disk disk-file-name=disk1/log

...

[admin@MikroTik] >  /file/print where name~"disk1/log"
 # NAME                                              TYPE                             SIZE CREATION-TIME       
 0 disk1/log                                        directory                             2015-07-03 12:44:09
 1 disk1/log/syslog.0.txt                           .txt file                         160 2015-07-03 12:44:11
```

:::note
**注意：** firewall、web-proxy 等日志主题以及其他一些容易在系统 NAND 磁盘上保存大量日志或快速打印日志的主题，可能会加快磁盘磨损，因此在这种情况下建议使用外接存储或远程日志，或将数据保存到 RAM folder 中
:::

### 为文件夹分配 RAM {#allocate-ram-to-folder}

可以添加与 RAM 关联的文件夹。文件夹会在重启或断电后被清空。  
RAM 会填充至 tmpfs-max-size；如果未提供该变量，则填充至可用 RAM 的 1/2。

```ros
[admin@MikroTik] >  /disk/add type=tmpfs tmpfs-max-size=100M
[admin@MikroTik] > file print 
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME            TYPE       SIZE             CREATION-TIME       
0  tmp1             disk     100 003 840        2022-12-12 11:01:48
```

### 测试磁盘性能 {#test-disk-performance}

:::danger
磁盘性能测试可能会缓慢降低磁盘健康状况

执行写入测试时，磁盘上的所有文件和文件系统都将被销毁
:::

从 7.16 开始，可运行磁盘性能测试。磁盘必须处于禁用状态，或没有可挂载的文件系统（未格式化）。  
检查可用磁盘，如果磁盘已挂载，请将其禁用。

```ros
[admin@MikroTik] > /disk/print
Flags: B - BLOCK-DEVICE; M - MOUNTED
Columns: SLOT, MODEL, SERIAL, INTERFACE, SIZE, FREE, FS
#    SLOT  MODEL             SERIAL         INTERFACE                    SIZE            FREE  FS
0 BM usb1  JMicron External  DD56419883891  USB 3.10 5000Mbps  64 023 257 088  62 692 188 160  ext4

[admin@MikroTik] > disk disable usb1

[admin@MikroTik] > disk test disk=usb1 pattern=sequential  type=device thread-count=4 block-size=4K direction=write
Columns: SEQ, RATE, IOPS, DISK, TYPE, PATTERN, DIR, BSIZE, THREADS
SEQ  RATE          IOPS  DISK  TYPE    PATTERN     DIR    BSIZE  THREADS
0    1622.5Mbps  49 516  usb2  device  sequential  write   4096        4
1    26.2Mbps       800  usb2  device  sequential  write   4096        4
2    33.0Mbps     1 008  usb2  device  sequential  write   4096        4
3    11.7Mbps       360  usb2  device  sequential  write   4096        4
4    28.5Mbps       872  usb2  device  sequential  write   4096        4
5    34.6Mbps     1 056  usb2  device  sequential  write   4096        4
6    33.8Mbps     1 032  usb2  device  sequential  write   4096        4
TOT  255.7Mbps    7 806  usb2  device  sequential  write   4096        4

```

### 交换空间 {#swap-space}

可以为 RouterOS 设备添加交换空间。在 RouterOS 上使用 [containers](/docs/containers) 时，若需要运行所需 RAM 远超 RouterOS 设备自身内存的 containers，该功能很有用。你可以将磁盘（或分区）用作交换空间，也可以将文件用作交换空间。

#### 交换分区 {#swap-partition}

交换分区要求您有一个磁盘（或分区）连接到 RouterOS 设备。整个磁盘（或分区）都将用作交换空间，不能用于其他用途。请确保为交换分区使用高速磁盘。使用交换分区的性能优于使用交换文件。   |

要将磁盘（或分区）用作交换分区，可以使用以下命令：

```routeros
/disk/set disk1 swap=yes   
```

请确保将 `disk1` 更改为正确的磁盘名称！

#### 交换文件 {#swap-file}

使用交换文件要求磁盘已使用文件系统格式化，例如 [Btrfs](/docs/storage/btrfs)。与交换分区选项相比，整个磁盘（或分区）不会用作交换空间，只会在磁盘（或分区）上占用交换文件大小的空间。使用交换文件的性能低于使用交换分区。

要在现有文件系统上创建交换文件，可以使用以下命令：

```routeros
/disk/add type=file file-path=disk1/swapfile file-size=1G swap=yes
```

确保将 `disk1` 更改为磁盘实际挂载的正确路径。

### 挂载镜像 {#mount-images}

RouterOS 也可以直接挂载 **.iso** 和 **.squashfs** 镜像。挂载镜像时，请使用以下命令：

```routeros
/disk/add type=file file-path=disk1/mycopy.iso 
```

请确保将 `disk1/mycopy.iso` 改为镜像所在的实际路径。
