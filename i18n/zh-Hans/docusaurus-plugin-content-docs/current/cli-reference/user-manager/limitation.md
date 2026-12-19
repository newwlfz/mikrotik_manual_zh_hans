---
sidebar_key: "cli-reference/user-manager/limitation"
sidebar_position: 5
title: "limitation"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/limitation
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/limitation 
**软件包：** userman-5
**类型：** 目录

配置文件的限制集合：速度、流量和时间。限制通过 `/user-manager/profile-limitation` 关联到配置文件。流量和时间限制会将用户的全部会话合并计算，并在路由器发送计费更新时进行检查。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the limitation.</ArgTableRow>
<ArgTableRow arg="download-limit" typ="num">Bytes that a user can download. Default: 0 (no limit).</ArgTableRow>
<ArgTableRow arg="upload-limit" typ="num">Bytes that a user can upload. Default: 0 (no limit).</ArgTableRow>
<ArgTableRow arg="transfer-limit" typ="num">Bytes that a user can download and upload together. Default: 0 (no limit).</ArgTableRow>
<ArgTableRow arg="uptime-limit" typ="time">Time that a user can be connected. Default: `0s` (no limit).</ArgTableRow>
<ArgTableRow arg="reset-counters-start-time" typ="date">Date and time from which `reset-counters-interval` is counted.</ArgTableRow>
<ArgTableRow arg="reset-counters-interval" typ="alt { constant: enum (disabled | hourly | daily | weekly | monthly)
, reset-counters-interval: time
 }">How often the counters of the users are cleared: `hourly`, `daily`, `weekly`, `monthly` or `disabled`. Default: `disabled`.</ArgTableRow>
<ArgTableRow arg="rate-limit-rx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: the speed that the router receives from the user (upload), in bits per second.</ArgTableRow>
<ArgTableRow arg="rate-limit-tx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: the speed that the router sends to the user (download), in bits per second.</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-rx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: burst rate for upload.</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-tx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: burst rate for download.</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-threshold-rx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: burst threshold for upload.</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-threshold-tx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: burst threshold for download.</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-time-rx" typ="time">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: burst time for upload.</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-time-tx" typ="time">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: burst time for download.</ArgTableRow>
<ArgTableRow arg="rate-limit-min-rx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: guaranteed rate (`limit-at`) for upload.</ArgTableRow>
<ArgTableRow arg="rate-limit-min-tx" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: guaranteed rate (`limit-at`) for download.</ArgTableRow>
<ArgTableRow arg="rate-limit-priority" typ="num">Part of the rate limit that is sent in the Mikrotik-Rate-Limit attribute: priority of the queue.</ArgTableRow>
</ArgTable>
