---
title: "PIM-SM"
description: 'This page introduces IP Multicast and Protocol Independent Multicast - Sparse Mode (PIM-SM) in MikroTik RouterOS, explaining how it enables efficient data sharing across networks. It covers basic PIM-SM configuration for multicast routing between separate interfaces, including interface setup, PIM instance creation, and IGMP integration.'
tags:
  - 'pim-sm'
  - 'igmp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/multicast/pim-sm
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:15:52.874Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

IP 组播是一种可通过互联网将数据高效共享给众多接收者的技术。发送方将数据发送到特定的组播 IP 地址，接收方则表明自己希望接收发送到该地址的数据。随后，网络负责将数据从发送方传送至接收方。

如果某个组播组的发送方和接收方位于同一本地网段，则该过程不需要路由器。通信可以直接进行，并且可通过使用支持 [IGMP snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping) 的交换机来增强。但是，如果发送方和接收方位于不同网段，则必须使用组播路由协议来建立二者之间的数据传输路径。

Protocol Independent Multicast - Sparse Mode（PIM-SM 或 PIM）使 RouterOS 能够支持在网络区域中进行组播流传输。PIM 代表 Protocol Independent Multicast，这意味着它不依赖于任何特定的单播路由。SM 代表 Sparse-Mode，这意味着特定的控制消息确保数据仅传送到有接收方需要该数据的网段。除了管理网段之间数据传输的路由协议外，路由器还需要一种方法来发现其直连网段上的本地接收方。对于 IPv4，这通过 Internet Group Management Protocol（IGMP）实现；对于 IPv6，则通过 Multicast Listener Discovery（MLD）实现。

![](/img/6708aabff35dbf61.webp)

:::info
RouterOS v7 在主 **system** 软件包中提供 PIM-SM 配置。较旧的 RouterOS 版本需要安装额外的 **multicast** 软件包才能使用 PIM-SM。详情请参阅[软件包](/docs/getting-started/installation-and-upgrade/packages)。

SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）不支持该功能。
:::

## 单台设备上的基本组播路由 {#basic-multicast-routing-on-single-device}

设想以下场景：你有一台带两个接口（即 ether1 和 ether2）的路由器，这两个接口分别位于不同的网络中。通常情况下，路由器会创建直连路由，两个网络中的主机便可通过单播流量通信。但是，如果要在这些网络之间启用组播通信，则需单独配置组播路由，否则将无法正常工作。在此场景中，需要创建一个简单配置。该配置包括创建 PIM 实例并配置所需的接口。

![](/img/8c9bb4fc76a4a35b.webp)

首先，确保已在路由器接口上配置 IP 地址。

```ros
/ip/address
add address=192.168.10.1/24 interface=ether1 network=192.168.10.0
add address=192.168.20.1/24 interface=ether2 network=192.168.20.0
```

配置 PIM 实例。在本示例中，默认设置即可正常工作。

```ros
/routing/pimsm/instance
add name=pimsm-instance-1
```

为将要接收组播流量的接口添加 PIM 接口模板。

```ros
/routing/pimsm/interface-template
add interfaces=ether1 instance=pimsm-instance-1
```

在 ether2 上配置 IGMP 查询器，以便 PIM 实例了解本地组成员关系。

```ros
/routing/pimsm/igmp-interface-template
add instance=pimsm-instance-1 interfaces=ether2
```

现在，路由器开始监听 IGMP 成员报告（客户端加入消息），并将组播流量路由到有兴趣接收该流量的客户端。

要测试该配置，可使用 RouterOS [traffic-generator](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) 配置组播发送端，并使用 [GMP](/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol) 配置 IGMP 客户端。

```ros
# Multicast Sender
/ip/address
add address=192.168.10.10/24 interface=ether1 network=192.168.10.0
/tool/traffic-generator/packet-template
add interface=ether1 ip-dst=229.1.1.2 mac-dst=01:00:5E:01:01:02/FF:FF:FF:FF:FF:FF name=multicast
/tool/traffic-generator/quick tx-template=multicast mbps=10

# Multicast Client
/ip/address
add address=192.168.20.10/24 interface=ether1 network=192.168.20.0
/routing/gmp
add disabled=no groups=229.1.1.2 interfaces=ether1
```

To verify whether multicast traffic is being properly routed, monitor the received packet counters on the client interface or use tools like [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) or a [Packet Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer).

It is also possible to monitor active multicast groups on the router:

```ros
/routing/pimsm/uib-g/print
Columns: INSTANCE, GROUP
# INSTANCE          GROUP    
0 pimsm-instance-1  229.1.1.2

/routing/pimsm/uib-sg/print
Flags: K - KEEPALIVE; S - SPT-BIT
Columns: INSTANCE, GROUP, SOURCE
#    INSTANCE          GROUP      SOURCE       
0 KS pimsm-instance-1  229.1.1.2  192.168.10.10

```

## Multicast routing with static RP

In the upcoming example, we'll be working with multiple PIM routers, as shown in the diagram below. PIM-SM uses shared trees, and to make this work, we need to designate a specific node as the multicast root distribution point. In PIM, this router is called the Rendezvous Point, or RP. There are various methods for selecting an RP in PIM, such as the Bootstrap Router (BSR) method. However, for this example, we'll be using a straightforward approach known as static RP configuration. This means that the administrator can manually specify one or more RPs for specific multicast groups.

![](/img/456509a833c70101.webp)

To get started, we'll need to configure IP addresses and set up unicast routing. In this example, we'll use OSPF to exchange routing information between the routers. See more details about [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf).

```ros
# R1 Rendezvous Point:
/ip/address
add address=10.0.0.1 interface=lo network=10.0.0.1
add address=10.0.1.1/24 interface=ether2 network=10.0.1.0
add address=10.0.2.1/24 interface=ether3 network=10.0.2.0
/routing/ospf/instance
add disabled=no name=ospf-instance-1 router-id=10.0.0.1
/routing/ospf/area
add disabled=no instance=ospf-instance-1 name=ospf-area-1
/routing/ospf/interface-template
add area=ospf-area-1 disabled=no interfaces=lo,ether2,ether3

# R2:
/ip/address
add address=10.0.0.2 interface=lo network=10.0.0.2
add address=10.0.1.2/24 interface=ether1 network=10.0.1.0
add address=192.168.20.1/24 interface=ether12 network=192.168.20.0
/routing/ospf/instance
add disabled=no name=ospf-instance-1 router-id=10.0.0.2
/routing/ospf/area
add disabled=no instance=ospf-instance-1 name=ospf-area-1
/routing/ospf/interface-template
add area=ospf-area-1 disabled=no interfaces=lo,ether1,ether12

# R3:
/ip/address
add address=10.0.0.3 interface=lo network=10.0.0.3
add address=10.0.2.3/24 interface=ether1 network=10.0.2.0
add address=192.168.30.1/24 interface=ether12 network=192.168.30.0
/routing/ospf/instance
add disabled=no name=ospf-instance-1 router-id=10.0.0.3
/routing/ospf/area
add disabled=no instance=ospf-instance-1 name=ospf-area-1
/routing/ospf/interface-template
add area=ospf-area-1 disabled=no interfaces=lo,ether1,ether12
```

As in the previous example with a single router, we need to configure the PIM instance and add the necessary interfaces on all routers.

```ros
# R1 Rendezvous Point:
/routing/pimsm/instance
add disabled=no name=pimsm-instance-1
/routing/pimsm/interface-template
add instance=pimsm-instance-1 interfaces=lo,ether2,ether3

# R2:
/routing/pimsm/instance
add disabled=no name=pimsm-instance-1
/routing/pimsm/interface-template
add instance=pimsm-instance-1 interfaces=lo,ether1,ether12
/routing/pimsm/igmp-interface-template
add instance=pimsm-instance-1 interfaces=ether12

# R3:
/routing/pimsm/instance
add disabled=no name=pimsm-instance-1
/routing/pimsm/interface-template
add instance=pimsm-instance-1 interfaces=lo,ether1,ether12
/routing/pimsm/igmp-interface-template
add instance=pimsm-instance-1 interfaces=ether12

```

Now, let's take a look at our PIM neighbors and their current statuses. On R1, there are two neighbors, while on R2 and R3, there's only one neighbor each.

```ros
# R1 Rendezvous Point:
/routing/pimsm/neighbor/print
Flags: R - DESIGNATED-ROUTER; J - JOIN-TRACKING
Columns: INSTANCE, ADDRESS, PRIORITY
#    INSTANCE          ADDRESS          PRIORITY
0 RJ pimsm-instance-1  10.0.1.2%ether2  1       
1 RJ pimsm-instance-1  10.0.2.3%ether3  1       

# R2:
/routing/pimsm/neighbor/print 
Flags: R - DESIGNATED-ROUTER; J - JOIN-TRACKING
Columns: INSTANCE, ADDRESS, PRIORITY
#    INSTANCE          ADDRESS          PRIORITY
0  J pimsm-instance-1  10.0.1.1%ether1  1       

# R3:
/routing/pimsm/neighbor/print 
Flags: J - JOIN-TRACKING
Columns: INSTANCE, ADDRESS, PRIORITY
#   INSTANCE          ADDRESS          PRIORITY
0 J pimsm-instance-1  10.0.2.1%ether1  1       

```

Finally, we will select one router to act as our Rendezvous Point (RP). We will configure the R1 loopback IP address on all PIM routers. It's important to ensure that each router has the correct routing information to reach the R1 loopback address.

```ros
# R1 Rendezvous Point:
/routing/pimsm/static-rp
add address=10.0.0.1 instance=pimsm-instance-1

# R2:
/routing/pimsm/static-rp
add address=10.0.0.1 instance=pimsm-instance-1

# R3:
/routing/pimsm/static-rp
add address=10.0.0.1 instance=pimsm-instance-1
```
