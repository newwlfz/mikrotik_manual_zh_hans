---
sidebar_key: "cli-reference/zerotier/interface"
sidebar_position: 2
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/zerotier/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## zerotier/interface 
**软件包：** zerotier
**类型：** Directory

ZeroTier 接口：路由器加入的每个 ZeroTier 网络对应一个接口。示例请参阅 [ZeroTier](/docs/virtual-private-networks)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">接口是否为动态创建。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的简短名称。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">ARP 超时值。</ArgTableRow>
<ArgTableRow arg="disable-running-check" typ="bool">强制将接口置为运行状态。</ArgTableRow>
<ArgTableRow arg="network" typ="string" mandatory="1">16 位数字的网络 ID。</ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">ZeroTier 实例名称。</ArgTableRow>
<ArgTableRow arg="allow-managed" typ="bool">路由器是否使用网络控制器分配的 IP 地址和路由。设为 `no` 时，路由器会移除从控制器获取的地址和路由。默认值：yes。</ArgTableRow>
<ArgTableRow arg="allow-global" typ="bool">ZeroTier IP 地址和路由可能与公网 IP 地址空间重叠。</ArgTableRow>
<ArgTableRow arg="allow-default" typ="bool">网络可以覆盖系统默认路由（强制 VPN 模式）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">ZeroTier 接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">接口的最大传输单元。</ArgTableRow>
<ArgTableRow arg="bridge" typ="bool">接口是否充当网桥。</ArgTableRow>
<ArgTableRow arg="dhcp" typ="bool">接口是否启用 DHCP。</ArgTableRow>
<ArgTableRow arg="network-name" typ="string">来自控制器的可读网络名称。</ArgTableRow>
<ArgTableRow arg="status" typ="string">
接口在网络中的当前状态：
- `REQUESTING_CONFIGURATION` - 路由器查找网络的控制器。
- `ACCESS_DENIED` - 控制器未授权该路由器，或已撤销其授权。
- `NOT_FOUND` - 控制器没有此 ID 的网络。
- `OK` - 路由器是该网络的成员。
</ArgTableRow>
<ArgTableRow arg="type" typ="string">网络接口的类型。</ArgTableRow>
</ArgTable>
