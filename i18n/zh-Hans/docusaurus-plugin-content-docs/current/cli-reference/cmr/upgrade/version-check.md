---
sidebar_key: "cli-reference/cmr/upgrade/version-check"
sidebar_position: 4
title: "version-check"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/version-check
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## cmr/upgrade/version-check
**软件包：** cmr
**类型：** 命令

列出升级规则中配置的每个升级通道可用的最新版本。未使用任何规则的通道不会被检查。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="channel" typ="alt">Channel checked.</ArgTableRow>
<ArgTableRow arg="version" typ="string">Available versions.</ArgTableRow>
</ArgTable>
