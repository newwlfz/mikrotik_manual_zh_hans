---
title: "interface"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/ospf/interface
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/interface 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" unset="1"></ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=4i)" unset="1"></ArgTableRow>
<ArgTableRow arg="area" typ="enum"></ArgTableRow>
<ArgTableRow arg="instance-id" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (broadcast | nbma | ptp | ptp-unnumbered | ptmp | ptmp-broadcast | virtual-link)">
该接口上的 OSPF 网络类型。注意，如果接口配置不存在，则 PtP 接口的默认网络类型为 `ptp`，其他所有接口的默认网络类型为 `broadcast`。
- `broadcast` - 适用于以太网及其他支持多播的链路层的网络类型。选举指定路由器。
- `nbma` - 非广播多路访问。协议数据包发送到每个邻居的单播地址。需要手动配置邻居。选举指定路由器。
- `ptp` - 适用于仅由两个节点组成的网络。不选举指定路由器。
- `ptmp` - 点到多点。比 NBMA 更易于配置，因为无需手动配置邻居。不选举指定路由器。这是最稳健的网络类型，因此适用于无线网络，前提是 `broadcast` 模式对其效果不够理想。
- `ptp-unnumbered` - 与 ptp 的作用相同，区别在于远端邻居没有与特定 PTP 接口关联的 IP 地址。例如，在使用 Cisco 设备的 IP unnumbered 时。
- `virtual-link` - 用于虚拟链路的接口。
</ArgTableRow>
<ArgTableRow arg="auth" typ="enum (simple | md5 | sha1 | sha256 | sha384 | sha512)" unset="1"></ArgTableRow>
<ArgTableRow arg="auth-key" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="auth-id" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="cost" typ="num"></ArgTableRow>
<ArgTableRow arg="priority" typ="num"></ArgTableRow>
<ArgTableRow arg="passive" typ="switch"></ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1"></ArgTableRow>
<ArgTableRow arg="retransmit-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="transmit-delay" typ="time"></ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="dead-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="vlink-transit-area" typ="enum" unset="1">两台路由器共同拥有的非骨干区域，虚拟链路将建立在该区域之上。虚拟链路不能通过末节区域建立。</ArgTableRow>
<ArgTableRow arg="vlink-neighbor-id" typ="ipAddr" unset="1">指定应通过虚拟链路连接的邻居的 **router-id**。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (down | loopback | ptp | passive | waiting | standby | dr-other | bdr | dr)"></ArgTableRow>
<ArgTableRow arg="dr" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="bdr" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="vlink-remote-address" typ="address (flags=46)"></ArgTableRow>
</ArgTable>
