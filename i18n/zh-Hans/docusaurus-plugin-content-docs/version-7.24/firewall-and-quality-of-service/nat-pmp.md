---
title: "NAT-PMP"
description: 'NAT-PMP is a protocol enabling transparent peer-to-peer connectivity by mapping internal IPv4 addresses to external ones via dynamic NAT rules, using UDP ports 5350 and 5351 on client and server sides respectively.'
tags:
  - 'nat-pmp'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/nat-pmp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T07:12:47.148Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

NAT 端口映射协议（NAT-PMP）是一种协议，用于实现个人计算机以及具备网络功能的智能设备或电器的透明点对点网络连接。

该协议通过获取 NAT 网关的外部 IPv4 地址来运作，由此允许客户端创建动态 NAT 规则，将其外部 IPv4 地址和端口告知可能希望与其通信的对等方。

NAT-PMP 在客户端使用 UDP 端口号 5350，在服务器端使用 5351。

PMP 有两种接口类型：**internal**（本地客户端所连接的接口）和 **external**（连接 Internet 的接口）。路由器上只能有一个活动的、带有“public”IP 地址的外部接口。

:::warning
A router can have only one active **external** interface with a 'public' IP address on it. The NAT-PMP **internal** interface can create NAT mapping for any subnet, not just the subnet present on the internal interface, so caution must be used when setting **internal** interfaces.
:::

For more details on NAT PMP see [**RFC 6886**](https://www.rfc-editor.org/rfc/rfc6886)

NAT-PMP configuration is accessible from the `/ip/nat-pmp` menu.

## Configuration Example

![](/img/a8f12d6db929635a.webp)

Let's consider that we already have this basic home setup illustrated above.

Before enabling PMP-NAT we need to masquerade outgoing LAN packets.

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=ether1
```

Now we can enable PMP and add internal, external interfaces:

```ros
/ip/nat-pmp/set enable=yes
/ip/nat-pmp/interfaces> add interface=ether1 type=external disabled=no
/ip/nat-pmp/interfaces> add interface=ether2 type=internal disabled=no

```

When the client from the internal interface side sends a PMP request, dynamic NAT rules are created on the router:

```text
[admin@MikroTik] > ip firewall nat print 
Flags: X - disabled, I - invalid, D - dynamic 

0 chain=srcnat action=masquerade out-interface=ether1

1 D ;;; nat-pmp 192.168.88.10: ApplicationX
chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000 protocol=tcp 
dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

2 D ;;; nat-pmp 192.168.88.10: ApplicationX
chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000 protocol=udp 
dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

```

## Properties

### General properties

Available from the `/ip/nat-pmp` menu.

| Property | Description |
| :-- | :-- |
| **enabled** (*yes \| no*) | Enables NAT-PMP service |

### NAT PMP Interfaces

Available from the `/ip/nat-pmp/interfaces` menu.

| Property | Description |
| :-- | :-- |
| **interface** (*string*; Default: ) | Interface name on which PMP will be running |
| **type** (*external \| internal*) | PMP interface type:<ul><li><span className="ros-background-accent-green-bolder"><code>external</code></span> - the interface a global IP address is assigned to</li><li><span className="ros-background-accent-green-bolder"><code>internal</code></span> - router's local interface the clients are connected to</li></ul> |
| **forced-ip** (*Ip*; Default: ) | Allows specifying what public IP to use if the external interface has more than one IP available. |

:::warning
In more complex setups with VLANs, where the VLAN interface is part of the LAN, for PMP to work properly, the VLAN interface itself should be specified as the internal interface.
:::
