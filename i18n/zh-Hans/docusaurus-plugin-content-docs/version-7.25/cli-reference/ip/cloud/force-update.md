---
title: "force-update"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/cloud/force-update
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T12:36:08.961Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/cloud/force-update 
**类型：** 命令

立即向云服务器发送 DDNS 更新，例如在互联网连接发生变化后。DDNS 关闭时不执行任何操作（`ddns-enabled=auto` 且未启用 Back To Home（远程回家）），且不会设置时钟。
