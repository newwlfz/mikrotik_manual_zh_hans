---
sidebar_key: "cli-reference/ipv6/dhcp-server/binding/send-reconfigure"
sidebar_position: 2
title: "send-reconfigure"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-server/binding/send-reconfigure
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-server/binding/send-reconfigure
**类型：** 命令

向绑定的客户端发送 Reconfigure 消息，使客户端立即续租。需要在服务器上设置 `use-reconfigure=yes`，并且客户端接受 Reconfigure 消息，例如设置了 `allow-reconfigure=yes` 的 RouterOS DHCPv6 客户端。
