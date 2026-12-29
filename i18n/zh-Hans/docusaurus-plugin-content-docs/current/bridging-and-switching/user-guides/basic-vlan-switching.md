---
sidebar_key: "bridging-and-switching/user-guides/basic-vlan-switching"
sidebar_position: 1
title: "基础 VLAN 交换"
description: "本页概述 MikroTik RouterOS 上的基本 VLAN 交换配置，涵盖搭载 Marvell Prestera 和 RTL8367/CRS 系列交换芯片的设备设置，包括硬件卸载的 VLAN 过滤和端口配置示例。"
tags:
  - 'vlan'
  - 'switch-chip'
  - 'bridging'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/basic-vlan-switching
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "基础 VLAN 交换"
---

许多 MikroTik 设备内置交换芯片，当配置使用该交换芯片支持的方法时，它会在硬件中以线速交换 VLAN。不同型号所支持的方法不同。本指南针对每种设备类型，演示如何配置基本设置：一个 Trunk 端口、两个 Access 端口，以及从 Trunk 端口对设备进行管理访问，并采用在该硬件上性能最佳的配置。

![A router on the trunk port ether1 of the switch with VLAN 20, 30 and 99, and two devices on the access ports ether2 (VLAN 20) and ether3 (VLAN 30)](/img/13be983760d55ff0.webp)

在所有示例中，**ether1** 是 Trunk 端口，VLAN 20、VLAN 30 和管理 VLAN 99 均带标签；**ether2** 是 VLAN 20 的 Access 端口，**ether3** 是 VLAN 30 的 Access 端口；设备在 VLAN 99 中具有管理地址 192.168.99.1。

执行完示例中的最后一条命令后，设备仅通过 trunk 端口在 VLAN 99 中接受管理连接。

:::warning
你可能会失去对设备的访问权限。确保 trunk 端口上的路由器已配置 VLAN 99，或通过串口连接。进行更改时使用[安全模式](../../getting-started/configuration-management.md#work-safely-with-safe-mode)。
:::

## 使用 Marvell Prestera 交换机以及 RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531、EN7523 和 QCA8386 交换芯片的 MikroTik 设备 {#mikrotik-devices-with-marvell-prestera-switch-and-rtl8367-88e6393x-88e6191x-88e6190-mt7621-mt7531-en7523-and-qca8386-switch-chips}

```ros
/interface/bridge
add name=bridge1 frame-types=admit-only-vlan-tagged
/interface/bridge/port
add bridge=bridge1 interface=ether1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether2 pvid=20 \
    frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether3 pvid=30 \
    frame-types=admit-only-untagged-and-priority-tagged
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 vlan-ids=20
add bridge=bridge1 tagged=ether1 vlan-ids=30
add bridge=bridge1 tagged=ether1,bridge1 vlan-ids=99
/interface/vlan
add interface=bridge1 vlan-id=99 name=MGMT
/ip/address
add address=192.168.99.1/24 interface=MGMT
/interface/bridge
set bridge1 vlan-filtering=yes
```

Access 端口不需要静态 VLAN 表项：RouterOS 会通过动态表项将每个 Access 端口添加为其 `pvid` VLAN 的未标记端口（注释为 `added by pvid`）。Trunk 端口和网桥仅允许带标签的帧通过，因此来自 Trunk 端口的未标记流量无法到达设备。

更详细的示例见 [网桥 VLAN 过滤](../../bridging-and-switching.md#bridge-vlan-filtering) 和 [网桥 VLAN 表](./bridge-vlan-table.md) 指南。

:::info
RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531、EN7523 和 QCA8386 交换芯片支持硬件卸载的 VLAN 过滤。
:::

:::warning
`frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 的网桥端口，会自动作为其 `pvid` VLAN 的未标记端口添加。
:::

## CRS1xx/CRS2xx series switches

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
/interface/ethernet/switch/ingress-vlan-translation
add ports=ether2 customer-vid=0 new-customer-vid=20
add ports=ether3 customer-vid=0 new-customer-vid=30
/interface/ethernet/switch/egress-vlan-tag
add tagged-ports=ether1 vlan-id=20
add tagged-ports=ether1 vlan-id=30
add tagged-ports=ether1,switch1-cpu vlan-id=99
/interface/ethernet/switch/vlan
add ports=ether1,ether2 vlan-id=20
add ports=ether1,ether3 vlan-id=30
add ports=ether1,switch1-cpu vlan-id=99
/interface/vlan
add interface=bridge1 vlan-id=99 name=MGMT
/ip/address
add address=192.168.99.1/24 interface=MGMT
/interface/ethernet/switch
set \
    drop-if-invalid-or-src-port-not-member-of-vlan-on-ports=ether1,ether2,ether3
```

更详细的示例请参阅 [CRS1xx/2xx 系列交换机示例的 VLAN 部分](./crs1xx-2xx-series-switches-examples.md#vlan)。

## 其他带有内置交换芯片的设备 {#other-devices-with-a-built-in-switch-chip}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
/interface/ethernet/switch/vlan
add ports=ether1,ether2 switch=switch1 vlan-id=20
add ports=ether1,ether3 switch=switch1 vlan-id=30
add ports=ether1,switch1-cpu switch=switch1 vlan-id=99
/interface/vlan
add interface=bridge1 vlan-id=99 name=MGMT
/ip/address
add address=192.168.99.1/24 interface=MGMT
/interface/ethernet/switch/port
set ether1 vlan-mode=secure vlan-header=add-if-missing
set ether2 vlan-mode=secure vlan-header=always-strip default-vlan-id=20
set ether3 vlan-mode=secure vlan-header=always-strip default-vlan-id=30
set switch1-cpu vlan-header=leave-as-is vlan-mode=secure
```

更详细的示例请参阅 [Switch Chip Features 配置示例](../switch-chip-features.md#setup-examples)。

:::info 适用性与范围
本配置适用于 RouterBOARD 系列设备（RB4xx、RB9xx、RB2011、RB3011、hAP、hEX、cAP 等）。

并非所有带有交换芯片的设备都支持硬件 VLAN 交换。支持 `VLAN table` 的设备可以使用内置交换芯片。可通过 `/interface/ethernet/switch/print` 或在[兼容性表](../switch-chip-features.md)中检查芯片的能力。
:::

:::warning 硬件限制与配置规则

- **多个交换芯片：** 在具有多个交换芯片的设备上（例如 RB2011、RB3011 和 RB1100），VLAN 流量仅在*同一*芯片的端口之间进行硬件交换。当网桥的端口位于不同芯片上时，VLAN 不会在硬件中过滤。要绕过此限制，可以在芯片之间连接物理电缆，或使用网桥 VLAN 过滤（这会禁用硬件卸载）。
- **QCA8337 和 Atheros8327 芯片：** 在 `vlan-mode=secure` 下，这些芯片会忽略 `vlan-header`，因此该示例在它们上可用，且可以省略 `vlan-header`。交换芯片使用 `default-vlan-id` 属性（仅在接入端口和混合端口上设置）将未标记的入向流量分配到 VLAN。
- **RSTP 冲突：** 默认情况下，网桥接口使用 `protocol-mode=rstp`。在某些设备上，这会禁用硬件卸载。有关支持的功能，请参阅 [网桥硬件卸载](../../bridging-and-switching.md#bridge-hardware-offloading) 部分。
:::

## 没有内置交换芯片的其他设备 {#other-devices-without-a-built-in-switch-chip}

没有交换芯片时，由 CPU 过滤 VLAN。有多种配置方式，但请使用 bridge VLAN filtering：

```ros
/interface/bridge
add name=bridge1 frame-types=admit-only-vlan-tagged
/interface/bridge/port
add bridge=bridge1 interface=ether1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether2 pvid=20 \
    frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether3 pvid=30 \
    frame-types=admit-only-untagged-and-priority-tagged
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 vlan-ids=20
add bridge=bridge1 tagged=ether1 vlan-ids=30
add bridge=bridge1 tagged=ether1,bridge1 vlan-ids=99
/interface/vlan
add interface=bridge1 vlan-id=99 name=MGMT
/ip/address
add address=192.168.99.1/24 interface=MGMT
/interface/bridge
set bridge1 vlan-filtering=yes
```

采用此配置后，**ether2** 上的设备可通过 trunk 端口在 VLAN 20 中访问路由器，**ether3** 上的设备在 VLAN 30 中访问路由器，而路由器则在 VLAN 99 中访问管理地址 192.168.99.1。即使地址属于同一子网，**ether2** 和 **ether3** 上的设备也无法在二层互相访问。

更详细的示例请参阅[网桥 VLAN 过滤](../../bridging-and-switching.md#bridge-vlan-filtering)。
