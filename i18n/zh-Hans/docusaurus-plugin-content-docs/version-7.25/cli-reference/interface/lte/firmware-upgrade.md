---
title: "firmware-upgrade"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/lte/firmware-upgrade
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/lte/firmware-upgrade 
**条件：** !smips
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="upgrade" typ="bool">执行升级或仅检查</ArgTableRow>
<ArgTableRow arg="firmware-file" typ="file">升级镜像的路径或 URL</ArgTableRow>
<ArgTableRow arg="update-channel" typ="enum (stable | testing)">固件更新通道</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="installed" typ="string"></ArgTableRow>
<ArgTableRow arg="latest" typ="string"></ArgTableRow>
<ArgTableRow arg="note" typ="string"></ArgTableRow>
<ArgTableRow arg="status" typ="string"></ArgTableRow>
</ArgTable>
