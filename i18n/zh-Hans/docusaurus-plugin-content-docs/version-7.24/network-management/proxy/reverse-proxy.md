---
title: "反向代理"
description: "在 MikroTik RouterOS 上，反向代理服务可通过简单的 URL 将 HTTPS 流量路由到服务器或应用，无需使用 NAT 规则；该服务支持配置 IP/端口和 SNI 设置，但需要禁用端口 443 上默认的 www-ssl 服务。"
tags:
  - 'reverse-proxy'
  - 'certificates'
source: https://manual.mikrotik.com/docs/7.24/network-management/proxy/reverse-proxy
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "反向代理"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

反向代理是一种服务，当应用设置中启用“use-https”参数时，它允许路由器通过简单 URL 将 HTTPS 流量发送到路由器后方的服务器或 RouterOS Container/应用，而无需使用 IP 地址并创建单独的目标 NAT 规则。

:::danger
请注意，默认情况下，反向代理服务使用 HTTPS 端口 443，与默认的 www-ssl 服务端口相同。为使反向代理正常工作，请确保 www-ssl 服务已禁用或使用不同的 TCP 端口。（[/ip/service 文档](../../system-information-and-utilities/services.md)）
:::

:::info
反向代理不支持 SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）。
:::

### 属性说明 {#property-description}

**子菜单：** `/ip/reverse-proxy`

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes* \| *no*；默认值：**yes**） | 反向代理记录是否启用。 |
| **ip-address**（IPv4/IPv6；默认值：**0.0.0.0**） | 服务器的 IP 地址，代理连接将指向该地址。 |
| **port**（integer：0..65535；默认值：**0**） | 服务器的监听端口。 |
| **sni**（string；默认值：） | 服务器的 Server Name Indication。 |
| **certificate**（certificate；默认值：**none**） | 特定反向代理实例所使用的[证书](../../authentication-authorization-accounting/certificates.md)名称。设置为 **none** 时，该反向代理实例将使用 `/ip/service` 菜单中设置的反向代理服务的证书。 |
| **vrf**（name；默认值：main） | 要使用的 Virtual Routing and Forwarding 实例。 |
| **comment**（string；默认值：） | 条目的描述性名称。 |
