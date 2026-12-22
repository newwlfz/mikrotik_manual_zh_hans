---
sidebar_key: "cli-reference/ip/address"
sidebar_position: 1
title: "address"
source: https://manual.mikrotik.com/docs/cli-reference/ip/address
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/address 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="S" typ="slave">该地址是否属于某个接口，且该接口为另一主接口的从端口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="composite { address: ipAddr
, netmask: [ num [ .. 32]]
 }" mandatory="1"></ArgTableRow>
<ArgTableRow arg="network" typ="ipAddr">网络地址，使用地址本身和网络掩码由 address 参数计算得出。</ArgTableRow>
<ArgTableRow arg="netmask" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="broadcast" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">指定在其上配置 IPv4 地址的接口。可以从路由器上可用接口的池中选择。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-interface" typ="iface_enum">设置该地址的实际接口。例如，如果地址配置在以太网接口上，且该以太网接口已加入网桥，则实际接口为网桥，而不是以太网接口。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">指示该 IP 地址与哪个 VRF 关联。</ArgTableRow>
</ArgTable>
