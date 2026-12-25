---
title: "IP 扫描"
description: "RouterOS 中的 IP Scan 工具用于扫描网络中的活动设备，收集 IP 地址、MAC 地址、响应时间、DNS 名称、SNMP 字符串和 NET-BIOS 名称。它可按 IPv4 前缀扫描，也可通过接口监听扫描；文档中另有警告，提示避免使用相互冲突的设置。"
tags:
  - 'ip'
  - 'arp'
  - 'scanning'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/ip-scan
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "IP 扫描"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

IP Scan 工具允许用户根据某个网络前缀进行网络扫描，也可以通过设置要监听的接口来扫描。无论采用哪种方式，该工具都会从网络中收集特定数据：

- address - 网络设备的 IP 地址。
- mac-address - 网络设备的 MAC 地址。
- time - 发现网络设备时该设备的响应时间。
- DNS - 网络设备的 DNS 名称。
- SNMP - 设备的 SNMP 名称。
- NET-BIOS  - 设备的 NET-BIOS 名称（如果设备通告了该名称）。

使用 IP Scan 工具时，用户必须选择要扫描的目标：

- 某个 IPv4 前缀 - 该工具将尝试扫描所有 IP 地址或已设置的地址。
- 路由器的接口 - 该工具将尝试监听“经过”的数据包，并在发现内容时尝试汇总结果。

:::danger
可以同时设置两者，但这样结果可能不确定！
:::

## 快速示例 {#quick-example}

`/tool/ip-scan` 工具是用户发现特定 IP 范围内活动主机的必备诊断工具。它尤其适合用于识别未授权设备、核对 IP 地址分配情况，或在缺少文档记录时梳理网段结构。该工具通过发送 ICMP 和 ARP 请求，实时显示可达地址、对应的 MAC 地址，以及兼容设备的 SNMP 标识字符串。

在初期现场勘察，或排查动态 DHCP 环境中的连接问题时，经常会用到该工具。对本地子网执行扫描后，你可以快速将物理硬件与逻辑 IP 地址对应起来，从而发现 IP 冲突或非法接入点。这种可见性对于维护网络完整性、确保所有已连接的基础设施与预期部署拓扑一致至关重要。

在以下示例中，我们将扫描 10.155.126.0/24 网络中的设备：

```ros
[admin@MikroTik] > /tool/ip-scan address-range=10.155.126.1-10.155.126.255
Columns: ADDRESS, MAC-ADDRESS, TIMe, SNMP
  ADDRESS         MAC-ADDRESS        TIM  SNMP     
  10.155.126.1    E4:8D:8C:1C:D3:18  2ms  CCR1036-8G-2S+
  10.155.126.251                     2ms           
  10.155.126.151  E4:8D:8C:49:49:DB  1ms           
  10.155.126.153  6C:3B:6B:48:0E:8B  1ms  750Gr3         
  10.155.126.249  CC:2D:E0:8D:01:88  0ms  CRS328-24P-4S+   
  10.155.126.250  B8:69:F4:B3:1B:D2  0ms           
  10.155.126.252  6C:3B:6B:ED:83:69  0ms           
  10.155.126.253  6C:3B:6B:ED:81:83  0ms
```
