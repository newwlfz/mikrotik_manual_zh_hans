---
sidebar_key: "cli-reference/disk/format"
sidebar_position: 6
title: "format"
source: https://manual.mikrotik.com/docs/cli-reference/disk/format
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/format 
**条件：** !smips
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-system" typ="enum (fat32 | ext4 | btrfs | xfs | wipe | wipe-quick | exfat | discard | discard-secure)">
What filesystem to format the disk.
- `ext4` - Format with ext4; the default for most use cases.
- `fat32` - Format with FAT32, readable by almost any device.
- `exfat` - Format with exFAT, for large files on memory cards and USB drives.
- `btrfs` - Format with Btrfs (data checksums, snapshots, RAID); needs the [存储](../../storage.md) package.
- `xfs` - Format with XFS; needs the [存储](../../storage.md) package.
- `discard` - Discard all blocks of the disk (the equivalent of `blkdiscard`) without writing a file system.
- `discard-secure` - Same, but with a secure discard that also erases the underlying data.
- `wipe` - Overwrite all data on the disk so it cannot be recovered.
- `wipe-quick` - Remove the file system without overwriting the data; fast, but data can be recovered with tools.
</ArgTableRow>
<ArgTableRow arg="label" typ="string">文件系统标签。默认：`<slot>-fs`。</ArgTableRow>
<ArgTableRow arg="mbr-partition-table" typ="bool">在格式化过程中将 MBR 分区表写入磁盘。若不启用，磁盘将没有分区表；之后可使用 `add type=partition` 创建分区，这些分区存储在 GUID 分区表中。默认：no。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="output" typ="string">格式化进度：`mkfs` 命令行及其输出、进度百分比或字节计数器，以及最后的 `format done` 行。</ArgTableRow>
</ArgTable>
