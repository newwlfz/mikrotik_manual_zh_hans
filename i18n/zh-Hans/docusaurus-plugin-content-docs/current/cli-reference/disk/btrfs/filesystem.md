---
sidebar_key: "cli-reference/disk/btrfs/filesystem"
title: "filesystem"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/filesystem
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/btrfs/filesystem
**条件：** !smips
**系统能力：** storage
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="missing-devs">文件系统的一个或多个设备缺失，因此文件系统处于降级状态。</ArgTableRow>
<ArgTableRow arg="b" typ="balancing">文件系统上正在运行平衡操作。</ArgTableRow>
<ArgTableRow arg="r" typ="replacing">文件系统上正在运行设备更换操作。</ArgTableRow>
<ArgTableRow arg="s" typ="scrubbing">文件系统上正在运行 scrub 操作。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="label" typ="string">Btrfs 文件系统的标签，用于在 btrfs 菜单中指定该文件系统，例如 `btrfsdisk`。</ArgTableRow>
<ArgTableRow arg="default-subvolume" typ="enum">在 `/file` 中作为文件系统根文件夹呈现的子卷。`<FS_ROOT>`（默认）是 Btrfs 文件系统本身的根。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="uuid" typ="string">Btrfs 文件系统的 UUID。</ArgTableRow>
<ArgTableRow arg="total-devs" typ="num">文件系统中的设备数量。</ArgTableRow>
<ArgTableRow arg="dev-ids" typ="multi { array-id, devid: num
 }">文件系统中设备的数字设备 ID；当设备缺失时，[`replace-device`](./filesystem/replace-device.md) 需要该 ID。</ArgTableRow>
<ArgTableRow arg="devs" typ="multi { array-id, dev: enum
 }">文件系统中设备的磁盘插槽，例如 `nvme8,nvme9`。</ArgTableRow>
<ArgTableRow arg="spaces" typ="multi { array-id, space: string
 }">文件系统的空间分配情况，按设备和存储配置文件（`data`、`system`、`meta`、`global-reserve`）列出，例如 `data,raid1:1.07GB nvme8:1.07GB nvme9:1.07GB, used:1%`。</ArgTableRow>
<ArgTableRow arg="balance-status" typ="string">balance 操作的状态，例如 `done`，或错误消息，例如 `BTRFS_IOC_BALANCE_V2 failed: ...`。</ArgTableRow>
<ArgTableRow arg="replace-status" typ="string">替换或移除设备操作的状态，例如 `done`，或错误消息，例如 `BTRFS_IOC_DEV_REPLACE failed: File exists` 或 `BTRFS_IOC_RM_DEV_V2 failed: Resource temporarily unavailable`。</ArgTableRow>
<ArgTableRow arg="scrub-status" typ="string">scrub 操作的状态，例如 `done`。</ArgTableRow>
<ArgTableRow arg="write-errors" typ="multi { snapshot: num
 }">写入错误计数器，文件系统中每个设备对应一个值。使用 [`reset-counters`](./filesystem/reset-counters.md) 重置。</ArgTableRow>
<ArgTableRow arg="read-errors" typ="multi { snapshot: num
 }">读取错误计数器，每个设备对应一个值。</ArgTableRow>
<ArgTableRow arg="flush-errors" typ="multi { snapshot: num
 }">刷新错误计数器，每台设备一个值。</ArgTableRow>
<ArgTableRow arg="corruption-errors" typ="multi { snapshot: num
 }">数据损坏错误计数器，每台设备一个值。</ArgTableRow>
<ArgTableRow arg="generation-errors" typ="multi { snapshot: num
 }">代际不匹配错误计数器，每台设备一个值。</ArgTableRow>
</ArgTable>
