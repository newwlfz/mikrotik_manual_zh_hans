---
title: "check-for-updates"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/package/update/check-for-updates
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/update/check-for-updates 
**类型：** 命令

在所选发布通道中检查 MikroTik 下载服务器是否有更新的 RouterOS 版本。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="fetch-changelog" typ="switch">是否在检查更新时一并获取变更日志。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="changelog" typ="string">最新可用版本的变更日志文本。</ArgTableRow>
</ArgTable>
