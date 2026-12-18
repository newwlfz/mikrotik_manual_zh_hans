---
sidebar_key: "bridging-and-switching/swos/gpen21"
sidebar_position: 4
title: "GPEN21 系列手册"
description: "MikroTik GPEN21 智能 PoE 供电注入器和中继器的 SwOS Lite 手册：功能、端口设置、VLAN 和交换机管理。"
tags:
  - 'swos'
  - 'switchos'
source: https://manual.mikrotik.com/docs/bridging-and-switching/swos/gpen21
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
sidebar_label: "GPEN21 系列手册"
---

## 摘要 {#summary}

GPEN21 是一款智能电源注入器，可作为先进的软件控制中继器使用。它不仅可以通过 PoE 为上行链路设备供电，还可以提供一系列实用的软件功能。GPEN21 配备一个以太网端口和一个 SFP 端口，用于光纤连接。用户可以选择使用 GPEN21 为光模块供电，以便上行连接至服务提供商；也可以提供 PoE，为以太网上行连接至服务提供商供电（该上行链路使用我们的 GPeR 和/或 netPower 产品）。GPEN21 设备可牢固地安装在墙壁或通信机柜上。以太网线缆可按需直接从其底部线缆开口引出，或布入墙内。

SwOS Lite 是专为管理 MikroTik GPEN21 产品而设计的操作系统。GPEN21 仅支持 SwOS Lite 操作系统。

---

## GPEN21 系列特性 {#gpen21-series-features}

| 特性 | 说明 |
| --- | --- |
| **转发** | 全非阻塞线速交换<br/>主机表中最多 2k 条 MAC 表项 ¹<br/>转发数据库仅基于 SVL 工作<br/>支持巨型帧：10222 字节 |
| **监控** | SNMP<br/>链路故障检测<br/>SFP 诊断<br/>接口统计信息 |
| **VLAN** | 完全兼容 IEEE802.1Q<br/>基于端口的 VLAN<br/>最多 250 条 VLAN 表项（受 SwOS 限制）<br/>VLAN 过滤 |
| **安全** | 端口锁定<br/>广播风暴控制 |
| **服务质量（QoS）** | 入方向流量限制<br/>出方向流量限制 |
| **访问控制列表** | 入方向 ACL 表<br/>最多 32 条 ACL 规则（受 SwOS 限制）<br/>基于端口、L2、L3、L4 协议头字段进行分类<br/>ACL 操作包括过滤、转发和修改协议头字段 |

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
SwOS 使用一种简单的算法来确保 TCP/IP 通信：它只向数据包来源的同一 IP 地址和 MAC 地址回复。这样设备本身就无需配置 Default Gateway。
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

| 属性 | 说明 |
| --- | --- |
| **Port Lock** | <code>Port Lock</code> - 启用或禁用此端口上的 MAC 地址学习。启用该选项后，将限制 MAC 地址学习，因此应配置静态 MAC 地址。任何收到的源 MAC 地址未知的帧都将被丢弃。<br/><code>Lock On First</code> - 允许从第一个接收到的帧学习源 MAC 地址；此属性应与 <code>Port Lock</code> 一起使用。每次接口状态发生变化时，第一个 MAC 地址的学习都会重置。 |
| **Uplink Port** | `Set As Uplink Port` - 允许在 PoE-in（Port1）、PoE-out（Port2）或 SFP 接口之间更改上行端口。在下游端口接收的数据包仅转发到上行端口；只能使用一个接口作为上行链路。 |
| **Broadcast Storm Control** | <code>Storm Rate</code> - 限制接口发送的广播数据包数量。速率以比特每秒（bps）为单位。<br/><code>Limit Unknown Unicast</code> - 将主机表中没有条目的单播数据包纳入 <code>Storm Rate</code> 限制。 |
| **Bandwidth Limit** | <code>Ingress Rate</code> - 限制进入此端口的流量（bps）<br/><code>Egress Rate</code> - 限制离开此端口的流量（bps） |

:::note
可以按端口限制入站/出站流量。policer 用于入站流量，shaper 用于出站流量。入站 policer 通过丢弃数据包来控制接收的流量——凡是超出设定限制的流量都会被丢弃。这可能会影响终端主机的 TCP 拥塞控制机制，实际达到的带宽可能低于设定值。出站 shaper 会尝试将超出限制的数据包排队，而不是将其丢弃。当输出队列被占满时，它最终也会丢弃数据包；不过，它应能更好地利用设定的吞吐量。
:::

---

## 统计、错误和直方图 {#stats-errors-and-histogram}

这些菜单提供有关接收和发送数据包的详细信息。

![Gpen21 stats](/img/8c24a317a5b42b3a.webp)

![Gpen21 errors](/img/3d5a295488158c9c.webp)

![Gpen21 hist](/img/077b5e39de0381bb.webp)

---

## VLAN 和 VLAN {#vlan-and-vlans}

设备端口的 VLAN 配置。

![Gpen21 vlan](/img/d06a967fc11b4004.webp)

| 属性 | 描述 |
| --- | --- |
| **VLAN Mode** (*disabled \| optional \| strict*；默认：**optional**) | VLAN 过滤模式；这些选项适用于出端口（strict 模式除外）。<br/><code>disabled</code> - 不使用 VLAN 表。设备会在出端口丢弃带有 VLAN 标签的数据包。如果数据包带有 VLAN 标签，且 VLAN ID 与出端口上的 <code>Default VLAN ID</code> 匹配，那么在 <code>VLAN Receive=any</code> 时，设备会移除 VLAN 标签并转发该数据包。<br/><code>optional</code> - 禁用 VLAN 过滤。对于带有 VLAN 标签 ID 但该 ID 不在 VLAN 表中的数据包，按无 VLAN 标签的数据包同样处理。<br/><code>strict</code> - 启用 VLAN 过滤并附加入端口过滤，该过滤会检查入端口是否是 VLAN 表中收到的 VLAN ID 的成员。入端口上收到的、VLAN ID 与 VLAN 表不匹配的数据包将被丢弃。必须为接入端口指定 Default VLAN ID，因为它将用于为特定端口的入流量打标签，并去除出流量的标签。 |
| **VLAN Receive** (*any \| only tagged \| only untagged*；默认：**optional**) | 基于是否存在 VLAN 标签对接收流量进行过滤。<br/><code>any</code> - 允许特定端口上的带标签和不带标签数据包<br/><code>only tagged</code> - 仅允许带有 VLAN 标签的数据包。“Default VLAN ID”将不起作用，因为它仅适用于不带标签的流量<br/><code>only untagged</code> - 仅允许不带 VLAN 标签的数据包 |
| **Default VLAN ID** (*integer: 1..4095*；默认：**1**) | 设备会将收到的未带标签数据包放入“Default VLAN ID”VLAN 中。仅对不带标签的流量有效，且仅在 **VLAN Receive** 设置为“any”或“only untagged”时生效。它不适用于带标签的流量。该参数通常用于为接入端口分配特定 VLAN。如果数据包的 VLAN ID 与 Default VLAN ID 匹配，该参数也用于去除出流量的 VLAN 标签。 |
| **Force VLAN ID** (*yes \| no*；默认：**no**) | 将 `Default VLAN ID` 值分配给所有入流量（带标签和不带标签）。在所有 VLAN 模式下均生效。如果端口接收到带标签流量，且 `Default VLAN ID` 设置为 1，则使用该参数后，出流量将不带标签。 |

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

> **警告：** 如果 VLAN 设置配置不正确，更改管理 VLAN 可能会完全禁用对设备管理的访问。更改此设置前，请保存配置备份；如果管理访问丢失，请使用[重置并重新安装](./gpen21.md#reset-and-reinstall)。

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
