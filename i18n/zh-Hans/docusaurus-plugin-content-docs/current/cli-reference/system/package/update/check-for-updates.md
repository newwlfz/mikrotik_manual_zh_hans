---
sidebar_key: "cli-reference/system/package/update/check-for-updates"
sidebar_position: 2
title: "check-for-updates"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/update/check-for-updates
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:22:48.478Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/package/update/check-for-updates 
**类型：** 命令

在所选发布通道中检查 MikroTik 下载服务器是否有更新的 RouterOS 版本。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="fetch-changelog" typ="switch">Whether to fetch the changelog along with the update check.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="changelog" typ="string">Changelog text for the latest available version.</ArgTableRow>
</ArgTable>
