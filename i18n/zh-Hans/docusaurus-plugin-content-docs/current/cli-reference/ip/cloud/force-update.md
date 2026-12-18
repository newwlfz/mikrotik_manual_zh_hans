---
sidebar_key: "cli-reference/ip/cloud/force-update"
sidebar_position: 4
title: "force-update"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/force-update
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T07:48:23.301Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/cloud/force-update 
**类型：** 命令

立即向云服务器发送 DDNS 更新，例如在互联网连接发生变化后。DDNS 关闭时不执行任何操作（`ddns-enabled=auto` 且未启用 Back To Home（远程回家）），且不会设置时钟。
