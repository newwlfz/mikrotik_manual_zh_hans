---
title: "balance-start"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/disk/btrfs/filesystem/balance-start
captured_at: '2026-12-12T06:33:11.813Z'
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
<ArgTableRow arg="data-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)">要将 `data` 块转换成的配置文件：`single` 只存储一份数据（仅在单设备上有意义），`dup` 在同一设备上存储两份，`raid*` 配置文件将数据分布到多个设备上。在 [`add-device`](./add-device.md) 之后更改配置文件，可将单盘文件系统变为 Btrfs RAID，例如 `data-profile=raid1`。</ArgTableRow>
<ArgTableRow arg="metadata-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)">要将 `meta`（元数据）块转换成的配置文件。元数据相比数据量很小，因此 `dup`（单设备时的默认值）或 `raid1` 是常见选择。</ArgTableRow>
<ArgTableRow arg="system-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)">要将 `system` 块转换成的配置文件；请保持与 `metadata-profile` 相同。</ArgTableRow>
<ArgTableRow arg="data-usage" typ="range">仅重新定位占用率不超过此百分比的数据块，例如 `data-usage=50` 会跳过占用超过一半的块。该值越低，平衡操作越快，但不完整。</ArgTableRow>
<ArgTableRow arg="metadata-usage" typ="range">仅重定位填充率不超过此百分比的元数据块。</ArgTableRow>
<ArgTableRow arg="system-usage" typ="range">仅重定位填充率不超过此百分比的系统块。</ArgTableRow>
</ArgTable>
