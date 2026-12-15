---
title: "send-reconfigure"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/dhcp-server/lease/send-reconfigure
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T13:04:27.579Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/dhcp-server/lease/send-reconfigure 
**类型：** 命令

向租约的客户端发送 Reconfigure（FORCERENEW）消息，使该客户端立即续订租约。该功能仅对已获取重新配置密钥的客户端有效，这要求服务器设置 `use-reconfigure=yes`，且客户端请求该密钥，例如 RouterOS DHCP Client 设置 `allow-reconfigure=yes`。
