---
title: "UPnP"
description: "MikroTik RouterOS 支持 UPnP，用于实现透明的点对点连接，并支持动态网络发现和 NAT 穿透。文档涵盖接口类型（internal/external）、安全设置等通用属性，以及在路由器接口上启用 UPnP 的配置示例。"
tags:
  - 'upnp'
  - 'nat'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/upnp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:12:36.587Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik RouterOS 支持 Universal Plug and Play（UPnP）架构，可在个人计算机与联网设备或家用电器之间实现透明的点对点网络连接。

UPnP 允许在任意两台设备之间进行数据通信，并由网络上的任意控制设备指挥。该技术完全独立于任何特定的物理介质。它支持带自动发现的联网，这意味着设备无需任何初始配置即可动态加入网络。DHCP 和 DNS 服务器是可选的，如果网络上存在这些服务器，则会使用它们。UPnP 实现了一种简单而强大的 NAT 穿透方案，使客户端能够在 NAT 后方获得完整的双向点对点网络支持。

UPnP 有两种接口类型：**internal**（本地客户端设备所连接的接口）和 **external**（连接到 Internet 的接口）。路由器只能有一个具有 'public' IP 地址的活动 external 接口，并可根据需要拥有任意多个 internal 接口，这些接口都具有经过源 NAT 处理的 'internal' IP 地址。该协议通过创建动态 NAT 条目规则来工作。

:::info
UPnP **internal** 接口可以为任意子网创建 NAT 映射，而不仅是 internal 接口上存在的子网，因此在设置 **internal** 接口时必须谨慎。
:::

UPnP 协议被许多现代应用程序使用，例如大多数 DirectX 游戏，也用于 Windows Messenger 的多项功能，如防火墙后的远程协助、应用程序共享、文件传输、语音和视频通信。

## 配置 {#configuration}

### 常规属性 {#general-properties}

**子菜单：** `/ip/upnp`

| 属性 | 说明 |
| :-- | :-- |
| **allow-disable-external-interface**（*yes \| no*；默认：**yes**） | 是否允许用户禁用路由器的外部接口。该功能（允许用户无需任何身份验证流程即可关闭路由器的外部接口）是标准所要求的，但在 UPnP 部署中有时并不被期望或并不受欢迎，因为该标准并非为此类部署而设计（它主要面向家庭用户搭建自己的本地网络），因此可以禁用此行为 |
| **enabled**（*yes \| no*） | 启用 UPnP 服务 |
| **show-dummy-rule**（*yes \| no*；默认：**yes**） | 为某些有缺陷的实现启用一种变通方案，这些实现在处理 UPnP 规则不存在的情况时行为不正确（例如弹出错误消息）。该选项指示服务器安装一条虚拟（无意义）的 UPnP 规则，那些否则无法正常工作的客户端可以观察到这条规则 |

:::danger
如果未禁用 **allow-disable-external-interface**，本地网络中的任何用户都可以（无需任何身份验证流程）禁用路由器的外部接口。
:::

### UPnP 接口 {#upnp-interfaces}

**子菜单：** `/ip/upnp/interfaces`

| 属性 | 说明 |
| :-- | :-- |
| **interface**（*string*；默认值：） | 运行 uPnP 的接口名称 |
| **type**（*external \| internal*） | UPnP 接口类型：<ul><li><span className="ros-background-accent-green-bolder"><code>external</code></span>：分配了全局 IP 地址的接口</li><li><code>internal </code>：客户端连接的路由器本地接口</li></ul> |
| **forced-external-ip**（*Ip*；默认值：） | 当外部接口有多个可用 IP 时，允许指定要使用的公网 IP。 |

:::warning
在涉及 VLAN 的更复杂设置中，如果 VLAN 接口被视为 LAN 接口，则应将 VLAN 接口本身指定为内部接口，UPnP 才能正常工作。
:::

## 配置示例 {#configuration-example}

![](/img/a8f12d6db929635a.webp)

我们的路由器已启用地址伪装：

```ros
[admin@MikroTik] /ip/upnp> /ip/firewall/nat/print
Flags: X - disabled, I - invalid, D - dynamic
  0   chain=srcnat action=masquerade out-interface=ether1
[admin@MikroTik] /ip/upnp>
```

要启用 UPnP 功能：

```ros
[admin@MikroTik] /ip/upnp> set enable=yes
[admin@MikroTik] /ip/upnp> print
                             enabled: yes
    allow-disable-external-interface: yes
                     show-dummy-rule: yes
[admin@MikroTik] /ip/upnp>
```

现在，只需添加接口：

```ros
[admin@MikroTik] /ip/upnp/interfaces> add interface=ether1 type=external
[admin@MikroTik] /ip/upnp/interfaces> add interface=ether2 type=internal
[admin@MikroTik] /ip/upnp/interfaces> print
Flags: X - disabled
  #   INTERFACE TYPE
  0 X ether1    external
  1 X ether2    internal

[admin@MikroTik] /ip/upnp/interfaces> enable 0,1
```

现在，一旦内部接口侧的客户端发送 UPnP 请求，路由器上就会创建动态 NAT 规则，示例规则可能如下所示：

```ros
[admin@MikroTik] > ip firewall nat print 
Flags: X - disabled, I - invalid, D - dynamic 

0 chain=srcnat action=masquerade out-interface=ether1

1 D ;;; upnp 192.168.88.10: ApplicationX
chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000 protocol=tcp 
dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

2 D ;;; upnp 192.168.88.10: ApplicationX
chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000 protocol=udp 
dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

```
