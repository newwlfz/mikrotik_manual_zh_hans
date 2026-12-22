---
sidebar_key: "cli-reference/user-manager/limitation"
sidebar_position: 5
title: "limitation"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/limitation
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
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
<ArgTableRow arg="name" typ="string" mandatory="1">限制的名称。</ArgTableRow>
<ArgTableRow arg="download-limit" typ="num">用户可下载的字节数。默认值：0（无限制）。</ArgTableRow>
<ArgTableRow arg="upload-limit" typ="num">用户可上传的字节数。默认值：0（无限制）。</ArgTableRow>
<ArgTableRow arg="transfer-limit" typ="num">用户可同时下载和上传的字节数。默认值：0（无限制）。</ArgTableRow>
<ArgTableRow arg="uptime-limit" typ="time">用户可保持连接的时间。默认值：`0s`（无限制）。</ArgTableRow>
<ArgTableRow arg="reset-counters-start-time" typ="date">计算 `reset-counters-interval` 的起始日期和时间。</ArgTableRow>
<ArgTableRow arg="reset-counters-interval" typ="alt { constant: enum (disabled | hourly | daily | weekly | monthly)
, reset-counters-interval: time
 }">清除用户计数器的频率：`hourly`、`daily`、`weekly`、`monthly` 或 `disabled`。默认：`disabled`。</ArgTableRow>
<ArgTableRow arg="rate-limit-rx" typ="num">通过 Mikrotik-Rate-Limit 属性下发的速率限制的一部分：路由器从用户接收的速率（上传），单位为比特每秒。</ArgTableRow>
<ArgTableRow arg="rate-limit-tx" typ="num">通过 Mikrotik-Rate-Limit 属性下发的速率限制的一部分：路由器向用户发送的速率（下载），单位为比特每秒。</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-rx" typ="num">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：上传的突发速率。</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-tx" typ="num">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：下载的突发速率。</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-threshold-rx" typ="num">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：上传的突发阈值。</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-threshold-tx" typ="num">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：下载的突发阈值。</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-time-rx" typ="time">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：上传的突发时间。</ArgTableRow>
<ArgTableRow arg="rate-limit-burst-time-tx" typ="time">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：下载的突发时间。</ArgTableRow>
<ArgTableRow arg="rate-limit-min-rx" typ="num">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：上传的保证速率（`limit-at`）。</ArgTableRow>
<ArgTableRow arg="rate-limit-min-tx" typ="num">Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：下载的保证速率（`limit-at`）。</ArgTableRow>
<ArgTableRow arg="rate-limit-priority" typ="num">在 Mikrotik-Rate-Limit 属性中发送的速率限制的一部分：队列的优先级。</ArgTableRow>
</ArgTable>
