---
sidebar_key: "network-management/proxy"
title: "代理"
description: "RouterOS 有两种 Web Proxy：正向代理负责转发、过滤并缓存网络中客户端的 Web 请求，反向代理则让路由器后方的 Web 服务器可通过主机名经 HTTPS 访问。"
tags:
  - 'proxy'
  - 'reverse-proxy'
source: https://manual.mikrotik.com/docs/network-management/proxy
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:45:35.955Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "代理"
---

代理接受来自客户端的请求，并代表客户端连接到服务器。RouterOS 有两个用于 Web 流量的代理，它们的工作方向相反：

| 代理 | 菜单 | 客户端 | 服务器 | 用途 |
| :-- | :-- | :-- | :-- | :-- |
| [Web proxy](/docs/network-management/proxy/web-proxy) | `/ip/proxy` | 位于你的网络中 | 位于互联网上 | 过滤并缓存用户的 Web 请求，或通过另一个代理发送这些请求。 |
| [反向代理](/docs/network-management/proxy/reverse-proxy) | `/ip/reverse-proxy` | 位于互联网上 | 位于路由器后方 | 通过主机名让路由器后方的 Web 服务器可通过 HTTPS 访问。 |

对于 Web 浏览器以外的应用程序，RouterOS 还在 `/ip/socks` 中提供 [SOCKS 代理](/docs/network-management/socks)。
