---
title: "RIP"
description: "MikroTik RouterOS 支持 RIP 版本 2，用于在自治系统内交换路由信息，并根据跳数选择最优路径。可在 `/routing/rip` 下进行配置。"
tags:
  - 'routing'
  - 'rip'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/unicast/rip
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
---

MikroTik RouterOS 实现 RIP 版本 2（RFC 2453）。不支持版本 1（RFC 1058）。

RIP 使自治系统中的路由器能够交换路由信息。它始终使用可用的最佳路径（即跳数最少（也就是路由器数量最少）的路径）。配置可在 [`/routing/rip`](/docs/cli-reference/routing/rip/instance) 下进行。
