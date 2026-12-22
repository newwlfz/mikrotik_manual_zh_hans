---
sidebar_key: "cli-reference/system/package/update/check-for-updates"
sidebar_position: 2
title: "check-for-updates"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/update/check-for-updates
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/package/update/check-for-updates 
**类型：** 命令

在所选发布通道中检查 MikroTik 下载服务器是否有更新的 RouterOS 版本。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="fetch-changelog" typ="switch">是否在检查更新时同时获取更新日志。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="changelog" typ="string">最新可用版本的更新日志文本。</ArgTableRow>
</ArgTable>
