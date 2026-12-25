---
title: "动态 DNS"
description: "Dynamic DNS Update Tool 使用符合 RFC 的算法，为动态 IP 地址的域名记录提供安全更新，并且仅支持 hmac-md5。它需要 BIND DNS 服务器，并可与 IP、DNS server、key 和 TTL 等指定属性配合使用。"
tags:
  - 'dns-updates'
  - 'dynamic-ip'
  - 'hmac-md5'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/dynamic-dns
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "动态 DNS"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

**子菜单：** `/tool/dns-update`

**标准：** `RFC 2136, RFC 3007`

动态 DNS 更新工具提供了一种方法，可使域名始终指向动态 IP 地址。它通过向承载待更新区域的名称服务器发送域名系统更新请求来工作。同时支持安全 DNS 更新。

DNS 更新工具仅支持一种算法：**hmac-md5**。它是唯一被提议用于签名 DNS 消息的算法。

:::warning
DNS 更新工具仅适用于 BIND 服务器；无法用于 DynDNS、EveryDNS 或其他类似服务。
:::

## 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **address** (*IP*; Default: ) | 定义与该域名关联的 IP 地址。 |
| **dns-server** (*IP*; Default: ) | 要向其发送更新的 DNS 服务器。 |
| **key** (*string*; Default: ) | 用于访问服务器的授权密钥。 |
| **key-name** (*string*; Default: ) | 用于访问服务器的授权密钥名称（类似于用户名）。 |
| **name** (*string*; Default: ) | 要附加到该 IP 地址的名称。 |
| **ttl** (*integer*; Default: ) | 该条目的生存时间（TTL，单位为秒）。 |
| **zone** (*string*; Default: ) | 要在其中更新域名的 DNS 区域。 |

:::warning
路由器上的系统时钟与 DNS 服务器的时间偏差不得超过 5 分钟。否则，DNS 服务器将忽略此请求。
:::

## 示例 {#example}

要让 23.34.45.56 DNS 服务器将 myzone.com 区域中的 mydomain 名称与 68.42.14.4 IP 地址（重新）关联，并指定密钥名称为 dns-update-key、实际密钥为 updates：

```ros
[admin@MikroTik] tool> dns-update dns-server=23.34.45.56 name=mydomain \
\... zone=myzone.com address=68.42.14.4 key-name=dns-update-key key=update
```
