---
sidebar_key: "cli-reference/routing/bgp/session/stop"
sidebar_position: 5
title: "stop"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/session/stop
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/bgp/session/stop 
**条件：** !smips
**类型：** 命令

停止 BGP 会话并使其保持关闭：该会话将带有 `stopped` 标志，且通过该会话接收的路由会被移除。使用 `/routing/bgp/session/clear <session> flag=stopped` 再次启动它。
