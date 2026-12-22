---
title: "address"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/address
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/address 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="S" typ="slave">地址是否属于作为其他主接口从端口的接口。</ArgTableRow>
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
<ArgTableRow arg="actual-interface" typ="iface_enum">实际配置地址的接口。例如，如果地址配置在 ethernet 接口上且该 ethernet 接口已加入网桥，则实际接口是网桥而非 ethernet。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">指示此 IP 地址所关联的 VRF。</ArgTableRow>
</ArgTable>
