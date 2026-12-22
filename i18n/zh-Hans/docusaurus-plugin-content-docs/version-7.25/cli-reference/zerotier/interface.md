---
title: "interface"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/zerotier/interface
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier/interface
**软件包：** zerotier
**类型：** 目录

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
<ArgTableRow arg="allow-managed" typ="bool">分配 ZeroTier 托管的 IP 地址和路由。</ArgTableRow>
<ArgTableRow arg="allow-global" typ="bool">ZeroTier IP 地址和路由可能与公网 IP 地址空间重叠。</ArgTableRow>
<ArgTableRow arg="allow-default" typ="bool">网络可以覆盖系统默认路由（强制 VPN 模式）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">ZeroTier 接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">接口的最大传输单元。</ArgTableRow>
<ArgTableRow arg="bridge" typ="bool">接口是否充当网桥。</ArgTableRow>
<ArgTableRow arg="dhcp" typ="bool">接口是否启用 DHCP。</ArgTableRow>
<ArgTableRow arg="network-name" typ="string">来自控制器的可读网络名称。</ArgTableRow>
<ArgTableRow arg="status" typ="string">接口在网络上的当前状态。</ArgTableRow>
<ArgTableRow arg="type" typ="string">网络接口的类型。</ArgTableRow>
</ArgTable>
