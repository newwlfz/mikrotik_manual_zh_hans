---
sidebar_key: "hardware/disks"
title: "磁盘"
description: "RouterOS 如何检测、格式化并管理磁盘和分区：槽位名称、自动挂载、挂载点、分区、交换空间、基于 RAM 的文件夹、文件系统检查和性能测试。"
tags:
  - 'disks'
  - 'storage'
  - 'filesystem'
source: https://manual.mikrotik.com/docs/hardware/disks
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "磁盘"
---

[*Disks CLI Reference*](/docs/cli-reference/disk)

RouterOS 会检测连接到路由器的存储驱动器（USB、SATA、NVMe 和 microSD 驱动器），并在启动时或插入时自动挂载它们。可使用任意数量的驱动器，上限取决于路由器的支持能力，例如用于 User Manager 数据库、Web Proxy 缓存、Container 存储或日志文件。

本页介绍驱动器本身：如何检测、格式化和管理。网络存储协议（iSCSI、NFS、SMB、NVMe over TCP）、RAID 和高级文件系统属于 [Storage](/docs/storage) 软件包，相关内容在 [Storage](/docs/storage) 章节中介绍。

:::info
**Storage 软件包**增加了磁盘监控、RAID、rsync、iSCSI、NVMe over TCP、NFS、SMB 客户端以及 Btrfs 和 XFS 文件系统。详情请参阅 [Storage](/docs/storage) 章节。
:::

:::danger
从 RouterOS 设备上物理移除磁盘前，务必先使用 `/disk/eject`，否则可能导致数据丢失。
:::

## 磁盘的检测方式 {#how-disks-are-detected}

`/disk` 菜单会列出所有受支持且工作正常的已连接存储设备，包括空的驱动器插槽。每个驱动器都会根据所连接的接口获得插槽名称和编号，例如 `usb1`、`sata1` 或 `nvme1`。

```ros
[admin@MikroTik] > /disk/print proplist=slot,model,interface,size,fs where slot=nvme9
Flags: B - BLOCK-DEVICE
Columns: SLOT, MODEL, INTERFACE, SIZE, FS
#   SLOT   MODEL        INTERFACE                   SIZE  FS
0 B nvme9  TS1TUTE210T  PCIe 2x8 GT/s  1 024 209 543 168  -
```

`print` 输出中的关键标志：

- `B - BLOCK-DEVICE` 表示该设备用于存储数据，因此可以格式化并使用。没有此标志的设备（例如 PCIe 桥接器）仅描述磁盘布局。
- `E - EMPTY` 表示空插槽。
- `M - MOUNTED` 表示文件系统已挂载的磁盘或分区。

完整的标志列表请参阅 [磁盘 CLI 参考](/docs/cli-reference/disk)。

文件系统和分区表受支持的磁盘会自动挂载，并显示在 `/file` 中。要确认磁盘是否可用，请在连接后检查它是否出现在 `/file` 中。

## 格式化磁盘 {#format-a-disk}

对于新磁盘，首先要做的就是格式化。要格式化磁盘，请选择文件系统，并使用槽位名称运行 `/disk/format`。RouterOS 会请求确认，格式化磁盘并自动挂载：

```ros
[admin@MikroTik] > /disk/format nvme9 file-system=ext4
nvme9: file-system: ext4
nvme9: mke2fs -t ext4 -L nvme9-fs /dev/nvme0n1
...
nvme9: Creating journal (262144 blocks): done
nvme9: Writing superblocks and filesystem accounting information: done
nvme9: format done
```

如果没有标签，RouterOS 会将文件系统标记为 `<slot>-fs`，因此 `nvme9` 的标签为 `nvme9-fs`。文件系统选项：

- `ext4`  -  大多数用例的默认选择。支持多个分区和日志功能，且速度快。
- `fat32` 和 `exfat`  -  几乎任何设备都可读取，例如相机或 Android 手机。`fat32` 有 4 GB 文件大小限制。
- `btrfs` 和 `xfs`  -  高级文件系统，需要 [Storage](/docs/storage) 软件包。请参阅 [Btrfs](/docs/storage/btrfs)。
- `discard` 和 `discard-secure`  -  丢弃驱动器上的所有块，而不写入文件系统。
- `wipe` 和 `wipe-quick`  -  删除文件系统和所有数据。`wipe` 会覆盖数据，因此无法恢复；`wipe-quick` 仅删除文件系统。

格式化会破坏目标设备上的所有数据。对于文件系统仅部分占用的磁盘，可使用 `file-system=wipe-quick` 快速将其删除。

格式化后，驱动器会自动挂载：

```ros
[admin@MikroTik] > /disk/print where slot=nvme9
Flags: B - BLOCK-DEVICE; M - MOUNTED
Columns: SLOT, MOUNT-POINT, MODEL, INTERFACE, SIZE, FS
#    SLOT   MOUNT-POINT  MODEL        INTERFACE                   SIZE  FS
0 BM nvme9  nvme9        TS1TUTE210T  PCIe 2x8 GT/s  1 024 209 543 168  ext4
```

```ros
[admin@MikroTik] > /file/print where name~"nvme9"
Columns: NAME, TYPE, LAST-MODIFIED
# NAME              TYPE       LAST-MODIFIED
0 nvme9             disk       2026-09-25 11:47:05
1 nvme9/lost+found  directory  2026-09-25 11:47:05
```

## 挂载点 {#mount-points}

已挂载的文件系统可通过其挂载点访问，该挂载点也是 `/file` 中以及其他功能引用文件时使用的路径前缀。默认情况下，挂载点就是插槽名称，因此 `nvme1` 上的文件以 `nvme1/...` 表示。

当同一驱动器在两次启动之间可能位于不同插槽时（例如在多盘位机箱中），请使用 `mount-point-template` 为其设置稳定的挂载点。该模板可以组合以下变量：

- `[slot]`
- `[model]`
- `[serial]`
- `[fw-version]`
- `[fs-label]`
- `[fs-uuid]`
- `[fs]`

例如，按序列号挂载磁盘：

```ros
/disk/set nvme1 mount-point-template="[serial]"
```

变量可以组合使用，例如 `mount-point-template="[model]-[fs]"`。空模板会被拒绝。`/disk/settings` 中的 `default-mount-point-template` 设置会将模板应用到每个新磁盘和分区。

## Partitions

要将磁盘划分为多个分区，请先在不带分区表的情况下对其格式化，然后再添加分区。RouterOS 将分区信息保存在 GUID 分区表（GPT）中。

```ros
/disk/format nvme9 file-system=ext4
/disk/add type=partition parent=nvme9 partition-size=4G
```

```ros
[admin@MikroTik] > /disk/print where slot~"nvme9"
Flags: B - BLOCK-DEVICE; g - GUID-PARTITION-TABLE, p - PARTITION
Columns: SLOT, MODEL, INTERFACE, SIZE, FS
#    SLOT         MODEL        INTERFACE                   SIZE  FS
0 Bg nvme9        TS1TUTE210T  PCIe 2x8 GT/s  1 024 209 543 168  -
1 Bp nvme9-part1  TS1TUTE210T                     4 000 000 000  -
```

每个分区都有自己的槽位名称，该名称由父级派生而来：`nvme9` 的第一个分区是 `nvme9-part1`。`g - GUID-PARTITION-TABLE` 标志标记父级，`p - PARTITION` 标志标记各个分区。

- 未指定 `partition-size` 时，分区将使用驱动器上的全部剩余空间。
- 使用 `partition-offset` 设置分区的起始位置，单位为字节。
- 分区的使用方式与磁盘类似：对其进行格式化、挂载，并以其自身的槽位名称进行管理。
- 在 `/disk/format` 中，`mbr-partition-table=yes` 会改为写入 MBR 分区表；仅在目标系统不接受 GPT 分区表时使用。

## 交换空间 {#swap-space}

:::info
交换空间需要 [container](/docs/containers) 软件包。
:::

交换空间为 [containers](/docs/containers) 预留，使其能够使用比路由器可用内存更多的内存运行。它可以是整个分区或一个文件。交换空间大小上限为路由器可用 RAM 的 10 倍。

交换分区将整个磁盘或分区专用于交换，性能优于交换文件：

```ros
/disk/set nvme9-part1 swap=yes
```

交换文件驻留在现有文件系统上，例如 [Btrfs](/docs/storage/btrfs) 磁盘，并且仅占用与其大小相等的空间：

```ros
/disk/add type=file file-path=nvme9-part1/swapfile file-size=512M swap=yes
```

交换文件会显示在 `/disk` 中，并带有 `S - SWAP-ENABLED` 标志：

```ros
[admin@MikroTik] > /disk/print where slot~"nvme9"
Flags: B - BLOCK-DEVICE; M - MOUNTED, S - SWAP-ENABLED
       g - GUID-PARTITION-TABLE, p - PARTITION
Columns: SLOT, MOUNT-POINT, SIZE, FS, SWAP
#     SLOT                       MOUNT-POINT               SIZE  FS    SWAP
0 B g nvme9                                   1 024 209 543 168  -     no
1 BMp nvme9-part1                nvme9-part1      4 000 000 000  ext4  no
2  S  file-nvme9-part1-swapfile                     536 866 816  -     yes
```

## 基于 RAM 的文件夹 {#ram-backed-folder}

要将文件保存在 RAM 中，请添加 `tmpfs` 文件夹。路由器重启或断电时，其内容会被清空。

```ros
/disk/add type=tmpfs tmpfs-max-size=100M
```

该文件夹在 `/file` 中显示为磁盘条目，例如 `tmp1`。`tmpfs-max-size` 限制该文件夹可使用的内存大小。在存储空间有限的设备上，或对于重启后必须清除的数据，请使用基于内存的文件夹。有关大小限制、共享以及重启后的行为，请参阅 [Tmpfs](/docs/storage/tmpfs)。

## 挂载镜像 {#mount-images}

RouterOS 还可以直接挂载 `.iso` 和 `.squashfs` 镜像。要挂载镜像，请使用以下命令：

```ros
/disk/add type=file file-path=disk1/mycopy.iso
```

请确保将 `disk1/mycopy.iso` 改为镜像所在的实际路径。

## 磁盘日志 {#log-on-disk}

在磁盘上配置日志记录时，请务必手动创建用于存放日志文件的目录，因为在这种情况下，不存在的目录不会自动创建。

```ros
[admin@MikroTik] >  /system/logging/action/set disk disk-file-name=disk1/log
```

日志文件会出现在 `/file` 中你创建的目录下：

```ros
[admin@MikroTik] >  /file/print where name~"disk1/log"
 # NAME                                              TYPE                             SIZE CREATION-TIME
 0 disk1/log                                        directory                             2015-07-03 12:44:09
 1 disk1/log/syslog.0.txt                           .txt file                         160 2015-07-03 12:44:11
```

:::note
firewall、web-proxy 等日志主题往往会在系统 NAND 磁盘上保存大量日志或快速写入日志，从而加速磁盘磨损。此时请改用外接存储或远程日志记录，或将数据保存到 RAM 文件夹中。
:::

## 磁盘上的 Web Proxy 缓存 {#web-proxy-cache-on-a-disk}

Web Proxy 将缓存存放在磁盘上，通常是 USB 驱动器。在 `IP -> Proxy` 下设置缓存路径（即 `/ip/proxy` 的 `cache-path` 设置），Web Proxy 的存储便会自动创建在 `/file` 中。如果使用不存在的目录路径，也会自动创建相应的子目录：

```ros
[admin@MikroTik] >  /ip/proxy/set cache-path=usb1/cache-n-db/proxy/
```

```ros
[admin@MikroTik] >  /file/print
 # NAME                                              TYPE                             SIZE CREATION-TIME
 0 skins                                             directory                             2015-03-02 18:56:23
 1 sys-note.txt                                      .txt file                        23   2015-07-03 11:40:48
 2 usb1                                             disk                                  2015-07-03 11:35:05
 3 usb1/lost+found                                  directory                             2015-07-03 11:34:56
 4 usb1/cache-n-db                                  directory                             2015-07-03 11:41:54
 5 usb1/cache-n-db/proxy                            web-proxy store                       2015-07-03 11:42:09
```

缓存配置请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

## 检查和修复 {#check-and-repair}

`/disk/check` 和 `/disk/repair` 用于对驱动器执行文件系统检查，相当于 `fsck`/`e2fsck`。它们适用于 ext4、Btrfs 和 XFS。仍在使用的文件系统无法检查：

```ros
/disk/check nvme9-part1
Columns: OUTPUT
OUTPUT
could not unmount, stop using it first
```

如果分区上的交换文件使其仍被占用，也会出现这种情况；请在检查分区前移除交换项。请先卸载文件系统：

```ros
/disk/set nvme9-part1 mount-filesystem=no
```

`check` 仅报告错误，不会更改任何内容：

```ros
/disk/check nvme9-part1
Columns: OUTPUT
OUTPUT
e2fsck 1.46.5 (30-Dec-2021)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
nvme9-part1-fs: 12/244320 files (0.0% non-contiguous), 166617/976562 blocks
```

`repair` 会修复发现的错误：

```ros
/disk/repair nvme9-part1
Columns: OUTPUT
OUTPUT
e2fsck 1.46.5 (30-Dec-2021)
nvme9-part1-fs: clean, 12/244320 files, 166617/976562 blocks
```

## 测试磁盘性能 {#test-disk-performance}

`/disk/test` 用于测量磁盘的持续吞吐量和 IOPS。测试在后台运行，每完成一个块就输出一行，并额外输出一行 `TOT` 来汇总结果。

```ros
/disk/test disk=nvme9-part2 direction=read pattern=sequential type=device block-size=4K duration=20
Columns: SEQ, RATE, IOPS, BYTES, DISK, THREAD, TYPE, PATTERN, DIR, BSIZE, STATE
  ...  11.7Gbps  359 651  1404.9MiB  nvme9-part2  0  device  sequential  read  4096
  ...  11.8Gbps  360 192  1407.0MiB  nvme9-part2  0  device  sequential  read  4096
R TOT  11.8Gbps  360 676  26.1GiB    nvme9-part2  0  device  sequential  read  4096
```

- `direction=read` 不会更改磁盘内容，并可在已挂载的文件系统上运行。
- `direction=write` 会销毁目标磁盘上的所有数据；仅对准备清除数据的磁盘运行写入测试。
- 为测试指定 `duration`，使其自行停止；若不指定，测试将持续运行，直到被停止。
- 新测试需要准备一段时间，在此期间 `state` 列显示 `clear caches`，直到开始输出数值。

:::danger
磁盘性能测试可能会逐渐降低磁盘健康状态。

写入操作将销毁其所在磁盘上的所有数据。
:::

## 监控流量与计数器 {#monitor-traffic-and-counters}

`/disk/monitor-traffic` 显示驱动器的实时活动：I/O 操作、传输的字节数与速度，同时给出累计值和每秒值：

```ros
/disk/monitor-traffic nvme9-part2 once
                  slot:    nvme9-part2
              read-ops:        113 229
   read-ops-per-second:              0
            read-bytes: 29 668 814 848
             read-rate:           0bps
           read-merges:              0
             read-time:       48s149ms
             write-ops:              0
```

`/disk/reset-counters` 将这些计数器重置为零，包括错误计数器。

## 弹出与扫描 {#eject-and-scan}

移除驱动器前，请先将其弹出，以免数据丢失：

```ros
/disk/eject nvme9
```

驱动器弹出后会被卸载，其插槽会显示 `E - EMPTY` 标志，直到驱动器被移除。`/disk/scan` 可重新检测在未重启的情况下插入或移除的驱动器，并在重新连接后恢复该驱动器。

`/disk/trim` 会丢弃已挂载文件系统中未使用的块（相当于 `fstrim`），以免 SSD 写入性能下降。USB 驱动器不支持 Trim，部分 NVMe 外接盒也不支持。

## S.M.A.R.T. 驱动器健康状态 {#smart-drive-health}

驱动器健康监控通过 S.M.A.R.T. 读取支持该功能的驱动器的诊断信息，例如温度、使用情况和错误计数器。请参阅 [S.M.A.R.T. 信息](/docs/hardware/disks/smart)。

## Related

- [存储](/docs/storage)  -  RAID、网络存储协议和高级文件系统。
- [Containers](/docs/containers)  -  占用磁盘空间用于存放镜像和交换空间。
- [S.M.A.R.T. 信息](/docs/hardware/disks/smart)  -  驱动器健康监控。
- [磁盘 CLI 参考](/docs/cli-reference/disk)  -  `/disk` 的所有命令和参数。
