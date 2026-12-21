---
sidebar_key: "mobile-networking/ppp"
sidebar_position: 5
title: "PPP"
description: "RouterOS 中的 PPP 支持点对点协议通信，用于传输多协议数据报，并包含 LCP 和 NCP 组件。它支持 PPP 客户端和服务器配置，示例包括按需拨号设置以及兼容调制解调器的固件升级。"
tags:
  - 'ppp'
source: https://manual.mikrotik.com/docs/mobile-networking/ppp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

## 概述 {#overview}

点对点协议（PPP）提供了在点对点链路上传输多协议数据报的标准方法。RouterOS 中的 PPP 基于 [RFC 1661 标准。](https://tools.ietf.org/html/rfc1661)

## 简介 {#introduction}

此时 PPP 的基本用途是在数据链路层的点对点链路上传输三层数据包。假定两个对等端之间的数据包按序交付。

PPP 由三个主要部分组成：

1. 用于封装多协议数据报的方法。
2. 用于建立、配置和测试数据链路连接的链路控制协议（LCP）。
3. 用于建立和配置不同网络层协议的一组网络控制协议（NCPs）。

有关 RouterOS 中 PPP 数据包处理的详细信息，请参阅[数据包流程图](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)。

### PPP 客户端 {#ppp-client}

**Sub-menu:** `/interface/ppp-client`

### PPP 客户端示例 {#ppp-client-example}

以下示例说明如何使用 LTE 调制解调器对外暴露的串行端口添加客户端。

```ros
/interface/ppp-client/add apn=yourapn dial-on-demand=no disabled=no port=usb2
```

为保持持续连接，应将 dial-on-demand 设置为“no”。

### PPP 服务器 {#ppp-server}

**Sub-menu:** `/interface/ppp-server`

## KNOT RB924i-2nD-BT5&BG77

如果看到消息“*调制解调器固件有新版本可用！*”，并且希望升级 BG77 调制解调器的固件，请使用以下命令：

```routeros
/interface/ppp-client/firmware-upgrade [find] upgrade=yes
```
