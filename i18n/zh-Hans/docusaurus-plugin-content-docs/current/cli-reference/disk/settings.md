---
sidebar_key: "cli-reference/disk/settings"
sidebar_position: 14
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/disk/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/settings
**条件：** !smips
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-mount-point-template" typ="string">新增磁盘和分区在添加时使用的挂载点模板，用于替代其自身的 `mount-point-template`。模板变量与磁盘项上的变量相同（`[slot]`、`[model]`、`[serial]`、`[fw-version]`、`[fs-label]`、`[fs-uuid]`、`[fs]`）。默认：[slot]。</ArgTableRow>
<ArgTableRow arg="auto-smb-sharing" typ="bool">新增磁盘或分区是否自动获得 SMB 共享（请参阅 SMB 页面）。后续格式化创建的新项也会获得该共享，新增的 `tmpfs` 文件夹同样如此。某些路由器（例如 hAP ax²）的默认配置将其设置为 `yes`，因此新磁盘和文件夹会在 LAN 上共享。默认：no。</ArgTableRow>
<ArgTableRow arg="auto-smb-user" typ="enum">由 `auto-smb-sharing=yes` 创建的自动 SMB 共享的默认用户。默认：guest。</ArgTableRow>
<ArgTableRow arg="auto-media-sharing" typ="bool">新增磁盘或分区（包括新增的 `tmpfs` 文件夹）是否自动添加到 DLNA 媒体服务器（`/ip/media`）。某些路由器（例如 hAP ax²）的默认配置将其设置为 `yes`。默认：no。</ArgTableRow>
<ArgTableRow arg="auto-media-interface" typ="iface_enum { none }">当 `auto-media-sharing=yes` 时，为新磁盘创建的动态 `/ip/media` 条目所使用的接口。某些路由器（例如 hAP ax²）的默认配置将其设置为 `bridge`。默认值：无。</ArgTableRow>
</ArgTable>
