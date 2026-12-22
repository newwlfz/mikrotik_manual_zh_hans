---
sidebar_key: "cli-reference/routing/bgp/session/stop"
sidebar_position: 5
title: "stop"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/session/stop
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## routing/bgp/session/stop 
**条件：** !smips
**类型：** 命令

停止 BGP 会话并使其保持关闭：该会话将带有 `stopped` 标志，且通过该会话接收的路由会被移除。使用 `/routing/bgp/session/clear <session> flag=stopped` 再次启动它。
