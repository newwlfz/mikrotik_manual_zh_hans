---
sidebar_key: "bridging-and-switching/swos/gpen21"
sidebar_position: 4
title: "GPEN21 系列手册"
description: "MikroTik GPEN21 智能 PoE 供电注入器和中继器的 SwOS Lite 手册：功能、端口设置、VLAN 和交换机管理。"
tags:
  - 'swos'
  - 'switchos'
source: https://manual.mikrotik.com/docs/bridging-and-switching/swos/gpen21
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "GPEN21 系列手册"
---

## 摘要 {#summary}

GPEN21 是一款智能电源注入器，可作为先进的软件控制中继器使用。它不仅可以通过 PoE 为上行链路设备供电，还可以提供一系列实用的软件功能。GPEN21 配备一个以太网端口和一个 SFP 端口，用于光纤连接。用户可以选择使用 GPEN21 为光模块供电，以便上行连接至服务提供商；也可以提供 PoE，为以太网上行连接至服务提供商供电（该上行链路使用我们的 GPeR 和/或 netPower 产品）。GPEN21 设备可牢固地安装在墙壁或通信机柜上。以太网线缆可按需直接从其底部线缆开口引出，或布入墙内。

SwOS Lite 是专为管理 MikroTik GPEN21 产品而设计的操作系统。GPEN21 仅支持 SwOS Lite 操作系统。

---

## GPEN21 系列特性 {#gpen21-series-features}

| Features | Description |
| --- | --- |
| **Forwarding** | Full non-blocking wirespeed switching<br/>Up to 2k MAC entries in the Host table ¹<br/>Forwarding Database works based only on SVL<br/>Jumbo frame support - 10222 bytes |
| **Monitoring** | SNMP<br/>Link fault detection<br/>SFP diagnostics<br/>Interface statistics |
| **VLAN** | Fully compatible with IEEE802.1Q<br/>Port-based VLAN<br/>Up to 250 VLAN entries (limited by SwOS)<br/>VLAN filtering |
| **Security** | Port Lock<br/>Broadcast Storm Control |
| **Quality of Service (QoS)** | Ingress traffic limiting<br/>Egress traffic limiting |
| **Access Control List** | Ingress ACL tables<br/>Up to 32 ACL rules (limited by SwOS)<br/>Classification based on ports, L2, L3, L4 protocol header fields<br/>ACL actions include filtering, forwarding, and modifying the protocol header fields |

¹ 主机表限制不会影响转发，因为即使达到 MAC 学习限制，数据包仍会从上游端口发送到下游端口，反之亦然。

---

## 连接设备 {#connecting-to-the-device}

打开 Web 浏览器，输入设备的 IP 地址（默认为 192.168.88.1），随后将显示登录界面。设备也可以运行 DHCP Client，请检查 DHCP Server 是否已分配了其他 IP 地址。

![Gpen21 login](/img/409dd330e4b344ae.webp)

SwOS 默认 IP 地址：**192.168.88.1**，用户名：**admin**，无密码。

[MikroTik Neighbor Discovery](/docs/system-information-and-utilities/neighbor-discovery) 可用于发现 MikroTik 交换机的 IP 地址。不支持 LLDP。

---

## 接口概览 {#interface-overview}

SwOS 接口菜单根据设备型号包含多个选项卡。SwOS 可能包含的菜单有：Link、SFP、Forwarding、Stats、Errors、Hist、VLAN、VLANs、Hosts、SNMP、ACL、System 和 Upgrade。

SwOS 配置工具中的按钮说明：

- **Append** - 在列表末尾添加新条目
- **Apply All** - 应用当前配置更改
- **Cut** - 从列表中删除条目
- **Clear** - 重置条目的属性
- **Discard Changes** - 删除未保存的配置
- **Insert** - 添加新条目到列表（置于当前条目之前）
- **Sort** - 按 VLAN-ID 排序 VLAN 表；按 MAC 地址排序主机表
- **Change Password** - 更改设备密码
- **Logout** - 从当前设备注销
- **Reboot** - 重启设备
- **Reset Configuration** - 将配置恢复为出厂默认值
- **Choose File** - 浏览升级或备份文件
- **Upgrade** - 使用所选文件升级设备固件
- **Download & Upgrade** - 自动尝试下载并升级固件，运行 Web 浏览器的 PC 应能访问互联网
- **Restore Backup** - 使用所选备份文件恢复设备
- **Save Backup** - 从设备生成并下载备份文件

:::note
每台设备都有各自的固件，无法安装到其他系列型号上！

- GPEN21 支持 SwOS Lite v2.13 及更高版本。
:::

---

## 系统 {#system}

System 选项卡执行以下功能：

- 设备通用信息
- 设备管理
- 配置重置
- 配置备份与恢复

:::note
SwOS 使用一种简单的算法来确保 TCP/IP 通信 - 它只向数据包来源的同一 IP 和 MAC 地址回复。这样设备本身就不需要默认网关。
:::

![Gpen21 system](/img/d54c34af2163e92c.webp)

| 属性 | 描述 |
| --- | --- |
| **Address Acquisition** | 指定要使用的地址获取方式：<br/><code>DHCP with fallback</code> - 交换机每秒发送 DHCP 请求，在没有 DHCP 服务器应答时，立即使用配置的 <strong>Static IP Address</strong> 值。当有服务器应答时，交换机在 1-2 秒内获得租约，并在租约时间过半时续租。如果续租无人应答，交换机将在 5 秒后回到 <strong>Static IP Address</strong> 值，并恢复每秒发送请求。<br/><code>static</code> - 地址设置为 <strong>Static IP Address</strong> 值（仅 IPv4）<br/><code>DHCP only</code> - 交换机使用 DHCPv4 客户端获取地址 |
| **Static IP Address** | 当 **Address Acquisition** 设置为 `DHCP with fallback` 或 `static` 时，设备的 IP 地址 |
| **Identity** | 设备名称（用于 Mikrotik Neighbor Discovery 协议） |
| **Allow From** | 可访问该设备的 IP 地址。默认值为 `0.0.0.0/0` - 任意地址 |
| **Allow From Ports** | 可访问该设备的端口列表 |
| **Allow From VLAN** | 可访问该服务的 VLAN ID。请确保先配置 VLAN 和 VLAN 页面 |
| **Watchdog** | 启用或禁用系统 Watchdog。发生故障时，它将复位设备的 CPU |
| **Mikrotik Discovery Protocol** | 启用或禁用 Mikrotik Neighbor Discovery 协议 |
| **Dark Mode** | 禁用或启用设备上的所有 LED |
| **MAC Address** | 设备的 MAC 地址（只读） |
| **Serial Number** | 设备的序列号（只读） |
| **Board Name** | 设备的 MikroTik 型号名称（只读） |
| **Uptime** | 设备当前运行时间（只读） |
| **PoE Out Mode** | 指定 PoE-Out 状态：<br/><code>auto-on</code> - 板卡将尝试检测是否可以向端口供电。要成功上电，备用线对上应有 3kΩ 至 26.5kΩ 范围内的电阻<br/><code>forced-on</code> - 移除检测范围。因此以太网供电将始终开启<br/><code>off</code> - 关闭该端口的所有检测和供电 |
| **PoE Out Status** | 显示端口上当前的 PoE-Out 状态（只读） |

### 密码与备份 {#password-and-backup}

![Swos system3 css326](/img/3ba4a76afdcc03bc.webp)

---

## 链接 {#link}

Link Tab 可用于配置各接口的设置并监控链路状态。

![Gpen21 link](/img/5ff6c176083c3282.webp)

| 属性 | 说明 |
| --- | --- |
| **Enabled** | 启用或禁用端口 |
| **Name** | 可编辑的端口名称 |
| **Link Status** | 当前链路状态（只读） |
| **Auto Negotiation** | 启用或禁用自动协商 |
| **Speed** | 显示协商后的速率，或允许手动更改端口速率设置（需先禁用自动协商） |
| **Full Duplex** | 显示协商后的双工模式，或允许手动更改端口双工模式（需先禁用自动协商） |
| **Hops** | 显示链路中 GPER 中继器的数量 |
| **Last Hop** | 若链路已终止，显示最后一个 GPER 中继器的编号 |
| **Length** | 若链路已终止，显示线缆长度（单位：米） |
| **Fault At** | 若线缆损坏但链路仍处于活动状态，显示到故障点的距离（单位：米） |
| **Cable Pairs** | 显示线对四个位置的及其状态：`O` - 开路；`S` - 短路；`P` - 极性反接 |

设备支持最大 10222 字节的 Jumbo frame。SwOS Lite 设备不支持手动降低 MTU 设置。

---

## SFP

SFP 选项卡可用于监控 SFP 模块的状态。

![Gpen21 sfp](/img/be292d329c1e86cf.webp)

---

## Forwarding

Forwarding 选项卡提供设备端口间的高级转发选项，以及端口锁定、带宽限制和广播风暴控制功能。

![Gpen21 forwarding](/img/cd3fc931cb10de58.webp)

| Property | Description |
| --- | --- |
| **Port Lock** | <code>Port Lock</code> - Enables or disables MAC address learning on this port. When the option is enabled, it will restrict MAC address learning and static MAC addresses should be configured. Any received frames with an unknown source MAC address will be dropped.<br/><code>Lock On First</code> - Allows learning of the source MAC address from the first received frame; this property should be used together with <code>Port Lock</code>. Learning of the first MAC address will reset every time an interface status changes. |
| **Uplink Port** | `Set As Uplink Port` - Allows changing the uplink port between PoE-in (Port1), PoE-out (Port2), or SFP interfaces. Packets received on downstream ports are forwarded only to the uplink port; only a single interface can be used as an uplink. |
| **Broadcast Storm Control** | <code>Storm Rate</code> - Limit the number of broadcast packets transmitted by an interface. The rate is measured in bits per second (bps).<br/><code>Limit Unknown Unicast</code> - Include unicast packets without an entry in the host table in <code>Storm Rate</code> limitation. |
| **Bandwidth Limit** | <code>Ingress Rate</code> - Limit traffic entering this port (bps)<br/><code>Egress Rate</code> - Limit traffic leaving this port (bps) |

:::note
可以按端口限制入方向和出方向的流量。policer 用于入方向流量，shaper 用于出方向流量。入方向 policer 通过丢包来控制接收的流量——超出所定义限制的所有流量都会被丢弃。这可能会影响终端主机上的 TCP 拥塞控制机制，实际达到的带宽可能低于所定义的值。出方向 shaper 会尝试将超出限制的数据包排队，而不是将其丢弃。最终，当输出队列满时它也会丢弃数据包；不过，它应当能更好地利用所定义的吞吐量。
:::

---

## 统计、错误和直方图 {#stats-errors-and-histogram}

这些菜单提供有关接收和发送数据包的详细信息。

![Gpen21 stats](/img/8c24a317a5b42b3a.webp)

![Gpen21 errors](/img/3d5a295488158c9c.webp)

![Gpen21 hist](/img/077b5e39de0381bb.webp)

---

## VLAN and VLANs

设备端口的 VLAN 配置。

![Gpen21 vlan](/img/d06a967fc11b4004.webp)

| Property | Description |
| --- | --- |
| **VLAN Mode** (*disabled \| optional \| strict*; Default: **optional**) | VLAN filtering mode; these options are relevant to egress ports (except for strict mode).<br/><code>disabled</code> - VLAN table is not used. The device discards packets with a VLAN tag on egress ports. If the packet has a VLAN tag and the VLAN ID matches <code>Default VLAN ID</code> on egress ports, then with <code>VLAN Receive=any</code> the device will remove the VLAN tag and forward the packet.<br/><code>optional</code> - Disabled VLAN filtering. Handle packets with VLAN tag ID that is not present in the VLAN table just like packets without VLAN tag.<br/><code>strict</code> - Enabled VLAN filtering with additional ingress filtering, which checks if the ingress port is a member of the received VLAN ID in the VLAN table. Received packets on the ingress port with a VLAN ID that does not match with the VLAN table will be dropped. Default VLAN ID must be specified for access ports since it will be used to tag ingress traffic and untag egress traffic for a certain port. |
| **VLAN Receive** (*any \| only tagged \| only untagged*; Default: **optional**) | Received traffic filtering based on VLAN tag presence.<br/><code>any</code> - allows tagged and untagged packets on a certain port<br/><code>only tagged</code> - allows only packets with a VLAN tag. The "Default VLAN ID" will not work, because it only applies for untagged traffic<br/><code>only untagged</code> - allows only packets without a VLAN tag |
| **Default VLAN ID** (*integer: 1..4095*; Default: **1**) | The device will place received untagged packets in the "Default VLAN ID" VLAN. Only has an effect on untagged traffic, and when **VLAN Receive** is set to "any" or "only untagged". It does not apply for tagged traffic. This parameter is usually used to allocate access ports with a specific VLAN. It is also used to untag egress traffic if the packet's VLAN ID matches Default VLAN ID. |
| **Force VLAN ID** (*yes \| no*; Default: **no**) | Assigns the `Default VLAN ID` value to all ingress traffic (tagged and untagged). Has effect in all VLAN Modes. If the port receives tagged traffic and `Default VLAN ID` is set to 1, then with this parameter the egress traffic will be untagged. |

设备端口的 VLAN 成员配置。

![Gpen21 vlans](/img/f6b4c2a55ea8de5f.webp)

| 属性 | 描述 |
| --- | --- |
| **VLAN ID** (*integer: 1..4094*；默认：**0**) | 要为端口分配的 VLAN ID |
| **Members** (*ports*；默认：**none**) | 允许在已定义 VLAN 上转发流量的端口组 |

### VLAN 配置示例 {#vlan-configuration-examples}

VLAN 配置示例取自 [CSS610 交换机用户手册](https://help.mikrotik.com/docs/display/SWOS/CSS610+series+Manual#CSS610seriesManual-VLANConfigurationExample)；不过，相同的原理同样适用于 GPEN21 设备。

#### Trunk 端口与 Access 端口 {#trunk-and-access-ports}

![Access ports](/img/dcbdce357964f958.webp)

1. 在 VLANs 菜单中添加 VLAN 条目，并指定端口成员关系。

![Css610 vlans](/img/dd2937f9ae0a3398.webp)

1. 在 VLAN 菜单中，为规划用作接入端口的接口（untagged）配置 Default VLAN ID，选择正确的 VLAN Receive 设置（Port2 only tagged、Port6-8 only untagged），并启用 strict VLAN filtering，以确保仅允许的 VLAN 能通过端口。

![Css610 vlan](/img/8fb78913b7a9e9ab.webp)

#### Trunk 端口与 Hybrid 端口 {#trunk-and-hybrid-ports}

![Hybrid ports](/img/90b987271e134d95.webp)

1. 在 VLANs 菜单中添加 VLAN 条目，并指定端口成员关系。

![Css610 vlans hybrid](/img/167fe7083c6b6f90.webp)

1. 在 VLAN 菜单中，为计划使用的混合端口配置 Default VLAN ID（用于未标记的 VLAN），选择正确的 VLAN Receive 设置（Port2 only tagged、Port6-8 any），并启用 strict VLAN filtering，以确保只有允许的 VLAN 才能通过端口。

![Css610 vlan hybrid](/img/2d8b9483f5a9f2de.webp)

#### 管理访问 {#management-access}

在本示例中，将在 VLAN 200 上创建设备管理访问。配置方案与“**Trunk and Access Ports**”相同，步骤 **1.、2.** 完全一致。额外的**第 3** 步需要在 System 菜单中指定管理 VLAN ID。应用配置后，设备将仅在 Port2 上响应带标签的 VLAN 200 数据包，在 Port6 上响应不带标签的数据包。DHCP Client 也将在指定的 VLAN ID 中工作。

![Css610 system vlan](/img/2a14134bc28aaf54.webp)

> **警告：** 如果 VLAN 设置配置不正确，更改管理 VLAN 可能会完全禁用对设备管理的访问。更改此设置前，请保存配置备份；如果管理访问丢失，请使用[重置并重新安装](/docs/bridging-and-switching/swos/gpen21#reset-and-reinstall)。

---

## Hosts

此表表示动态学习的 MAC 地址到端口映射条目。它可以包含两种条目：动态和静态。动态条目会自动添加——这也称为学习过程：当设备从某个端口收到数据包时，它会将数据包的源 MAC 地址以及接收该数据包的端口添加到主机表中，因此当带有某个目标 MAC 地址的数据包到达时，设备就知道应将数据包转发到哪个端口。如果主机表中不存在该目标 MAC 地址，则会将数据包转发到该组中的所有端口。动态条目大约 5 分钟后超时。

如果已存在具有相同 MAC 地址的动态条目，静态条目将取代动态条目。添加静态条目还可提供更多功能。

![Gpen21 hosts](/img/63754074b05b2fc7.webp)

**静态主机属性**

| Property | Description |
| --- | --- |
| **Ports** | 数据包应转发到的端口 |
| **MAC** | MAC 地址 |

**动态主机属性（只读）**

| Property | Description |
| --- | --- |
| **Port** | 数据包应转发到的端口 |
| **MAC** | 学习到的 MAC 地址 |

---

## SNMP

SwOS 支持 SNMP v1 和 v2c（对 GetRequest、GetNextRequest 和 GetBulkRequest 的响应），并使用 IF-MIB、SNMPv2-MIB、BRIDGE-MIB 和 MIKROTIK-MIB（仅用于健康状态、PoE-out 和 SFP 诊断）。不支持 SNMP trap，也不支持写入 SwOS 配置。

可用的 SNMP 数据：

- 系统信息
- 系统运行时间
- 端口状态
- 接口统计信息
- 主机表信息

![Swos snmp2 1](/img/f3b87569bbcad587.webp)

| 属性 | 说明 |
| --- | --- |
| **Enabled** | 启用或禁用 SNMP 服务 |
| **Community** | SNMP 团体名 |
| **Contact Info** | NMS 的联系信息 |
| **Location** | NMS 的位置信息 |

---

## ACL

访问控制列表（ACL）规则表是一种非常强大的工具，可基于 L2、L3 和 L4 协议头部字段条件，进行线速数据包过滤、转发和 VLAN 标记。每条规则包含条件部分和操作部分。

![Gpen21 acl](/img/c6424e2e468a15af.webp)

**条件部分参数**

| 属性 | 描述 |
| --- | --- |
| **From** | 数据包进入的端口 |
| **MAC Src** | 源 MAC 地址和掩码 |
| **MAC Dst** | 目的 MAC 地址和掩码 |
| **Ethertype** | 封装在以太网帧有效载荷中的协议 |
| **VLAN** | VLAN 头存在情况：`any` / `present` / `not present` |
| **VLAN ID** | VLAN 标记 ID |
| **Priority** | VLAN 标记中的优先级 |
| **IP Src** (IP/netmask:port) | 源 IPv4 地址、子网掩码和 L4 端口号 |
| **IP Dst** (IP/netmask:port) | 目的 IPv4 地址、子网掩码和 L4 端口号 |
| **Protocol** *(整数)* | IP 协议 |
| **DSCP** | IP DSCP 字段 |

**动作部分参数**

| 属性 | 说明 |
| --- | --- |
| **Drop** | 丢弃数据包 |
| **Set VLAN ID** | 若存在 VLAN 标签，则修改 VLAN 标签 ID |
| **Priority** | 若存在 VLAN 标签，则修改 VLAN 标签优先级位 |

---

## 重置并重新安装 {#reset-and-reinstall}

GPEN21 内置备份 SwOS 固件，当标准固件损坏或升级失败时，可加载该固件：

- 设备启动时按住 Reset 按钮几秒钟，将重置配置并加载备份固件。Reset 按钮位于前盖后方。
- 加载备份固件后，可使用网页浏览器连接 192.168.88.1（或 DHCP Server 分配的租用地址），并安装新的 SwOS 固件。
