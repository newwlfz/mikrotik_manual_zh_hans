---
title: "VETH"
description: "VETH（Virtual Ethernet）为 RouterOS 中的 Container 提供网络连接，作为虚拟接口支持静态 IP、DHCP 分配的 IP 和 SLAAC，并可集成到网桥或路由配置中。"
tags:
  - 'veth'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.24/containers/veth
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:17:48.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

VETH（Virtual Ethernet，虚拟以太网）是一种虚拟网络接口，可为 Container 提供网络连接。它充当虚拟以太网端口，将 RouterOS 连接到 Container，使 Container 能够与其他接口和网络通信。

VETH 接口的行为与标准以太网接口相同。可以为其分配静态 IPv4 和 IPv6 地址，通过 DHCP client 获取地址，并支持 SLAAC。此外，与物理接口一样，VETH 接口也可参与网桥或路由配置。

## 基本配置示例 {#basic-configuration-example}

配置 VETH 有多种方式。以下是一些简单示例。

```ros
# VETH with DHCP-client
/interface/veth/add dhcp=yes

# VETH with static address
/interface/veth/add address=10.1.1.10/24 gateway=10.1.1.1 
```

配置接口后，即可将其分配给 Container。  
该 Container 应获取 DHCP Server 分配的 IP 或静态地址。

## 属性 {#properties}

### VETH

**子菜单：** `/interface/veth/add`

VETH 接口的配置设置。

| 参数 | 类型 | 默认值 | 说明 |
| :-- | :-- | :-- | :-- |
| **address** | IPv4/IPv6 地址 | **None** | 将分配给接口的 IPv4 或 IPv6 地址 |
| **gateway** | IPv4 地址 | **None** | IPv4 网关地址 |
| **gateway6** | IPv6 地址 | **None** | IPv6 网关地址 |
| **mac-address** | MAC 地址 | **None** | 接口 MAC 地址 |
| **container-mac-address** | MAC 地址 | **None** | 将分配给 Container 的 MAC 地址 |
| **dhcp** | yes / no | **no** | 在接口上启用 DHCP Client |
| **name** | string | **None** | 接口名称 |
