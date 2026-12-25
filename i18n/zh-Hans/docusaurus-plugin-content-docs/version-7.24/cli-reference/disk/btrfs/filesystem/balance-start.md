---
title: "balance-start"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/disk/btrfs/filesystem/balance-start
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## disk/btrfs/filesystem/balance-start 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="data-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)"></ArgTableRow>
<ArgTableRow arg="metadata-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)"></ArgTableRow>
<ArgTableRow arg="system-profile" typ="enum (single | dup | raid0 | raid1 | raid1c3 | raid1c4 | raid10)"></ArgTableRow>
<ArgTableRow arg="data-usage" typ="range"></ArgTableRow>
<ArgTableRow arg="metadata-usage" typ="range"></ArgTableRow>
<ArgTableRow arg="system-usage" typ="range"></ArgTableRow>
</ArgTable>
