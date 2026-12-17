---
sidebar_key: "bridging-and-switching/swos"
title: "SwitchOS (SwOS) 简介"
description: "SwitchOS（SwOS）是专为管理 MikroTik 交换硬件而构建的轻量级操作系统。它可在所有标准以太网帧上提供最大线速的二层转发能力，并无缝处理 IPv4、IPv6 和非 IP 流量。"
tags:
  - 'swos'
  - 'switchos'
source: https://manual.mikrotik.com/docs/bridging-and-switching/swos
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "SwitchOS (SwOS) 简介"
---

SwitchOS (SwOS) 是专为管理 MikroTik 交换硬件而构建的轻量级操作系统。它在所有标准以太网帧上提供最高线速的二层转发能力，可无缝处理 IPv4、IPv6 和非 IP 流量。

## 核心与高级功能 {#core--advanced-features}

除标准网管型交换机的功能外，SwOS 还提供一套强大的网络功能：

* **VLAN 管理：** 为复杂 VLAN 配置提供完整配置支持，包括 Access 端口和 Trunk 端口。
* **流量控制：** 高级广播风暴控制、带宽限制和端口到端口转发设置。
* **监控与镜像：** 入站/出站流量镜像以及实时端口级统计信息。
* **安全与过滤：** 细粒度访问控制列表（ACL）引擎，能够按 MAC、IP 和端口级规则匹配流量。
* **硬件卸载：** 在支持的设备型号上，由硬件直接处理特定 MAC 和 IP 头字段。

:::note 管理限制
SwOS 仅可通过 IPv4 上的标准 Web 浏览器（HTTP）进行配置。它不支持通过串行控制台/SSH 访问命令行界面（CLI），也不支持 API 访问、WinBox 或其他替代管理协议。
:::

<DocCardList />
