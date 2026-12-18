---
sidebar_key: "cli-reference/ip/ipsec/mode-config"
sidebar_position: 5
title: "mode-config"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/mode-config
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:19:31.791Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/ipsec/mode-config 
**类型：** 目录

ISAKMP 和 IKEv2 的配置属性在此菜单中配置。

:::note
并非所有 IKE 实现都支持 `split-include` 选项所提供的多个分离网络。
:::

:::note
若 RouterOS 客户端为发起方，则始终发送 CISCO UNITY 扩展，且 RouterOS 仅支持该扩展中的 split-include。
:::

:::note
Cisco Unity Split DNS 属性（属性类型 28675）和 RFC8598 属性（属性类型 25）均受支持。ROS 仅在作为响应方时响应这些属性。
:::

:::note
不能同时使用 `system-dns` 和 `static-dns`；ROS 仅可使用一个 DNS。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">Whether the item is the default.</ArgTableRow>
<ArgTableRow arg="R" typ="responder">Whether the item acts as a responder.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Mode config entry name.</ArgTableRow>
<ArgTableRow arg="responder" typ="bool">Specifies whether the configuration will work as an initiator (client) or responder (server). The initiator will request mode-config parameters from the responder.</ArgTableRow>
<ArgTableRow arg="system-dns" typ="bool">When this option is enabled, DNS addresses will be taken from /ip/dns.</ArgTableRow>
<ArgTableRow arg="static-dns" typ="object { address: alt { address4: ipAddr
, address6: ip6Addr
 }
 }">Manually specified DNS server IP addresses to be sent to the client.</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">Address to assign to the peer.</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (none) { none:-1 }">issue one address for peer from this pool</ArgTableRow>
<ArgTableRow arg="address-prefix-length" typ="num">issued address netmask</ArgTableRow>
<ArgTableRow arg="address6" typ="ip6Prefix">IPv6 address assigned to peer</ArgTableRow>
<ArgTableRow arg="address6-pool" typ="enum (none) { none:-1 }">issue one IPv6 address for peer from this pool</ArgTableRow>
<ArgTableRow arg="split-include" typ="object { subnet: alt { subnet4: ipPrefix
, subnet6: ip6Prefix
 }
 }">List of subnets in CIDR format, which will be tunneled. Subnets will be sent to the peer using the CISCO UNITY extension. A remote peer will create specific dynamic policies.</ArgTableRow>
<ArgTableRow arg="split-dns" typ="multi { array-id, dns: string
 }">List of DNS names that will be resolved using a system-dns=yes or static-dns= setting.</ArgTableRow>
<ArgTableRow arg="src-address-list" typ="enum ()">Specifying an address list will generate dynamic source NAT rules. This parameter is only available with responder=no. A roadWarrior client with NAT</ArgTableRow>
<ArgTableRow arg="connection-mark" typ="enum ()">conection-mark to be added to srcnat chain for initiator</ArgTableRow>
<ArgTableRow arg="use-responder-dns" typ="enum (no | yes | exclusively)">if the dns servers sent should be used by the initiator</ArgTableRow>
</ArgTable>
