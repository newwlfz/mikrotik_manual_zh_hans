---
sidebar_key: "cli-reference/interface/bridge/host"
sidebar_position: 3
title: "host"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/host
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/host
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">静态主机条目已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">主机条目无效，例如接口已被移除的静态主机。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该主机是动态学习到的。</ArgTableRow>
<ArgTableRow arg="L" typ="local">该主机条目属于网桥本身，网桥会显示所有本地接口。</ArgTableRow>
<ArgTableRow arg="E" typ="external">该主机条目从外部表学习而来，例如交换芯片转发表、VXLAN 隧道或 Wireless 注册表。无论静态主机条目是否具有 `vid`，都不会显示此标志。</ArgTableRow>
<ArgTableRow arg="A" typ="aged">该主机条目已在 MLAG dual bond 上本地老化，但未被移除，因为此类主机仅在两个对等体上都老化后才会被移除。</ArgTableRow>
<ArgTableRow arg="a" typ="aged-peer">该主机条目已在 MLAG 对等体的 dual bond 上老化。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" mandatory="1">静态主机条目的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="vid" typ="num">与静态主机条目关联的 VLAN ID。该条目仅应用于指定的 VLAN。仅当网桥上启用 `vlan-filtering` 时才生效。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">用于转发此 MAC 地址流量的接口。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1">该主机条目所属的网桥接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="on-interface" typ="iface_enum">该主机被学习到的网桥端口。</ArgTableRow>
<ArgTableRow arg="remote-ip" typ="alt { ipv4: ipAddr
, ipv6: ip6Addr
 }">通过 VXLAN 学习到的主机的远程隧道端点 IP 地址。</ArgTableRow>
<ArgTableRow arg="dhcpv4-ip" typ="ipAddr">DHCP snooping 绑定表中与此 MAC 地址绑定的 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="dhcpv4-server-id" typ="ipAddr">为此主机分配租约的 DHCP Server。</ArgTableRow>
<ArgTableRow arg="dhcpv4-status" typ="enum (bound | requesting | searching | renewing | rebinding | expired | relay-agent)">此主机的 DHCP snooping 绑定状态。</ArgTableRow>
<ArgTableRow arg="dhcpv4-expires-after" typ="time">此主机 DHCP snooping 绑定的剩余生存时间。</ArgTableRow>
</ArgTable>
