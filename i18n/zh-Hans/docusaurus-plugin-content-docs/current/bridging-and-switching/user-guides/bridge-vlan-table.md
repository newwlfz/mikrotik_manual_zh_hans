---
sidebar_key: "bridging-and-switching/user-guides/bridge-vlan-table"
sidebar_position: 3
title: "网桥 VLAN 表"
description: "本页介绍 MikroTik RouterOS 的 Bridge VLAN Table 功能，说明如何在网桥中使用 tagged/untagged 端口、PVID 以及入口/出口规则配置 VLAN 过滤。文中提供了 trunk 端口和 access 端口的配置示例，并强调通过管理访问控制和 EtherType 过滤来保障安全。"
tags:
  - 'bridge-vlan-filtering'
  - 'vlan'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/bridge-vlan-table
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "网桥 VLAN 表"
---

网桥可以通过 [bridge VLAN filtering](../../bridging-and-switching.md#bridge-vlan-filtering) 功能在网络中过滤 VLAN。请使用该功能，而不要使用那些已知会导致性能或连接问题的 VLAN 错误配置，例如常见的 [VLAN in a bridge with a physical interface](./layer2-misconfiguration.md#vlan-in-a-bridge-with-a-physical-interface)。网桥 VLAN 过滤最重要的部分是网桥 VLAN 表，它规定了每个端口允许使用哪些 VLAN。对于通用配置，请参照 [Trunk and Access Ports](../../bridging-and-switching.md#vlan-example-trunk-and-access-ports) 示例。本指南深入讲解网桥 VLAN 表，并指出使用网桥 VLAN 过滤时需要注意的行为。

## Background

配置网桥 VLAN 过滤之前，请先了解以下基本概念：

- **Tagged and untagged** - `/interface/bridge/vlan` 菜单中的条目会列出 tagged 端口和 untagged 端口。一般而言，tagged 端口是 trunk 端口，untagged 端口是 access 端口。网桥通过 tagged 端口发送帧时会带上 VLAN 标签（出方向），而通过 untagged 端口发送帧时会移除 VLAN 标签。
- **VLAN IDs** - `/interface/bridge/vlan` 菜单中的条目允许特定 VLAN 在特定端口上使用。VLAN ID 在出端口上进行检查：如果网桥 VLAN 表中没有条目允许某个帧的 VLAN ID 在出端口上通过，该帧在发出之前会被丢弃。
- **PVID** - 端口 VLAN ID 用于 access 端口，为所有 untagged 入方向流量打上特定的 VLAN ID 标签。对于每个正在使用的 PVID，RouterOS 都会向网桥 VLAN 表添加一条动态条目，并将该端口作为 untagged 成员。
- **Ingress filtering** - 未启用入方向过滤时，属于端口不允许的 VLAN 的帧只会在发出之前（出方向）被丢弃。启用入方向过滤后，这些帧在收到时（入方向）就会被丢弃。
- **Management access** - 网桥在其端口之间转发帧，因此对其他设备而言，它就像端口之间的一根连线。通过网桥 VLAN 过滤，可以限制哪些帧能够到达配置了网桥的设备。最常见的做法是只允许在特定 VLAN 中访问该设备，但也有其他授予访问权限的方式。当通过网桥端口访问设备时，管理访问提供了另一层安全保障；这样的端口有时称为管理端口。在支持带硬件卸载的 VLAN 过滤的设备上，管理访问还与网桥的 CPU 端口相关。
- **CPU port** - 每台带有交换芯片的设备都有一个称为 CPU 端口的特殊用途端口，用于与设备的 CPU 通信。在支持带硬件卸载的 VLAN 过滤的设备上，该端口就是网桥接口本身。CPU 端口主要用于管理访问，但也可用于其他用途，例如在 VLAN 之间路由流量、标记数据包以及应用队列。
- **Frame types** - `frame-types` 属性根据帧是否带有 VLAN 标签来过滤帧。可使用它在网桥端口上增加一层额外的安全防护。
- **EtherType** - 默认情况下，支持 VLAN 的网桥通过检查 C-TAG（`0x8100`）来过滤 VLAN。所有其他 VLAN 标签类型都视为 untagged（不带 VLAN 标签）。选定的 EtherType 用于 VLAN 过滤以及打标签和去标签。
- **VLAN tunnelling** - 如果帧的 EtherType 与网桥配置的 EtherType 不匹配，网桥会将入方向的帧视为 untagged。这样就可以将 VLAN 封装到另一个 VLAN 中，并将特定流量引导到网络中的其他设备。
- **Tag stacking** - VLAN 标签与 EtherType 匹配的帧被视为 tagged，但无论帧的内容如何，都可以再添加一个 VLAN 标签。在网桥端口上设置 `tag-stacking=yes` 后，网桥会在所有入方向帧已有标签的上方再添加一个带有 PVID 值的 VLAN 标签。

## Trunk/Access 端口设置 {#trunkaccess-port-setup}

如需不含说明的 Trunk 端口和 Access 端口配置，请参阅 [VLAN 示例：Trunk 端口和 Access 端口](../../bridging-and-switching.md#vlan-example-trunk-and-access-ports)。本节将逐步搭建此配置，并说明过程中需要注意的事项。

典型配置由一个 trunk 端口和若干个 access 端口组成：

![A router connected to the switch trunk port ether1 with tagged VLAN 20 and VLAN 30, and two workstations on the untagged access ports ether2 and ether3](/img/20938aff1d4b205b.webp)

此设置使用一台交换机和一台路由器将网络划分为多个网段。企业用它来隔离不同部门。借助 VLAN，可以在每个 VLAN 中运行一个 DHCP Server，从每个 VLAN 的不同子网分配地址，从而更便于创建防火墙规则和 QoS。

在此类设置中，台式机等通用设备连接到 **ether2** 和 **ether3**。这些工作站通常仅使用未标记流量（工作站可以为其所有流量添加标签，但这并不常见）。为了将各工作站相互隔离，交换机会为进入 **ether2** 或 **ether3** 的所有帧添加 VLAN 标签。VLAN ID 取决于端口：此概念称为 **基于端口的 VLAN**。在此设置中，来自 **ether2** 上设备的帧会被添加 **VLAN20** 标签，来自 **ether3** 上设备的帧会被添加 **VLAN30** 标签。只要有足够的网桥端口，此概念即可扩展。网桥与 **ether2** 和 **ether3** 后所连设备之间的流量是未标记的，因此称为未标记端口。

确定未标记端口后，确定标记端口。标记端口是承载多个 VLAN 的 Trunk 端口，通常连接到路由器，或连接到另一台交换机或网桥。可以有多个 Trunk 端口。标记端口始终承载带 VLAN 标签的帧，因此得名；对于该端口转发的每个 VLAN ID，必须**始终**指定标记端口。一个端口可以同时作为一个 VLAN ID 的标记端口和另一个 VLAN ID 的未标记端口，但这属于另一种设置类型（混合端口）。

PVID 属性适用于接入端口，但 Trunk 端口也可以使用它（在混合端口设置中）。PVID 会使用 PVID 中的 VLAN ID 为该网桥端口上收到的所有**未标记**帧添加 VLAN 标签。PVID 对标记帧没有影响：例如，如果带有 `pvid=20` 的 **ether2** 收到标记为 **VLAN40** 的帧，则该标签**不会**更改，转发取决于网桥 VLAN 表中的条目。

要配置中继/接入端口，首先创建网桥：

```ros
/interface/bridge
add name=bridge1
```

:::warning
此时不要启用 VLAN 过滤：如果尚未配置本节末尾所述的管理访问，可能会失去对设备的访问。
:::

添加网桥端口，并为每个接入端口指定 PVID：

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2 pvid=20
add bridge=bridge1 interface=ether3 pvid=30
```

:::warning
在启用 VLAN 过滤之前，PVID 不会生效。
:::

将条目添加到网桥 VLAN 表中：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2 vlan-ids=20
add bridge=bridge1 tagged=ether1 untagged=ether3 vlan-ids=30
```

你可能认为单个条目可以替代这两个条目：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2,ether3 vlan-ids=20,30
```

**不要**在 access 端口上使用多个 VLAN ID。该条目允许 **VLAN20** 和 **VLAN30** 同时通过两个 access 端口。**ether3** 会为所有入站帧打上 **VLAN30** 标签（因为 `pvid=30`），但 PVID 并不限制端口可以发送哪些 VLAN。网桥 VLAN 表决定是否允许某个 VLAN 从端口发出，而上面的条目允许 **VLAN20** 和 **VLAN30** 从 **ether2** 和 **ether3** 发出，且不带 VLAN 标签。结果，流量会从 VLAN 泄漏到本不应接收它的端口：

![The single entry for VLAN 20 and VLAN 30 sends VLAN20 traffic out of ether3 and VLAN30 traffic out of ether2](/img/a7093a0683d04f73.webp)

配置错误的 VLAN 表会将 VLAN20 从 ether3 发出，将 VLAN30 从 ether2 发出。

:::danger
不要在网桥 VLAN 表条目的 access 端口上指定多个 VLAN ID。仅对 trunk 端口指定多个 VLAN ID。
:::

无需自行将网桥端口添加为 untagged 端口：RouterOS 会在网桥 VLAN 表中添加一条动态条目，将每个网桥端口作为其 PVID 对应 VLAN ID 的 untagged 端口。此功能存在一些注意事项。具有相同 PVID 的所有端口都会作为 untagged 端口添加到该 VLAN ID 的单个条目中。**网桥接口**也是一个网桥端口，它同样具有 PVID。

要查看结果，请启用 VLAN filtering。这可能会使你失去对设备的访问权限，因为管理访问尚未配置（将在本节后面配置）。请通过串行控制台配置 VLAN filtering，或通过不在网桥中的端口连接，然后启用 VLAN filtering：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::warning
启用 VLAN filtering 后，你可能不会立即失去对设备的访问权限，但可能会断开连接，因为网桥必须重置自身才能使 VLAN filtering 生效，这会迫使你重新连接（这主要与使用 MAC-Telnet 时相关）。如下文所述，你仍可能通过 untagged 流量访问设备。
:::

网桥 VLAN 表现在如下所示：

```text
[admin@MikroTik] > /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
0   bridge1        20  ether1          ether2
1   bridge1        30  ether1          ether3
;;; added by pvid
2 D bridge1         1                  bridge1
                                       ether1
```

**VLAN1** 的动态条目之所以存在，是因为所有网桥端口默认都有 `pvid=1`，包括 trunk 端口 **ether1**。**bridge1** 接口（CPU 端口）也会被动态加入其中：**bridge1** 同样是网桥端口，因此网桥 VLAN 表可以动态包含它。这可能使你意外获得了对设备的访问权限。在本示例中，trunk 端口 **ether1** 和 CPU 端口 **bridge1** 都有 `pvid=1`，因此来自 **ether1** 的未打标签流量可以到达设备。网桥 VLAN 表也显示了这一点：

![Untagged management access through the trunk port ether1 is allowed, because ether1 and bridge1 both have PVID 1](/img/f93fac4718d29a3f.webp)

通过 trunk 端口的未打标签流量意外允许了管理访问。

:::danger
请始终检查网桥 VLAN 表，确认是否有你无意中在端口上允许的 VLAN 或未打标签流量，尤其是 CPU 端口（网桥）上的情况。
:::

为避免网桥（CPU 端口）被添加为 untagged 端口，将 trunk 端口的 PVID 设置为与网桥的 PVID 不同的值，或更改网桥的 PVID。还有一种更直观且推荐的方案：trunk 端口预期只接收带标签的流量（本示例中为 **VLAN20** 和 **VLAN30**），不接收 untagged 流量，因此可以使用 `ingress-filtering` 和 `frame-types` 丢弃不需要的帧。要理解入口过滤，请先了解管理访问。

管理访问让您可以通过启用了 VLAN 过滤的网桥访问设备。最简单的形式是 untagged 访问。假设 **ether3** 后面的工作站需要访问设备。它是一台普通计算机，只发送 untagged 帧，因此 CPU 端口（**bridge1**）必须是 **ether3** 所属 VLAN 的 untagged 成员。为 **bridge1** 设置与 **ether3** 相同的 PVID：

```ros
/interface/bridge/set [find name=bridge1] pvid=30
```

RouterOS 会通过为 untagged 端口按其 PVID 自动添加的功能，将 **bridge1** 动态添加为 **VLAN30** 的 untagged 成员。也可以将 **bridge1** 添加到静态 **VLAN30** 条目的 `untagged` 列表中。

允许通过 untagged 流量访问设备不是良好的安全实践。更好的方式是只允许在特定 VLAN（有时称为管理 VLAN）中访问。在本示例中，该 VLAN 为 **VLAN99**。这样攻击者必须猜测用于管理的 VLAN ID，然后再猜测登录凭据。还可以通过仅允许来自特定 IP 地址的访问来增加一层安全防护。为说明其中的注意事项，本示例先允许通过带标签流量的接入端口进行访问（如下图所示）。要允许从 **ether3** 在 **VLAN99** 中访问设备，请在网桥 VLAN 表中添加一条条目。连接到 **ether3** 的网络设备必须支持 VLAN 标签。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3 vlan-ids=99
```

![Management access in VLAN 99 from the access port ether3, which makes ether3 a hybrid port](/img/2e50b643c921b4f2.webp)

通过 access 端口使用带标签流量进行管理访问（这使其成为 hybrid 端口）。

:::warning
如果 ether1 和 bridge1 的 PVID 相同（默认情况下确实相同，两者均为 1），则来自 ether1 的无标签流量可以到达设备，因为 RouterOS 会动态地将无标签端口添加到网桥 VLAN 表中。
:::

**VLAN99** 中的 access 尚不可用：设备需要一个能够接收带标签流量的 VLAN 接口。为 VLAN ID 创建接口并为其分配 IP 地址：

```ros
/interface/vlan
add interface=bridge1 name=VLAN99 vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=VLAN99
```

:::warning
access 端口 **ether3** 现在同时期望带标签和无标签流量。此类端口称为 **hybrid port**。
:::

现在使用 `ingress-filtering` 和 `frame-types`。`frame-types` 限制允许的帧类型（带标签、不带标签或两者皆可）。在此示例中，**ether3** 必须接受带标签流量（**VLAN99**）以访问设备，同时接受来自工作站的不带标签流量，因此它接受两种类型。**ether1** 和 **ether2** 各只需要一种类型：**ether1** 是 trunk 端口，仅传输带标签帧；**ether2** 是 access 端口，不传输带标签帧。丢弃无效帧：

```ros
/interface/bridge/port
set [find where interface=ether1] ingress-filtering=yes \
    frame-types=admit-only-vlan-tagged
set [find where interface=ether2] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
```

如果忘记在 **ether1** 上设置 `frame-types` 和 `ingress-filtering`，来自 **ether1** 的不带标签流量就能到达设备，因为 **bridge1** 和 **ether1** 具有相同的 PVID，尽管你期望只有带标签流量能到达设备。要丢弃所有发往 **CPU port** 的不带标签帧，请设置网桥接口的帧类型：

```ros
/interface/bridge
set bridge1 frame-types=admit-only-vlan-tagged ingress-filtering=yes
```

这会丢弃不带标签帧，同时还会阻止 RouterOS 将网桥接口添加为动态不带标签端口。**bridge1** 在网桥 VLAN 表中不再是不带标签端口：

```text
[admin@MikroTik] > /interface/bridge/vlan/print
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
# BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
0 bridge1        20  ether1          ether2
1 bridge1        30  ether1          ether3
2 bridge1        99  bridge1
                     ether3
```

:::warning
带有 `frame-types=admit-only-vlan-tagged` 的端口不会被动态添加为其 PVID 的不带标签端口。
:::

虽然 `frame-types` 会丢弃某一类型的帧，但 `ingress-filtering` 会丢弃入接口上不允许的 VLAN 中的帧。考虑以下场景：**ether3** 和 **bridge1** 上允许 **VLAN99**，但来自 **ether1** 的 **VLAN99** 流量仍能到达 **ether3**。如果没有入向过滤，网桥 VLAN 表仅在出接口上检查：**ether3** 允许承载 **VLAN99**，因此该帧会被转发。启用入向过滤后，网桥还会检查入接口。网桥 VLAN 表中没有允许 **VLAN99** 通过 **ether1** 的条目，因此该帧一收到就会被丢弃。在此场景中，即使启用了入向过滤也无法建立连接，因为 **VLAN99** 仅从 **ether1** 转发到 **ether3**，而不会从 **ether3** 转发到 **ether1**。这种错误配置仍会允许 ARP 欺骗之类的攻击。下图展示了丢弃行为：

![VLAN 99 frames from ether1 reach ether3 without ingress filtering, and are dropped on ether1 with ingress filtering](/img/7749e7dc360a6532.webp)

启用和未启用入向过滤时的 Trunk/access 端口设置。入向过滤可阻止不需要的流量被转发。网桥 VLAN 表中不允许 ether1 承载 VLAN99。

:::danger
尽可能使用 `ingress-filtering`。它增加了一层重要的安全防护。
:::

也可以在 **CPU 端口**（网桥）上使用 `ingress-filtering`，以阻断某些攻击途径，并限制可到达 CPU 的 VLAN。在入接口上丢弃帧比在出接口上丢弃更好：它能降低 CPU 负载，这在将硬件卸载与网桥 VLAN 过滤配合使用时很重要。

:::note
`ingress-filtering` 仅影响入方向流量。`frame-types` 过滤入方向流量，同时也会影响出方向：只允许 tagged 帧的端口不会作为其 PVID 的动态 untagged 端口被添加。
:::

即使端口上限制了允许的 VLAN 和帧类型，通过 access 端口允许访问设备也不是良好的安全实践：攻击者可以嗅探数据包并获知管理 VLAN 的 ID。仅允许从 trunk 端口（**ether1**）访问设备，因为 trunk 端口通常具有更好的物理安全性。删除之前的条目，并允许通过连接到路由器的端口访问设备（如下图所示）：

```ros
/interface/bridge/vlan
remove [find vlan-ids=99]
add bridge=bridge1 tagged=bridge1,ether1 vlan-ids=99
```

![Management access in VLAN 99 through the trunk port ether1](/img/3d52e43430750024.webp)

此时网桥 VLAN 表仅允许 **VLAN99** 在 trunk 端口与设备之间通信：

```text
[admin@MikroTik] > /interface/bridge/vlan/print
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
# BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
0 bridge1        20  ether1          ether2
1 bridge1        30  ether1          ether3
2 bridge1        99  bridge1
                     ether1
```

## VLAN 隧道设置 {#vlan-tunnelling-setup}

有时需要将已带有标签的流量通过某些交换机转发。该设置在骨干网络中很常见：它封装来自（例如）边缘路由器的流量，并通过骨干网将其转发到另一个边缘路由器。下面是 VLAN 隧道拓扑的示例：

![Provider bridge topology: R1 and R2 on ether1 and ether2 of SW1, R3 and R4 on ether1 and ether2 of SW2, and SW1 and SW2 connected on ether3 with service VLANs 200 and 300](/img/e772ab697f2fae91.webp)

提供商网桥拓扑。SVID 表示服务 VID：即标签类型与 VID 的组合。

:::warning
配置 VLAN 隧道之前，请先阅读 Trunk/Access 端口设置章节。
:::

有两种实现方式：标准的 IEEE 802.1ad 方式和**标签堆叠**。两者的原理相同，只有少数几个参数不同，因此本节先介绍标准方式。对于 VLAN 隧道，网桥会检查外层 VLAN 标签是否使用 `ether-type` 中设置的 EtherType。如果使用，则该帧为带标签帧，否则为不带标签帧。

:::warning
网桥只检查外层标签（最靠近 MAC 地址的标签），并忽略网桥配置中其他位置的所有其他标签。网桥并不了解帧的内容：即使还存在另一个 VLAN 标签，也只会检查第一个 VLAN 标签。
:::

`ether-type` 属性用于为 VLAN 标签选择以下 EtherType 之一：

- `0x88a8` - IEEE 802.1ad，服务标签。
- `0x8100` - IEEE 802.1Q，客户 VLAN（常规 VLAN 标签）。
- `0x9100` - 非官方标签类型（很少使用）。

要正确配置网桥 VLAN 过滤，需要了解网桥如何区分带标签帧和不带标签帧。网桥会检查外层 VLAN 标签的 EtherType 是否与 `ether-type` 匹配。例如，考虑以下帧：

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

当 **`ether-type=0x88a8`** 时，网桥会将上述帧视为不带标签帧，因为它查找的是另一种 VLAN 标签。现在考虑以下帧：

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

使用 **`ether-type=0x8100`** 时，网桥也会将该帧视为 untagged，因为外层标签是 IEEE 802.1ad 标签。同样的原理也适用于其他 VLAN 功能：例如，PVID 会在 access 端口上添加新的 VLAN 标签，且该标签使用 `ether-type` 中设置的 EtherType。

**SW1** 和 **SW2** 使用相同的配置：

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

在本示例中，所有路由器发送的流量都带有常规（客户）VLAN 标签。按照上述原理，交换机将这些流量视为 untagged。交换机会用服务 VLAN 标签（外层 802.1ad 标签）对其进行封装，**SW1** 和 **SW2** 之间的流量为 tagged。在流量到达目的地之前，交换机会移除外层标签，并转发原始的 802.1Q tagged 帧。来自 **ether1** 上路由器、客户 VLAN 为 10 的帧在跨越 **SW1** 与 **SW2** 之间的链路时，外层为服务标签 200（EtherType `0x88a8`），内层为客户标签 10（EtherType `0x8100`）。数据包示例如下：

![A packet before and after the 802.1ad encapsulation](/img/b77a2f1f9e4171e9.webp)

802.1ad VLAN 封装前后的数据包示例。

:::warning
常规 IEEE 802.1Q trunk/access 端口设置的所有原则同样适用于 VLAN 隧道设置。使用网桥 VLAN 表和入口过滤来适当限制 VLAN 和帧类型。
:::

要创建从 **ether3** 到设备、位于 **VLAN99** 的管理访问，请使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3 vlan-ids=99
/interface/vlan
add interface=bridge1 name=VLAN99 use-service-tag=yes vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=VLAN99
```

唯一区别是 VLAN 接口使用 `use-service-tag=yes`，使其接收和发送 IEEE 802.1ad VLAN 标签。随后必须使用 IEEE 802.1ad VLAN 标签才能访问管理 VLAN 中的设备：启用网桥 VLAN 过滤时，无法使用常规 VLAN 标签连接到设备。`ether-type` 属性按网桥设置，并影响所有网桥 VLAN 过滤功能。

:::danger
采用 Marvell-98DX3257 交换芯片的设备（例如 CRS354 系列）不支持在 1 Gbps 以太网接口上对其他 VLAN 类型（`0x88a8` 和 `0x9100`）进行 VLAN 过滤。
:::

### 标签堆叠 {#tag-stacking}

在 VLAN 隧道配置中，网桥添加了一个与现有标签类型不同的新 VLAN 标签。你也可以不受帧内容影响而添加新的 VLAN 标签。与常规 VLAN 隧道配置不同，网桥不检查帧是否带标签：它将端口上接收的所有帧都视为不带标签，并且无论是否存在标签都添加新的 VLAN 标签。这称为**标签堆叠**（tag stacking），因为它在原有标签之上堆叠 VLAN 标签，而不考虑标签类型。在不支持 IEEE 802.1ad 标准但仍需将 VLAN 流量封装到新 VLAN 中的网络中，这是一种常见配置。

添加的 VLAN 标签取决于 `ether-type` 和 PVID。例如，端口上设置 `ether-type=0x8100` 和 `pvid=200` 时，网桥会在任何其他标签（如果存在）之上添加新的 IEEE 802.1Q VLAN 标签。VLAN 过滤原则同样适用：确定哪些端口是 trunk 端口并将其标记为 tagged 端口，确定哪些是 access 端口并将其添加为 untagged 端口。

为演示标签堆叠下的打标签与去标签工作方式，使用与之前相同的网络拓扑：

![A router on the trunk port ether1 of the switch with VLAN 20, 30 and 99, and two devices on the access ports ether2 and ether3](/img/02a6439c12aa7838.webp)

目标是无论 **ether2** 和 **ether3** 接收到什么，都用新的 VLAN 标签封装来自这些端口的流量。`tag-stacking` 会强制添加新的 VLAN 标签，因此可实现该配置。使用与 Trunk/Access 端口配置相同的配置，并在 access 端口上启用 `tag-stacking`：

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
添加的 VLAN 标签使用配置的 `ether-type`，VLAN 过滤也使用相同的 EtherType。只检查外层标签，但在标签堆叠的情况下会跳过检查，并且无论哪种情况都会添加新标签。
:::

假设 **ether2** 和 **ether3** 后面的设备发送带有 **VLAN40** 标签的流量。使用此配置时，**所有**帧都会获得一个新的外层 VLAN 标签。将外层标签的 VLAN ID 添加到网桥 VLAN 表。**VLAN40** 不在网桥 VLAN 表中：它是内层标签，不会被检查。只有外层标签起作用，即 **VLAN20** 或 **VLAN30**，具体取决于端口。

与其他设置一样，网桥 VLAN 表决定是否移除 VLAN 标签。例如，当 **ether1** 收到带有 **VLAN20** 标签的帧时，网桥会检查 **ether2** 是否允许承载 **VLAN20**，并将帧从 **ether2** 发出。它还会在网桥 VLAN 表中检查是否移除标签：**ether2** 是 untagged 端口，因此网桥将帧从 **ether1** 转发到 **ether2** 时不带 **VLAN20** 标签。

在 access 端口上，适用与 Trunk/Access 端口设置相同的原则。在 **ether2** 上收到的所有帧都会获得一个带有 PVID 中 VLAN ID 的新 VLAN 标签（本例中为 **VLAN20**），并且该 VLAN 受 VLAN 过滤约束。来自 **ether2** 上设备的带有 **VLAN40** 标签的帧从 **ether1** 发出时带有两个 IEEE 802.1Q 标签：外层标签 **VLAN20** 和内层标签 **VLAN40**。请参阅下面的数据包示例：

![A packet before and after tag stacking](/img/ef2698e5bd946e5c.webp)

标签堆叠前后的数据包示例。

网桥 VLAN 表的所有属性均在 [CLI 参考](../vlan.md) 中说明。
