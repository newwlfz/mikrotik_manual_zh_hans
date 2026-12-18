---
sidebar_key: "cli-reference/ip/dhcp-server/lease/send-reconfigure"
sidebar_position: 3
title: "send-reconfigure"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/lease/send-reconfigure
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T08:18:56.947Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-server/lease/send-reconfigure 
**类型：** 命令

向租约的客户端发送 Reconfigure（FORCERENEW）消息，使该客户端立即续订租约。该功能仅对已获取重新配置密钥的客户端有效，这要求服务器设置 `use-reconfigure=yes`，且客户端请求该密钥，例如 RouterOS DHCP Client 设置 `allow-reconfigure=yes`。
