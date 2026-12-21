---
sidebar_key: "network-management"
title: "网络服务"
description: "Network Services 文档提供基础网络服务的配置指南，涵盖 DHCP、DNS、ARP、Cloud 服务、代理功能、SOCKS 和 OpenFlow，以支持面向网络的操作。"
tags:
  - 'dhcp'
  - 'dns'
source: https://manual.mikrotik.com/docs/network-management
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "网络服务"
---

本节介绍路由器为其网络中的主机提供的服务，以及路由器自身使用的服务：

- [DHCP](./network-management/dhcp.md)：RouterOS 中 DHCP 和 DHCPv6 的工作方式，以及应使用哪个组件。
  - [DHCP client](./network-management/dhcp/client.md)：从 DHCP 服务器为接口获取 IPv4 地址和网络设置。
  - [DHCP server](./network-management/dhcp/server.md)：从 IP 池为客户端分配 IPv4 地址和网络设置。
  - [DHCP relay](./network-management/dhcp/relay.md)：将 DHCP 和 DHCPv6 请求转发到其他网络中的服务器。
  - [DHCPv6 客户端](./network-management/dhcp/dhcpv6-client.md)：从 DHCPv6 服务器请求 IPv6 地址和委派前缀。
  - [DHCPv6 server](./network-management/dhcp/dhcpv6-server.md)：向客户端委派 IPv6 前缀并分配 IPv6 地址。
- [DNS](./network-management/dns.md)：将路由器用作网络的 DNS 服务器，支持本地名称、转发器、adlists 和 DNS over HTTPS。
- [云](./network-management/cloud.md)：MikroTik 云服务，例如 DDNS 名称和启动时的时钟。
  - [Back To Home（远程回家）](./network-management/cloud/back-to-home.md)：路由器上的 WireGuard VPN 服务器，可从任何位置访问，也支持位于 NAT 之后。
  - [云备份](./network-management/cloud/cloud-backup.md)：将加密备份存储在 MikroTik 云服务器上，并可从中恢复。
  - [文件共享](./network-management/cloud/file-share.md)：通过密钥链接经 HTTPS 从路由器存储提供文件。
  - [与 MikroTik 云服务通信](./network-management/cloud/communication-mikrotik-cloud-servers.md)：RouterOS 与 MikroTik 服务器建立的所有连接，以及如何关闭这些连接。
- [代理](./network-management/proxy.md)：RouterOS 的两种 Web 代理。
  - [Web proxy](./network-management/proxy/web-proxy.md)：为网络中的客户端获取、过滤和缓存 Web 内容。
  - [反向代理](./network-management/proxy/reverse-proxy.md)：按主机名通过 HTTPS 访问路由器后面的 Web 服务器。
- [SOCKS](./network-management/socks.md)：SOCKS 代理服务器及其访问列表和用户。
  - [Socksify](./network-management/socks/socksify.md)：将通过防火墙 NAT 规则选定的流量发送到上游 SOCKS5 服务器。
- [OpenFlow](./network-management/openflow.md)：为软件定义网络控制器提供 OpenFlow 1.0 和 1.3 支持。

<DocCardList />
