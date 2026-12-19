---
sidebar_key: "storage/tmpfs"
sidebar_position: 13
title: "Tmpfs"
description: "Tmpfs 是 RAM 中用于存放数据包捕获和下载等临时文件的文件夹。其大小设有上限，重启后内容会丢失。"
tags:
  - 'storage'
  - 'tmpfs'
source: https://manual.mikrotik.com/docs/storage/tmpfs
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

Tmpfs 是 RAM 中的文件夹。RouterOS 将其显示为磁盘，例如 `tmp1`，文件可以像放入其他磁盘一样放入其中。将其用于只需短时间保留且不应磨损或占满闪存的文件：数据包捕获文件、脚本下载并导入的文件以及其他临时文件。Tmpfs 是 RouterOS 基础软件包的一部分，可在所有具有 `/disk` 菜单的设备上使用，而 SMIPS 设备没有该菜单。

:::warning
路由器重启或断电时，Tmpfs 中的内容会丢失。请将要保留的文件复制到闪存、USB 磁盘或计算机。
:::

## 创建 RAM 文件夹 {#create-a-ram-folder}

添加一个最大可容纳 100 MB 的文件夹：

```ros
/disk/add type=tmpfs tmpfs-max-size=100M
```

```ros
[admin@MikroTik] > /disk/print
Flags: M - MOUNTED
Columns: SLOT, MOUNT-POINT, MODEL, INTERFACE, SIZE, FREE, USE, FS
#   SLOT  MOUNT-POINT  MODEL  INTERFACE         SIZE         FREE  USE  FS
0 M tmp1  tmp1         tmpfs  ram        100 003 840  100 003 840  0%   tmpfs
```

第一个文件夹获得槽位名称 `tmp1`，下一个获得 `tmp2`。槽位名称是文件路径的开头，例如 `tmp1/capture.pcap`，其他命令通过该名称引用此文件夹。

大小采用十进制单位：`100M` 等于 100 000 000 字节。`/disk/print` 中显示的大小会向上取整为完整的 4 KiB 内存页，因此该文件夹显示为 100 003 840。`tmpfs-max-size` 是该文件夹可增长到的最大值；RAM 仅由存储在该文件夹中的文件占用。

## 检查文件夹共享了什么 {#check-what-the-folder-shares}

在默认配置启用了自动磁盘共享的路由器上，新建的 tmpfs 一经创建即会共享。请先检查路由器的设置：

```ros
/disk/settings/print
```

例如，hAP ax² 的默认配置会设置 `auto-smb-sharing=yes`、`auto-media-sharing=yes` 和 `auto-media-interface=bridge`。随后，该文件夹会获得一个供只读用户 `guest` 使用的 SMB 共享（该用户无需密码），并在 `bridge` 上获得一个 DLNA 媒体服务器。当 `/ip/smb` 设置为 `enabled=auto` 时，该共享还会启动 SMB 服务器。SMB 服务器监听所有接口（`interfaces=all`），只有防火墙限制谁能访问它；默认防火墙允许 LAN。任何能访问 SMB 服务器的人都可以以 `guest` 身份读取该文件夹中的文件，包括数据包捕获文件，除非在 `/ip/smb/users` 中禁用了 `guest` 用户。

开启自动共享时，创建文件夹并关闭共享。重启后该设置仍会保留：

```ros
/disk/add type=tmpfs tmpfs-max-size=100M smb-sharing=no media-sharing=no
```

`/disk/print` 中的标志 `s`（SMB 共享）和 `m`（媒体共享）显示哪些文件夹已共享。此处 `tmp1` 是通过自动共享创建的，而 `tmp2` 是通过上一条命令创建的：

```ros
[admin@MikroTik] > /disk/print
Flags: M - MOUNTED; s - SMB-SHARING; m - MEDIA-SHARING
Columns: SLOT, MOUNT-POINT, MODEL, INTERFACE, SIZE, FREE, USE, FS
#     SLOT  MOUNT-POINT  MODEL  INTERFACE         SIZE         FREE  USE  FS
0 Msm tmp1  tmp1         tmpfs  ram        100 003 840  100 003 840  0%   tmpfs
1 M   tmp2  tmp2         tmpfs  ram        100 003 840  100 003 840  0%   tmpfs
```

文件夹的 SMB 共享是 `/ip/smb/shares` 中的一个动态条目：

```ros
[admin@MikroTik] > /ip/smb/shares/print
Flags: D - DYNAMIC; X - DISABLED; * - DEFAULT
Columns: NAME, DIRECTORY, REQUIRE-ENCRYPTION, VALID-USERS
#     NAME  DIRECTORY  REQUIRE-ENCRYPTION  VALID-USERS
0  X* pub   /pub       no
1 D   tmp1  /tmp1      no                  guest
```

停止共享已共享的文件夹：

```ros
/disk/set tmp1 smb-sharing=no media-sharing=no
```

停止自动共享新磁盘和文件夹：

```ros
/disk/settings/set auto-smb-sharing=no auto-media-sharing=no
```

如需主动与自己的用户共享文件，请参阅 [SMB](/docs/storage/smb) 和 [DLNA 媒体服务器](/docs/storage/dlna)。

## 将数据包捕获保留在 RAM 中 {#keep-packet-captures-in-ram}

数据包捕获文件可能增长得很快。请将其写入 tmpfs 而不是闪存，并将 `file-limit`（单位为 KiB）保持在文件夹大小以下：`50000KiB` 约为 51 MB，可容纳在 100 MB 的文件夹中。

```ros
/tool/sniffer/set file-name=tmp1/capture.pcap file-limit=50000KiB \
    filter-interface=ether1
/tool/sniffer/start
```

捕获到所需数据包后，停止捕获：

```ros
/tool/sniffer/stop
```

在路由器重启之前，通过 WinBox 或 WebFig 中的 Files 菜单（参见[在 WinBox 中管理文件](/docs/system-information-and-utilities/files#manage-files-in-winbox)），或从计算机使用 `scp` 下载 `tmp1/capture.pcap`：

```bash
scp admin@192.168.88.1:tmp1/capture.pcap .
```

有关过滤器和实时流式传输，请参见[数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

## 检查文件夹的占用情况 {#check-how-full-the-folder-is}

`/disk/print` 的 `FREE` 和 `USE` 列显示文件夹已使用的容量。写入后几秒钟，这些列会更新。列出文件夹中的文件：

```ros
[admin@MikroTik] > /file/print where name~"^tmp1"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME               TYPE        SIZE     LAST-MODIFIED
0 tmp1               disk                 2026-10-01 08:35:03
1 tmp1/capture.pcap  .pcap file  19.8KiB  2026-10-01 08:35:08
```

当文件夹已满时，写入操作会失败。例如，`/tool/fetch` 会以 `failure: cannot download: file too large, no space left on disk` 停止，并且不会保留部分文件。

## 更改大小或删除文件夹 {#change-the-size-or-delete-the-folder}

新大小会立即生效，对已挂载的文件夹同样适用：

```ros
/disk/set tmp1 tmpfs-max-size=200M
```

删除该文件夹及其中的所有文件。RouterOS 不会要求确认：

```ros
/disk/remove tmp1
```

## 技术细节 {#technical-details}

### 大小限制 {#size-limit}

未设置 `tmpfs-max-size`（此时读数为 `0`）时，文件夹可增长到路由器 RAM 的约一半，例如在具有 1 GB RAM 的路由器上为 464 MB。RouterOS 会累加所有 tmpfs 文件夹的最大大小，其中未设置 `tmpfs-max-size` 的文件夹按 RAM 的一半计算；当总计超过路由器可提供的内存时，RouterOS 会拒绝新的容量值：

```text
failure: too much memory requested for tmpfs/ramdisk
```

### 内存使用 {#memory-use}

空的 tmpfs 不预留 RAM。其中的文件会占用 RAM，并降低 `/system/resource` 中的 `free-memory`。占满 RAM 的文件可能导致路由器内存耗尽，因此请将 `tmpfs-max-size` 设置得远低于空闲内存。

### 重启之后 {#after-a-reboot}

`/disk` 条目及其设置会保留在配置中。重启后，RouterOS 会在相同的 slot 名称下重新挂载该文件夹，且内容为空。该文件夹的 SMB 和 DLNA 自动共享也会随之恢复；而设置为 `smb-sharing=no` 和 `media-sharing=no` 的文件夹则保持不共享。

### 不是块设备 {#not-a-block-device}

tmpfs 是文件系统，不是块设备，因此无法对其进行格式化：

```text
failure: cannot format nfs/smb/tmpfs/sshfs file systems
```

若 RAM 用作块设备（例如作为 RAID 成员），请使用 [Ramdisk](/docs/storage/ramdisk)。

有关各参数，请参阅 [`/disk` CLI reference](/docs/cli-reference/disk)。
