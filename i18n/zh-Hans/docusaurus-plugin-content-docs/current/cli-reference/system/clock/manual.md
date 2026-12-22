---
sidebar_key: "cli-reference/system/clock/manual"
sidebar_position: 1
title: "manual"
source: https://manual.mikrotik.com/docs/cli-reference/system/clock/manual
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/clock/manual
**类型：** 设置目录

手动 GMT 偏移与夏令时设置，在 [`/system/clock`](/docs/cli-reference/system/clock/docs/cli-reference/system/clock) 中 `time-zone-name` 为 `manual` 时生效。参阅 [时钟](../../../system-information-and-utilities.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="time-zone" typ="timezone">夏令时未生效时的 GMT 偏移量。仅当 `time-zone-name` 为 `manual` 时生效。默认值：+00:00。</ArgTableRow>
<ArgTableRow arg="dst-delta" typ="timezone">夏令时生效时添加到 `time-zone` 的偏移量。对于冬季时间为夏令时段的时区，接受负值。默认值：+00:00。</ArgTableRow>
<ArgTableRow arg="dst-start" typ="date">夏令时时段开始的本地日期和时间。夏令时严格按配置从 `dst-start` 生效到 `dst-end`：该时段为单个日期范围，不会在后续年份重复。如果 `dst-start` 晚于 `dst-end`，则夏令时永不生效。格式：YYYY-MM-DD HH:MM:SS。若省略日期或时间部分，该部分会被重置：日期为 1970-01-01，时间为 00:00:00（例如 `dst-start=05:00:00` 会得到 `1970-01-01 05:00:00`），因此请始终同时提供两部分。默认值：1970-01-01 00:00:00。</ArgTableRow>
<ArgTableRow arg="dst-end" typ="date">夏令时时段结束的本地日期和时间。时段的应用方式请参阅 `dst-start`。格式：YYYY-MM-DD HH:MM:SS。若省略日期或时间部分，该部分会被重置：日期为 1970-01-01，时间为 00:00:00，因此请始终同时提供两部分。默认值：1970-01-01 00:00:00。</ArgTableRow>
</ArgTable>
