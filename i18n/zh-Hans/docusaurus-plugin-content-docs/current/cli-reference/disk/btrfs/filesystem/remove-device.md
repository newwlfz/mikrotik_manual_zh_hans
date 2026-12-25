---
sidebar_key: "cli-reference/disk/btrfs/filesystem/remove-device"
sidebar_position: 4
title: "remove-device"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/filesystem/remove-device
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## disk/btrfs/filesystem/remove-device
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="device" typ="enum">要从文件系统中移除的设备磁盘槽位，例如 `nvme9`。设备上的数据会先迁移到其余设备；如果使用更少的设备无法保留当前配置文件，移除操作将失败（例如设备数量降至两个以下时，无法保留 `data,raid1`）。</ArgTableRow>
<ArgTableRow arg="device-id" typ="num">要移除设备的数字设备 ID（请参阅 [`filesystem`](../filesystem.md) 中的 `dev-ids`）；当设备缺失且不再有槽位时需要此项。</ArgTableRow>
</ArgTable>
