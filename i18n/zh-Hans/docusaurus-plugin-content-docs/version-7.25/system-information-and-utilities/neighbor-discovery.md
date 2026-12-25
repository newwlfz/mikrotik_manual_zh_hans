---
title: "邻居发现"
description: "邻居发现协议可在二层域中检测使用 MNDP、CDP 或 LLDP 的设备，并显示已连接邻居的 IP/MAC 地址和接口。配置选项包括协议选择、发现间隔调整，以及用于 QoS 和 VLAN 共享的 LLDP TLV。"
tags:
  - 'neighbor-discovery'
  - 'lldp'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/neighbor-discovery
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "邻居发现"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

邻居发现协议可用于在二层广播域中查找兼容 MNDP（MikroTik Neighbor Discovery Protocol）、CDP（Cisco Discovery Protocol）或 LLDP（Link Layer Discovery Protocol）的设备。这些协议可用于梳理网络拓扑。

所有只读的邻居参数记录在 [`/ip/neighbor`](../cli-reference/ip/neighbor.md) 命令行参考中。

通过 LLDP 发现的邻居显示在 [`/ip/neighbor/lldp`](../cli-reference/ip/neighbor/lldp.md) 的独立只读菜单中。

与汇总所有发现协议（MNDP、CDP 和 LLDP）邻居的通用 `/ip/neighbor` 菜单不同，`/ip/neighbor/lldp` 仅显示通过 LLDP 发现的条目。

`lldpRemTable` SNMP 表仅报告通过 LLDP 发现的邻居。仅由 CDP 或 MNDP 发现的条目不会包含在 SNMP LLDP-MIB 中。

## 在 WinBox 中查看和配置发现 {#view-and-configure-discovery-in-winbox}

打开 **IP > Neighbors** 可查看已发现的设备以及发现这些设备所用的接口。选择 **LLDP** 选项卡可查看仅通过 LLDP 发现的条目。要配置发现，请在右侧面板中选择 **Discovery Settings**：

1. 在 **Interface** 中选择接口列表。该项对应 `discover-interface-list`；请选择包含应参与发现的接口的列表。
2. 选中所需的 **Protocol** 复选框，并检查 **Mode**，该选项控制发现是发送、接收还是两者兼有。选择 **OK** 保存设置。

![WinBox Discovery Settings dialog with interface list, protocol, and mode controls](/img/2c85b54d0d8cc634.webp)

截图显示的是现有配置。请为你的网络选择接口列表，而不要照搬其中的选择。

发现设置在 [`/ip/neighbor/discovery-settings`](../cli-reference/ip/neighbor/discovery-settings.md) 菜单中配置。

你可以通过[接口列表](../cli-reference/interface/list.md)更改某个接口是否参与邻居发现。如果接口包含在发现接口列表中，该接口将发送有关系统的基本信息，并处理接收到的、在二层网络中广播的发现数据包。从接口列表中移除某个接口，将同时禁用该接口上的邻居发现，并消除在该接口上发现本设备自身的可能性。

邻居发现作用于各个从接口。当主接口（例如 bonding 或 bridge）包含在发现接口列表中时，其所有从接口将自动参与邻居发现。若只允许在某些从接口上进行邻居发现，请将特定的从接口加入列表，并确保主接口未包含在列表中。

```ros
/interface/bonding
add name=bond1 slaves=ether5,ether6
/interface/list
add name=only-ether5
/interface/list/member
add interface=ether5 list=only-ether5
/ip/neighbor/discovery-settings
set discover-interface-list=only-ether5
```

现在，邻居列表会显示主接口以及实际接收到发现消息的从接口：

```ros
[admin@R2] > ip neighbor print
 # INTERFACE ADDRESS                                           MAC-ADDRESS       IDENTITY   VERSION    BOARD         
 0 ether5    192.168.88.1                                      CC:2D:E0:11:22:33 R1         6.45.4 ... CCR1036-8G-2S+
    bond1    
```

### LLDP-MED Network Policy VLAN 示例 {#lldp-med-network-policy-vlan-example}

该示例为串联 PC 的 VoIP 电话配置交换机端口。电话使用带标签的流量传输语音，并通过 LLDP-MED Network Policy TLV 分配。PC 使用不带标签的流量，由网桥端口 PVID 分配到另一个 VLAN。

在此设置中：

- **ether1** 是上游 trunk 端口，将全部 VLAN 以带标签方式传送到路由器。
- **ether2** 是电话端口。VoIP 电话直接连接，PC 则通过电话连接。
  - 语音流量使用 **VLAN 100**（带标签），通过 `lldp-med-net-policy-vlan` 通告。
  - 来自 PC 的数据流量使用 **VLAN 200**（在电话端口上不带标签），由网桥端口 `pvid` 分配。

创建网桥并添加端口：

```ros
/interface/bridge
add name=bridge1 frame-types=admit-only-vlan-tagged

/interface/bridge/port
add bridge=bridge1 interface=ether1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether2 pvid=200
```

创建网桥 VLAN 表。trunk 端口以带标签方式承载两个 VLAN。电话端口以带标签方式承载语音 VLAN。PC 的数据 VLAN 由网桥端口 `pvid` 分配，该端口会动态添加不带标签的成员关系——无需显式设置 `untagged=ether2`：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1,ether2 vlan-ids=100
add bridge=bridge1 tagged=ether1 vlan-ids=200
```

启用 LLDP-MED 并设置语音 VLAN。禁用 CDP，以免干扰 LLDP-MED：

```ros
/ip/neighbor/discovery-settings
set lldp-med=yes lldp-med-net-policy-vlan=100 protocol=lldp,mndp
```

在网桥上启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::note
LLDP-MED Network Policy TLV 仅在发现支持 LLDP-MED 的设备的接口上发送。不会在不存在支持 MED 的邻居的接口上广播。
:::

:::info
有关网桥 VLAN 配置的更多详细信息，请参阅[网桥 VLAN 过滤](../bridging-and-switching.md#bridge-vlan-filtering)。
:::

## LLDP

根据 RouterOS 配置，LLDP 消息中可以发送不同的 TLV（type-length-value）。包括：

- 机箱 ID（MAC 地址）。
- 端口 ID（接口名称）。
- 生存时间。
- 系统名称（系统标识）。
- 系统描述（平台 - MikroTik，软件版本 - RouterOS 版本，硬件名称 - RouterBoard 名称）。
- 管理地址（该端口上配置的所有 IP 地址）。
- 系统能力（已启用的系统能力，例如 bridge 或 router）。
- 端口描述（组合接口名称，如“bridge/ether1”，前提是发送接口属于某个网桥或 bond；否则为与端口 ID 相同的接口名称）。
- IEEE 802.1 端口 VLAN ID。
- IEEE 802.1 端口和协议 VLAN ID。
- IEEE 802.1 VLAN 名称。
- IEEE 802.3 MAC/PHY 配置/状态。
- IEEE 802.3 通过 MDI 供电。
- IEEE 802.3 最大帧大小。
- LLDP-MED 媒体能力（MED 能力列表）。
- LLDP-MED 网络策略（为语音流量分配的 VLAN ID）。
- LLDP-MED 通过 MDI 扩展供电。
- LLDPDU 结束。
