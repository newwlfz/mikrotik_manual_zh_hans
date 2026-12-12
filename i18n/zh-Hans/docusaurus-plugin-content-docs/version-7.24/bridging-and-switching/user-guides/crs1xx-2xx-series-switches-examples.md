---
title: "CRS1xx/2xx series switches examples"
description: 'This page provides configuration examples and use cases for Cloud Router Switch features on CRS1xx/2xx series switches, covering port switching, management access setup with VLAN filtering, and security considerations for IP-based access.'
tags:
  - 'vlan'
  - 'bridge-hardware-offloading'
  - 'management-access'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T14:10:57.392Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

Cloud Router Switch 功能的基本使用场景和配置示例。

:::info
本文适用于 CRS1xx 和 CRS2xx 系列交换机，不适用于 [配备 Marvell Prestera 交换机的 MikroTik 设备](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)（例如 CRS3xx 系列交换机）。
:::

## 端口交换 {#port-switching}

---

要在 CRS1xx/2xx 系列交换机上配置端口交换，请参阅[网桥硬件卸载](/docs/user-guides#bridge-hardware-offloading)页面。

:::danger
通过使用多个启用了硬件卸载的网桥，可以创建多个隔离的交换机组；这仅在 CRS1xx/2xx 系列交换机上可行。对于更复杂的配置（例如 VLAN 过滤），应改用端口隔离功能。
:::

## 管理访问配置 {#management-access-configuration}

---

通常，交换机只应通过内置交换芯片转发数据包，而出于安全原因，不应允许访问设备本身。可以使用设备的串口进行管理访问，但在大多数情况下并不希望采用这种访问方式，使用 IP 地址访问更为合适。在这种情况下，需要配置管理访问。

在所有类型的管理访问中，均假定端口必须置于同一个交换组中。使用以下命令将所需端口置于同一个交换组中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether5 hw=yes
```

还应给网桥接口分配 IP 地址，以便可以通过 IP 地址访问设备（也可以通过 MAC 地址访问设备）：

```ros
/ip/address
add address=192.168.88.1/24 interface=bridge1
```

### Untagged

如果未启用无效 VLAN 过滤，则已允许从任意端口使用带标签或不带标签（**VLAN 0**）的流量对设备进行管理访问，尽管这不是良好做法；这可能导致安全问题，并在某些情况下（最常见于广播类型的流量）导致设备 CPU 过载。

如果打算使用无效 VLAN 过滤（建议这样做），则必须将用于访问交换机的端口添加到 VLAN 表中，以处理不带标签（**VLAN 0**）流量，例如，在要从 **ether2** 访问交换机的情况下：

```ros
/interface/ethernet/switch/vlan
add vlan-id=0 ports=ether2,switch1-cpu  
```

### Tagged

仅允许带标签的流量通过特定端口获得设备管理访问权限，是更好的做法。例如，若要仅允许 **VLAN99** 通过 **ether2** 访问设备，应先向 VLAN 表添加条目，使所选端口和 CPU 端口（**switch1-cpu**）能够转发所选 VLAN ID，从而允许管理访问：

```ros
/interface/ethernet/switch/vlan
add ports=ether2,switch1-cpu vlan-id=99
```

从 CPU 发出的数据包（例如 ping 应答）不会带有 VLAN 标签。要解决此问题，需要指定哪些端口应始终针对特定 VLAN ID 发送带有 VLAN 标签的数据包：

```ros
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether2,switch1-cpu vlan-id=99
```

完成有效的 VLAN99 配置后，可以启用未知/无效 VLAN 过滤；这样将不允许通过 VLAN 表中所指定端口以外的端口进行管理访问：

```ros
/interface/ethernet/switch
set drop-if-invalid-or-src-port-not-member-of-vlan-on-ports=ether2,ether3,ether4,ether5
```

在此示例中，将使用 VLAN99 访问设备。必须在网桥上创建 VLAN 接口，并为其分配 IP 地址。

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

## VLAN

---

:::danger 锁死风险
在配置 VLAN 之前，强烈建议先准备好串口控制台线缆并完成测试。配置错误很容易导致无法访问 CPU 或所连接的端口。
:::

:::tip 排查缓存的 MAC 地址
由于已学习到的 MAC 地址，某些更改可能看起来生效延迟。如果更改后流量未按预期传输，请刷新单播转发数据库：
`/interface/ethernet/switch/unicast-fdb/flush`
:::

:::info 架构最佳实践
使用多个硬件卸载的网桥是实现简单端口隔离的快捷方式，但会限制 CRS 交换芯片上的高级 VLAN 功能。对于高级配置，请为所有端口使用**单个网桥**，配置 VLAN，并使用端口隔离配置文件隔离端口组。
:::

### 基于端口的 VLAN {#port-based-vlan}

:::warning
对于 CRS3xx 系列设备，必须使用网桥 VLAN 过滤；详情请参阅[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)一节。
:::

#### 示例 1（Trunk 和 Access 端口） {#example-1-trunk-and-access-ports}

![Access Ports](/img/dcbdce357964f958.webp)

将所需端口组合到同一交换机中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

为每个 Access 端口指定交换机必须为未打标签（VLAN0）流量设置的 VLAN ID：

```ros
/interface/ethernet/switch/ingress-vlan-translation
add ports=ether6 customer-vid=0 new-customer-vid=200
add ports=ether7 customer-vid=0 new-customer-vid=300
add ports=ether8 customer-vid=0 new-customer-vid=400
```

:::warning
在 `/interface/ethernet/switch/ingress-vlan-translation` 下创建条目后，交换芯片会在指定端口的入站帧上添加 VLAN 标签。要为同一端口的出站帧移除 VLAN 标签，应针对同一 VLAN ID 创建 `/interface/ethernet/switch/egress-vlan-tag` 条目，并在其中仅指定带标签端口。如果特定 VLAN 仅在接入端口之间转发，仍应在不指定任何带标签端口的情况下创建 `/interface/ethernet/switch/egress-vlan-tag` 条目。另一种方法是在 `/interface/ethernet/switch/egress-vlan-translation` 菜单下创建额外条目，以设置未标记（VLAN0）流量。
:::

还必须指定哪些 VLAN 应以 VLAN 标签发送到 Trunk 端口。使用 tagged-ports 属性设置 Trunk 端口：

```ros
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether2 vlan-id=200
add tagged-ports=ether2 vlan-id=300
add tagged-ports=ether2 vlan-id=400
```

向 VLAN 表添加条目，以指定每个端口和每个 VLAN ID 的 VLAN 成员关系：

```ros
/interface/ethernet/switch/vlan
add ports=ether2,ether6 vlan-id=200
add ports=ether2,ether7 vlan-id=300
add ports=ether2,ether8 vlan-id=400
```

完成有效的 VLAN 配置后，即可启用未知/无效 VLAN 过滤：

```ros
/interface/ethernet/switch
set drop-if-invalid-or-src-port-not-member-of-vlan-on-ports=ether2,ether6,ether7,ether8
```

:::warning
可以同时使用内置交换芯片和 CPU 构建 Switch-Router 组合，使设备同时充当交换机和路由器。
:::

#### 示例 2（Trunk 和 Hybrid 端口） {#example-2-trunk-and-hybrid-ports}

![Hybrid Ports](/img/90b987271e134d95.webp)

将所需端口组合到同一交换机中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

为每个接入端口指定交换机必须为 untagged（VLAN0）流量设置的 VLAN ID：

```ros
/interface/ethernet/switch/ingress-vlan-translation
add ports=ether6 customer-vid=0 new-customer-vid=200
add ports=ether7 customer-vid=0 new-customer-vid=300
add ports=ether8 customer-vid=0 new-customer-vid=400
```

将端口指定为 tagged-ports 后，交换机将始终以带有相应 VLAN ID 的 tagged 数据包发出数据包。根据上图添加相应条目：

```ros
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether2,ether7,ether8 vlan-id=200
add tagged-ports=ether2,ether6,ether8 vlan-id=300
add tagged-ports=ether2,ether6,ether7 vlan-id=400
```

向 VLAN 表中添加条目，以为每个端口和每个 VLAN ID 指定 VLAN 成员关系：

```ros
/interface/ethernet/switch/vlan
add ports=ether2,ether6,ether7,ether8 vlan-id=200 learn=yes
add ports=ether2,ether6,ether7,ether8 vlan-id=300 learn=yes
add ports=ether2,ether6,ether7,ether8 vlan-id=400 learn=yes
```

在有效 VLAN 配置设置完成后，即可启用 unknown/invalid VLAN 过滤：

```ros
/interface/ethernet/switch
set drop-if-invalid-or-src-port-not-member-of-vlan-on-ports=ether2,ether6,ether7,ether8
```

### 基于协议的 VLAN {#protocol-based-vlan}

![Protocol Based VLAN](/img/279b50d6fabcdc21.webp)

将所需端口组合到同一交换机中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

为 IP 和 ARP 协议设置 VLAN：

```ros
/interface/ethernet/switch/protocol-based-vlan
add port=ether2 protocol=arp set-customer-vid-for=all new-customer-vid=0
add port=ether6 protocol=arp set-customer-vid-for=all new-customer-vid=200
add port=ether2 protocol=ip set-customer-vid-for=all new-customer-vid=0
add port=ether6 protocol=ip set-customer-vid-for=all new-customer-vid=200
```

为 IPX 协议设置 VLAN：

```ros
/interface/ethernet/switch/protocol-based-vlan
add port=ether2 protocol=ipx set-customer-vid-for=all new-customer-vid=0
add port=ether7 protocol=ipx set-customer-vid-for=all new-customer-vid=300
```

为 AppleTalk AARP 和 AppleTalk DDP 协议设置 VLAN：

```ros
/interface/ethernet/switch/protocol-based-vlan
add port=ether2 protocol=0x80F3 set-customer-vid-for=all new-customer-vid=0
add port=ether8 protocol=0x80F3 set-customer-vid-for=all new-customer-vid=400
add port=ether2 protocol=0x809B set-customer-vid-for=all new-customer-vid=0
add port=ether8 protocol=0x809B set-customer-vid-for=all new-customer-vid=400
```

### 基于 MAC 的 VLAN {#mac-based-vlan}

:::danger
在内部，基于 MAC 的 VLAN 中的所有 MAC 地址都会进行哈希处理。某些 MAC 地址可能具有相同的哈希值；如果该哈希值与已加载的 MAC 地址的哈希值匹配，则会阻止该 MAC 地址加载到交换芯片中。因此，建议将基于端口的 VLAN 与基于 MAC 的 VLAN 结合使用。这是硬件限制。
:::

![MAC Based VLAN](/img/fb1b49b2f44e71a3.webp)

将所需端口组合到同一交换机中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
```

在接入端口上启用基于 MAC 的 VLAN 转换：

```ros
/interface/ethernet/switch/port
set ether7 allow-fdb-based-vlan-translate=yes
```

在基于 MAC 的 VLAN 表中添加 MAC 到 VLAN 映射条目：

```ros
/interface/ethernet/switch/mac-based-vlan
add src-mac=A4:12:6D:77:94:43 new-customer-vid=200
add src-mac=84:37:62:DF:04:20 new-customer-vid=300
add src-mac=E7:16:34:A1:CD:18 new-customer-vid=400
```

在 ether2 端口上添加 VLAN200、VLAN300 和 VLAN400 标记，将其创建为 VLAN trunk 端口：

```ros
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether2 vlan-id=200
add tagged-ports=ether2 vlan-id=300
add tagged-ports=ether2 vlan-id=400
```

此外，在 VLAN 表中添加条目，为每个端口指定 VLAN 成员关系，并启用未知/无效 VLAN 过滤，参见下方示例：未知/无效 VLAN 过滤。当更多接口添加到网桥时，这是网络配置所必需的，因为它允许定义 VLAN 边界。

### InterVLAN 路由 {#intervlan-routing}

![VLAN Routing](/img/f659d62947a98802.webp)

InterVLAN 路由配置由两个主要部分组成：在 switch-chip 中进行 VLAN 标记，以及在 RouterOS 中进行路由。在每个 VLAN 中，将该配置与 DHCP server、Hotspot、PPP 及其他功能结合使用，即可应用于多种场景。

将所需端口组合到同一交换机中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

为所有 VLAN 在 CPU 端口上设置 VLAN 标记，使数据包在路由前带上标签：

```ros
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=switch1-cpu vlan-id=200
add tagged-ports=switch1-cpu vlan-id=300
add tagged-ports=switch1-cpu vlan-id=400
```

添加入方向 VLAN 转换规则，确保在接入端口上正确分配 VLAN ID：

```ros
/interface/ethernet/switch/ingress-vlan-translation
add ports=ether6 customer-vid=0 new-customer-vid=200
add ports=ether7 customer-vid=0 new-customer-vid=300
add ports=ether8 customer-vid=0 new-customer-vid=400
```

在网桥接口之上创建 VLAN 接口：

```ros
/interface/vlan
add name=VLAN200 interface=bridge1 vlan-id=200
add name=VLAN300 interface=bridge1 vlan-id=300
add name=VLAN400 interface=bridge1 vlan-id=400
```

:::danger
确保将 VLAN 接口创建在网桥接口之上，而不是任何物理接口之上。如果将 VLAN 接口创建在从接口上，则数据包可能无法被正确接收，从而导致路由失败。更多详细信息，请参阅 [从接口上的 VLAN 接口](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-interface-on-a-slave-interface) 手册页。
:::

在已创建的 VLAN 接口上添加 IP 地址。在此示例中，将三个 192.168.x.1 地址分别添加到 VLAN200、VLAN300 和 VLAN400 接口：

```ros
/ip/address
add address=192.168.20.1/24 interface=VLAN200
add address=192.168.30.1/24 interface=VLAN300
add address=192.168.40.1/24 interface=VLAN400
```

### 未知/无效 VLAN 过滤 {#unknowninvalid-vlan-filtering}

VLAN 成员关系在 VLAN 表中定义。添加带有 VLAN ID 和端口的条目，可使该 VLAN 流量在这些端口上有效。设置好有效的 VLAN 配置后，即可启用未知/无效 VLAN 过滤。此 VLAN 过滤配置示例适用于 InterVLAN Routing 设置。

```ros
/interface/ethernet/switch/vlan
add ports=switch1-cpu,ether6 vlan-id=200
add ports=switch1-cpu,ether7 vlan-id=300
add ports=switch1-cpu,ether8 vlan-id=400
```

- 选项 1：在特定端口上禁用无效 VLAN 转发（更常见）。

```ros
/interface/ethernet/switch
set drop-if-invalid-or-src-port-not-member-of-vlan-on-ports=ether6,ether7,ether8
```

- 选项 2：在所有端口上禁用无效 VLAN 转发。

```ros
/interface/ethernet/switch
set forward-unknown-vlan=no
```

:::danger
在单个交换芯片上使用多个网桥并启用未知/无效 VLAN 过滤，可能会导致意外行为。使用 VLAN 过滤时，应始终采用单一网桥配置。如果需要端口隔离，则应使用端口隔离功能，而不是使用多个网桥。
:::

### VLAN 隧道（Q-in-Q） {#vlan-tunneling-q-in-q}

本示例介绍一个典型的 VLAN 隧道使用场景：服务提供商设备添加另一个 VLAN 标签以进行独立转发，同时允许客户使用自己的 VLAN。

:::warning
本示例仅包含服务 VLAN 标记部分。建议在端口上额外设置 Unknown/Invalid VLAN 过滤配置。
:::

![QinQ](/img/1f0680bc5266cc50.webp)

**CRS-1**：服务提供商网络边缘的第一台交换机必须正确识别端口上来自客户 VLAN ID 的流量，并通过入方向 VLAN 转换规则分配新的服务 VLAN ID。服务提供商 VLAN 标记的 VLAN trunk 端口配置位于同一个 `egress-vlan-tag` 表中。与基本的基于端口 VLAN 配置的主要区别在于，必须将 CRS 交换芯片设置为根据服务（*外层*）VLAN ID 而不是客户（*内层*）VLAN ID 进行转发。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether9 hw=yes

/interface/ethernet/switch/ingress-vlan-translation
add customer-vid=200 new-service-vid=400 ports=ether1
add customer-vid=300 new-service-vid=500 ports=ether2

/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether9 vlan-id=400
add tagged-ports=ether9 vlan-id=500

/interface/ethernet/switch
set bridge-type=service-vid-used-as-lookup-vid
```

**CRS-2**：服务提供商网络中的第二台交换机只需让交换端口根据服务（*外层*）VLAN ID 而不是客户（*内层*）VLAN ID 进行转发。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether9 hw=yes
add bridge=bridge1 interface=ether10 hw=yes

/interface/ethernet/switch
set bridge-type=service-vid-used-as-lookup-vid
```

**CRS-3**：第三台交换机的配置与 CRS-1 类似：

- 使用网桥的交换机组中的端口。
- 入方向 VLAN 转换规则，用于在端口上定义新的服务 VLAN 分配。
- 用于服务提供商 VLAN 中继的 tagged-ports。
- CRS switch-chip 设置为在交换查找中使用服务 VLAN ID。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether10 hw=yes

/interface/ethernet/switch/ingress-vlan-translation
add customer-vid=200 new-service-vid=400 ports=ether3
add customer-vid=300 new-service-vid=500 ports=ether4

/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether10 vlan-id=400
add tagged-ports=ether10 vlan-id=500

/interface/ethernet/switch
set bridge-type=service-vid-used-as-lookup-vid
```

### CVID 堆叠 {#cvid-stacking}

可以在 CVID 堆叠设置中使用 CRS1xx/CRS2xx 系列交换机。CRS1xx/CRS2xx 系列交换机能够基于具有两个 CVID 标签（双 CVID 标签）的带标签数据包的外层标签进行 VLAN 过滤。这些交换机还能够在现有 CVID 标签之上再添加一个 CVID 标签（CVID 堆叠）。例如，在 **ether1** 接收带有 CVID 10 的带标签数据包，但要求 **ether2** 在过滤掉其他所有 VLAN 的同时，使用另一个标签 CVID 20（VLAN10 位于 VLAN20 内）发送这些数据包的设置中，必须配置以下内容：

将 **ether1** 和 **ether2** 置于同一交换组：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes
add bridge=bridge1 interface=ether2 hw=yes
```

Set the switch to filter VLANs based on the service tag (0x88a8):

```ros
/interface/ethernet/switch
set bridge-type=service-vid-used-as-lookup-vid
```

为 **ether1** 上带有 CVID 10 标签的数据包添加服务标签 SVID 20：

```ros
/interface/ethernet/switch/ingress-vlan-translation
add customer-vid=10 new-service-vid=20 ports=ether1
```

将 **ether2** 指定为 SVID 20 的 tagged/trunk 端口：

```ros
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether2 vlan-id=20
```

允许 **ether1** 和 **ether2** 转发 SVID 20：

```ros
/interface/ethernet/switch/vlan
add ports=ether1,ether2 vlan-id=20
```

在 **ether2** 上将 SVID EtherType (0x88a8) 覆盖为 CVID EtherType (0x8100)：

```ros
/interface/ethernet/switch/port
set ether2 egress-service-tpid-override=0x8100 ingress-service-tpid-override=0x8100
```

启用未知/无效 VLAN 过滤：

```ros
/interface/ethernet/switch
set drop-if-invalid-or-src-port-not-member-of-vlan-on-ports=ether1,ether2
```

:::warning
由于交换机是基于 service tag 查找 VLAN ID 的，而该 tag 已被覆盖为不同的 EtherType，因此 VLAN 过滤只针对数据包的外层标签进行；内层标签不会被检查。
:::

## Mirroring

---

![Mirroring](/img/7c1963a9e5b62ba0.webp)

Cloud Router Switch 支持三种镜像类型。基于端口的镜像可应用于任意 switch-chip 端口；基于 VLAN 的镜像适用于所有指定的 VLAN，与 switch-chip 端口无关；基于 MAC 的镜像则复制从 Unicast Forwarding Database 中配置的端口可达的特定设备所发送或接收的流量。

### 基于端口的镜像 {#port-based-mirroring}

第一种配置将 ether5 端口设置为 mirror0 分析端口，同时用于入方向和出方向镜像。镜像流量将发送到该端口。基于端口的入方向和出方向镜像从 ether6 端口启用。

```ros
/interface/ethernet/switch
set ingress-mirror0=ether5 egress-mirror0=ether5

/interface/ethernet/switch/port
set ether6 ingress-mirror-to=mirror0 egress-mirror-to=mirror0
```

### 基于 VLAN 的镜像 {#vlan-based-mirroring}

第二个示例要求端口以组为单位进行交换。镜像配置将 ether5 端口设置为 mirror0 分析端口，并指定在发生来自 VLAN 的镜像时使用 mirror0 端口。VLAN 表项仅对 ether2 和 ether7 端口之间 VLAN 300 的流量启用镜像。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether7 hw=yes

/interface/ethernet/switch
set ingress-mirror0=ether5 vlan-uses=mirror0

/interface/ethernet/switch/vlan
add ports=ether2,ether7 vlan-id=300 learn=yes ingress-mirror=yes
```

### 基于 MAC 的镜像 {#mac-based-mirroring}

第三种配置同样需要将端口作为一组进行交换。镜像配置将 ether5 端口设置为 mirror0 分析端口，并设置从 Unicast Forwarding 数据库进行镜像时使用的 mirror0 端口。Unicast Forwarding 数据库中的条目为来自 ether8 端口、源或目的 MAC 地址为 E7:16:34:A1:CD:18 的数据包启用镜像。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether8 hw=yes

/interface/ethernet/switch
set ingress-mirror0=ether5 fdb-uses=mirror0

/interface/ethernet/switch/unicast-fdb
add port=ether8 mirror=yes svl=yes mac-address=E7:16:34:A1:CD:18
```

## Trunking

---

![Trunking 3](/img/601e6a4b07f4a6d0.webp)

Cloud Router Switches 中的 Trunking 提供静态链路聚合组，并具备硬件自动故障切换和负载均衡。目前尚不支持兼容 IEEE802.3ad 和 IEEE802.1ax 的 Link Aggregation Control Protocol。最多支持 8 个 Trunk 组，每个 Trunk 组最多支持 8 个 Trunk 成员端口。

配置需要一组交换端口以及 Trunk 表中的条目：

```ros
/interface/bridge
add name=bridge1 protocol-mode=none
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes

/interface/ethernet/switch/trunk
add name=trunk1 member-ports=ether6,ether7,ether8
```

此示例还展示了另一端 RouterOS 中正确的 bonding 配置：

```ros
/interface/bonding
add name=bonding1 slaves=ether2,ether3,ether4 mode=balance-xor transmit-hash-policy=layer-2-and-3
```

:::danger
网桥 (R)STP 并不了解底层交换机的 trunking 配置，某些 trunk 端口可能会进入丢弃或阻塞状态。当 trunking 成员端口连接到其他网桥时，应禁用 (R)STP，或在 trunk 设备之间过滤所有 BPDU（例如使用 ACL 规则）。
:::

## 每端口受限 MAC 访问 {#limited-mac-access-per-port}

---

禁用 MAC 学习并配置静态 MAC 地址后，即可控制具体哪些设备能与 CRS1xx/2xx 交换机通信，以及通过它们进行通信。

配置需要一组交换端口、在这些端口上禁用 MAC 学习，以及静态 FDB 表项：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes learn=no unknown-unicast-flood=no
add bridge=bridge1 interface=ether7 hw=yes learn=no unknown-unicast-flood=no

/interface/ethernet/switch/unicast-fdb
add mac-address=4C:5E:0C:00:00:01 port=ether6 svl=yes
add mac-address=D4:CA:6D:00:00:02 port=ether7 svl=yes

/interface/ethernet/switch/acl
add action=drop src-mac-addr-state=sa-not-found src-ports=ether6,ether7 table=egress
add action=drop src-mac-addr-state=static-station-move src-ports=ether6,ether7 table=egress
```

CRS1xx/2xx 交换机还允许每个端口学习一个动态 MAC，以确保无论终端设备的 MAC 地址是什么，每个端口只连接一个终端用户设备：

```ros
/interface/ethernet/switch/port
set ether6 learn-limit=1
set ether7 learn-limit=1
```

## Isolation

---

### 端口级隔离 {#port-level-isolation}

![Port Level Isolation](/img/b0340fbe7ac5c7ee.webp)

端口级隔离常用于 Private VLAN，其中：

- 所有用户共享一个或多个上行端口，用于访问网关或路由器。
- 端口组 Isolated Ports 用于访客用户。仅通过上行端口通信。
- 端口组 Community 0 用于部门 A。组内成员之间以及通过上行端口均可通信。
- 端口组 Community X 用于部门 X。组内成员之间以及通过上行端口均可通信。

Cloud Router Switches 使用端口级隔离配置文件实现 Private VLAN：

- 上行端口 – 端口级隔离配置文件 0
- 隔离端口 – 端口级隔离配置文件 1
- Community 0 端口 - 端口级隔离配置文件 2
- Community X（X \<= 30）端口 - 端口级隔离配置文件 X

**This example requires a group of switched ports. Assume that all ports used in this example are in one switch group.**

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
add bridge=bridge1 interface=ether9 hw=yes
add bridge=bridge1 interface=ether10 hw=yes
```

端口隔离配置的第一部分是设置 Uplink 端口：将 ether2 的 port profile 设为 0：

```ros
/interface/ethernet/switch/port
set ether2 isolation-leakage-profile-override=0
```

接着在所有隔离端口上设置 isolation profile 1，并为端口隔离配置 1 添加通信端口：

```ros
/interface/ethernet/switch/port
set ether5 isolation-leakage-profile-override=1
set ether6 isolation-leakage-profile-override=1

/interface/ethernet/switch/port-isolation
add port-profile=1 ports=ether2 type=dst
```

设置 Community 2 和 Community 3 端口的配置类似：

```ros
/interface/ethernet/switch/port
set ether7 isolation-leakage-profile-override=2
set ether8 isolation-leakage-profile-override=2

/interface/ethernet/switch/port-isolation
add port-profile=2 ports=ether2,ether7,ether8 type=dst

/interface/ethernet/switch/port
set ether9 isolation-leakage-profile-override=3
set ether10 isolation-leakage-profile-override=3

/interface/ethernet/switch/port-isolation
add port-profile=3 ports=ether2,ether9,ether10 type=dst
```

### 协议级隔离 {#protocol-level-isolation}

![Protocol Level Isolation](/img/efafb0531d23c36a.webp)

CRS 交换机的协议级隔离可用于增强网络安全。例如，限制用户（ether2、ether3、ether4、ether5）之间的 DHCP 流量，只允许与受信任的 DHCP Server 端口（ether1）通信，即可防范 DHCP 欺骗攻击等安全风险。以下示例说明如何在 CRS 上配置该功能。

将所需端口组合到同一交换机中：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether5 hw=yes
```

为所有 DHCP Client 端口设置相同的 Community 端口配置。Community 端口配置编号范围为 2 到 30。

```ros
/interface/ethernet/switch/port
set ether2 isolation-leakage-profile-override=2
set ether3 isolation-leakage-profile-override=2
set ether4 isolation-leakage-profile-override=2
set ether5 isolation-leakage-profile-override=2
```

为选定的 Community（2）设置端口隔离/泄漏配置，以仅允许发往受信任的 DHCP Server 所在端口的 DHCP 流量。必须将 Registration status 和 traffic-type 属性设置为空，以便仅对 DHCP 协议应用限制。

```ros
/interface/ethernet/switch/port-isolation
add port-profile=2 protocol-type=dhcpv4 type=dst forwarding-type=bridged ports=ether1 registration-status="" traffic-type=""
```

## Quality of Service (QoS)

---

**QoS configuration schemes**

基于 MAC 的流量调度与整形：[MAC address in UFDB] -> [QoS Group] -> [Priority] -> [Queue] -> [Shaper]

基于 VLAN 的流量调度与整形：[VLAN id in VLAN table] -> [QoS Group] -> [Priority] -> [Queue] -> [Shaper]

基于协议的流量调度与整形：[Protocol in Protocol VLAN table] -> [QoS Group] -> [Priority] -> [Queue] -> [Shaper]

基于 PCP/DEI 的流量调度与整形：[Switch port PCP/DEI mapping] -> [Priority] -> [Queue] -> [Shaper]

基于 DSCP 的流量调度与整形：[QoS DSCP 映射] -> [优先级] -> [队列] -> [整形器]

### 基于 MAC 的流量调度（使用内部优先级） {#mac-based-traffic-scheduling-using-internal-priority}

在 Strict Priority 调度模式下，优先调度优先级最高的队列。队列编号表示优先级，编号最大的队列优先级最高。流量从优先级最高的队列开始发送，直到该队列为空，然后转向下一个优先级最高的队列，依此类推。如果出端口没有拥塞，数据包一经收到就会立即发送。如果高优先级流量持续涌入的端口发生拥塞，低优先级队列将长期得不到调度。

在所有 CRS 交换机上，根据内部优先级执行基于 MAC 的出站流量调度的方案如下：[MAC 地址] -> [QoS 组] -> [优先级] -> [队列]；  
对于端口 ether7 上的发送流量，host1（E7:16:34:00:00:01）和 host2（E7:16:34:00:00:02）将具有较高的优先级 1，其余主机将具有较低的优先级 0。请注意，CRS 每个端口最多有 8 个队列。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

Create a QoS group for use in UFDB:

```ros
/interface/ethernet/switch/qos-group
add name=group1 priority=1
```

Add UFDB entries to match specific MACs on ether7 and apply the QoS group1:

```ros
/interface/ethernet/switch/unicast-fdb
add mac-address=E7:16:34:00:00:01 port=ether7 qos-group=group1 svl=yes
add mac-address=E7:16:34:00:00:02 port=ether7 qos-group=group1 svl=yes
```

Configure ether7 port queues to work according to Strict Priority and QoS scheme only for the destination address:

```ros
/interface/ethernet/switch/port
set ether7 per-queue-scheduling="strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0" priority-to-queue=0:0,1:1 qos-scheme-precedence=da-based
```

### MAC-based traffic shaping using internal Priority

The scheme where MAC-based traffic shaping is done according to internal Priority would be as follows: [MAC address] -> [QoS Group] -> [Priority] -> [Queue] -> [Shaper];  
In this example, unlimited traffic will have priority 0 and limited traffic will have priority 1 with a bandwidth limit of 10Mbit. Note that CRS has a maximum of 8 queues per port.

Create a group of ports for switching:

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

Create a QoS group for use in UFDB:

```ros
/interface/ethernet/switch/qos-group
add name=group1 priority=1
```

Add a UFDB entry to match a specific MAC on ether8 and apply QoS group1:

```ros
/interface/ethernet/switch/unicast-fdb
add mac-address=E7:16:34:A1:CD:18 port=ether8 qos-group=group1 svl=yes
```

Configure ether8 port queues to work according to Strict Priority and QoS scheme only for the destination address:

```ros
/interface/ethernet/switch/port
set ether8 per-queue-scheduling="strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0" priority-to-queue=0:0,1:1 qos-scheme-precedence=da-based
```

Apply bandwidth limit for queue1 on ether8:

```ros
/interface/ethernet/switch/shaper
add port=ether8 rate=10M target=queue1
```

If the CRS switch supports Access Control Lists, this configuration is simpler:

```ros
/interface/ethernet/switch/acl/policer
add name=policer1 yellow-burst=100k yellow-rate=10M

/interface/ethernet/switch/acl
add mac-dst-address=E7:16:34:A1:CD:18 policer=policer1
```

### VLAN-based traffic scheduling + shaping using internal Priorities

The best practice is to assign lower internal QoS Priority for traffic limited by shaper to also make it less important in the Strict Priority scheduler. (Higher priority should be more important and unlimited)

In this example:  
Switch port ether6 is using a shaper to limit the traffic that comes from ether7 and ether8.  
When the link has reached its capacity, the traffic with the highest priority will be sent out first.  
VLAN10 -> QoS group0 = lowest priority  
VLAN20 -> QoS group1 = normal priority  
VLAN30 -> QoS group2 = highest priority

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

Create QoS groups for use in the VLAN table.

```ros
/interface/ethernet/switch/qos-group
add name=group0 priority=0
add name=group1 priority=1
add name=group2 priority=2
```

Add VLAN entries to apply QoS groups for certain VLANs.

```ros
/interface/ethernet/switch/vlan
add ports=ether6,ether7,ether8 qos-group=group0 vlan-id=10
add ports=ether6,ether7,ether8 qos-group=group1 vlan-id=20
add ports=ether6,ether7,ether8 qos-group=group2 vlan-id=30
```

Configure ether6, ether7, and ether8 port queues to work according to Strict Priority and QoS schemes only for VLAN-based QoS.

```ros
/interface/ethernet/switch/port
set ether6 per-queue-scheduling="strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0" priority-to-queue=0:0,1:1,2:2 qos-scheme-precedence=vlan-based
set ether7 per-queue-scheduling="strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0" priority-to-queue=0:0,1:1,2:2 qos-scheme-precedence=vlan-based
set ether8 per-queue-scheduling="strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0" priority-to-queue=0:0,1:1,2:2 qos-scheme-precedence=vlan-based
```

Apply a bandwidth limit on ether6.

```ros
/interface/ethernet/switch/shaper
add port=ether6 rate=10M
```

### PCP-based traffic scheduling

By default, CRS1xx/CRS2xx series devices will ignore the PCP/CoS/802.1p value and forward packets in a FIFO (First-In-First-Out) manner. When the device's internal queue is not full, then packets are sent in a FIFO manner, but as soon as a queue is filled, then higher-priority traffic can be sent out first. Let us consider a scenario where **ether1** and **ether2** are forwarding data to **ether3**, but when **ether3** is congested, then packets are going to be scheduled. We can configure the switch to hold the lowest priority packets until all higher priority packets are sent out. This is a very common scenario for VoIP type setups, where some traffic needs to be prioritized.

To achieve such a behavior, switch together **ether1**, **ether2,** and **ether3** ports:

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
```

Enable **Strict Policy** for each internal queue on each port:

```ros
/interface/ethernet/switch/port
set ether1,ether2,ether3 per-queue-scheduling="strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0,strict-priority:0"
```

Map each PCP value to an internal priority value, for convenience reasons, simply map PCP to an internal priority 1-to-1:

```ros
/interface/ethernet/switch/port
set ether1,ether2,ether3 pcp-based-qos-priority-mapping=0:0,1:1,2:2,3:3,4:4,5:5,6:6,7:7
```

Since the switch will empty the largest queue first and you need the highest priority to be served first, you can assign this internal priority to a queue 1-to-1:

```ros
/interface/ethernet/switch/port
set ether1,ether2,ether3 priority-to-queue=0:0,1:1,2:2,3:3,4:4,5:5,6:6,7:7
```

Finally, set each switch port to schedule packets based on the PCP value:

```ros
/interface/ethernet/switch/port
set ether1,ether2,ether3 qos-scheme-precedence=pcp-based
```

## Bandwidth Limiting

---

Both Ingress Port policer and Shaper provide bandwidth-limiting features for CRS switches.

- Ingress Port Policer sets RX limit on port:

```ros
/interface/ethernet/switch/ingress-port-policer
add port=ether5 meter-unit=bit rate=10M
```

- Shaper sets TX limit on a port.

```ros
/interface/ethernet/switch/shaper
add port=ether5 meter-unit=bit rate=10M
```

## Traffic Storm Control

---

The same Ingress Port policer also can be used for traffic storm control to prevent disruptions on Layer 2 ports caused by broadcast, multicast, or unicast traffic storms.

- Broadcast storm control example on the ether5 port with a 500 packet limit per second:

```ros
/interface/ethernet/switch/ingress-port-policer
add port=ether5 rate=500 meter-unit=packet packet-types=broadcast  
```

- Example with multiple packet types which include ARP and ND protocols and unregistered multicast traffic. Unregistered multicast is traffic that is not defined in the Multicast Forwarding Database.

```ros
/interface/ethernet/switch/ingress-port-policer
add port=ether5 rate=5k meter-unit=packet packet-types=broadcast,arp-or-nd,unregistered-multicast
```

## See also

---

- [Basic VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching)
- [Bridge Hardware Offloading](/docs/user-guides#bridge-hardware-offloading)
- [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)
- [IGMP Snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)
- [DHCP Snooping and Option 82](/docs/user-guides#dhcp-snooping-and-dhcp-option-82)
- [MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)
- [Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
