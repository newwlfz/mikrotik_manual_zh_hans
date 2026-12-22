---
sidebar_key: "cli-reference/disk/btrfs/filesystem/balance-start"
sidebar_position: 3
title: "balance-start"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/filesystem/balance-start
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## disk/btrfs/filesystem/balance-start 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="data-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)">要转换 `data` 块所使用的配置文件：`single` 只存储一次块（仅适用于单块设备），`dup` 在同一设备上存储两次，`raid*` 配置文件则将这些块分布到多块设备上。在 [`add-device`](./add-device.md) 之后更改配置文件，即可将单磁盘文件系统转换为 Btrfs RAID，例如 `data-profile=raid1`。</ArgTableRow>
<ArgTableRow arg="metadata-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)">要将 `meta`（元数据）块转换到的配置文件。元数据相比数据量较小，因此 `dup`（单块设备的默认值）或 `raid1` 是常见选择。</ArgTableRow>
<ArgTableRow arg="system-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)">要将 `system` 块转换到的配置文件；请保持与 `metadata-profile` 相同。</ArgTableRow>
<ArgTableRow arg="data-usage" typ="range">仅重新定位使用率不超过此百分比的块，例如 `data-usage=50` 会跳过已使用超过一半的块。该值越低，平衡操作越快，但越不彻底。</ArgTableRow>
<ArgTableRow arg="metadata-usage" typ="range">仅重新定位占用率不超过此百分比的元数据块。</ArgTableRow>
<ArgTableRow arg="system-usage" typ="range">仅重新定位占用率不超过此百分比的系统块。</ArgTableRow>
</ArgTable>
