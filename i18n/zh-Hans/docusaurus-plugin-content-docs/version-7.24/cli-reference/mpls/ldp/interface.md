---
title: "interface"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/mpls/ldp/interface
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/ldp/interface
**条件：** !smips
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="enum ()" mandatory="1">LDP 将在其中侦听数据的接口或接口列表名称。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time" unset="1">路由器在指定接口上发送的 hello 数据包之间的时间间隔。默认值为 5s。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="time" unset="1">指定在接口上发现邻居后，将其声明为不可达之前的时间间隔。默认值为 15s。</ArgTableRow>
<ArgTableRow arg="transport-addresses" typ="multi { array-id, transport-address: address (flags=46)
 }" unset="1">当传输地址与 LDP Instance 设置不同时使用的传输地址。</ArgTableRow>
<ArgTableRow arg="accept-dynamic-neighbors" typ="bool" unset="1">定义是动态发现邻居，还是仅使用在 LDP neighbors 菜单中静态配置的邻居。</ArgTableRow>
<ArgTableRow arg="afi" typ="ubit (ip, ipv6)" unset="1">确定接口的地址族。仅考虑实例已配置为支持的 AFI。如果未显式指定该值，则视为等于实例支持的 AFI。</ArgTableRow>
</ArgTable>
