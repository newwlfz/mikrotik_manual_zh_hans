---
sidebar_key: "cli-reference/interface/lte/settings"
sidebar_position: 9
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/lte/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/lte/settings
**条件：** !smips
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mode" typ="enum (auto | serial | mbim | user)"></ArgTableRow>
<ArgTableRow arg="esim-channel" typ="enum (auto | at)"></ArgTableRow>
<ArgTableRow arg="firmware-path" typ="string"></ArgTableRow>
<ArgTableRow arg="log-dir" typ="file" syscap="modemlog"></ArgTableRow>
<ArgTableRow arg="log-file-count" typ="num" syscap="modemlog">在 log-dir 中保留的轮转调制解调器日志文件数量</ArgTableRow>
<ArgTableRow arg="log-filter-file" typ="file" syscap="modemlog">用于捕获调制解调器日志的过滤器文件</ArgTableRow>
<ArgTableRow arg="info-polling-interval" typ="num" syscap="tr069-client">info 轮询间隔，单位为秒</ArgTableRow>
<ArgTableRow arg="link-recovery-timer" typ="num">单位为秒</ArgTableRow>
<ArgTableRow arg="sim-slot" typ="enum" syscap="sim-slot"></ArgTableRow>
<ArgTableRow arg="sim-link" typ="enum" syscap="sim-link"></ArgTableRow>
<ArgTableRow arg="external-antenna" typ="enum (main | div | both | none)" syscap="modem-antenna-switch"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="external-antenna-selected" typ="enum (main | div | both | none | none)" syscap="modem-antenna-switch"></ArgTableRow>
</ArgTable>
