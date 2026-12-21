---
title: "文档更新 - 2026 年 11 月 17 日"
date: 2026-11-17T00:00:00.000Z
slug: /changelog-2026-11-17
source: https://manual.mikrotik.com/changelog/changelog-2026-11-17
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 11 月 17 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 17 日所做的文档更改摘要。

## 防火墙与 QoS {#firewall--qos}

-   **[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)**：按读者常见的任务重写了该页面。现在涵盖如何查看连接列表及其标志（`S`、`A`、`C`、`F`、`E`、`h`、`s`、`d`、`D`）、如何删除连接、连接状态及常用的基于状态的过滤规则、从中间开始的 TCP 连接（`loose-tcp-tracking`）、条目的保留时长及相关设置（当存在 filter、mangle 或 NAT 规则时，`enabled=auto` 会启动跟踪；各状态超时时间；`max-entries`），以及需要连接跟踪的功能。FastTrack 部分包含规则对、前提条件、如何查看 FastTrack 连接和 dummy 规则计数器，以及快速路径绕过的内容。规则被删除后，连接将不再走快速路径；Traffic Flow 会统计 FastTrack 流量，因此 Traffic Flow 不在绕过列表中。

## CLI 参考 {#cli-reference}

-   **[/ip/firewall/connection/tracking](/docs/cli-reference/ip/firewall/connection/tracking)**：介绍了全部 23 项设置和只读值，并在正文中说明其默认值：`enabled` 及其 `auto` 模式（当 filter、NAT 或 mangle 规则需要时启动跟踪）、每种 TCP 状态的超时时间、`loose-tcp-tracking` 和 `liberal-tcp-tracking`（`yes` 时接受窗口外分段）、UDP、ICMP 和通用超时时间，以及取决于 RAM 的 `max-entries`。
-   **[/ip/firewall/connection](/docs/cli-reference/ip/firewall/connection) 和 [/ipv6/firewall/connection](/docs/cli-reference/ipv6/firewall/connection)**：介绍了连接列表的全部 39 个字段，包括各标志的含义、`orig` 和 `repl` 统计的方向、NAT 后的回复元组、`tcp-state` 值、ICMP 和 GRE 字段，以及 `connection-type` 名称。
