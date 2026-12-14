---
title: "MACVLAN"
description: 'MACVLAN allows creating multiple virtual network interfaces with unique MAC addresses on a physical interface, enabling efficient IP address management and distinct PPPoE connections. It operates at the MAC level without VLAN tagging but has limitations like restricted packet reception and requires careful configuration for bridging scenarios.'
tags:
  - 'macvlan'
  - 'arp'
source: https://manual.mikrotik.com/docs/7.25/bridging-and-switching/macvlan
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T14:31:44.398Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MACVLAN 可用于创建多个虚拟网络接口，每个接口都拥有各自唯一的媒体访问控制（MAC）地址，并依附于物理网络接口。该技术用于满足特定的网络需求，例如获取多个 IP 地址，或从单个物理以太网接口建立不同的 PPPoE 客户端连接，同时使用不同的 MAC 地址。与依赖带有 VLAN 标识的以太网帧的传统 [VLAN](/docs/bridging-and-switching/vlan)（虚拟局域网）接口不同，MACVLAN 在 MAC 地址层面工作，因此是特定网络场景下通用且高效的解决方案。

:::info
MACVLAN 接口只能接收广播数据包、发往其自身 MAC 地址的数据包以及有限数量的组播地址。如果物理接口配置了 VLAN，则 MACVLAN 接口无法接收来自该 VLAN 的数据包。

对于涉及 VLAN 的网桥和更复杂的二层解决方案，应改用专用交换机。
:::

## 基本配置示例 {#basic-configuration-example}

设想这样一个场景：ether1 接口连接到你的 ISP，而你的路由器需要租用两个 IP 地址，每个地址都有不同的 MAC 地址。传统上，这需要使用两个物理以太网接口和一台额外的交换机。不过，更高效的解决方案是创建一个虚拟 MACVLAN 接口。

创建 MACVLAN 接口时，选择所需的以太网接口。如果未手动指定，将自动分配 MAC 地址：

```ros
/interface/macvlan
add interface=ether1 name=macvlan1

/interface/macvlan/print
Flags: R - RUNNING
Columns: NAME, MTU, INTERFACE, MAC-ADDRESS, MODE
#   NAME       MTU  INTERFACE  MAC-ADDRESS        MODE  
0 R macvlan1  1500  ether1     76:81:BF:68:69:83  bridge
```

现在，可以在 ether1 和 macvlan1 接口上创建 DHCP Client：

```ros
/ip/dhcp-client
add interface=ether1
add interface=macvlan1
```

## 属性参考 {#property-reference}

**子菜单：** `/interface/macvlan`

MACVLAN 接口的配置设置。

| 属性 | 描述 |
| :-- | :-- |
| **arp**（*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*；默认：**enabled**） | ARP（Address Resolution Protocol）设置<ul><li><span className="ros-icon-success"><code>disabled</code></span>：接口不会使用 ARP</li><li><span className="ros-icon-success"><code>enabled</code></span>：接口将使用 ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span>：路由器在接口上执行代理 ARP，并向同一接口发送应答</li><li><span className="ros-icon-success"><code>proxy-arp</code></span>：路由器在接口上执行代理 ARP，并向其他接口发送应答</li><li><span className="ros-icon-success"><code>reply-only</code></span>：接口仅应答来自匹配 IP 地址/MAC 地址组合的请求，这些组合作为静态条目输入到 IP/ARP 表中。不会自动在 IP/ARP 表中存储动态条目。因此，为使通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout**（*auto \| integer*；默认：**auto**） | 设置在没有从 IP 收到数据包后，ARP 记录在 ARP 表中保留的时长。值 `auto` 等于 `/ip/settings/` 中 `arp-timeout` 的值，默认为 30s。 |
| **arp-accept**（*yes \| no*；默认：**no**） | 定义接受来自尚未存在于 ARP 表中的设备所发送的免费 ARP（GARP）帧的行为：<ul><li><span className="ros-icon-success"><code>no</code></span>：不会在 ARP 表中创建新条目</li><li><span className="ros-icon-success"><code>yes</code></span>：会在 ARP 表中创建新条目</li></ul> 该设置从 RouterOS 7.25.1 版本起可用。 |
| **comment**（*string*；默认：） | 接口的简短描述。 |
| **disabled**（*yes \| no*；默认：**no**） | 更改接口是否被禁用。 |
| **interface**（*name*；默认：） | MACVLAN 将在其上运行的底层接口的名称。可以在任何具有 MAC 地址的接口上创建 MACVLAN 接口。 <br/><br/><strong>警告：</strong><ul><li>不支持在 MACVLAN 接口之上添加 VLAN 接口。</li><li>不支持在已加入网桥或已绑定的接口上添加 MACVLAN。</li></ul> |
| **loop-protect**（*on \| off \| default*；默认：**default**） | 启用或禁用接口上的 Loop Protect，**default** 的作用等同于关闭。 |
| **loop-protect-disable-time**（*time interval \| 0*；默认：**5m**） | 设置检测到环路时，所选接口被禁用的时长。**0** 表示永久。 |
| **loop-protect-send-interval**（*time interval*；默认：**5s**） | 设置所选接口上发送 Loop Protect 数据包的频率。 |
| **mac-address**（*MAC*；默认：） | 接口的静态 MAC 地址。未指定时，将分配随机生成的 MAC 地址。 |
| **mode**（*private \| bridge*；默认：**bridge**） | 设置 MACVLAN 接口模式： <br/><ul><li><span className="ros-icon-success"><code>private</code></span>：不允许同一父<strong>接口</strong>上的 MACVLAN 实例之间通信。</li><li><span className="ros-icon-success"><code>bridge</code></span>：允许同一父<strong>接口</strong>上的 MACVLAN 实例之间通信。</li></ul> |
| **mtu**（*integer*；默认：**1500**） | 设置第 3 层最大传输单元。对于 MACVLAN 接口，其值不能高于父**接口**。 |
| **name**（*string*；默认：） | 接口名称。 |
