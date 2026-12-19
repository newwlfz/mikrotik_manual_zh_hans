---
sidebar_key: "system-information-and-utilities/neighbor-discovery"
sidebar_position: 8
title: "邻居发现"
description: "邻居发现使用 MNDP、CDP 和 LLDP 在二层网络上查找 MikroTik 设备及第三方设备：涵盖邻居列表、各协议设置、接口参与方式、LLDP TLV 以及 LLDP-MED 语音 VLAN 示例。"
tags:
  - 'neighbor-discovery'
  - 'lldp'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/neighbor-discovery
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "邻居发现"
---

邻居发现协议可用于在二层广播域中查找兼容 MNDP（MikroTik Neighbor Discovery Protocol）、CDP（Cisco Discovery Protocol）或 LLDP（Link Layer Discovery Protocol）的设备。这些协议可用于梳理网络拓扑。

`/ip/neighbor` 会列出所有已发现的邻居，无论其由哪种协议通告（`discovered-by` 的值显示具体协议），并带有通用汇总字段。只读的 [`/ip/neighbor/lldp`](/docs/cli-reference/ip/neighbor/lldp) 菜单仅显示由 LLDP 发现的条目及 LLDP 专有字段，字段名称与 LLDP 标准一致。`/ip/neighbor` 的只读参数在其 [`/ip/neighbor`](/docs/cli-reference/ip/neighbor) CLI 参考中有说明：

```ros
[admin@MikroTik] > /ip/neighbor/print where identity="Router-A"
Columns: INTERFACE, ADDRESS4, ADDRESS6, MAC-ADDRESS
#  INTERFACE  ADDRESS4       ADDRESS6                   MAC-ADDRESS
0  ether2     192.168.88.24  fe80::de2c:6eff:fee7:106a  DC:2C:6E:E7:10:6B
   bridge
```

只要设备持续通告自身，邻居列表就会保留相应条目。设备每 30 秒通告一次自身存在（默认值 `discover-interval`）；当通告停止后，该条目会在老化超时后被移除。每个协议单独跟踪：当某邻居停止通过一种协议通告但仍通过另一种协议通告时，`discovered-by` 会移除静默的协议，而只要仍能通过至少一种协议收到通告，该条目就会保留。`lldpRemTable` SNMP 表包含与 `/ip/neighbor/lldp` 相同的由 LLDP 发现的条目；仅通过 CDP 或 MNDP 发现的条目不属于 SNMP LLDP-MIB。

## 在 WinBox 中查看和配置发现 {#view-and-configure-discovery-in-winbox}

打开 **IP > Neighbors** 可查看已发现的设备以及发现这些设备所用的接口。选择 **LLDP** 选项卡可查看仅通过 LLDP 发现的条目。要配置发现，请在右侧面板中选择 **Discovery Settings**：

1. 在 **Interface** 中选择接口列表。该项对应 `discover-interface-list`；请选择包含应参与发现的接口的列表。
2. 选中所需的 **Protocol** 复选框，并检查 **Mode**，该选项控制发现是发送、接收还是两者兼有。选择 **OK** 保存设置。

![WinBox Discovery Settings dialog with interface list, protocol, and mode controls](/img/2c85b54d0d8cc634.webp)

截图显示的是现有配置。请为你的网络选择接口列表，而不要照搬其中的选择。

## 选择参与发现的接口 {#choose-which-interfaces-participate}

发现设置在 [`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings) 菜单中配置：

```ros
/ip/neighbor/discovery-settings/print
```

发现功能运行在 `discover-interface-list` [接口列表](/docs/cli-reference/interface/list) 中的接口上（默认为 `static`）。列表中的接口既通告本路由器（发送发现数据包），也接受在该接口上收到的邻居。从列表中移除接口会同时禁用该接口上两个方向的发现：路由器不再在该接口上通告自身，并停止接受在该接口上收到的邻居。将列表设置为 `none` 会完全关闭发现：通告停止（在其他设备上，本路由器的条目会老化——其 `age` 值持续增长，直到条目消失），本路由器自己的邻居列表也会清空。若只想停止通告但继续查看邻居（例如在 WAN 上），请设置 `mode=rx-only`。

邻居发现在各个从接口上生效。当主接口（bonding 或 bridge）被包含在发现接口列表中时，其所有从接口会自动参与。邻居列表会同时显示主接口和收到通告的从接口（参见上方示例中的 `ether2` + `bridge` 条目）。若只允许在部分从接口上进行邻居发现，请仅在列表中包含这些从接口，并确保主接口未被包含：

```ros
/interface/bonding add name=bond1 slaves=ether5,ether6
/interface/list add name=only-ether5
/interface/list/member add interface=ether5 list=only-ether5
/ip/neighbor/discovery-settings set discover-interface-list=only-ether5
```

## LLDP-MED 网络策略 VLAN 示例 {#lldp-med-network-policy-vlan-example}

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

有关网桥 VLAN 配置的更多详情，请参阅 [Bridge VLAN Filtering](/docs/bridging-and-switching#bridge-vlan-filtering)。

## LLDP

根据 RouterOS 配置，LLDP 消息中可以发送不同的 TLV（type-length-value）。包括：

- 机箱 ID（MAC 地址）。
- 端口 ID（接口名称）。
- 生存时间。
- 系统名称（系统身份）。
- 系统描述（平台：MikroTik，软件版本：RouterOS 版本，硬件名称：RouterBoard 名称）。
- 管理地址（端口上配置的所有 IP 地址）。
- 系统能力（已启用的系统能力，例如网桥或路由器）。
- 端口描述（组合接口名称，如发送接口属于网桥或 bond 时为“bridge/ether1”，或为与 Port ID 相同的接口名称）。
- IEEE 802.1 端口 VLAN ID。
- IEEE 802.1 端口和协议 VLAN ID。
- IEEE 802.1 VLAN 名称。
- IEEE 802.3 MAC/PHY 配置/状态。
- IEEE 802.3 通过 MDI 供电。
- IEEE 802.3 最大帧大小。
- LLDP-MED 媒体能力（MED 能力列表）。
- LLDP-MED 网络策略（为语音流量分配的 VLAN ID）。
- LLDP-MED 通过 MDI 的扩展供电。
- LLDPDU 结束。

## 技术细节 {#technical-details}

- 设备每隔 `discover-interval`（默认 30s）发送一次通告；在接收端，如果超时未收到通告，则删除相应条目。CDP 和 LLDP 通告携带的 TTL 为 `(discover-interval * 4) + 1`。
- 只要启用了 IPv6，MNDP 就会在发送 IPv4 通告的同时发送 IPv6 通告。接口不需要自身拥有 IPv6 地址即可发送，因此当只有主接口拥有地址时，网桥或 bonding 从端口仍可通过 IPv6 发送通告。
- 通告从最顶层主接口（最外层的网桥或 bonding）的地址发送，优先使用链路本地地址，其次是全局地址，最后是未指定地址 `::`。IPv6-Address TLV 仅携带该主接口的有效单播地址；如果该主接口没有此类地址，则不携带任何地址。IP-in-IP（IPIP）隧道不通过 IPv6 发送 MNDP。
- 通告内容和可选 TLV 由 [`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings) 参数控制，包括 PoE TLV（`lldp-poe-power`、`lldp-poe-in-power`）和 DCBX（`lldp-dcbx`）。
- `dying-gasp` 在正常重启、关机或升级前发送 TTL=0 的发现数据包，以便邻居立即删除对应条目。
- `add-dns-entries` 根据身份为发现的邻居创建动态 DNS 条目。详情请参阅 [DNS](/docs/network-management/dns)。每个身份和记录类型仅创建一条条目。当多个邻居通告相同身份时，保留第一条条目，后续添加操作将被跳过并记录到 `discover,debug` 主题中：

  ```text
  discover,debug neighbour:<identity>@<mac> DNS add <name>@<address> failed: entry already exists
  ```

  为每台设备设置唯一身份，使其拥有各自的 DNS 条目。

有关所有参数和只读值，请参阅 [`/ip/neighbor`](/docs/cli-reference/ip/neighbor)、[`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings) 和 [`/ip/neighbor/lldp`](/docs/cli-reference/ip/neighbor/lldp) CLI 参考页面。
