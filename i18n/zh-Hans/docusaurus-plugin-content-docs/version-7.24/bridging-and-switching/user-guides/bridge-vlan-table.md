---
title: "Bridge VLAN Table"
description: 'This page introduces MikroTik RouterOS''s Bridge VLAN Table feature, explaining how to configure VLAN filtering in bridges using tagged/untagged ports, PVIDs, and ingress/egress rules. It includes setup examples for trunk and access ports, emphasizing security through management access control and EtherType filtering.'
tags:
  - 'bridge-vlan-filtering'
  - 'vlan'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/user-guides/bridge-vlan-table
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T13:39:24.476Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

可以使用网桥来过滤网络中的 VLAN。为此，应使用[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)功能。应使用该功能，而不是许多已知的 VLAN 错误配置，这些错误配置很可能导致性能问题或连接问题。可以在[带物理接口的网桥中的 VLAN](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-in-a-bridge-with-a-physical-interface)一节中了解一种最常见的错误配置。网桥 VLAN 过滤功能最重要的部分是网桥 VLAN 表，它指定每个端口上允许哪些 VLAN；但如果要构建更高级的设置，配置它可能会变得相当复杂。对于通用设置，应能使用 [Trunk 和 Access 端口](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports)示例来配置设备；不过，本指南旨在提供深入说明，并指出使用网桥 VLAN 过滤时的一些行为特征。

## Background

---

在深入解释网桥 VLAN 过滤之前，应了解网桥 VLAN 过滤涉及的几个基本概念。

- **Tagged/Untagged** - 在 `/interface/bridge/vlan` 菜单下，可以指定包含 tagged 和 untagged 端口的条目。通常，tagged 端口应为 Trunk 端口，untagged 端口应为 Access 端口。通过指定 tagged 端口，网桥会始终为经该端口发出的数据包设置 VLAN 标记（出方向）。通过指定 untagged 端口，网桥会始终从出方向数据包中移除 VLAN 标记。

- **VLAN-ids** - 在 `/interface/bridge/vlan` 菜单下，可以指定一个条目，在其中允许特定端口上使用某些 VLAN。系统会在出方向端口上检查 VLAN ID。如果数据包包含的 VLAN ID 不存在于该出方向端口的网桥 VLAN 表中，则数据包会在发出之前被丢弃。

- **PVID** - 端口 VLAN ID 用于接入端口，为所有入站流量打上特定 VLAN ID 的标签。每使用一个 PVID，都会在网桥 VLAN 表中添加一条动态条目，并且该端口会自动作为无标记端口添加。

- **入站过滤** - 默认情况下，网桥 VLAN 表中不存在的 VLAN 会在发出（egress）之前被丢弃，但该属性允许在接收（ingress）时将其丢弃。

- **管理访问** - 网桥本应只是在网桥端口之间转发数据包，对其他设备而言，就好像它们之间只是一根线缆。使用网桥 VLAN 过滤时，可以限制允许哪些数据包访问配置了该网桥的设备。最常见的做法是仅允许通过某一特定 VLAN ID 访问设备，但还有其他方式可以授予对设备的访问权限。通过网桥端口访问设备时，管理访问是增加另一层安全防护的好方法；这种访问有时称为管理端口。对于支持带硬件卸载的 VLAN 过滤的设备，这也与网桥的 CPU 端口有关。

- **CPU 端口** - 每个带有交换芯片的设备都有一个称为 CPU 端口的专用端口，用于与该设备的 CPU 通信。对于支持带硬件卸载的 VLAN 过滤的设备，此端口就是网桥接口本身。此端口主要用于创建管理访问，但也可用于其他目的，例如在 VLAN 之间路由流量、标记数据包以及应用队列。

- **frame-type** - 可根据数据包是否带有 VLAN 标签进行过滤；这有助于为网桥端口增加一层额外的安全防护。

- **EtherType** - 默认情况下，支持 VLAN 的网桥通过检查 C-TAG（0x8100）来过滤 VLAN；其他所有 VLAN 标签类型都被视为不带标签的数据包（无 VLAN 标签）。所选的 EtherType 将用于 VLAN 过滤以及 VLAN 标记/取消标记。

- **VLAN Tunnelling** - 如果数据包的 EtherType 与网桥配置的 EtherType 不匹配，则入站数据包被视为不带标签的数据包；此行为可以将 VLAN 封装到另一个不同的 VLAN 中。这也使得可以将特定流量经由网络中的不同设备转发。

- **Tag stacking** - 如果数据包的 VLAN 标签与 EtherType 匹配，则该数据包被视为带标签的数据包，但无论数据包内容如何，您都可以强制添加另一个 VLAN 标签。在网桥端口上设置 `tag-stacking=yes` 后，将为所有入站数据包在最外层标签之上再添加一个使用 PVID 值的 VLAN 标签。

## Trunk/Access 端口设置 {#trunkaccess-port-setup}

---

下面是一个非常典型的组网示意图，该组网由 1 个 Trunk 端口和多个 Access 端口组成：

![Trunk and Access Setup](/img/20938aff1d4b205b.webp)

这种组网非常常见，因为它在只使用 1 台交换机、甚至 1 台路由器的情况下，就能把网络划分为多个网段。对于希望隔离多个部门的公司来说，这种需求十分普遍。借助 VLAN，可以使用不同的 DHCP Server，由其根据 VLAN ID 从不同子网分配 IP 地址，从而使防火墙规则和 QoS 的配置容易得多。

在这种组网中，通常会将台式机等普通设备连接到 **ether2** 和 **ether3**。这些设备可视为工作站，一般只使用未打标签的流量（也可以为普通工作站发出的所有流量强制添加 VLAN 标签，但这样做并不常见）。要将某些工作站与其他工作站隔离，必须为进入 **ether2** 或 **ether3** 的所有数据包添加 VLAN 标签；而要确定数据包应获得哪个 VLAN ID，则需要使用 **Port-based VLANs** 这一概念。在该概念中，数据包会根据设备所连接的网桥端口获得带有相应 VLAN ID 的 VLAN 标签。例如，在此组网中，**ether2** 上的设备会获得带有 **VLAN20** 的 VLAN 标签，**ether3** 上的设备会获得带有 **VLAN30** 的 VLAN 标签。只要网桥端口足够，该概念就具有很强的可扩展性。由此应当可以理解：网桥与 **ether2/ether3** 后端的设备之间的流量是未打标签的（因为没有 VLAN 标签，untagged 之名由此而来）。

确定无标签端口后，即可确定带标签端口。带标签端口即 trunk 端口（承载多个 VLAN 的端口），通常连接到路由器或其他交换机/网桥。也可以有多个 trunk 端口。带标签端口始终承载带 VLAN 标签的数据包（因此得名），对于希望该端口转发的每个 VLAN ID，都必须 **始终** 指定带标签端口。同一端口可能对某个 VLAN ID 是带标签端口，而对另一 VLAN ID 是无标签端口，但这属于另一种设置（Hybrid 端口设置）。

PVID 属性需要特别说明。该属性应在接入端口上使用，但也可用于 trunk 端口（在 Hybrid 端口设置中）。使用 PVID 属性时，会为在该特定网桥端口上接收到的所有 **无标签** 数据包添加一个新的 VLAN 标签，其 VLAN ID 由 PVID 指定。PVID 对带标签数据包没有任何影响；这意味着，例如，如果在 `PVID=20` 的 **ether2** 上接收到一个 VLAN 标签为 **VLAN40** 的数据包，则 VLAN 标签**不会**更改，转发将取决于网桥 VLAN 表中的条目。

要配置 trunk/接入端口设置，首先创建网桥：

```ros
/interface/bridge
add name=bridge1
```

:::danger
此时不要启用 VLAN filtering，否则可能因缺少管理访问权限而无法再访问设备；管理访问将在最后配置。
:::

Add the bridge ports and specify PVID for each access port:

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2 pvid=20
add bridge=bridge1 interface=ether3 pvid=30
```

:::warning
PVID has no effect until VLAN filtering is enabled.
:::

Add appropriate entries in the bridge VLAN table:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2 vlan-ids=20
add bridge=bridge1 tagged=ether1 untagged=ether3 vlan-ids=30
```

You might think that you could simplify these entries with a single entry, similar to this:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2,ether3 vlan-ids=20,30
```

Do **NOT** use multiple VLAN IDs on access ports. This will unintentionally allow both **VLAN20** and **VLAN30** on both access ports. In the example above, **ether3** is supposed to set a VLAN tag for all ingress packets to use **VLAN30** (since `PVID=30`), but this does not limit the allowed VLANs on this port when VLANs are being sent out through this port. The bridge VLAN table is responsible for deciding whether a VLAN is allowed to be sent through a specific port or not. The entry above specifies that both **VLAN20** and **VLAN30** are allowed to be sent out through **ether2** and **ether3** and on top of that the entry specifies that packets should be sent out without a VLAN tag (packets are sent out as untagged packets). As a result, you may create a packet leak from VLANs to ports that are not even supposed to receive such traffic, see the image below.

![Trunk and Access Setup Bad](/img/a7093a0683d04f73.webp)

A misconfigured VLAN table allows VLAN20 to be sent through ether3; it will also allow VLAN30 through ether2

:::danger
Don't use more than one VLAN ID specified in a bridge VLAN table entry for access ports; you should only specify multiple VLAN IDs for trunk ports.
:::

It is not necessary to add a bridge port as an untagged port, because each bridge port is added as an untagged port dynamically with a VLAN ID that is specified in the PVID property. This is because of a feature that automatically will add an appropriate entry in the bridge VLAN table for convenience and performance reasons. This feature does have some caveats that you must be aware of. All ports that have the same PVID will be added to a single entry for the appropriate VLAN ID as untagged ports, but note that the **Bridge interface** also has a VLAN ID.

For testing purposes, we are going to enable VLAN filtering, but note that it might make you lose access to the device since it does not have management access configured yet (we will configure it later). It is always recommended to configure VLAN filtering while using a serial console, though you can also configure a device through a port that is not added to a bridge. Make sure you are using a serial console or connected through a different port (that is not in a bridge) and enable VLAN filtering:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::warning
You might not lose access to the device as soon as you enable VLAN filtering, but you might get disconnected since the bridge must reset itself in order for VLAN filtering to take any effect, which will force you to reconnect (this is mostly relevant when using MAC-telnet). There is a chance you might be able to access your device using untagged traffic. This scenario is described below.
:::

If you have enabled VLAN filtering now and printed out the current VLAN table, you would see such a table:

```text
[admin@MikroTik] > /interface/bridge/vlan/print
Flags: X - disabled, D - dynamic 
 #   BRIDGE                     VLAN-IDS  CURRENT-TAGGED       CURRENT-UNTAGGED
 0   bridge1                    20        ether1               ether2
 1   bridge1                    30        ether1               ether3
 2 D bridge1                    1                              bridge1
                                                               ether1
```

There is a dynamic entry added for **VLAN1** since `PVID=1` is set by default to all bridge ports (including our trunk port, **ether1**), but you should also notice that the **bridge1** interface (the CPU port) is also added dynamically. You should be aware that **bridge1** is also a bridge port and therefore might get added to the bridge VLAN table dynamically. There is a chance that you might unintentionally allow access to the device because of this feature. For example, if you have followed this guide and left **PVID=1** set for the trunk port (**ether1**) and did not change the PVID for the CPU port (**bridge1**) as well, then access through **ether1** to the device using untagged traffic is allowed. This is also visible when you print out the bridge VLAN table. This scenario is illustrated in the image below:

![Trunk and Access Setup Unintentional Management](/img/f93fac4718d29a3f.webp)

Unintentionally allowed management access using untagged traffic through the trunk port

:::danger
Always check the bridge VLAN table if you have not unintentionally allowed certain VLANs or untagged traffic to specific ports, especially the CPU port (bridge).
:::

There is a simple way to prevent the bridge (CPU port) from being added as an untagged port. You can simply set the PVID on the trunk port to be different than the bridge's PVID (or change the bridge's PVID), but there is another option, which is more intuitive and recommended. Since you are expecting that the trunk port is only supposed to receive tagged traffic (in this example, it should only receive **VLAN20/VLAN30**), but no untagged traffic, you can use ingress-filtering along with frame-type to filter out unwanted packets, but to fully understand the behavior of ingress filtering, we must first understand the details of management access.

Management access is used to create a way to access a device through a bridge that has VLAN filtering enabled. You could simply allow untagged access and doing that is fairly simple. Let us say you wanted the workstation behind **ether3** to be able to access the device. We assumed before that the workstation is a generic computer that will not use tagged packets and therefore will only send out untagged packets. This means that we should add the CPU port (**bridge1**) as an untagged interface to the bridge VLAN table, to do so, simply use the same PVID value for the **bridge1** and **ether3** ports and set both ports as untagged members for the VLAN ID. In this case, you are going to connect from **ether3** that has `PVID=30`, so you change the configuration accordingly:

```ros
/interface/bridge/set [find name=bridge1] pvid=30
/interface/bridge/vlan/set [find vlan-ids=30] untagged=bridge1,ether3
```

:::warning
You can use the feature that dynamically adds untagged ports with the same PVID value, or you can simply change the PVID to match between **ether3** and **bridge1**.
:::

Allowing access to the device using untagged traffic is not considered a good security practice. A much better way is to allow access to the device using a very specific VLAN sometimes called the management VLAN. In our case, this is going to be **VLAN99**. This adds a significant layer of security since an attacker must guess the VLAN ID that is being used for management purposes and then guess the login credentials. On top of this, you can even add another layer of security by allowing access to the device using only certain IP addresses. The purpose of this guide is to provide an in-depth explanation. For that reason, we are adding a level of complexity to our setup to understand some possible caveats that you must take into account. We are going to allow access from an access port using tagged traffic (illustrated in the image below). To allow access to the device using **VLAN99** from **ether3**, we must add a proper entry in the bridge VLAN table. Additionally, a network device connected to ether3 must support VLAN tagging.

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3 vlan-ids=99
```

![Trunk and Access Setup Management Access](/img/2e50b643c921b4f2.webp)

Management access using tagged traffic through an access port (which makes it a hybrid port)

:::warning
If PVID for ether1 and bridge1 match (by default, it does match with 1), then access to the device is allowed using untagged traffic from ether1 because of the feature that dynamically adds untagged ports to the bridge VLAN table.
:::

But you might notice that access using **VLAN99** does not work at this point. This is because you need a VLAN interface that listens for tagged traffic. You can simply create this interface for the appropriate VLAN ID and you can set an IP address for the interface as well:

```ros
/interface/vlan
add interface=bridge1 name=VLAN99 vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=VLAN99
```

:::warning
Our access port (**ether3**) at this point expects tagged and untagged traffic at the same time; such a port is called a **hybrid port**.
:::

At this point, we can benefit from using `ingress-filtering` and `frame-type`. First, we are going to focus on `frame-type`, which limits the allowed packet types (tagged, untagged, both), but for `frame-type` to work properly, `ingress-filtering` must be enabled, otherwise it will not have any effect. In our example, where we wanted to allow access from **ether3** using tagged traffic (**VLAN99**) and at the same time allow a generic workstation to access the network, we can conclude that this port needs to allow tagged and untagged packets, but **ether1** and **ether2** are supposed to receive only specific types of packets, for these reasons we can enhance our network's security. Since **ether1** is our trunk port, it is only supposed to carry tagged packets, but **ether2** is our access port so it should not carry any tagged packets, based on these conclusions we can drop invalid packets:

```ros
/interface/bridge/port
set [find where interface=ether1] ingress-filtering=yes frame-types=admit-only-vlan-tagged
set [find where interface=ether2] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
```

Let's say that you forgot to enable ingress-filtering and change the frame-type property on **ether1**, this would unintentionally add access to the device through **ether1** using untagged traffic since PVID matches for **bridge1** and **ether1**, but you are expecting only tagged traffic to be able to access the device. It is possible to drop all untagged packets that are destined for the **CPU port**:

```ros
/interface/bridge
set bridge1 frame-types=admit-only-vlan-tagged ingress-filtering=yes
```

This not only drops untagged packets, but disables the feature that dynamically adds untagged ports to the bridge VLAN table. If you print out the current bridge VLAN table, you will notice that **bridge1** is not dynamically added as an untagged port:

```text
[admin@MikroTik] > /interface/bridge/vlan/print 
Flags: X - disabled, D - dynamic 
 #   BRIDGE       VLAN-IDS  CURRENT-TAGGED        CURRENT-UNTAGGED
 0   bridge1      20        ether1
 1   bridge1      30        ether1                ether3
 2 D bridge1      1                               ether1
 3   bridge1      99        bridge1
                            ether3  
```

:::warning
When `frame-type=admit-only-vlan-tagged` is used on a port, then the port is not dynamically added as an untagged port for the PVID.
:::

While `frame-type` can be used to drop a certain type of packet, the `ingress-filtering` can be used to filter out packets before they can be sent out. To fully understand the need for ingress filtering, consider the following scenario: **VLAN99** is allowed on **ether3** and **bridge1**, but you can still send **VLAN99** traffic from **ether1** to **ether3**. This is because the bridge VLAN table checks if a port is allowed to carry a certain VLAN only on egress ports. In our case, **ether3** is allowed to carry **VLAN99** and for this reason, it is forwarded. To prevent this, you **MUST** use ingress-filtering. With ingress filtering, ingress packets are also checked. In our case, the bridge VLAN table does not contain an entry that **VLAN99** is allowed on **ether1**, and therefore the packet will be dropped immediately. Of course, in our scenario without ingress filtering, the connection cannot be established since **VLAN99** can be forwarded only from **ether1** to **ether3**, but not from **ether3** to **ether1**, though there are still possible attacks that can be used in such a misconfiguration (for example, ARP poisoning). The packet dropping behavior is illustrated in the image below:

![Trunk and Access Setup Ingress](/img/7749e7dc360a6532.webp)

Trunk/access port setup with and without ingress filtering. Ingress filtering can prevent unwanted traffic from being forwarded. Note that ether1 is not allowed to carry VLAN99 in the bridge VLAN table.

:::danger
Always try to use `ingress-filtering` wherever it is possible. It adds a significant layer of security.
:::

The ingress-filtering can be used on the **CPU port**(bridge) as well. This can be used to prevent some possible attack vectors and limit the allowed VLANs that can access the CPU. It is better to drop a packet on an ingress port, rather than on an egress port. This reduces the CPU load, which is quite crucial when you are using hardware offloading with bridge VLAN filtering.

:::warning
The `ingress-filtering` property only affects ingress traffic, but `frame-type` affects both egress and ingress traffic.
:::

Even though you can limit the allowed VLANs and packet types on a port, it is never a good security practice to allow access to a device through access ports since an attacker could sniff packets and extract the management VLAN's ID. You should only allow access to the device from the trunk port (**ether1**) since trunk ports usually have better physical security. You should remove the previous entry and allow access to the device through the port that is connected to your router (illustrated in the image below):

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether1 vlan-ids=99
```

![Basic VLAN Switching](/img/3d52e43430750024.webp)

## VLAN Tunnelling setup

---

In some cases, you might want to forward already tagged traffic through certain switches. This is a quite common setup for backbone infrastructures since it provides a possibility to encapsulate traffic from, for example, your edge routers and seamlessly forward it over your backbone to another edge router. Below you can find an example of a VLAN tunneling topology:

![Provider Bridge](/img/e772ab697f2fae91.webp)

Provider bridge topology

SVID stands for Service VID, indicating the tag type along with the VID.

:::warning
To fully understand how to configure VLAN tunneling properly, you should first read the Trunk/Access port setup section before proceeding any further.
:::

There are two possible ways to achieve this, one is the standardized IEEE 802.1ad way, and the other way is using **Tag stacking**. We will first review the standardized way since the same principles apply to both ways and only a couple of parameters must be changed to use the other method. The way VLAN tunneling works is that the bridge checks if the outer VLAN tag is using the same VLAN tag as specified in ether-type. If the VLAN tag matches, the packet is considered as a tagged packet, otherwise, it is considered as an untagged packet.

:::warning
The bridge checks only the outer tag (closest to the MAC address); any other tag is ignored anywhere in a bridge configuration. The bridge is not aware of the packet contents; even though there might be another VLAN tag, only the first VLAN tag is checked.
:::

The ether-type property allows you to select the following EtherTypes for the VLAN tag:

- 0x88a8 - IEEE 802.1ad, Service Tag.
- 0x8100 - IEEE 802.1Q, Customer VLAN (regular VLAN tag).
- 0x9100 - Unofficial tag type (rarely used).

To properly configure bridge VLAN filtering, you must understand how the bridge distinguishes between tagged and untagged packets. As mentioned before, the bridge will check if EtherType matches with the outer VLAN tag in the packet. For example, consider the following packet:

```text
FFFFFFFFFFFF 6C3B6B7C413E 8100 6063 9999
----------------------------------------
DST-MAC = FFFFFFFFFFFF
SRC-MAC = 6C3B6B7C413E
Outer EtherType = 8100 (IEEE 802.1Q VLAN tag)
VLAN priority = 3
VLAN ID = 99 (HEX = 63)
Inner EtherType = 9999
```

Let us assume that we have set **`ether-type=0x88a8`**, in this case, the packet above will be considered untagged since the bridge is looking for a different VLAN tag. Let's now consider the following packet:

```text
FFFFFFFFFFFF 6C3B6B7C413E 88A8 6063 8100 5062 9999
----------------------------------------
DST-MAC = FFFFFFFFFFFF
SRC-MAC = 6C3B6B7C413E
Outer EtherType = 88A8 (IEEE 802.1ad VLAN tag)
VLAN priority = 3
VLAN ID = 99 (HEX = 63)
Inner EtherType 1 = 8100 (IEEE 802.1Q VLAN tag)
VLAN priority = 2
VLAN ID = 98 (HEX = 62)
Inner EtherType 2 = 9999
```

This time let us assume that we have set **`ether-type=0x8100`**. In this case, the packet above is considered as untagged as well since the outer tag is using an IEEE 802.1ad VLAN tag. The same principles apply to other VLAN-related functions, for example, the `PVID` property will add a new VLAN tag on access ports and the VLAN tag will be using the EtherType specified in ether-type.

Both **SW1** and **SW2** are using the same configuration:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes ether-type=0x88a8
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200
add interface=ether2 bridge=bridge1 pvid=300
add interface=ether3 bridge=bridge1
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

In this example, we are assuming that all routers are passing traffic that is using a regular/customer VLAN tag. Such traffic on switches will be considered as untagged traffic based on the principle described above. Switches will encapsulate this traffic using a Service VLAN tag (the outer 802.1ad tag) and traffic between **SW1** and **SW2** will be considered as tagged. Before traffic reaches its destination, the switches will decapsulate the outer tag and forward the original 802.1Q tagged frame. See a packet example below:

![Service VLAN 802.1ad](/img/b77a2f1f9e4171e9.webp)A packet example before and after 802.1ad VLAN encapsulation

:::warning
All principles that apply to the regular trunk/access port setup using IEEE 802.1Q also apply to VLAN tunneling setups. Make sure you are limiting VLANs and packet type properly using the bridge VLAN table and ingress filtering.
:::

In case you want to create management access from, let's say, **ether3** to the device and want to use **VLAN99**, then you would use such commands:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3 vlan-ids=99
/interface/vlan
add interface=bridge1 name=VLAN99 use-service-tag=yes vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=VLAN99
```

As you may notice, the only difference is that the VLAN interface is using `use-service-tag=yes`; this sets the VLAN interface to listen to IEEE 802.1ad VLAN tags. This will require you to use the IEEE 802.1ad VLAN tag to access the device using the management VLAN - you will not be able to connect to the device using a regular VLAN tag while bridge VLAN filtering is enabled. The ether-type is set globally and will affect all bridge VLAN filtering functions.

:::danger
Devices with switch chip Marvell-98DX3257 (e.g. CRS354 series) do not support VLAN filtering on 1Gbps Ethernet interfaces for other VLAN types (`0x88a8` and `0x9100`).
:::

### Tag Stacking

In the VLAN Tunnelling setup, we were adding a new VLAN tag that was different from the VLAN tag, but it is possible to add a new VLAN tag regardless of the packet contents. The difference from the regular VLAN tunneling setup is that the bridge does not check if the packet is tagged or untagged, it assumes that all packets that are received on a specific port are all untagged packets and will add a new VLAN tag regardless of whether a VLAN tag is present or not. This is called **Tag Stacking** since it "stacks" VLAN tags on top of the previous tag, regardless of the VLAN tag type. This is a very common setup for networks that do not support the IEEE 802.1ad standard, but still want to encapsulate VLAN traffic into a new VLAN.

The VLAN tag that is going to be added depends on `ether-type` and `PVID`. For example, if you have `ether-type=0x8100` and `PVID=200` on a port, then the bridge will add a new IEEE 802.1Q VLAN tag right on top of any other tag (if such is present). The same VLAN filtering principles still apply. You have to determine which ports are going to be your trunk ports and mark them as tagged ports, determine your access ports, and add them as untagged ports.

To explain how VLAN tagging and untagging works with tag stacking, let us use the same network topology as before:

![Basic VLAN Switching 2](/img/02a6439c12aa7838.webp)

What we want to achieve is that regardless of what is being received on **ether2** and **ether3**, a new VLAN tag will be added to encapsulate the traffic that is coming from those ports. `Tag-stacking` forces a new VLAN tag, so we can use this property to achieve our desired setup. We are going to be using the same configuration as in the Trunk/Access port setup, but with `tag-stacking` enabled on the access ports:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes ether-type=0x8100
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2 tag-stacking=yes pvid=20
add bridge=bridge1 interface=ether3 tag-stacking=yes pvid=30
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2 vlan-ids=20
add bridge=bridge1 tagged=ether1 untagged=ether3 vlan-ids=30
```

:::warning
The added VLAN tag will use the specified `ether-type`. The selected EtherType will also be used for VLAN filtering. Only the outer tag is checked, but with tag-stacking in place, the tag checking is skipped, and it is assumed that a new tag must be added either way.
:::

Let us assume that the devices behind **ether2** and **ether3** are sending tagged **VLAN40** traffic. With this configuration, **ALL** packets will get encapsulated with a new VLAN tag, but you must make sure that you have added the VLAN ID from the outer tag to the bridge VLAN table. **VLAN40** is not added to the bridge VLAN table since it is the inner tag and it is not checked; we are only concerned about the outer tag, which is either **VLAN20** or **VLAN30** depending on the port.

Similar to other setups, the bridge VLAN table is going to be used to determine if the VLAN tag needs to be removed or not. For example, when **ether1** receives tagged **VLAN20** packets, the bridge checks that **ether2** is allowed to carry **VLAN20** so it is about to send it out through **ether2**, but it also checks the bridge VLAN table whether the VLAN tag should be removed and since **ether2** is marked as an untagged port, the bridge will forward these packets from **ether1** to **ether2** without the **VLAN20** VLAN tag.

From the access port perspective, the same principles as in the Trunk/Access port setup apply. All packets that are received on **ether2** will get a new VLAN tag with the VLAN ID that is specified in PVID, in this case, a new VLAN tag will be added with **VLAN20** and this VLAN will be subjected to VLAN filtering. See a packet example below:

![Tag Stacking](/img/ef2698e5bd946e5c.webp)

A packet example before and after tag stacking
