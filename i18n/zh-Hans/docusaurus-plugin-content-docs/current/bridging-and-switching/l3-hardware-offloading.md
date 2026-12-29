---
sidebar_key: "bridging-and-switching/l3-hardware-offloading"
sidebar_position: 2
title: "L3 硬件卸载"
description: "L3 硬件卸载通过将 CPU 密集型任务卸载到交换芯片，实现线速路由。本页详细介绍如何为整个交换机、单个端口以及 IPv6 支持和 FastTrack 卸载等全局设置配置 L3HW，并警告可能对现有连接造成的影响。"
tags:
  - 'l3hw'
  - 'switching'
source: https://manual.mikrotik.com/docs/bridging-and-switching/l3-hardware-offloading
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "L3 硬件卸载"
---

**三层硬件卸载**（**L3HW**，也称为 IP 交换或硬件路由）可将部分路由器功能卸载到交换芯片。路由随后可达到线速，而仅靠 CPU 无法实现这一点。

## 交换机配置 {#switch-configuration}

要启用三层硬件卸载，请在交换机上设置 [`l3-hw-offloading=yes`](../cli-reference/interface/ethernet/switch.md#l3-hw-offloading)：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

### 交换机端口配置 {#switch-port-configuration}

第 3 层硬件卸载也可以通过 [`l3-hw-offloading`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#l3-hw-offloading) 端口属性为每个物理交换机端口单独设置（默认 `yes`）。例如：

```ros
/interface/ethernet/switch/port/set sfp-sfpplus1 l3-hw-offloading=yes
```

交换机设置和端口设置的作用方式不同：

- 交换机上的 `l3-hw-offloading=no` 会完全禁用卸载：所有数据包均由 CPU 路由。
- 交换机端口上的 `l3-hw-offloading=no` 仅禁用与该端口之间的硬件路由。该端口仍可参与 FastTrack 连接卸载。

要启用完整的硬件路由，请在所有交换机端口上启用 L3HW：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
/interface/ethernet/switch/port/set [find] l3-hw-offloading=yes
```

要让所有数据包先经过 CPU，并仅卸载 FastTrack 连接，请在所有端口上禁用 L3HW，但在交换芯片本身上保持启用：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
/interface/ethernet/switch/port/set [find] l3-hw-offloading=no
```

:::info
**当入端口和出端口均具有 `l3-hw-offloading=yes` 时，硬件会路由数据包。**

如果入端口和出端口均具有 `l3-hw-offloading=no`，数据包将经过 CPU 和防火墙，并且仅卸载 FastTrack 连接。

要让数据包经过 CPU 和防火墙，仅在出端口上设置 `l3-hw-offloading=no` 就足够了。但是，仅在入端口上设置 `l3-hw-offloading=no` 可能导致不可预测的行为：例如，硬件仍可路由数据包，且数据包会完全绕过 CPU 和防火墙。
:::

下一个示例在所有端口上启用硬件路由，但上游端口（sfp-sfpplus16）除外。发往和来自 sfp-sfpplus16 的数据包会进入 CPU，因此由防火墙和 NAT 处理。

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
/interface/ethernet/switch/port/set [find] l3-hw-offloading=yes
/interface/ethernet/switch/port/set sfp-sfpplus16 l3-hw-offloading=no
```

:::warning
更改 `l3-hw-offloading` 设置可能不会影响现有连接。
:::

### L3HW 设置 {#l3hw-settings}

使用 [`/interface/ethernet/switch/l3hw-settings`](../cli-reference/interface/ethernet/switch/l3hw-settings.md) 菜单根据网络环境需求调整 L3HW。

`fasttrack-hw` 设置控制是否将 FastTrack 连接写入交换芯片。设置为 `fasttrack-hw=no` 时，连接保留“F”标记并在软件中继续 FastTrack，因此仍会绕过防火墙，但不会占用硬件连接表和 NAT 表，这些内存将留给[交换机规则](./marvell-prestera-switch-chip-features.md#switch-rules-acl)。只读参数 `hw-supports-fasttrack` 显示交换芯片是否支持 FastTrack 卸载。

### 接口列表 {#interface-lists}

接口列表无法直接控制 `l3-hw-offloading`：接口列表可以包含虚拟接口（例如 VLAN），而 `l3-hw-offloading` 仅适用于物理交换机端口。要禁用端口上单个 VLAN 接口的硬件路由，请使用 `/interface/vlan` 菜单中的按 VLAN 设置的 `l3-hw-offloading` 参数（参阅 [按 VLAN 分流](./l3-hardware-offloading.md#per-vlan-offloading)）。

不过，接口列表可以用于选择端口。以下示例在 LAN 端口（“LAN”接口列表的成员）上启用硬件路由，并在 WAN 端口上将其禁用：

```ros
:foreach i in=[/interface/list/member/find where list=LAN] do={
    /interface/ethernet/switch/port/set \
        [/interface/list/member/get $i interface] l3-hw-offloading=yes
}

:foreach i in=[/interface/list/member/find where list=WAN] do={
    /interface/ethernet/switch/port/set \
        [/interface/list/member/get $i interface] l3-hw-offloading=no
}
```

接口列表不直接控制硬件路由，因此**对接口列表的更改不会自动更改 L3HW**。例如，将交换机端口添加到“LAN”接口列表并不会在其上启用 `l3-hw-offloading`。请再次运行脚本以应用更改。

### MTU

硬件最多支持 8 个 MTU 配置文件，因此接口最多可使用 8 个不同的 MTU 值：默认值 1500 和 7 个自定义值。

:::tip
更改接口的 MTU 和 L2MTU 值时，请禁用 `l3-hw-offloading`。
:::

更改三个端口的 MTU：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=no
/interface/set sfp-sfpplus1 mtu=9000 l2mtu=9022
/interface/set sfp-sfpplus2 mtu=9000 l2mtu=9022
/interface/set sfp-sfpplus3 mtu=10000 l2mtu=10022
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

### 二层依赖关系 {#layer-2-dependency}

三层硬件处理建立在二层硬件处理之上，因此 L3HW 卸载要求底层接口启用 L2HW 卸载。L2HW 卸载默认启用，但存在一些例外。例如，搭载 Marvell Prestera 交换芯片的 MikroTik 设备仅支持一个硬件网桥。如果存在多个网桥，CPU 会处理其余网桥，L3HW 不会应用于它们。

交换机规则是另一个例子。如果规则将流量重定向到 CPU 进行软件处理，则不会进行硬件路由（L3HW）。

禁用特定端口上硬件处理的交换机规则：

```ros
/interface/ethernet/switch/rule/add switch=switch1 ports=ether1 \
    redirect-to-cpu=yes
```

:::tip
更改二层配置时，关闭 L3HW 卸载。
:::

为使三层在软件和硬件中均与二层保持同步，请在配置二层功能时禁用 L3HW。这适用于：

- 添加、删除、启用或禁用网桥。
- 向网桥添加交换端口或从中移除交换端口。
- 对交换端口进行绑定或移除绑定。
- 更改 VLAN 设置。
- 更改交换端口的 MTU 或 L2MTU。
- 更改以太网（MAC）地址。

简而言之，在 `/interface/bridge/` 和 `/interface/vlan/` 下进行更改时，请禁用 `l3-hw-offloading`。以下是二层更改的模板：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=no

/interface/bridge
# 在此处填写网桥配置更改

/interface/vlan
# 定义/更改 VLAN 接口
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

### MAC Telnet

当 **98DX8xxx**、**98DX4xxx** 或 **98DX325x** 交换芯片启用 L3HW 卸载时，MAC Telnet 存在限制：MAC Telnet 数据包会被丢弃且无法到达 CPU，因此无法访问设备。

要在使用 L3HW 的同时使用 MAC Telnet，请创建一条将此类数据包发送到 CPU 的交换规则。

例如，对于 sfp-sfpplus1 和 sfp-sfpplus2 上的 MAC Telnet 访问，请添加此交换机规则。如需选择更多接口，请使用 `ports` 设置。

```ros
/interface/ethernet/switch/rule
add dst-port=20561 ports=sfp-sfpplus1,sfp-sfpplus2 protocol=udp \
    redirect-to-cpu=yes switch=switch1
```

### VLAN 间路由 {#inter-vlan-routing}

L3HW 依赖 L2HW，而 L2HW 负责 VLAN 处理，因此 VLAN 间*硬件*路由通常需要底层有一个硬件网桥。即使某个 VLAN 只有一个带标签的端口成员，该端口也必须是网桥成员，并且必须在网桥上创建 VLAN 接口。

采用 Marvell 98DX7xxx 系列交换机芯片的设备是例外：它们还支持在直接创建于以太网交换机端口上的 VLAN 接口之间进行硬件路由，无需网桥：

`/interface/vlan/add interface=ether2 name=vlan20 vlan-id=20`

对于所有其他 L3HW 设备，不要直接在交换机端口上创建 VLAN 接口：此类接口不会被卸载，其流量由 CPU 路由。应改为在网桥上创建 VLAN 接口。随后 VLAN 配置会卸载到硬件，并且在启用 L3HW 后，硬件会在 VLAN 之间路由流量。

VLAN 配置示例：

```ros
/interface/ethernet/switch/set 0 l3-hw-offloading=no
/interface/bridge/port/add bridge=bridge interface=ether2
/interface/bridge/vlan/add bridge=bridge tagged=bridge,ether2 \
    vlan-ids=20
/interface/vlan/add interface=bridge name=vlan20 vlan-id=20
/ip/address/add address=192.0.2.1/24 interface=vlan20
/interface/bridge/set bridge vlan-filtering=yes
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

:::info
进行 VLAN 间路由时，网桥接口必须是每个可路由的 `/interface/bridge/vlan/` 条目的 tagged 成员。
:::

### 按 VLAN 卸载 {#per-vlan-offloading}

可以在 `/interface/vlan` 菜单中使用 [`l3-hw-offloading`](./vlan.md#l3-hw-offloading) 设置为每个 VLAN 接口配置 L3HW 卸载。它控制交换机芯片卸载哪些 VLAN（及其路由）、哪些由 CPU 处理，而无需在交换机端口上禁用 L3HW。

仅当满足以下所有条件时，VLAN 接口才会被卸载（获得 H 标志）：

- VLAN 接口需设置 `l3-hw-offloading=yes`。
- VLAN 接口创建在启用 VLAN filtering 的硬件卸载网桥上，或者在 98DX7xxx 交换机上直接创建在以太网交换机端口上。
- 所有涉及的交换机端口都需设置 `l3-hw-offloading=yes`：对于网桥 VLAN，为 VLAN 的所有成员端口；对于直接创建在交换机端口上的 VLAN 接口，为父端口。

对于 VLAN 间路由，入口和出口 VLAN 都必须卸载；否则，数据包会被发送到 CPU。

:::info
如果交换机端口承载多个具有不同 L3HW 设置的 VLAN，请在该端口上保留 `l3-hw-offloading=yes`。
:::

### L3HW MAC 地址范围限制（仅限 DX2000/DX3000 系列） {#l3hw-mac-address-range-limitation-dx2000dx3000-series-only}

Marvell Prestera DX2000 和 DX3000 交换芯片存在硬件限制：每个接口只能设置 MAC 地址的最后一个（最低有效）字节。其余五个（最高有效）字节为全局设置，因此所有接口（交换端口、网桥、VLAN）上的这五个字节必须相同。MAC 地址的格式必须为“**XX:XX:XX:XX:XX:??**”，其中：

- “**XX:XX:XX:XX:XX**”部分对所有接口都是相同的。
- “**??**”是可变化的部分。

**此要求仅适用于三层（路由）。** 二层（桥接）不使用交换机的以太网地址。此要求也不适用于网桥端口，因为网桥端口使用网桥的 MAC 地址。

以下对象需要使用这五个相同的字节：

- 启用硬件路由的独立交换机端口（非网桥成员，`l3-hw-offloading=yes`）。
- 网桥本身。
- VLAN 接口（默认使用网桥的 MAC 地址）。

## 路由配置 {#route-configuration}

### 禁止硬件卸载 {#suppressing-hw-offload}

默认情况下，所有路由都是硬件卸载的候选对象。要选择卸载哪些流量，请为每条路由设置 **`suppress-hw-offload`**。

例如，如果大部分流量发往服务器所在的网络，则只为该目标启用卸载。更改之前，所有静态路由都带有 H 标志：

```ros
[admin@MikroTik] > /ip/route/print where static
Flags: A - ACTIVE; s - STATIC; H - HW-OFFLOADED
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS      GATEWAY         ROUTING-TABLE  DISTANCE
1 AsH 192.168.3.0/24   192.168.99.254  main                  1
2 AsH 198.51.100.0/24  192.168.99.254  main                  1
3 AsH 203.0.113.0/24   192.168.99.254  main                  1
```

抑制所有其他静态路由的硬件卸载：

```ros
/ip/route/set [find where static && dst-address!="192.168.3.0/24"] \
    suppress-hw-offload=yes
```

现在只有通往 192.168.3.0/24 的路由带有 H 标志，因此它是唯一可被选择进行硬件卸载的路由：

```ros
[admin@MikroTik] > /ip/route/print where static
Flags: A - ACTIVE; s - STATIC; H - HW-OFFLOADED
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS      GATEWAY         ROUTING-TABLE  DISTANCE
1 AsH 192.168.3.0/24   192.168.99.254  main                  1
2 As  198.51.100.0/24  192.168.99.254  main                  1
3 As  203.0.113.0/24   192.168.99.254  main                  1
```

:::danger
H 标志并不表示该路由实际上已卸载到硬件；它只表示该路由可以被选择进行硬件卸载。
:::

### 路由过滤器 {#routing-filters}

对于 OSPF 和 BGP 等动态路由协议，使用 [routing filters](../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md) 禁止硬件卸载。例如，要禁止某个 OSPF 实例的所有路由进行硬件卸载，请使用 **`suppress-hw-offload yes`** 属性：

```ros
/routing/ospf/instance
set [find name=instance1] in-filter-chain=ospf-input
/routing/filter/rule
add chain="ospf-input" rule="set suppress-hw-offload yes; accept"
```

### 卸载 FastTrack 连接 {#offloading-fasttrack-connections}

防火墙过滤规则具有用于 FastTrack 的 **`hw-offload`** 选项，用于选择要卸载的连接。FastTrack 连接的硬件内存非常有限，因此请选择要卸载的连接类型，使其接近线速流量。下一个示例仅卸载 TCP 连接，而 UDP 数据包由 CPU 路由，且不占用硬件内存：

```ros
/ip/firewall/filter
add action=fasttrack-connection chain=forward \
    connection-state=established,related hw-offload=yes protocol=tcp
add action=fasttrack-connection chain=forward \
    connection-state=established,related hw-offload=no
add action=accept chain=forward connection-state=established,related
```

### 无状态硬件防火墙 {#stateless-hardware-firewall}

只有 CPU 能够执行连接跟踪和有状态防火墙，但硬件可以通过[交换机规则（ACL）](./marvell-prestera-switch-chip-features.md#switch-rules-acl)执行无状态防火墙。以下示例在硬件中阻止从 ether1 访问 MySQL 服务器，并将来自 ether2 和 ether3 的此类数据包重定向到 CPU 和防火墙：

```ros
/interface/ethernet/switch/rule
add switch=switch1 dst-address=10.0.1.2/32 dst-port=3306 ports=ether1 \
    new-dst-ports=""
add switch=switch1 dst-address=10.0.1.2/32 dst-port=3306 \
    ports=ether2,ether3 redirect-to-cpu=yes
```

### 交换机规则（ACL）与 FastTrack 硬件卸载对比 {#switch-rules-acl-vs-fasttrack-hw-offloading}

部分防火墙规则既可以通过[交换机规则（ACL）](./marvell-prestera-switch-chip-features.md#switch-rules-acl)实现，也可以通过 CPU [过滤器](../firewall-and-quality-of-service/firewall/filter.md)配合 FastTrack 硬件卸载实现。两者的性能都接近线速。应选择哪一种？

首先，[并非所有设备都支持 FastTrack 硬件卸载](./l3-hardware-offloading.md#l3hw-device-support)，而在没有硬件卸载的情况下，防火墙过滤器仅使用软件路由，其速度远低于硬件路由。其次，即使支持 FastTrack 硬件卸载，经验法则是：

:::tip
尽可能始终使用 switch rules（ACL）。
:::

switch rules 与 FastTrack 连接共享硬件内存。不过，每个 FastTrack 连接都会占用硬件资源，而单条 switch rule 可以匹配多个连接。例如，如果访客 Wi-Fi 网络连接到 sfp-sfpplus1 的 VLAN 10，且不得访问内部网络，请创建一条 switch rule：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=sfp-sfpplus1 vlan-id=10 \
    dst-address=10.0.0.0/8 new-dst-ports=""
```

硬件会丢弃匹配的数据包。这比将*所有*访客数据包发送到 CPU 进行防火墙过滤要好得多。

switch rules 无法匹配所有内容。例如，它们无法按连接状态过滤（接受已建立的连接，丢弃其他连接）。这正是 FastTrack 硬件卸载发挥作用之处：数据包默认发送到 CPU 进行防火墙过滤，而已建立的 FastTrack 连接则被卸载。要将流量发送到 CPU，无需在整个交换机或端口上禁用 `l3-hw-offloading`。

:::info
要缩小发往 CPU 的流量范围，请定义带 `redirect-to-cpu=yes` 的交换机规则，而不是在交换机端口上设置 `l3-hw-offloading=no`。
:::

### 硬件卸载 VRF {#hardware-offloaded-vrf}

硬件卸载 VRF 在 [98DX8xxx、98DX4xxx、98DX325x、98CX8410](./l3-hardware-offloading.md#ccr2xxx-crs3xx-crs5xx-switch-98dx8xxx-and-98dx4xxx-series) 和 [98DX7xxx](./l3-hardware-offloading.md#crs8xx-switch-98dx7xxx-series) 交换机芯片上受支持，在 [98DX3xxx 和 98DX2xxx](./l3-hardware-offloading.md#crs3xx-switch-98dx3xxx-and-98dx2xxx-series) 系列上不受支持。

如果路由位于 VRF 中，且出接口支持 L3HW，则由交换机芯片转发数据包。任何支持 L3HW 的接口（Ethernet、bonding、网桥、VLAN）都可以添加到 VRF。始终将主接口添加到 VRF，而不是带 `S`（slave）标志的接口，例如网桥端口或 bonding 端口。FastTrack 和 NAT 卸载仅在 `main` 路由表中生效。VXLAN-VRF 卸载在运行 [switch-marvell 软件包](../getting-started/installation-and-upgrade/packages.md#extra-packages)的交换机上受支持；在其他交换机芯片上，除非设备支持矩阵明确列出 VXLAN-VRF 支持，否则将 VXLAN underlay 保留在 `main` 中。

VRF 在 `/ip/vrf` 下配置。详情请参阅 [VRF](../user-guides/routing-and-networking-protocols/vrf.md) 手册。

98DX8208、98DX8212、98DX8332、98DX3257 和 98DX3255 交换芯片最多支持 512 个 VRF 表。其他受支持的交换芯片最多支持 1024 个。

#### 使用交换规则分配 VRF {#vrf-assignment-with-switch-rules}

L3HW 可以通过交换规则将入站流量分配到 VRF。`/interface/ethernet/switch/rule` 中的 [`new-vrf`](../cli-reference/interface/ethernet/switch/rule.md#new-vrf) 选项会将匹配的数据包发送到指定的 VRF 表。

在不支持 VRF 的交换机（98DX3xxx 和 98DX2xxx 系列）上，将 `new-vrf` 设置为 `main` 以外的任何值都会导致 `redirect-to-cpu=yes`。

有关交换机规则的更多信息，请参阅[交换机规则 (ACL)](./marvell-prestera-switch-chip-features.md#switch-rules-acl)。

## 配置示例 {#configuration-examples}

### 上游端口位于防火墙和 NAT 之后时的 VLAN 间路由 {#inter-vlan-routing-with-the-upstream-port-behind-firewall-and-nat}

本示例在防火墙和 NAT 继续作用于上游端口的同时，实现接近线速的 VLAN 间路由。发往上游端口的 FastTrack 连接也会卸载到硬件，使其速度接近线速。所有 VLAN 间流量均由硬件路由：不进入 CPU 和防火墙，因此不会占用 FastTrack 连接的硬件内存。

本示例使用 **CRS317-1G-16S+**，配置如下：

- sfp1-sfp4 - 网桥端口，VLAN ID 20，不带标签。
- sfp5-sfp8 - 网桥端口，VLAN ID 30，不带标签。
- sfp16 - 上游端口。
- ether1 - 管理端口。

设置接口列表以简化配置：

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

设置网桥：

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
add bridge=bridge tagged=bridge vlan-ids=20 \
    untagged=sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4
add bridge=bridge tagged=bridge vlan-ids=30 \
    untagged=sfp-sfpplus5,sfp-sfpplus6,sfp-sfpplus7,sfp-sfpplus8
```

路由需要专用的 VLAN 接口。对于纯 L2 VLAN 网桥（不进行 VLAN 间路由），跳过下一步。为路由创建 VLAN 接口：

```ros
/interface/vlan
add interface=bridge name=vlan20 vlan-id=20
add interface=bridge name=vlan30 vlan-id=30

/ip/address
add address=192.168.20.17/24 interface=vlan20 network=192.168.20.0
add address=192.168.30.17/24 interface=vlan30 network=192.168.30.0
```

配置管理端口和上游端口、基本防火墙和 NAT，并启用 FastTrack 连接的硬件卸载：

```ros
/ip/address
add address=192.168.88.1/24 interface=ether1
add address=10.0.0.17/24 interface=sfp-sfpplus16

/ip/route
add gateway=10.0.0.1

/ip/firewall/filter
add chain=input action=accept connection-state=established,related
add chain=input action=accept protocol=icmp
add chain=input action=drop in-interface-list=WAN \
    comment="drop access to the router from WAN"
add chain=forward action=fasttrack-connection \
    connection-state=established,related hw-offload=yes
add chain=forward action=accept connection-state=established,related
add chain=forward action=drop connection-state=invalid
add chain=forward action=drop connection-state=new \
    connection-nat-state=!dstnat in-interface-list=WAN \
    comment="drop new connections from WAN"
add chain=forward action=drop connection-state=new \
    out-interface-list=MGMT comment="drop access to the management port"

/ip/firewall/nat
add action=masquerade chain=srcnat out-interface-list=WAN
```

最后一条过滤规则将 VLAN 与管理端口的网络隔离开。VLAN 仍可向路由器自身发起连接：如需禁止，请添加 `input` 规则。

此时，CPU 仍负责所有路由。在交换机芯片上启用硬件路由：

```ros
# 在 LAN 端口上启用完整硬件路由
:foreach i in=[/interface/list/member/find where list=LAN] do={
    /interface/ethernet/switch/port/set \
        [/interface/list/member/get $i interface] l3-hw-offloading=yes
}

# 在 WAN 或管理端口上禁用完整硬件路由
:foreach i in=[/interface/list/member/find \
        where list=WAN or list=MGMT] do={
    /interface/ethernet/switch/port/set \
        [/interface/list/member/get $i interface] l3-hw-offloading=no
}

# 在交换芯片上激活 Layer 3 Hardware Offloading
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

Results:

- 在同一 VLAN 内（例如 sfp1-sfp4），硬件在第 2 层转发流量 *(L2HW)*。
- 在不同 VLAN 之间（例如 sfp1-sfp5），硬件在第 3 层路由流量 *(L3HW)*。
- CPU 和防火墙先处理来自和发往 WAN 端口的流量。然后 FastTrack 连接被卸载到硬件 *(hardware-accelerated L4 stateful firewall)*。NAT 同时适用于 CPU 处理和硬件处理的数据包。
- 防火墙丢弃从 WAN 端口到路由器和 VLAN 的新连接，以及从 VLAN 到管理端口网络的新连接。它不会看到硬件路由的 VLAN 间流量。

## 典型错误配置 {#typical-misconfiguration}

三层硬件卸载配置中的典型错误：

### 交换机端口或 bond 上的 VLAN 接口 {#vlan-interface-on-a-switch-port-or-bond}

```ros
/interface/vlan
add name=vlan10 vlan-id=10 interface=sfp-sfpplus1
add name=vlan20 vlan-id=20 interface=bond1
```

由于二层依赖性，在大多数设备上，只有创建在启用了 VLAN filtering 的硬件卸载网桥上的 VLAN 接口才能被卸载。在 98DX7xxx 交换机上，直接创建在以太网交换机端口上的 VLAN 接口也会被卸载（请参阅 [VLAN 间路由](./l3-hardware-offloading.md#inter-vlan-routing)）。正确的配置如下：

```ros
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 \
    frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=bond1 frame-types=admit-only-vlan-tagged

/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=bridge1,bond1 vlan-ids=20

/interface/vlan
add name=vlan10 vlan-id=10 interface=bridge1
add name=vlan20 vlan-id=20 interface=bridge1
```

:::info
在不支持卸载直接创建在以太网或 bonding 接口上的 VLAN 接口的设备上（请参阅 [VLAN 间路由](./l3-hardware-offloading.md#inter-vlan-routing)），此类接口不会被卸载，其流量由 CPU 路由。
:::

### 未将网桥接口添加到 /interface/bridge/vlan/ {#not-adding-the-bridge-interface-to-interfacebridgevlan}

进行 VLAN 间路由时，网桥接口本身必须是这些 VLAN 的 tagged 成员。在下一个示例中，VLAN 10 和 11 之间可以正常进行 VLAN 间路由，但数据包不会路由到 VLAN 20。

```ros
/interface/bridge/vlan
add bridge=bridge1 vlan-ids=10 tagged=bridge1,sfp-sfpplus1
add bridge=bridge1 vlan-ids=11 tagged=bridge1 \
    untagged=sfp-sfpplus2,sfp-sfpplus3
add bridge=bridge1 vlan-ids=20 tagged=sfp-sfpplus1 \
    untagged=sfp-sfpplus4,sfp-sfpplus5
```

这并不一定是错误：可能希望设备在某些或所有 VLAN 中作为普通二层交换机工作。请确保是有意这样配置的。

### 创建多个网桥 {#creating-multiple-bridges}

设备仅支持一个硬件网桥。如果创建多个网桥，只有一个网桥能获得硬件卸载。对于 L2，其他网桥通过软件转发；对于 L3HW，多个网桥可能导致未定义的行为。

:::tip
不要创建多个网桥，而应创建一个网桥并使用 VLAN filtering 分隔 L2 网络。
:::

### 使用不属于交换机的端口 {#using-ports-that-do-not-belong-to-the-switch}

部分设备有两个交换芯片，或有一个直接连接到 CPU 的管理端口。例如，**CRS312-4C+8XG** 有一个连接到独立交换芯片的 **ether9** 端口。将该端口添加到网桥或在 L3HW 设置中使用它会导致意外结果。管理端口仅用于管理。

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

### 过度依赖 FastTrack 硬件卸载 {#relying-on-fasttrack-hw-offloading-too-much}

FastTrack 硬件卸载无需额外配置即可提供接近线速的性能，因此很容易被当作默认方案使用。但硬件 FastTrack 连接数量非常有限，其余流量由 CPU 处理。应尽可能使用硬件路由，通过交换机规则将 CPU 处理的流量降至最低，然后再用防火墙过滤规则选择要卸载的 FastTrack 连接。

### 尝试卸载 slow-path 连接 {#trying-to-offload-slow-path-connections}

某些配置（例如网桥的 “**use-ip-firewall**” 设置，或网桥 NAT 和过滤规则）以及某些功能（如 sniffer 或 Torch）会禁用 RouterOS [FastPath](../firewall-and-quality-of-service/packet-flow-in-routeros.md#fast-path)。此时连接无法被 FastTrack 正确跟踪和卸载。如果需要硬件卸载的 FastTrack，请确保没有任何设置禁用 FastPath，并检查连接是否获得 “H” 标志，或使用 L3HW [monitor](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/l3hw-settings/monitor) 命令查看已卸载连接的数量。

## L3HW 功能支持 {#l3hw-feature-support}

- **HW** - 该功能受支持并卸载到硬件。
- **CPU** - 该功能受支持，但由软件（CPU）执行。
- **N/A** - 该功能不能与 L3HW 同时使用。必须完全禁用三层硬件卸载（**switch** `l3-hw-offloading=no`）才能使该功能生效。
- **FW** - 该功能要求给定的 **switch 端口** 使用 `l3-hw-offloading=no`。在 **switch** 级别，使用 `l3-hw-offloading=yes`。

| 功能 | 支持 | 备注 |
| :-- | :-- | :-- |
| IPv4 单播路由 | **HW** |  |
| IPv6 单播路由 | **HW** | <br/><code>/interface/ethernet/switch/l3hw-settings/set ipv6-hw=yes</code><br/> |
| IPv4 组播路由 | **CPU** |  |
| IPv6 组播路由 | **CPU** |  |
| ECMP | **HW** | 多路径路由。L3HW 使用交换机芯片自身的 ECMP 哈希掩码，其中包含 TCP/UDP 的 L4 端口；对于硬件转发的 ECMP，配置的哈希策略会被忽略。FastTrack 卸载的连接遵循内核 FIB 查找，可能选择不同的下一跳。[FastPath](../firewall-and-quality-of-service/packet-flow-in-routeros.md#fast-path) 对 IPv4 和 IPv6 流量应用 `l4` 策略且不读取内部头部，因此 `l3-inner` 策略不会为 FastPath 缓存的流量提供按流分发。只有当 ECMP 组中的每条路径都可卸载时，该组才会被卸载：如果任一下一跳经由 `l3-hw-offloading=no` 的交换机端口到达，则整个组由 CPU 路由，以免硬件哈希和软件哈希对同一流产生不同的拆分结果。 |
| 黑洞 | **HW** | <br/><code>/ip/route/add dst-address=10.0.99.0/24 blackhole</code><br/> |
| `gateway=<interface_name>` | **CPU/HW** | <br/><code>/ip/route/add dst-address=10.0.0.0/24 gateway=ether1</code><br/><br/> 该方式仅适用于直连网络。由于硬件不知道如何发送 ARP 请求，CPU 会在收到匹配该 DST IP 地址的连接的第一个数据包时发送 ARP 请求并等待应答，以确定 DST MAC 地址。确定 DST MAC 后，添加 HW 表项，后续所有数据包将由交换机芯片处理。 |
| 网桥 | **HW** | 从/到[硬件卸载网桥](../bridging-and-switching.md#bridge-hardware-offloading)接口的路由。 |
| VLAN | **HW** | 在使用 <a href="/docs/bridging-and-switching#bridge-vlan-filtering">vlan-filtering</a> 的硬件卸载网桥接口上创建的 VLAN 接口之间的路由。 <br/><br/>在 <a href="#crs8xx-switch-98dx7xxx-series">98DX7xxx</a> 交换机上，还包括直接在以太网交换机端口上创建的 VLAN 接口之间的路由。 <br/><br/><code>/interface/vlan</code><br/> |
| 绑定 | **HW** | 绑定接口之间的路由。 <br/><br/><code>/interface/bonding</code><br/><br/> 只有 <code>802.3ad</code> 和 <code>balance-xor</code> 绑定模式支持硬件卸载。 |
| IPv4 防火墙 | **FW** | 用户必须在硬件加速路由和防火墙之间二选一。防火墙规则由 CPU 处理。***FastTrack*** 连接会被卸载到 HW。 |
| IPv4 NAT | **FW** | 应用于已卸载的 ***FastTrack*** 连接的 NAT 规则同样由 HW 处理。 |
| MLAG | **N/A** |  |
| VRF | **HW** | [硬件卸载 VRF](./l3-hardware-offloading.md#hardware-offloaded-vrf)。 |
| VRRP | **HW** | 只有处于 master 状态的 VRRP 实例会被卸载。98DX3236、98DX224S、98DX226S 和 98DX2528 交换机不支持。 |
| 流量流 | **N/A** | L3HW 卸载的流量不会通过[流量流](../diagnostics-monitoring-and-troubleshooting/traffic-flow.md)上报。 |
| VXLAN | **HW** | 支持硬件卸载的 <a href="/docs/bridging-and-switching/vxlan">VXLAN</a> 数据平面，包括封装和解封装，涵盖静态的一对一 untagged VLAN 到 VNI 映射，以及 VLAN-filtering 网桥内带标签的 VLAN-aware 映射。 <br/><strong>Underlay（路由封装的 VXLAN 数据包）：</strong><br/> 1. VTEP 不支持经由 ECMP <br/> 2. VTEP 不支持经由 bond、bridge、VLAN 接口（仅支持独立的可路由以太网接口） <br/> 3. VTEP 不支持经由组播 <br/> 4. VXLAN-VRF 卸载仅在运行 <a href="/docs/getting-started/installation-and-upgrade/packages#extra-packages">switch-marvell package</a> 的交换机上受支持。在其他交换机芯片上，除非设备支持矩阵明确列出 VXLAN-VRF 支持，否则请将 VTEP 保留在 <code>main</code> 中 <br/> 5. VTEP 不支持 IPv6 <br/><strong>Overlay（在以太网和 VXLAN 之间转发）：</strong><br/> 1. 支持带标签的 VLAN-aware 映射 <br/> 2. 不支持在不同 VXLAN VNI 之间路由 <br/> 3. VTEP 之间相互隔离，没有机制控制它们之间的 “horizon”。 <br/> 4. 桥接的 VXLAN 接口不支持 IGMP snooping。启用 snooping 时，VXLAN 上的 MDB 表项不会被卸载，组播流量在以太网和 VXLAN 之间会受到限制。 <br/> 5. 桥接的 VXLAN 接口不支持 MLAG。 <br/><br/><code>/interface/vxlan</code><br/> |
| MTU | **HW** | 硬件最多支持 8 个 MTU 配置文件。 |
| QinQ 路由 | **CPU** | 堆叠的可路由 VLAN 接口会失去 L3HW 卸载，而直接在网桥接口上创建的可路由 VLAN 接口仍可使用 HW 卸载。 |
| IPv4 路由使用 IPv6 下一跳，或反之 | **N/A** |  |

:::warning
同一流中混合硬件转发的数据包和 FastTrack/CPU 转发的数据包，可能会选择不同的 ECMP 下一跳，从而导致非对称路由和连接重置。
:::

## L3HW 设备支持 {#l3hw-device-support}

只有以下列出的设备支持 L3 硬件卸载。

### CRS3xx: switch 98DX3xxx and 98DX2xxx series

以下设备基于 Marvell 98DX224S、98DX226S、98DX2528 或 98DX3236 交换芯片。98DX3255 和 98DX3257 是例外：它们的功能集与 98DX8xxx 系列相同，而非 98DX3xxx 系列。

:::warning
这些设备缺少其他交换机型号支持的若干功能：

- FastTrack 和 NAT 连接卸载
- 按 VLAN 统计的数据包和字节计数器
- VXLAN 卸载
- VRRP 卸载
- 硬件卸载的 VRF
:::

| 交换芯片 | 型号 | IPv4 路由前缀 <sup>1</sup> | IPv6 路由前缀 <sup>2</sup> | 下一跳 | 每个前缀的 ECMP 路径数 <sup>3</sup> |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **98DX3236** | CRS305-1G-4S+IN <br/> CRS326-24G-2S+ (RM/IN) <br/> CRS328-24P-4S+RM <br/> CRS328-4C-20S-4S+RM | 13312 | 3328 | 4K | 8 |
| **98DX226S** | CRS305-1G-4S+OUT (FiberBox Plus) <br/> CRS310-1G-5S-4S+ (netFiber 9/IN) <br/> CRS310-8G+2S+IN <br/> CRS318-16P-2S+OUT (netPower 16P) <br/> CRS320-8P-8B-4S+RM <br/> CRS418-8P-8G-2S+RM <br/> CRS418-8P-8G-2S+5axQ2axQ-RM | 13312 | 3328 | 4K | 8 |
| **98DX224S** | CRS318-1Fi-15Fr-2S-OUT (netPower 15FR) | 13312 | 3328 | 4K | 8 |
| **98DX2528** | CRS304-4XG-IN | 13312 | 3328 | 4K | 8 |

<sup>1</sup> Since the total number of routes that can be offloaded is limited, the hardware prefers prefixes with a longer netmask (for example /32, /30, /29). The CPU processes the prefixes that do not fit into the hardware table. Directly connected hosts are offloaded as /32 (IPv4) or /128 (IPv6) route prefixes. The number of hosts is also limited by max-neighbor-entries in [IP Settings](/docs/bridging-and-switching/docs/cli-reference/ip/settings) / [IPv6 Settings](/docs/bridging-and-switching/docs/cli-reference/ipv6/settings).  
<sup>2</sup> IPv4 and IPv6 routing tables share the same hardware memory.  
<sup>3</sup> If a route has more paths than the hardware ECMP limit (X), only the first X paths get offloaded.

#### 部分卸载 {#partial-offloading}

在 **98DX3xxx** 和 **98DX2xxx** 交换芯片系列上，情况很简单：一条 RouterOS 路由条目（`/ip/route/`）对应一条硬件 IPv4 路由前缀条目。已连接主机（/32 路由）使用同一张表。只要路由数量（`/ip/route/print count-only`）加上已连接主机数量（`/ip/arp/print count-only where status=reachable or status=stale`）不超过 **13312（13k）**，所有条目都会卸载到硬件。超过该数量后，前缀*较短*的路由将保留在 CPU 上。

### CCR2xxx, CRS3xx, CRS5xx: switch 98DX8xxx and 98DX4xxx series

以下设备基于 **Marvell 98DX8xxx** 或 **98DX4xxx** 交换芯片，或基于 **98DX325x**。

<WideTable>

| Switch Chip | Models | IPv4 Routes <sup>1</sup> | IPv4 Hosts <sup>5</sup> | IPv6 Routes <sup>1</sup> | IPv6 Hosts <sup>5</sup> | Nexthops | IPv4 FastTrack connections <sup>2, 3, 4</sup> | IPv4 NAT entries <sup>2, 4</sup> | IPv4 FastTrack/NAT, VXLAN offloading Per-VLAN packet/byte counters |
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

<sup>1</sup> Depends on the complexity of the routing table. Whole-byte IP prefixes (/8, /16, /24 and so on) take less hardware space than others (for example /22). When the hardware routing table is full, only routes with longer subnet prefixes are offloaded (/30, /29, /28 and so on), and the CPU processes the shorter prefixes. Choose which routes to offload with routing filters (for dynamic routes) or suppressing hardware offload per switch port, static route or VLAN. IPv4 and IPv6 routing tables share the same hardware memory.  
<sup>2</sup> When the HW limit of FastTrack or NAT entries is reached, other connections will fall back to the CPU. MikroTik's smart connection offload algorithm ensures that the connections with the most traffic are offloaded to the hardware.  
<sup>3</sup> FastTrack connections share the same HW memory with ACL rules. Depending on the complexity, one ACL rule may occupy the memory of 3-6 FastTrack connections.  
<sup>4</sup> If a FastTrack connection requires Network Address Translation, a hardware NAT entry is created. The hardware supports both SRCNAT and DSTNAT.  
<sup>5</sup> DX4000/DX8000 switch chips store directly connected hosts, IPv4 /32, and IPv6 /128 route entries in the FDB table rather than the routing table. The HW memory is shared between regular FDB L2 entries (MAC), IPv4, and IPv6 addresses. The number of hosts is also limited by max-neighbor-entries in [IP Settings](/docs/bridging-and-switching/docs/cli-reference/ip/settings) / [IPv6 Settings](/docs/bridging-and-switching/docs/cli-reference/ipv6/settings).  
<sup>6</sup> The switch chip has a feature set of the DX8000 series.

#### 部分卸载 {#partial-offloading-1}

**98DX8xxx** 和 **98DX4xxx** 具有完全不同的路由表。它们卸载的不是前缀，而是路由索引。必须为整个 IPv4 地址范围（IPv6 同理）建立索引，即 0.0.0.0 - 255.255.255.255。添加路由条目会重建索引，并额外占用 0-5 个硬件内存条目，具体取决于路由表的复杂程度。因此无法给出确切数字。例如，某些包含 240K 条目的路由表可以完全装入 CRS317 硬件，而另一些包含 160K 条目的路由表则勉强装下。只有尝试之后才能知道。

由于整个 IP 地址范围（0.0.0.0 - 255.255.255.255）都被索引，因此可以按需卸载任意数量的路由，只要还存在具有相同 next-hop 的默认路由（0.0.0.0/0）。

例如，在 CCR2216 路由器上创建了约 950k 条前缀为 /30 的路由，它们都具有相同的下一跳，同时还创建了一条默认路由。所有路由均被卸载，且 lpm-usage 保持在最低水平。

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

然而，地址范围中的“空洞”，例如没有默认路由或存在多个下一跳，会占用硬件表。当硬件路由表已满时，只有子网前缀更长的路由会被卸载（/30、/29、/28 等），而 CPU 处理较短的前缀。当默认路由被禁用或使用不同的下一跳时，硬件表中只能容纳 37k 条前缀为 /30 的路由。这是 CCR2216 的最坏情况：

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

在许多情况下，仅卸载子网前缀较长路由的默认行为并非最优，尤其是当 CPU 处理的路由数量远多于硬件时。此时硬件转发数据包的概率会显著下降。

如果硬件内存不足并发生部分卸载，更好的做法是仅卸载承载流量最多的路由，将需求较低的路由保留在 CPU 上，并避免部分卸载。

有多种方式可以实现这一点：按交换机端口和按静态路由抑制，以及[按多种属性筛选动态路由](../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。例如，使用 AS path 选择需求最大的前缀（Google、Meta），并对所有其他路由抑制 L3HW。

### CRS8xx: switch 98DX7xxx series

以下设备基于 **Marvell 98DX7xxx** 交换芯片。

:::danger
以下功能的软件支持尚不可用：

- FastTrack 和 NAT 连接卸载
- VXLAN 卸载
:::

<WideTable>

| 交换芯片 | 型号 | IPv4 路由 <sup>1</sup> | IPv4 主机 <sup>2</sup> | IPv6 路由 <sup>1</sup> | IPv6 主机 <sup>2</sup> | 下一跳 | IPv4 FastTrack 连接 | IPv4 NAT 条目 | VXLAN 卸载 | 每 VLAN 数据包/字节计数器 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **98DX7335** | CRS812-8DS-2DQ-2DDQ-RM | 最高 240K | 最高 64K | 最高 40K | 最高 48K | 16K | 待公布 | 待公布 | 待公布 | + |
| **98DX7335** | CRS804-4DDQ-hRM | 最高 240K | 最高 64K | 最高 40K | 最高 48K | 16K | 待公布 | 待公布 | 待公布 | + |

</WideTable>

<sup>1</sup> Depends on the complexity of the routing table. Whole-byte IP prefixes (/8, /16, /24 and so on) take less hardware space than others (for example /22). When the hardware routing table is full, only routes with longer subnet prefixes are offloaded (/30, /29, /28 and so on), and the CPU processes the shorter prefixes. Choose which routes to offload with routing filters (for dynamic routes) or suppressing hardware offload of static routes. IPv4 and IPv6 routing tables share the same hardware memory.  
<sup>2</sup> 98DX7xxx switch chips store directly connected hosts, IPv4 /32 route entries, and IPv6 /128 route entries in the FDB table rather than the routing table. The HW memory is shared between regular FDB L2 entries (MAC), IPv4 addresses, and IPv6 addresses. The number of hosts is also limited by max-neighbor-entries in [IP Settings](/docs/bridging-and-switching/docs/cli-reference/ip/settings) / [IPv6 Settings](/docs/bridging-and-switching/docs/cli-reference/ipv6/settings).
