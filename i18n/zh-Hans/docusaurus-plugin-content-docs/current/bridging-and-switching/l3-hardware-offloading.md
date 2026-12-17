---
sidebar_key: "bridging-and-switching/l3-hardware-offloading"
sidebar_position: 2
title: "L3 Hardware Offloading"
description: 'L3 Hardware Offloading enables routing at wire speed by offloading CPU-intensive tasks to the switch chip. This page details how to configure L3HW for entire switches, individual ports, and global settings like IPv6 support and FastTrack offloading, with warnings about potential impacts on existing connections.'
tags:
  - 'l3hw'
  - 'switching'
source: https://manual.mikrotik.com/docs/bridging-and-switching/l3-hardware-offloading
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**三层硬件卸载**（**L3HW**，也称为 IP 交换或硬件路由）可将部分路由器功能卸载到交换芯片上。这样在路由数据包时可达到线速，而仅靠 CPU 根本无法实现。

## 交换机配置 {#switch-configuration}

要启用三层硬件卸载，请为交换机设置 `l3-hw-offloading=yes`：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

### 交换机端口配置 {#switch-port-configuration}

Layer 3 Hardware Offloading 可按每个物理交换机端口进行配置。例如：

```ros
/interface/ethernet/switch/port/set sfp-sfpplus1 l3-hw-offloading=yes
```

请注意，交换机和端口的 l3hw 设置并不相同：

- 对交换机设置 `l3-hw-offloading``=no` 会完全禁用卸载——所有数据包都将由 CPU 路由。
- 但是，对交换机端口设置 `l3-hw-offloading``=no` 只会禁用该特定端口的入/出硬件路由。此外，该端口仍可参与 Fasttrack 连接卸载。

要启用完全硬件路由，请在所有交换机端口上启用 l3hw：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
/interface/ethernet/switch/port/set [find] l3-hw-offloading=yes
```

如需让所有数据包先经过 CPU，并仅卸载 Fasttrack 连接，请在所有端口上禁用 l3hw，但在交换芯片本身上保持启用：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
/interface/ethernet/switch/port/set [find] l3-hw-offloading=no
```

:::info
**当入口端口和出口端口均设置为 `l3-hw-offloading=yes` 时，数据包由硬件路由。**

如果入口端口和出口端口均设置为 `l3-hw-offloading=no`，数据包将经过 CPU/防火墙，同时仅卸载 Fasttrack 连接。

可以仅在出口端口上设置 `l3-hw-offloading=no`，使数据包经过 CPU/防火墙。但是，仅在入口端口上设置 `l3-hw-offloading=no` 可能导致不可预测的行为，例如，数据包仍可能由硬件路由并完全绕过 CPU/防火墙。
:::

下一个示例在除上游端口（sfp-sfpplus16）之外的所有端口上启用硬件路由。进出 sfp-sfpplus16 的数据包将进入 CPU，因此会接受防火墙/NAT 处理。

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
/interface/ethernet/switch/port/set [find] l3-hw-offloading=yes
/interface/ethernet/switch/port/set sfp-sfpplus16 l3-hw-offloading=no
```

:::warning
现有连接可能不受 `l3-hw-offloading` 设置更改的影响。
:::

### L3HW Settings

Settings 菜单 [`/interface/ethernet/switch/l3hw-settings`](/docs/cli-reference/interface/ethernet/switch/l3hw-settings) 可用于根据部署需要调整 L3HW 的行为。

`fasttrack-hw` 设置用于控制是否将 FastTrack 连接写入交换机芯片。当 `fasttrack-hw=no` 时，连接会保留“F”标记，并仍由软件进行 FastTrack 处理，因此它们仍会绕过防火墙，但不再占用硬件连接表和 NAT 表，从而将这部分内存留给[交换机规则](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl)。只读的 `hw-supports-fasttrack` 显示交换机芯片是否支持该功能。

### 接口列表 {#interface-lists}

无法直接使用接口列表控制 `l3-hw-offloading`，因为接口列表可能包含虚拟接口（例如 VLAN），而 `l3-hw-offloading` 设置只能应用于物理交换机端口。要禁用端口上单个 VLAN 接口的硬件路由，请在 `/interface/vlan` 菜单中使用针对每个 VLAN 的 `l3-hw-offloading` 设置（请参阅 [按 VLAN 卸载](/docs/bridging-and-switching/l3-hardware-offloading#per-vlan-offloading)）。

不过，接口列表也可用作端口选择器。以下示例演示如何在 LAN 端口（属于“LAN”接口列表的端口）上启用硬件路由，并在 WAN 端口上禁用该功能：

```ros
:foreach i in=[/interface/list/member/find where list=LAN] do={
    /interface/ethernet/switch/port/set [/interface/list/member/get $i interface] l3-hw-offloading=yes
}

:foreach i in=[/interface/list/member/find where list=WAN] do={
    /interface/ethernet/switch/port/set [/interface/list/member/get $i interface] l3-hw-offloading=no
}
```

请注意，由于接口列表并不直接用于硬件路由控制，**修改接口列表也不会自动反映到 l3hw 更改中**。例如，将交换机端口添加到“LAN”接口列表并不会自动在其上启用 `l3-hw-offloading`。用户必须重新运行上述脚本才能应用更改。

### MTU

硬件最多支持 8 个 MTU 配置文件，这意味着用户最多可为接口设置 8 个不同的 MTU 值：默认的 1500 加七个自定义值。

:::tip
建议在更改接口的 MTU/L2MTU 值时禁用 `l3-hw-offloading`。
:::

**MTU 更改示例**

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=no
/interface/set sfp-sfpplus1 mtu=9000 l2mtu=9022
/interface/set sfp-sfpplus2 mtu=9000 l2mtu=9022
/interface/set sfp-sfpplus3 mtu=10000 l2mtu=10022
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

### 二层依赖 {#layer-2-dependency}

三层硬件处理建立在二层硬件处理之上。因此，L3HW 卸载要求底层接口启用 L2HW 卸载。后者默认启用，但存在一些例外。例如，配备 Marvell Prestera 交换机的 MikroTik 设备仅支持一个硬件网桥。如果存在多个网桥，其他网桥由 CPU 处理，而不由 L3HW 处理。

另一个例子是 ACL 规则。如果规则将流量重定向到 CPU 进行软件处理，则不会触发硬件路由（L3HW）：

#### 在特定端口上禁用硬件处理的 ACL 规则 {#acl-rule-to-disable-hardware-processing-on-a-specific-port}

```ros
/interface/ethernet/switch/rule/add switch=switch1 ports=ether1 redirect-to-cpu=yes
```

:::tip
建议在 L2 配置期间关闭 L3HW 卸载。
:::

为确保三层在软件和硬件两侧均与二层保持同步，建议在配置二层功能时禁用 L3HW。该建议适用于以下配置：

- 添加/删除/启用/禁用网桥。
- 向网桥添加交换机端口/从网桥移除交换机端口。
- 绑定交换机端口 / 移除绑定。
- 更改 VLAN 设置。
- 更改交换机端口上的 MTU/L2MTU。
- 更改以太网（MAC）地址。

简而言之，在 `/interface/bridge/` 和 `/interface/vlan/` 下进行更改时，请禁用 `l3-hw-offloading`：

#### 二层配置模板 {#layer-2-configuration-template}

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=no

/interface/bridge
# put bridge configuration changes here

/interface/vlan
# define/change VLAN interfaces
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

### MAC telnet

在 **98DX8xxx**、**98DX4xxx,** 或 **98DX325x** 交换芯片上启用 L3HW 卸载时，MAC telnet 存在限制。来自 MAC Telnet 的数据包会被丢弃，无法到达 CPU，因此将无法访问设备。

如果需要在结合 L3HW 的情况下使用 MAC telnet，可以创建特定的 ACL 规则，强制将这些数据包发送到 CPU。

例如，如果需要在 sfp-sfpplus1 和 sfp-sfpplus2 上使用 MAC telnet 访问，则需要添加此 ACL 规则。通过 `ports` 设置还可以选择更多接口。

```ros
/interface/ethernet/switch/rule
add dst-port=20561 ports=sfp-sfpplus1,sfp-sfpplus2 protocol=udp redirect-to-cpu=yes switch=switch1
```

### Inter-VLAN Routing

由于 L3HW 依赖 L2HW，而 VLAN 处理正是由 L2HW 完成的，因此 VLAN 间*硬件*路由通常需要底层有一个硬件网桥。即使某个 VLAN 只有一个 tagged 端口成员，该端口也必须是网桥成员，并且必须将 VLAN 接口分配给网桥。

搭载 Marvell 98DX7xxx 系列交换芯片的设备是例外——它们还支持在直接创建于以太网交换端口上的 VLAN 接口之间进行硬件路由，无需网桥：

`/interface/vlan/add interface=ether2 name=vlan20 vlan-id=20`

在其他所有 L3HW 设备上，不要将 VLAN 接口直接分配给交换端口——这样的接口不会被卸载，其流量由 CPU 路由。请改为将 VLAN 接口分配给网桥。这样，VLAN 配置会被卸载到硬件，并且在启用 L3HW 的情况下，流量将受 VLAN 间硬件路由处理。

#### VLAN 配置示例 {#vlan-configuration-example}

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=no
/interface/bridge/port/add bridge=bridge interface=ether2
/interface/bridge/vlan/add bridge=bridge tagged=bridge,ether2 vlan-ids=20
/interface/vlan/add interface=bridge name=vlan20 vlan-id=20
/ip/address/add address=192.0.2.1/24 interface=vlan20
/interface/bridge/set bridge vlan-filtering=yes
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

:::info
要进行 VLAN 间路由，网桥接口必须是每个可路由的 `/interface/bridge/vlan/` 条目的 tagged 成员。
:::

### Per-VLAN offloading

可以通过 `/interface/vlan` 菜单中的 `l3-hw-offloading=yes|no` 设置为单个 VLAN 接口配置 L3HW 卸载。这样可以更精细地控制哪些 VLAN（及其相关路由）卸载到交换芯片，哪些由 CPU 处理。无需再在交换机端口上禁用 L3HW 来禁用特定 VLAN 的 L3HW 路由。

仅当满足以下所有条件时，VLAN 接口才会被卸载（收到 H 标志）：

- VLAN 接口的 `l3-hw-offloading=yes`。
- VLAN 接口创建在启用了硬件卸载和 vlan-filtering 的网桥上，或者在 98DX7xxx 交换机上直接创建在以太网交换机端口上。
- 所有涉及的交换机端口都设置了 l3-hw-offloading=yes：在网桥场景下指该 VLAN 的所有成员端口；对于直接创建在交换机端口上的 VLAN 接口，则指其父端口。

对于 VLAN 间路由，入站和出站 VLAN 都必须进行硬件卸载，否则数据包会被发送到 CPU。

:::info
如果交换机端口承载多个 VLAN，且这些 VLAN 的 L3HW 设置不同，请保留该端口的 `l3-hw-offloading=yes`。
:::

### L3HW MAC 地址范围限制（仅限 DX2000/DX3000 系列） {#l3hw-mac-address-range-limitation-dx2000dx3000-series-only}

Marvell Prestera DX2000 和 DX3000 交换芯片存在一项硬件限制：每个接口只能配置 MAC 地址的最后一个（最低有效）字节。其余五个（最高有效）字节为全局配置，因此所有接口（交换端口、网桥、VLAN）必须保持一致。换言之，MAC 地址必须采用“**XX:XX:XX:XX:XX:??**”格式，其中：

- “**XX:XX:XX:XX:XX**” 部分对所有接口都通用。
- “**??**” 是可变部分。

**该要求仅适用于三层（路由）。** 二层（桥接）不使用交换机的以太网地址。此外，该要求不适用于网桥端口，因为它们使用网桥的 MAC 地址。

前五个八位组必须相同的要求适用于：

- 启用硬件路由（`l3-hw-offloading=yes`）的独立交换机端口（非网桥成员）。
- 网桥本身。
- VLAN 接口（默认使用网桥的 MAC 地址的接口）。

## 路由配置 {#route-configuration}

---

### 禁用硬件卸载 {#suppressing-hw-offload}

默认情况下，所有路由都是硬件候选路由。要进一步精细调整需要卸载哪些流量，每条路由都提供了一个选项，用于禁用或启用 **`suppress-hw-offload`**。

例如，如果已知大部分流量流向服务器所在网络，就可以仅对该特定目标启用卸载：

```ros
/ip/route/set [find where static && dst-address!="192.168.3.0/24"] suppress-hw-offload=yes
```

现在只有通往 192.168.3.0/24 的路由带有 H-flag，表示它是唯一可被选中进行硬件卸载的路由：

```ros
[admin@MikroTik] > /ip/route/print where static
Flags: A - ACTIVE; s - STATIC, y - COPY; H - HW-OFFLOADED
Columns: DST-ADDRESS, GATEWAY, DISTANCE
#     DST-ADDRESS       GATEWAY         D
0 As  0.0.0.0/0         172.16.2.1      1
1 As  10.0.0.0/8        10.155.121.254  1
2 AsH 192.168.3.0/24    172.16.2.1      1
```

:::danger
H-flag 并不表示该路由实际上已经硬件卸载；它只表示该路由可被选中进行硬件卸载。
:::

### 路由过滤器 {#routing-filters}

对于 OSPF 和 BGP 等动态路由协议，可以使用[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)来抑制硬件卸载。例如，要在所有 OSPF 实例路由上抑制硬件卸载，请使用“**`suppress-hw-offload yes`**”属性：

```ros
/routing/ospf/instance
set [find name=instance1] in-filter-chain=ospf-input
/routing/filter/rule
add chain="ospf-input" rule="set suppress-hw-offload yes; accept"
```

### 卸载 Fasttrack 连接 {#offloading-fasttrack-connections}

防火墙过滤规则为 Fasttrack 提供了 **`hw-offload`** 选项，可用于微调连接卸载。由于 Fasttrack 连接的硬件内存非常有限，因此可以选择卸载哪些类型的连接，从而获得接近线速的流量。以下示例仅卸载 TCP 连接，而 UDP 数据包通过 CPU 路由，不占用硬件内存：

```ros
/ip/firewall/filter
add action=fasttrack-connection chain=forward connection-state=established,related hw-offload=yes protocol=tcp
add action=fasttrack-connection chain=forward connection-state=established,related hw-offload=no
add action=accept chain=forward connection-state=established,related
```

### 无状态硬件防火墙 {#stateless-hardware-firewall}

连接跟踪和有状态防火墙只能由 CPU 执行，而硬件可通过 [switch rules (ACL)](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl) 执行无状态防火墙。下一个示例在硬件层面阻止从 ether1 访问 MySQL 服务器，并将来自 ether2 和 ether3 的数据包重定向到 CPU/防火墙：

```ros
/interface/ethernet/switch/rule
add switch=switch1 dst-address=10.0.1.2/32 dst-port=3306 ports=ether1 new-dst-ports=""
add switch=switch1 dst-address=10.0.1.2/32 dst-port=3306 ports=ether2,ether3 redirect-to-cpu=yes
```

### Switch Rules (ACL) 与 Fasttrack HW Offloading 对比 {#switch-rules-acl-vs-fasttrack-hw-offloading}

某些防火墙规则既可通过 [switch rules (ACL)](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl) 实现，也可通过 CPU [Firewall Filter](/docs/firewall-and-quality-of-service/firewall/filter) + Fasttrack HW Offloading 实现。两种方案都能提供接近线速的性能。那么应选择哪一种？

首先，[并非所有设备都支持 Fasttrack 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support)，而如果没有硬件卸载，Firewall Filter 就只能使用软件路由，其速度远低于硬件路由。其次，即使可以使用 Fasttrack 硬件卸载，也有一条经验法则：

:::tip
只要有可能，就始终使用 Switch Rules (ACL)。
:::

Switch 规则与 Fasttrack 连接共享硬件内存。但是，每条 Fasttrack 连接都会分配硬件资源，而单条 ACL 规则可以匹配多条连接。例如，如果有一个访客 WiFi 网络连接在 sfp-sfpplus1 VLAN 10 上，而您不希望它访问内部网络，只需创建一条 ACL 规则：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=sfp-sfpplus1 vlan-id=10 dst-address=10.0.0.0/8 new-dst-ports=""
```

匹配的数据包将在硬件层面被丢弃。这比让*所有*访客数据包都送到 CPU 由 Firewall 过滤要好得多。

当然，ACL 规则无法匹配所有内容。例如，ACL 规则无法过滤连接状态：接受已建立的连接，丢弃其他连接。这正是 Fasttrack HW Offloading 发挥作用的地方——默认将数据包重定向到 CPU 进行防火墙过滤，然后卸载已建立的 Fasttrack 连接。但是，为整个交换机或端口禁用 `l3-hw-offloading` 并非唯一选择。

:::info
如需缩小发往 CPU 的流量范围，请使用 `redirect-to-cpu=yes` 定义 ACL 规则，而不是在交换机端口上设置 `l3-hw-offloading=no`。
:::

### Hardware-Offloaded VRF

[98DX8xxx、98DX4xxx、98DX325x、98CX8410](/docs/bridging-and-switching/l3-hardware-offloading#ccr2xxx-crs3xx-crs5xx-switch-98dx8xxx-and-98dx4xxx-series) 和 [98DX7xxx](/docs/bridging-and-switching/l3-hardware-offloading#crs8xx-switch-98dx7xxx-series) 交换芯片支持硬件卸载的 VRF。[98DX3xxx 和 98DX2xxx](/docs/bridging-and-switching/l3-hardware-offloading#crs3xx-switch-98dx3xxx-and-98dx2xxx-series) 系列不支持。

如果路由位于 VRF 中，且出接口支持 L3HW，则交换芯片会路由该数据包。可以将任何支持 L3HW 的接口（Ethernet、bonding、网桥、VLAN）与 VRF 关联。务必将主接口与 VRF 关联，而不要关联标记为 `S`（从属）标志的接口，例如网桥或 bonding 端口。Fasttrack 和 NAT 卸载仅限于 `main` 路由表。运行 [switch-marvell package](/docs/getting-started/installation-and-upgrade/packages#extra-packages) 的交换机支持 VXLAN-VRF 卸载；在其他交换芯片上，除非设备支持矩阵明确列出 VXLAN-VRF 支持，否则请将 VXLAN 底层网络保留在 `main` 中。

VRF 在 `/ip/vrf` 下配置。详情请参阅 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf) 手册。

98DX8208、98DX8212、98DX8332、98DX3257、98DX3255 最多支持 512 个 VRF 表。其他所有受支持的交换芯片最多支持 1024 个 VRF 表。

#### 通过 ACL 分配 VRF {#vrf-assignment-via-acl}

L3HW 支持使用 ACL 交换机规则为入口流量分配 VRF。`/interface/ethernet/switch/rule` 中的 `new-vrf` 选项可将匹配的数据包定向到指定的 VRF 表。

在不支持 VRF 的交换机（98DX3xxx 和 98DX2xxx 系列）上，将 `new-vrf` 设置为 `main` 以外的任何值都会导致 `redirect-to-cpu=yes`。

有关 ACL 规则的更多详细信息，请参阅[交换机规则（ACL）](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl)。

## 配置示例 {#configuration-examples}

---

### 上游端口位于防火墙/NAT 之后的 VLAN 间路由 {#inter-vlan-routing-with-upstream-port-behind-firewallnat}

本示例演示如何在保持上游端口上的防火墙和 NAT 正常运行的同时，获得接近线速的 VLAN 间路由性能。此外，发往上游端口的 Fasttrack 连接也会被卸载到硬件，使流量速度提升至接近线速。VLAN 间流量完全由硬件路由，不会进入 CPU/防火墙，因此也不会占用 Fasttrack 连接的硬件内存。

以下配置使用 **CRS317-1G-16S+** 型号：

- sfp1-sfp4 - 网桥端口，VLAN ID 20，不带标签。
- sfp5-sfp8 - 网桥端口，VLAN ID 30，不带标签。
- sfp16 - 上游端口。
- ether1 - 管理端口。

为便于访问，请设置接口列表：

### 接口列表 {#interface-lists-1}

```ros
/interface/list
add name=LAN
add name=WAN
add name=MGMT 

/interface/list/member
add interface=sfp-sfpplus1 list=LAN
add interface=sfp-sfpplus2 list=LAN
add interface=sfp-sfpplus3 list=LAN
add interface=sfp-sfpplus4 list=LAN
add interface=sfp-sfpplus5 list=LAN
add interface=sfp-sfpplus6 list=LAN
add interface=sfp-sfpplus7 list=LAN
add interface=sfp-sfpplus8 list=LAN
add interface=sfp-sfpplus16 list=WAN
add interface=ether1 list=MGMT 
```

### 网桥设置 {#bridge-setup}

```ros
/interface/bridge
add name=bridge vlan-filtering=yes

/interface/bridge/port
add bridge=bridge interface=sfp-sfpplus1 pvid=20
add bridge=bridge interface=sfp-sfpplus2 pvid=20
add bridge=bridge interface=sfp-sfpplus3 pvid=20
add bridge=bridge interface=sfp-sfpplus4 pvid=20
add bridge=bridge interface=sfp-sfpplus5 pvid=30
add bridge=bridge interface=sfp-sfpplus6 pvid=30
add bridge=bridge interface=sfp-sfpplus7 pvid=30
add bridge=bridge interface=sfp-sfpplus8 pvid=30

/interface/bridge/vlan
add bridge=bridge tagged=bridge untagged=sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4 vlan-ids=20
add bridge=bridge tagged=bridge untagged=sfp-sfpplus5,sfp-sfpplus6,sfp-sfpplus7,sfp-sfpplus8 vlan-ids=30
```

路由功能需要专用的 VLAN 接口。若仅进行标准 L2 VLAN 桥接（不涉及 VLAN 间路由），可省略下一步。

#### 用于路由的 VLAN 接口配置 {#vlan-interface-setup-for-routing}

```ros
/interface/vlan
add interface=bridge name=vlan20 vlan-id=20
add interface=bridge name=vlan30 vlan-id=30

/ip/address
add address=192.168.20.17/24 interface=vlan20 network=192.168.20.0
add address=192.168.30.17/24 interface=vlan30 network=192.168.30.0
```

配置管理端口和上行端口、基本防火墙、NAT，并启用 Fasttrack 连接的硬件卸载：

#### 防火墙配置 {#firewall-setup}

```ros
/ip/address
add address=192.168.88.1/24 interface=ether1
add address=10.0.0.17/24 interface=sfp-sfpplus16

/ip/route
add gateway=10.0.0.1

/ip/firewall/filter
add action=fasttrack-connection chain=forward connection-state=established,related hw-offload=yes
add action=accept chain=forward connection-state=established,related

/ip/firewall/nat
add action=masquerade chain=srcnat out-interface-list=WAN
```

此时，所有路由仍由 CPU 执行。在交换芯片上启用硬件路由：

#### Enable Layer 3 Hardware Offloading

```ros
# Enable full hardware routing on LAN ports
:foreach i in=[/interface/list/member/find where list=LAN] do={ 
    /interface/ethernet/switch/port/set [/interface/list/member/get $i interface] l3-hw-offloading=yes 
} 

# Disable full hardware routing on WAN or Management ports
:foreach i in=[/interface/list/member/find where list=WAN or list=MGMT] do={ 
    /interface/ethernet/switch/port/set [/interface/list/member/get $i interface] l3-hw-offloading=no 
}

# Activate Layer 3 Hardware Offloading on the switch chip
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

Results:

- 在同一 VLAN 内（例如 sfp1-sfp4），流量由硬件在二层转发 *（L2HW）*。
- VLAN 间流量（例如 sfp1-sfp5）由硬件在三层路由 *（L3HW）*。
- 进出 WAN 端口的流量先由 CPU/防火墙处理。随后，Fasttrack 连接卸载到硬件 *（硬件加速的 L4 有状态防火墙）*。NAT 对由 CPU 和硬件处理的数据包均生效。
- 发往管理端口的流量受防火墙保护。

## 典型错误配置 {#typical-misconfiguration}

---
以下是配置三层硬件卸载时常见的用户错误。

### 交换机端口或 bond 上的 VLAN 接口 {#vlan-interface-on-a-switch-port-or-bond}

```ros
/interface/vlan
add name=vlan10 vlan-id=10 interface=sfp-sfpplus1
add name=vlan20 vlan-id=20 interface=bond1
```

Due to Layer 2 dependency, on most devices only VLAN interfaces created on a hardware-offloaded, vlan-filtering bridge are capable of L3HW offloading. On 98DX7xxx switches, a VLAN interface created directly on an Ethernet switch port is also offloaded (see [Inter-VLAN Routing](/docs/bridging-and-switching/l3-hardware-offloading#inter-vlan-routing)). The correct configuration is:

```ros
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=bond1 frame-types=admit-only-vlan-tagged
 
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=bridge1,bond1 vlan-ids=20
 
/interface/vlan
add name=vlan10 vlan-id=10 interface=bridge1
add name=vlan20 vlan-id=20 interface=bridge1
```

:::info
On devices that do not support offloading VLAN interfaces created directly on Ethernet or bonding interfaces (see [Inter-VLAN Routing](/docs/bridging-and-switching/l3-hardware-offloading#inter-vlan-routing)), such interfaces are not offloaded and their traffic is routed by the CPU.
:::

### Not adding the bridge interface to /interface/bridge/vlan/

For Inter-VLAN routing, the bridge interface itself needs to be added to the tagged members of the given VLANs. In the next example, Inter-VLAN routing works between VLAN 10 and 11, but packets are NOT routed to VLAN 20.

```ros
/interface/bridge/vlan
add bridge=bridge1 vlan-ids=10 tagged=bridge1,sfp-sfpplus1
add bridge=bridge1 vlan-ids=11 tagged=bridge1 untagged=sfp-sfpplus2,sfp-sfpplus3 
add bridge=bridge1 vlan-ids=20 tagged=sfp-sfpplus1 untagged=sfp-sfpplus4,sfp-sfpplus5
```

The above example does not always mean an error. Sometimes, you may want the device to act as a simple L2 switch in some/all VLANs. Just make sure you set such behavior on purpose, not due to a mistake.

### Creating multiple bridges

The devices support only one hardware bridge. If there are multiple bridges created, only one gets hardware offloading. While for L2 that means software forwarding for other bridges, in the case of L3HW, multiple bridges may lead to undefined behavior.

:::tip
Instead of creating multiple bridges, create one and segregate L2 networks with VLAN filtering.
:::

### Using ports that do not belong to the switch

Some devices have two switch chips or the management port directly connected to the CPU. For example, **CRS312-4C+8XG** has an **ether9** port connected to a separate switch chip. Trying to add this port to a bridge or involve it in the L3HW setup leads to unexpected results. Leave the management port for management!

```ros
[admin@crs312] /interface/ethernet/switch> print
Columns: NAME, TYPE, L3-HW-OFFLOADING
# NAME     TYPE              L3-HW-OFFLOADING
0 switch1  Marvell-98DX8212  yes            
1 switch2  Atheros-8227      no   
           
[admin@crs312] /interface/ethernet/switch> port print
Columns: NAME, SWITCH, L3-HW-OFFLOADING, STORM-RATE
 # NAME         SWITCH   L3-HW-OFFLOADING  STORM-RATE
 0 ether9       switch2                             
 1 ether1       switch1  yes                      100
 2 ether2       switch1  yes                      100
 3 ether3       switch1  yes                      100
 4 ether4       switch1  yes                      100
 5 ether5       switch1  yes                      100
 6 ether6       switch1  yes                      100
 7 ether7       switch1  yes                      100
 8 ether8       switch1  yes                      100
 9 combo1       switch1  yes                      100
10 combo2       switch1  yes                      100
11 combo3       switch1  yes                      100
12 combo4       switch1  yes                      100
13 switch1-cpu  switch1                           100
14 switch2-cpu  switch2
```

### Relying on Fasttrack HW Offloading too much

Since Fasttrack HW Offloading offers near-the-wire-speed performance at zero configuration overhead, users are tempted to use it as the default solution. However, the number of HW Fasttrack connections is very limited, leaving the other traffic for the CPU. Try using the hardware routing as much as possible, reduce the CPU traffic to the minimum via switch ACL rules, and then fine-tune which Fasttrack connections to offload with firewall filter rules.

### Trying to offload slow-path connections

Using certain configurations (e.g. enabling bridge "**use-ip-firewall**" setting, creating bridge nat/filter rules) or running specific features like sniffer or torch can disable RouterOS [FastPath](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path), which will affect the ability to properly FastTrack and HW offload connections. If HW offloaded Fasttrack is required, make sure that there are no settings that disable the FastPath and verify that connections are getting the "H" flag or use the L3HW [monitor](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/l3hw-settings/monitor) command to see the number of HW offloaded connections.

## L3HW Feature Support

- **HW** - The feature is supported and offloaded to the hardware.
- **CPU** - The feature is supported but performed by software (CPU).
- **N/A** - The feature is not available together with L3HW. Layer 3 hardware offloading must be completely disabled (**switch** `l3-hw-offloading=no`) to make this feature work.
- **FW** - The feature requires `l3-hw-offloading=no` for a given **switch port**. On the **switch** level, `l3-hw-offloading=yes`.

| Feature | Support | Comments | Release |
| :-- | :-- | :-- | :-- |
| IPv4 Unicast Routing | **HW** |  | 7.1 |
| IPv6 Unicast Routing | **HW** | <br/><code>/interface/ethernet/switch/l3hw-settings/set ipv6-hw=yes</code><br/> | 7.6 |
| IPv4 Multicast Routing | **CPU** |  |  |
| IPv6 Multicast Routing | **CPU** |  |  |
| ECMP | **HW** | Multipath routing. L3HW uses the switch chip's own ECMP hash mask, which includes L4 ports for TCP/UDP; the configured hash policy is ignored for hardware-forwarded ECMP. FastTrack-offloaded connections follow the kernel FIB lookup and may select a different nexthop. [FastPath](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path) applies the `l4` policy to IPv4 and IPv6 traffic and does not read inner headers, so the `l3-inner` policy does not provide per-flow distribution for FastPath-cached traffic. An ECMP group is offloaded only when every path in it can be offloaded: if any nexthop is reached via a switch port with `l3-hw-offloading=no`, the whole group is routed by the CPU, so that hardware and software hashing cannot split the same flow differently. | 7.1 |
| Blackholes | **HW** | <br/><code>/ip/route/add dst-address=10.0.99.0/24 blackhole</code><br/> | 7.1 |
| `gateway=<interface_name>` | **CPU/HW** | <br/><code>/ip/route/add dst-address=10.0.0.0/24 gateway=ether1</code><br/><br/> This works only for directly connected networks. Since HW does not know how to send ARP requests, CPU sends an ARP request and waits for a reply to find out the DST MAC address on the first received packet of the connection that matches a DST IP address. After DST MAC is determined, HW entry is added and all further packets will be processed by the switch chip. | 7.1 |
| Bridge | **HW** | Routing from/to [hardware-offloaded bridge](/docs/bridging-and-switching#bridge-hardware-offloading) interface. | 7.1 |
| VLAN | **HW** | Routing between VLAN interfaces that are created on hardware-offloaded bridge interface with <a href="/docs/bridging-and-switching#bridge-vlan-filtering">vlan-filtering</a>. <br/><br/>On <a href="#crs8xx-switch-98dx7xxx-series">98DX7xxx</a> switches, also between VLAN interfaces created directly on Ethernet switch ports. <br/><br/><code>/interface/vlan</code><br/> | 7.1 |
| Bonding | **HW** | Routing between bonding interfaces. <br/><br/><code>/interface/bonding</code><br/><br/> Only <code>802.3ad</code> and <code>balance-xor</code> bonding modes are hardware offloaded. | 7.1 |
| IPv4 Firewall | **FW** | Users must choose either HW-accelerated routing or firewall. Firewall rules get processed by the CPU. ***Fasttrack*** connections get offloaded to HW. | 7.1 |
| IPv4 NAT | **FW** | NAT rules applied to the offloaded ***Fasttrack*** connections get processed by HW too. | 7.1 |
| MLAG | **N/A** |  |  |
| VRF | **HW** | [Hardware-offloaded VRF](/docs/bridging-and-switching/l3-hardware-offloading#hardware-offloaded-vrf). |  |
| VRRP | **HW** | Only a VRRP instance in the master state is offloaded. Not supported on 98DX3236, 98DX224S, 98DX226S and 98DX2528 switches. |  |
| Traffic-Flow | **N/A** | L3HW offloaded traffic is not reported through [Traffic Flow](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow). |  |
| VXLAN | **HW** | Support for hardware-offloaded <a href="/docs/bridging-and-switching/vxlan">VXLAN</a> data plane, encapsulation and decapsulation, including static one-to-one untagged VLAN-to-VNI mappings and tagged VLAN-aware mappings within a VLAN-filtering bridge. <br/><strong>Underlay (routing encapsulated VXLAN packets):</strong><br/> 1. VTEPs are not supported over ECMP <br/> 2. VTEPs are not supported over bond, bridge, VLAN interfaces (only stand-alone routed Ethernet interfaces are supported) <br/> 3. VTEPs are not supported over multicast <br/> 4. VXLAN-VRF offload is supported on switches that run the <a href="/docs/getting-started/installation-and-upgrade/packages#extra-packages">switch-marvell package</a>. On other switch chips, keep VTEPs in <code>main</code> unless the device support matrix explicitly lists VXLAN-VRF support <br/> 5. VTEPs are not supported with IPv6 <br/><strong>Overlay (forwarding between Ethernet and VXLAN):</strong><br/> 1. Tagged VLAN-aware mappings are supported <br/> 2. Routing between different VXLAN VNIs is not supported <br/> 3. VTEPs are isolated, and there is no mechanism to control "horizon" between them. <br/> 4. Bridged VXLAN interfaces do not support IGMP snooping. When snooping is enabled, MDB entries on VXLAN are not offloaded, and multicast traffic gets restricted between Ethernet and VXLAN. <br/> 5. Bridged VXLAN interfaces are not supported by MLAG. <br/><br/><code>/interface/vxlan</code><br/> |  |
| MTU | **HW** | The hardware supports up to 8 MTU profiles. | 7.1 |
| QinQ Routing | **CPU** | Stacked routable VLAN interfaces will lose L3HW offloading, while routable VLAN interfaces created directly on the bridge interface can still use HW offloading. |  |
| IPv4 routes with IPv6 nexthops or vice versa | **N/A** |  |  |

:::warning
Mixing hardware-forwarded and FastTrack/CPU-forwarded packets of the same flow can select different ECMP nexthops, causing asymmetric routing and connection resets.
:::

## L3HW Device Support

Only the devices listed in the table below support L3 HW Offloading.

### CRS3xx: Switch 98DX3xxx and 98DX2xxx Series

The devices below are based on Marvell 98DX224S, 98DX226S, 98DX2528, or 98DX3236 switch chip models. The 98DX3255 and 98DX3257 models are exceptions, which have a feature set of the 98DX8xxx rather than the 98DX3xxx series.

:::warning
These devices are missing several features that other switch models support:

- Fasttrack and NAT connection offloading
- per-VLAN packet and byte counters
- VXLAN offloading
- VRRP offloading
- hardware-offloaded VRF

:::

| Switch Chip | Models | IPv4 Route Prefixes <sup>1</sup> | IPv6 Route Prefixes <sup>2</sup> | Nexthops | ECMP paths per prefix <sup>3</sup> |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **98DX3236** | CRS305-1G-4S+IN <br/> CRS326-24G-2S+ (RM/IN) <br/> CRS328-24P-4S+RM <br/> CRS328-4C-20S-4S+RM | 13312 | 3328 | 4K | 8 |
| **98DX226S** | CRS305-1G-4S+OUT (FiberBox Plus) <br/> CRS310-1G-5S-4S+ (netFiber 9/IN) <br/> CRS310-8G+2S+IN <br/> CRS318-16P-2S+OUT (netPower 16P) <br/> CRS320-8P-8B-4S+RM <br/> CRS418-8P-8G-2S+RM <br/> CRS418-8P-8G-2S+5axQ2axQ-RM | 13312 | 3328 | 4K | 8 |
| **98DX224S** | CRS318-1Fi-15Fr-2S-OUT (netPower 15FR) | 13312 | 3328 | 4K | 8 |
| **98DX2528** | CRS304-4XG-IN | 13312 | 3328 | 4K | 8 |

---

<sup>1</sup> Since the total number of routes that can be offloaded is limited, prefixes with higher netmask are preferred to be forwarded by hardware (e.g., /32, /30, /29, etc.). Any other prefixes that do not fit in the HW table will be processed by the CPU. Directly connected hosts are offloaded as /32 (IPv4) or /128 (IPv6) route prefixes. The number of hosts is also limited by max-neighbor-entries in [IP Settings](/docs/bridging-and-switching/docs/cli-reference/ip/settings) / [IPv6 Settings](/docs/bridging-and-switching/docs/cli-reference/ipv6/settings).  
<sup>2</sup> IPv4 and IPv6 routing tables share the same hardware memory.  
<sup>3</sup> If a route has more paths than the hardware ECMP limit (X), only the first X paths get offloaded.

#### Partial offloading

In the case of **98DX3xxx**, **98DX2xxx** switch chip series, it is quite simple: one RouterOS route entry (/ip/route/) reflects into one HW IPv4 route prefix entry. Connected hosts (/32 routes) also occupy the same table. As long as the total number of routes ("/ip/route/print count-only") + connected host count ("/ip/arp/print count-only where status=reachable or status=stale"), does not exceed **13312 (13k)**, everything gets offloaded. Exceeding the number, routes with *shorter* prefixes stay on the CPU.

### CCR2xxx, CRS3xx, CRS5xx: Switch 98DX8xxx and 98DX4xxx Series

The devices below are based on **Marvell 98DX8xxx**, **98DX4xxx** switch chips, or **98DX325x** model.

<WideTable>

| Switch Chip | Models | IPv4 Routes <sup>1</sup> | IPv4 Hosts <sup>5</sup> | IPv6 Routes <sup>1</sup> | IPv6 Hosts <sup>5</sup> | Nexthops | IPv4 Fasttrack connections <sup>2, 3, 4</sup> | IPv4 NAT entries <sup>2, 4</sup> | IPv4 Fasttrack/NAT, VXLAN offloading Per-VLAN packet/byte counters |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **98DX8208** | CRS309-1G-8S+IN | up to 36K | up to 16K | up to 6K | up to 12K | 8K | 4.5K | 3.9K | + |
| **98DX8212** | CRS312-4C+8XG-RM | up to 36K | up to 16K | up to 6K | up to 12K | 8K | 2.25K | 2.25K | + |
| **98DX8216** | CRS317-1G-16S+RM | up to 240K | up to 64K | up to 40K | up to 48K | 8K | 4.5K | 4K | + |
| **98DX8332** | CRS326-24S+2Q+RM <br/> CRS326-4C+20G+2Q+RM | up to 36K | up to 16K | up to 6K | up to 12K | 8K | 2.25K | 2.25K | + |
| **98DX3257** <sup>6</sup> | CRS354-48G-4S+2Q+RM <br/> CRS354-48P-4S+2Q+RM | up to 36K | up to 16K | up to 6K | up to 12K | 8K | 2.25K | 2.25K | + |
| **98DX4310** | CRS504-4XQ (IN/OUT) <br/> CRS510-8XS-2XQ-IN <br/> RDS2216-2XG-4S+4XS-2XQ | up to 120K | up to 64K | up to 20K | up to 48K | 8K | 4.5K | 4K | + |
| **98CX8410** | CRS520-4XS-16XQ-RM | up to 240K | up to 64K | up to 40K | up to 48K | 8K | 4.5K | 4K | + |
| **98DX3255** <sup>6</sup> | CCR2116-12G-4S+ | up to 36K | up to 16K | up to 6K | up to 12K | 8K | 2.25K | 2.25K | + |
| **98DX8525** | CCR2216-1G-12XS-2XQ <br/> CRS518-16XS-2XQ-RM | up to 120K | up to 64K | up to 20K | up to 48K | 8K | 4.5K | 4K | + |

</WideTable>

<sup>1</sup> Depends on the complexity of the routing table. Whole-byte IP prefixes (/8, /16, /24, etc.) occupy less HW space than others (e.g., /22). When the Routing HW table gets full, only routes with longer subnet prefixes are offloaded (/30, /29, /28, etc.) while the CPU processes the shorter prefixes. Users can fine-tune what routes to offload via routing filters (for dynamic routes) or suppressing hardware offload per switch port, static route or VLAN. IPv4 and IPv6 routing tables share the same hardware memory.  
<sup>2</sup> When the HW limit of Fasttrack or NAT entries is reached, other connections will fall back to the CPU. MikroTik's smart connection offload algorithm ensures that the connections with the most traffic are offloaded to the hardware.  
<sup>3</sup> Fasttrack connections share the same HW memory with ACL rules. Depending on the complexity, one ACL rule may occupy the memory of 3-6 Fasttrack connections.  
<sup>4</sup> If a Fasttrack connection requires Network Address Translation, a hardware NAT entry is created. The hardware supports both SRCNAT and DSTNAT.  
<sup>5</sup> DX4000/DX8000 switch chips store directly connected hosts, IPv4 /32, and IPv6 /128 route entries in the FDB table rather than the routing table. The HW memory is shared between regular FDB L2 entries (MAC), IPv4, and IPv6 addresses. The number of hosts is also limited by max-neighbor-entries in [IP Settings](/docs/bridging-and-switching/docs/cli-reference/ip/settings) / [IPv6 Settings](/docs/bridging-and-switching/docs/cli-reference/ipv6/settings).  
<sup>6</sup> The switch chip has a feature set of the DX8000 series.

#### Partial offloading

The **98DX8xxx**, **98DX4xxx** have entirely different routing tables. Instead of prefixes, we have to offload route indexes. The entire IPv4 address range (same for IPv6) must be indexed, i.e., 0.0.0.0 - 255.255.255.255. Adding new route entries causes an index rebuild, increasing hardware memory by 0-5 entries depending on the complexity of the routing table. That's why no exact numbers are given. For example, some routing tables containing 240K entries can be fully offloaded to CRS317 HW, while others with 160K entries barely fit. And you will never know until you try.

When indexing the entire IP address range (0.0.0.0 - 255.255.255.255), you can offload as many routes as needed, as long as you also have a default route (0.0.0.0/0) using the same next-hop.

For example, on a CCR2216 router around 950k routes with a /30 prefix are created, all using the same next-hop along with a default route. As a result, all routes were offloaded, while the lpm-usage remained minimal.

```routeros
[admin@MikroTik] > /interface/ethernet/switch/l3hw-settings/advanced/monitor 
        ipv4-routes-total: 942338
           ipv4-routes-hw: 942326
          ipv4-routes-cpu:     11
  ipv4-shortest-hw-prefix:      0
               ipv4-hosts:      1
         route-queue-size:      0
         route-queue-rate:      0
       route-process-rate:      0
              nexthop-cap:   8192
            nexthop-usage:     85
    vxlan-mtu-packet-drop:      0
     fasttrack-ipv4-conns:      0
     fasttrack-queue-size:      0
     fasttrack-queue-rate:      0
   fasttrack-process-rate:      0
   fasttrack-hw-min-speed:      0
   fasttrack-hw-offloaded:      0
    fasttrack-hw-unloaded:      0
                  lpm-cap:  27200
                lpm-usage:     11
             lpm-bank-cap:   1360
           lpm-bank-usage:      1
                                0
                                0
                                0
                                1
                                0
                                0
                                0
                                4
                                0
                                0
                                0
                                5
                                0
                                0
                                0
                                0
                                0
                                0
                                0
                  pbr-cap:   8192
                pbr-usage:      0
             pbr-lpm-bank:      2
                nat-usage:      0
```

However, if there are "gaps" in the address range, such as not using a default route or having multiple next-hops, this consumes HW table. When the routing HW table gets full, only routes with longer subnet prefixes are offloaded (/30, /29, /28, etc.) while the CPU processes the shorter prefixes. Here is what happens when the default route gets disabled or different next-hops are used: only 37k routes with a /30 prefix fit in the HW table. This is the worst-case scenario for the CCR2216.

```routeros
[admin@MikroTik] > /interface/ethernet/switch/l3hw-settings/advanced/monitor 
        ipv4-routes-total: 942337
           ipv4-routes-hw:  37729
          ipv4-routes-cpu: 904608
  ipv4-shortest-hw-prefix:     30
               ipv4-hosts:      1
         route-queue-size:      0
         route-queue-rate:      0
       route-process-rate:      0
              nexthop-cap:   8192
            nexthop-usage:     85
    vxlan-mtu-packet-drop:      0
     fasttrack-ipv4-conns:      0
     fasttrack-queue-size:      0
     fasttrack-queue-rate:      0
   fasttrack-process-rate:      0
   fasttrack-hw-min-speed:      0
   fasttrack-hw-offloaded:      0
    fasttrack-hw-unloaded:      0
                  lpm-cap:  27200
                lpm-usage:  22392
             lpm-bank-cap:   1360
           lpm-bank-usage:   1022
                             1033
                             1027
                             1028
                             1221
                             1033
                             1040
                              678
                             1358
                             1245
                             1254
                             1242
                             1246
                             1249
                             1273
                             1260
                             1101
                             1024
                             1031
                             1027
                  pbr-cap:   8192
                pbr-usage:      0
             pbr-lpm-bank:      2
                nat-usage:      0
```

In many cases, the default behavior "offloading only routes with longer subnet prefixes" is not optimal, especially if the ratio of CPU-handled routes to HW-offloaded routes is too high. When this happens, the chances of a packet being hardware-forwarded drop significantly.

If HW memory is insufficient and partial offloading occurs, a better approach for you as a network administrator would be to offload only the routes that carry the most traffic while keeping less demanding routes on the CPU, and not letting the partial offloading happen.

Fortunately, there are several ways to manage this. There is per-switch-port and static route suppression, and [filtering dynamic routes using a wide range of attributes](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering). One example is to use as-path to filter most demanding prefixes (Google, Meta), while all other routes get L3HW suppressed.

### CRS8xx: Switch 98DX7xxx Series

The devices below are based on **Marvell 98DX7xxx** switch chip models.

:::danger
The software support for the following features is still in development and not available yet:

- FastTrack and NAT connection offloading
- VXLAN offloading

:::

<WideTable>

| Switch Chip | Models | IPv4 Routes <sup>1</sup> | IPv4 Hosts <sup>2</sup> | IPv6 Routes <sup>1</sup> | IPv6 Hosts <sup>2</sup> | Nexthops | IPv4 Fasttrack connections | IPv4 NAT entries | VXLAN offloading | Per-VLAN packet/byte counters |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **98DX7335** | CRS812-8DS-2DQ-2DDQ-RM | up to 240K | up to 64K | up to 40K | up to 48K | 16K | to be announced | to be announced | to be announced | + |
| **98DX7335** | CRS804-4DDQ-hRM | up to 240K | up to 64K | up to 40K | up to 48K | 16K | to be announced | to be announced | to be announced | + |

</WideTable>

---

<sup>1</sup> Depends on the complexity of the routing table. Whole-byte IP prefixes (/8, /16, /24, etc.) occupy less HW space than others (e.g., /22). When the Routing HW table gets full, only routes with longer subnet prefixes are offloaded (/30, /29, /28, etc.) while the CPU processes the shorter prefixes. Users can fine-tune what routes to offload via routing filters (for dynamic routes) or suppressing hardware offload of static routes. IPv4 and IPv6 routing tables share the same hardware memory.  
<sup>2</sup> 98DX7xxx switch chips store directly connected hosts, IPv4 /32 route entries, and IPv6 /128 route entries in the FDB table rather than the routing table. The HW memory is shared between regular FDB L2 entries (MAC), IPv4 addresses, and IPv6 addresses. The number of hosts is also limited by max-neighbor-entries in [IP Settings](/docs/bridging-and-switching/docs/cli-reference/ip/settings) / [IPv6 Settings](/docs/bridging-and-switching/docs/cli-reference/ipv6/settings).
