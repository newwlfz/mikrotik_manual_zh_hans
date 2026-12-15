---
title: "send-reconfigure"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/dhcp-server/binding/send-reconfigure
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T16:25:01.593Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ipv6/dhcp-server/binding/send-reconfigure
**类型：** 命令

向绑定的客户端发送 Reconfigure 消息，使客户端立即续租。需要在服务器上设置 `use-reconfigure=yes`，并且客户端接受 Reconfigure 消息，例如设置了 `allow-reconfigure=yes` 的 RouterOS DHCPv6 客户端。
