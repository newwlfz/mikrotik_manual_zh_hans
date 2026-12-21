---
sidebar_key: "firewall-and-quality-of-service/user-guides/building-advanced-firewall"
sidebar_position: 2
title: "构建高级防火墙"
description: "本页指导如何在 MikroTik RouterOS 上构建高级防火墙：配置接口列表、IPv4 和 IPv6 的过滤规则、接受 ICMP/DHCPv6 并阻止无效地址，以及管理 WAN 与 LAN 接口之间的流量。"
tags:
  - 'firewall'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/user-guides/building-advanced-firewall
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "构建高级防火墙"
---

本示例为将本地网络连接到 Internet 的路由器构建完整的防火墙。它尽可能多地使用防火墙功能，以展示这些功能如何协同工作：接口列表、地址列表、连接状态、FastTrack、NAT、用户自定义链和 RAW 规则，同时适用于 IPv4 和 IPv6。

大部分过滤在 [RAW](/docs/firewall-and-quality-of-service/firewall/raw) 表中完成，位于连接跟踪之前。[filter](/docs/firewall-and-quality-of-service/firewall/filter) 表只有一组基本规则：接受 established、related 和 untracked 连接，并丢弃所有不是来自 LAN 的其他流量。

## 开始之前 {#before-you-start}

- 该示例是一套完整的规则集，适用于没有任何防火墙规则的路由器。默认配置已有自己的防火墙规则，承担其中一部分相同作用。在这类路由器上，本示例中的规则会替代默认过滤规则、NAT 规则和 IPv6 防火墙规则；在默认规则之后添加的规则属于重复规则。
- 示例中的 LAN 网络是接口 `bridge` 上的 192.168.88.0/24，WAN 接口是 `ether1`。有两条 RAW 规则包含该 LAN 网络。添加这些规则前，将其替换为你的网络：规则“drop local if not from default IP range”会丢弃 LAN 设备使用其他地址发送的所有内容，包括你自己的会话。
- 从 LAN 网络中的设备添加这些规则，并使用 [Safe Mode](/docs/management-tools/console#safe-mode)。这些规则不接受来自 WAN 侧的管理访问。
- 每个接口都必须位于 `WAN` 或 `LAN` 列表中。最后一条 RAW 规则会丢弃到达既不在 `WAN` 也不在 `LAN` 列表中的接口的所有数据包，例如之后添加的 PPPoE 客户端、VPN 或 VLAN 接口。
- 按页面顺序添加各块，先添加某节的地址列表，再添加该节的规则。使用空地址列表的规则在添加时不会报错。
- 仅当路由器使用 IPv6 时，才需要这些 IPv6 块。

## 接口列表 {#interface-lists}

使用两个接口列表：`WAN` 和 `LAN`。这些列表使规则不依赖接口名称。`WAN` 列表包含连接到互联网的接口，在本示例中为 `ether1`。`LAN` 列表包含本地网络接口，在本示例中为 `bridge`。

```ros
/interface/list
add name=WAN comment=defconf
add name=LAN comment=defconf
/interface/list/member
add list=LAN interface=bridge comment=defconf
add list=WAN interface=ether1 comment=defconf
```

默认配置已包含这些列表和成员。如果路由器已有这些列表和成员，请跳过此块。

## 保护路由器 {#protect-the-router}

目标是仅允许从 LAN 访问路由器，并丢弃其他所有流量。

同时也接受 ICMP。该规则接受已通过 RAW 规则的 ICMP 数据包。

```ros
/ip/firewall/filter
add chain=input action=accept protocol=icmp \
    comment="defconf: accept ICMP after RAW"
add chain=input action=accept \
    connection-state=established,related,untracked \
    comment="defconf: accept established,related,untracked"
add chain=input action=drop in-interface-list=!LAN \
    comment="defconf: drop all not coming from LAN"
```

IPv6 部分还额外接受 UDP traceroute、DHCPv6 客户端前缀委派和 IPsec（IKE、AH、ESP），这与 RFC 的建议一致。

```ros
/ipv6/firewall/filter
add chain=input action=accept protocol=icmpv6 \
    comment="defconf: accept ICMPv6 after RAW"
add chain=input action=accept \
    connection-state=established,related,untracked \
    comment="defconf: accept established,related,untracked"
add chain=input action=accept protocol=udp dst-port=33434-33534 \
    comment="defconf: accept UDP traceroute"
add chain=input action=accept protocol=udp dst-port=546 \
    src-address=fe80::/10 \
    comment="defconf: accept DHCPv6-Client prefix delegation"
add chain=input action=accept protocol=udp dst-port=500,4500 \
    comment="defconf: accept IKE"
add chain=input action=accept protocol=ipsec-ah \
    comment="defconf: accept IPSec AH"
add chain=input action=accept protocol=ipsec-esp \
    comment="defconf: accept IPSec ESP"
add chain=input action=drop in-interface-list=!LAN \
    comment="defconf: drop all not coming from LAN"
```

:::warning
在使用 DHCPv6 中继的部署中，数据包的源地址可能不在链路本地地址范围内。此时，请删除 DHCPv6 规则的 `src-address` 参数，或将其改为中继的地址。
:::

## 保护客户端 {#protect-the-clients}

在添加转发规则之前，请创建一个地址列表，包含不得转发的 IPv4 地址。

组播地址范围就在此列表中。大多数网络不转发组播，因此该条目会阻止组播。如果网络需要转发组播，请禁用该地址列表条目。

```ros
/ip/firewall/address-list
add list=no_forward_ipv4 address=0.0.0.0/8 comment="defconf: RFC6890"
add list=no_forward_ipv4 address=169.254.0.0/16 \
    comment="defconf: RFC6890"
add list=no_forward_ipv4 address=224.0.0.0/4 \
    comment="defconf: multicast"
add list=no_forward_ipv4 address=255.255.255.255/32 \
    comment="defconf: RFC6890"
```

IPv6 同样如此：如果需要组播转发，则禁用组播条目。

```ros
/ipv6/firewall/address-list
add list=no_forward_ipv6 address=fe80::/10 \
    comment="defconf: RFC6890 Link-Scoped Unicast"
add list=no_forward_ipv6 address=ff00::/8 comment="defconf: multicast"
```

forward 链执行以下操作：

- 对已建立和相关连接进行 FastTrack。
- 接受已建立、相关和未跟踪的连接。
- 丢弃连接状态为 invalid 的数据包。
- 丢弃来自 WAN 且未经目的 NAT 的新连接。
- 丢弃不得转发的地址。

丢弃来自 WAN 的新连接的规则可在 WAN 侧人员知晓 LAN 网络时保护客户端免受直接访问。本示例的 RAW 规则已经丢弃这些数据包。该过滤规则是额外的安全层，以防 RAW 规则被误改。

```ros
/ip/firewall/filter
add chain=forward action=accept ipsec-policy=in,ipsec disabled=yes \
    comment="defconf: accept all that matches IPSec policy"
add chain=forward action=fasttrack-connection \
    connection-state=established,related comment="defconf: fasttrack"
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="defconf: accept established,related,untracked"
add chain=forward action=drop connection-state=invalid \
    comment="defconf: drop invalid"
add chain=forward action=drop connection-state=new \
    connection-nat-state=!dstnat in-interface-list=WAN \
    comment="defconf: drop all from WAN not DSTNATed"
add chain=forward action=drop src-address-list=no_forward_ipv4 \
    comment="defconf: drop bad forward IPs"
add chain=forward action=drop dst-address-list=no_forward_ipv4 \
    comment="defconf: drop bad forward IPs"
```

IPv6 转发链类似。按照 RFC 的建议，它也接受 IPsec 和 HIP，并丢弃跳数限制为 1 的 ICMPv6 数据包。此示例中 IPv6 没有 NAT，因此最后一条规则会丢弃所有不是来自 LAN 的流量。

```ros
/ipv6/firewall/filter
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="defconf: accept established,related,untracked"
add chain=forward action=drop connection-state=invalid \
    comment="defconf: drop invalid"
add chain=forward action=drop src-address-list=no_forward_ipv6 \
    comment="defconf: drop bad forward IPs"
add chain=forward action=drop dst-address-list=no_forward_ipv6 \
    comment="defconf: drop bad forward IPs"
add chain=forward action=drop protocol=icmpv6 hop-limit=equal:1 \
    comment="defconf: rfc4890 drop hop-limit=1"
add chain=forward action=accept protocol=icmpv6 \
    comment="defconf: accept ICMPv6 after RAW"
add chain=forward action=accept protocol=139 \
    comment="defconf: accept HIP"
add chain=forward action=accept protocol=udp dst-port=500,4500 \
    comment="defconf: accept IKE"
add chain=forward action=accept protocol=ipsec-ah \
    comment="defconf: accept AH"
add chain=forward action=accept protocol=ipsec-esp \
    comment="defconf: accept ESP"
add chain=forward action=accept ipsec-policy=in,ipsec \
    comment="defconf: accept all that matches IPSec policy"
add chain=forward action=drop in-interface-list=!LAN \
    comment="defconf: drop everything else not coming from LAN"
```

注意 IPv4 转发链中的 IPsec 策略匹配规则。IPsec 流量不得进行 FastTrack。因此，在 FastTrack 规则之前放置一条已禁用的规则，用于接受与 IPsec 策略匹配的流量。当路由器使用 IPsec 隧道时，启用该规则。此示例的 IPv6 规则不使用 FastTrack，因此不需要此规则。

使 IPsec 流量避开 FastTrack 的另一种方法是使用 RAW 规则，详情请参阅 [IPsec](/docs/virtual-private-networks/ipsec)。

## 伪装本地网络 {#masquerade-the-local-network}

本地网络中的设备需要通过源 NAT 才能访问 Internet。该示例使用 `masquerade`，它适用于 WAN 地址会发生变化的情况。关于 `masquerade` 和 `src-nat` 的区别，请参阅 [NAT](/docs/firewall-and-quality-of-service/firewall/nat)。

```ros
/ip/firewall/nat
add chain=srcnat action=accept ipsec-policy=out,ipsec disabled=yes \
    comment="defconf: accept all that matches IPSec policy"
add chain=srcnat action=masquerade out-interface-list=WAN \
    comment="defconf: masquerade"
```

被禁用的策略匹配规则的作用与过滤规则中的相同。必须将 IPsec 流量排除在 NAT 之外，除非 IPsec 策略配置为匹配经过 NAT 的地址。当路由器使用 IPsec 隧道时，启用此规则。

## RAW 过滤 {#raw-filtering}

### IPv4 地址列表 {#ipv4-address-lists}

RAW 规则需要多个地址列表。参考标准为 RFC 6890。

第一个列表包含完全不能用作源地址或目的地址的 IPv4 地址。带有此类地址的数据包会被丢弃。

```ros
/ip/firewall/address-list
add list=bad_ipv4 address=127.0.0.0/8 comment="defconf: RFC6890"
add list=bad_ipv4 address=192.0.0.0/24 comment="defconf: RFC6890"
add list=bad_ipv4 address=192.0.2.0/24 \
    comment="defconf: RFC6890 documentation"
add list=bad_ipv4 address=198.51.100.0/24 \
    comment="defconf: RFC6890 documentation"
add list=bad_ipv4 address=203.0.113.0/24 \
    comment="defconf: RFC6890 documentation"
add list=bad_ipv4 address=240.0.0.0/4 \
    comment="defconf: RFC6890 reserved"
```

第二个列表包含不能全局路由的 IPv4 地址。

```ros
/ip/firewall/address-list
add list=not_global_ipv4 address=0.0.0.0/8 comment="defconf: RFC6890"
add list=not_global_ipv4 address=10.0.0.0/8 comment="defconf: RFC6890"
add list=not_global_ipv4 address=100.64.0.0/10 \
    comment="defconf: RFC6890"
add list=not_global_ipv4 address=169.254.0.0/16 \
    comment="defconf: RFC6890"
add list=not_global_ipv4 address=172.16.0.0/12 \
    comment="defconf: RFC6890"
add list=not_global_ipv4 address=192.0.0.0/29 \
    comment="defconf: RFC6890"
add list=not_global_ipv4 address=192.168.0.0/16 \
    comment="defconf: RFC6890"
add list=not_global_ipv4 address=198.18.0.0/15 \
    comment="defconf: RFC6890 benchmark"
add list=not_global_ipv4 address=255.255.255.255/32 \
    comment="defconf: RFC6890"
```

最后两个列表包含不能用作源地址的地址（`bad_src_ipv4`）和不能用作目的地址的地址（`bad_dst_ipv4`）。

```ros
/ip/firewall/address-list
add list=bad_src_ipv4 address=224.0.0.0/4 comment="defconf: multicast"
add list=bad_src_ipv4 address=255.255.255.255/32 \
    comment="defconf: RFC6890"
add list=bad_dst_ipv4 address=0.0.0.0/8 comment="defconf: RFC6890"
add list=bad_dst_ipv4 address=224.0.0.0/4 comment="defconf: RFC6890"
```

:::warning
`bad_dst_ipv4` 列表包含组播范围，因此 RAW 规则会丢弃所有以组播为目的地的数据包，包括发往路由器自身的数据包。如果路由器运行接收组播的服务（例如 OSPF、VRRP、IGMP Proxy、UPnP 或 mDNS），或者网络需要组播转发，请禁用该条目，或在丢弃规则之前接受这些服务的数据包。
:::

### IPv4 RAW 规则 {#ipv4-raw-rules}

IPv4 RAW 规则的作用如下：

- 开头是一条已禁用的接受规则，注释为“enable for transparent firewall”。启用该规则即可关闭 RAW 过滤，而无需禁用所有 RAW 规则。
- 接受 DHCP discover 数据包。大多数 DHCP 数据包不会被 IP 防火墙看到，但其中一些会被看到，因此务必确保它们被接受。
- 丢弃源地址为 bogon 地址的数据包。
- 丢弃源地址和目的地址无效的数据包。
- 丢弃来自 WAN、源地址不是全局可路由地址的数据包。
- 丢弃来自 WAN、发往 192.168.88.0/24 网络的数据包。如果 WAN 侧有人知晓内部网络，此规则可保护客户端。
- 丢弃来自 LAN、源地址不在 192.168.88.0/24 中的数据包。
- 丢弃无效的 ICMP、UDP 和 TCP 数据包。
- 接受来自 WAN 和 LAN 的其他所有数据包。
- 接受路由器各接口之间的本地流量。
- 丢弃其他所有数据包，从而保护之后添加的、不在列表中的接口（例如到服务提供商的 PPPoE 连接）。

:::warning
如果路由器的 WAN 网络使用私有地址，例如位于执行 NAT 的另一台路由器之后，或使用运营商级 NAT（100.64.0.0/10）的 ISP，则“drop non global from WAN”规则会丢弃来自该网络地址的所有数据包，例如上游路由器的 DNS 应答。在此类网络中禁用该规则，或从 `not_global_ipv4` 列表中移除该 WAN 网络的地址范围。
:::

```ros
/ip/firewall/raw
add chain=prerouting action=accept disabled=yes \
    comment="defconf: enable for transparent firewall"
add chain=prerouting action=accept protocol=udp \
    src-address=0.0.0.0 src-port=68 \
    dst-address=255.255.255.255 dst-port=67 in-interface-list=LAN \
    comment="defconf: accept DHCP discover"
add chain=prerouting action=drop src-address-list=bad_ipv4 \
    comment="defconf: drop bogon IP's"
add chain=prerouting action=drop dst-address-list=bad_ipv4 \
    comment="defconf: drop bogon IP's"
add chain=prerouting action=drop src-address-list=bad_src_ipv4 \
    comment="defconf: drop bogon IP's"
add chain=prerouting action=drop dst-address-list=bad_dst_ipv4 \
    comment="defconf: drop bogon IP's"
add chain=prerouting action=drop src-address-list=not_global_ipv4 \
    in-interface-list=WAN comment="defconf: drop non global from WAN"
add chain=prerouting action=drop in-interface-list=WAN \
    dst-address=192.168.88.0/24 \
    comment="defconf: drop forward to local lan from WAN"
add chain=prerouting action=drop in-interface-list=LAN \
    src-address=!192.168.88.0/24 \
    comment="defconf: drop local if not from default IP range"
add chain=prerouting action=drop protocol=udp port=0 \
    comment="defconf: drop bad UDP"
add chain=prerouting action=jump jump-target=icmp4 protocol=icmp \
    comment="defconf: jump to ICMP chain"
add chain=prerouting action=jump jump-target=bad_tcp protocol=tcp \
    comment="defconf: jump to TCP chain"
add chain=prerouting action=accept in-interface-list=LAN \
    comment="defconf: accept everything else from LAN"
add chain=prerouting action=accept in-interface-list=WAN \
    comment="defconf: accept everything else from WAN"
add chain=prerouting action=accept src-address-type=local \
    comment="defconf: accept local traffic between router interfaces"
add chain=prerouting action=drop comment="defconf: drop the rest"
```

这些规则还使用了另外两个链。`bad_tcp` 链会丢弃已知无效的 TCP 数据包：

```ros
/ip/firewall/raw
add chain=bad_tcp action=drop protocol=tcp \
    tcp-flags=!fin,!syn,!rst,!ack comment="defconf: TCP flag filter"
add chain=bad_tcp action=drop protocol=tcp tcp-flags=fin,syn \
    comment=defconf
add chain=bad_tcp action=drop protocol=tcp tcp-flags=fin,rst \
    comment=defconf
add chain=bad_tcp action=drop protocol=tcp tcp-flags=fin,!ack \
    comment=defconf
add chain=bad_tcp action=drop protocol=tcp tcp-flags=fin,urg \
    comment=defconf
add chain=bad_tcp action=drop protocol=tcp tcp-flags=syn,rst \
    comment=defconf
add chain=bad_tcp action=drop protocol=tcp tcp-flags=rst,urg \
    comment=defconf
add chain=bad_tcp action=drop protocol=tcp port=0 \
    comment="defconf: TCP port 0 drop"
```

`icmp4` 链仅接受列出的 ICMP 类型，并对回显请求和回显应答进行限制。这种严格的 ICMP 过滤适用于非常严格的防火墙。大多数情况下并无必要，而且会增加路由器 CPU 的负载。

```ros
/ip/firewall/raw
add chain=icmp4 action=accept protocol=icmp icmp-options=0:0 \
    limit=5,10:packet comment="defconf: echo reply"
add chain=icmp4 action=accept protocol=icmp icmp-options=3:0 \
    comment="defconf: net unreachable"
add chain=icmp4 action=accept protocol=icmp icmp-options=3:1 \
    comment="defconf: host unreachable"
add chain=icmp4 action=accept protocol=icmp icmp-options=3:2 \
    comment="defconf: protocol unreachable"
add chain=icmp4 action=accept protocol=icmp icmp-options=3:3 \
    comment="defconf: port unreachable"
add chain=icmp4 action=accept protocol=icmp icmp-options=3:4 \
    comment="defconf: fragmentation needed"
add chain=icmp4 action=accept protocol=icmp icmp-options=8:0 \
    limit=5,10:packet comment="defconf: echo"
add chain=icmp4 action=accept protocol=icmp icmp-options=11:0-255 \
    comment="defconf: time exceeded"
add chain=icmp4 action=drop protocol=icmp \
    comment="defconf: drop other icmp"
```

### IPv6 地址列表 {#ipv6-address-lists}

立即丢弃的 IPv6 地址：

```ros
/ipv6/firewall/address-list
add list=bad_ipv6 address=::1/128 comment="defconf: RFC6890 lo"
add list=bad_ipv6 address=::ffff:0:0/96 \
    comment="defconf: RFC6890 IPv4 mapped"
add list=bad_ipv6 address=2001::/23 comment="defconf: RFC6890"
add list=bad_ipv6 address=2001:db8::/32 \
    comment="defconf: RFC6890 documentation"
add list=bad_ipv6 address=2001:10::/28 comment="defconf: RFC6890 orchid"
add list=bad_ipv6 address=::/96 comment="defconf: ipv4 compat"
```

非全局可路由的 IPv6 地址：

```ros
/ipv6/firewall/address-list
add list=not_global_ipv6 address=100::/64 \
    comment="defconf: RFC6890 Discard-only"
add list=not_global_ipv6 address=2001::/32 \
    comment="defconf: RFC6890 TEREDO"
add list=not_global_ipv6 address=2001:2::/48 \
    comment="defconf: RFC6890 Benchmark"
add list=not_global_ipv6 address=fc00::/7 \
    comment="defconf: RFC6890 Unique-Local"
```

作为目的地址和源地址均无效的地址：

```ros
/ipv6/firewall/address-list
add list=bad_dst_ipv6 address=::/128 comment="defconf: unspecified"
add list=bad_src_ipv6 address=::/128 comment="defconf: unspecified"
add list=bad_src_ipv6 address=ff00::/8 comment="defconf: multicast"
```

### IPv6 RAW 规则 {#ipv6-raw-rules}

IPv6 RAW 规则的作用如下：

- 开头是一条禁用的 accept 规则。启用该规则即可关闭 RAW 过滤，而无需禁用所有 RAW 规则。
- 接受主机从未指定地址发送的邻居请求，以检查其地址是否未被使用。
- 丢弃带有 bogon 地址的数据包。
- 丢弃源地址和目的地址无效的数据包。
- 丢弃来自 WAN 且源地址不是全局可路由的数据包。
- 丢弃无效的 ICMPv6。
- 接受链路本地多播范围，并丢弃其他多播目的地址。
- 接受来自 WAN 和 LAN 的其余所有流量。
- 丢弃其余所有流量，从而保护之后添加且不在列表中的接口（例如，到服务提供商的 PPPoE 连接）。

```ros
/ipv6/firewall/raw
add chain=prerouting action=accept disabled=yes \
    comment="defconf: enable for transparent firewall"
add chain=prerouting action=accept protocol=icmpv6 \
    icmp-options=135 src-address=::/128 \
    dst-address=ff02:0:0:0:0:1:ff00::/104 \
    comment="defconf: RFC4291, section 2.7.1"
add chain=prerouting action=drop src-address-list=bad_ipv6 \
    comment="defconf: drop bogon IP's"
add chain=prerouting action=drop dst-address-list=bad_ipv6 \
    comment="defconf: drop bogon IP's"
add chain=prerouting action=drop src-address-list=bad_src_ipv6 \
    comment="defconf: drop packets with bad SRC ipv6"
add chain=prerouting action=drop dst-address-list=bad_dst_ipv6 \
    comment="defconf: drop packets with bad dst ipv6"
add chain=prerouting action=drop src-address-list=not_global_ipv6 \
    in-interface-list=WAN comment="defconf: drop non global from WAN"
add chain=prerouting action=jump jump-target=icmp6 protocol=icmpv6 \
    comment="defconf: jump to ICMPv6 chain"
add chain=prerouting action=accept dst-address=ff02::/16 \
    comment="defconf: accept local multicast scope"
add chain=prerouting action=drop dst-address=ff00::/8 \
    comment="defconf: drop other multicast destinations"
add chain=prerouting action=accept in-interface-list=WAN \
    comment="defconf: accept everything else from WAN"
add chain=prerouting action=accept in-interface-list=LAN \
    comment="defconf: accept everything else from LAN"
add chain=prerouting action=drop comment="defconf: drop the rest"
```

`icmp6` 链与 `icmp4` 链一样严格：在大多数情况下并非必需，而且会增加路由器 CPU 的负载。该链的第一条规则会丢弃发往链路本地地址且跳数限制不为 255 的 ICMPv6 数据包。操作系统发送数据包时使用不同的默认跳数限制，因此当发送方不使用 255 时，该规则也会丢弃发往路由器链路本地地址的 Ping。邻居请求、邻居通告和路由器通告会在每个接口上被接受，因为路由器在 WAN 侧也需要通过这些报文访问邻居。路由器请求和反向邻居发现仅从 LAN 接受。

```ros
/ipv6/firewall/raw
add chain=icmp6 action=drop protocol=icmpv6 dst-address=fe80::/10 \
    hop-limit=not-equal:255 \
    comment="defconf: rfc4890 drop ll if hop-limit!=255"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=1:0-255 \
    comment="defconf: dst unreachable"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=2:0-255 \
    comment="defconf: packet too big"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=3:0-1 \
    comment="defconf: limit exceeded"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=4:0-2 \
    comment="defconf: bad header"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=144:0-255 \
    comment="defconf: Mobile home agent address discovery"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=145:0-255 \
    comment="defconf: Mobile home agent address discovery"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=146:0-255 \
    comment="defconf: Mobile prefix solic"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=147:0-255 \
    comment="defconf: Mobile prefix advert"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=128:0-255 \
    limit=5,10:packet comment="defconf: echo request limit 5,10"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=129:0-255 \
    limit=5,10:packet comment="defconf: echo reply limit 5,10"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=133:0-255 \
    hop-limit=equal:255 in-interface-list=LAN limit=5,10:packet \
    comment="defconf: rfc4890 router solic limit 5,10 only LAN"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=134:0-255 \
    hop-limit=equal:255 limit=5,10:packet \
    comment="defconf: rfc4890 router advert limit 5,10"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=135:0-255 \
    hop-limit=equal:255 limit=5,10:packet \
    comment="defconf: rfc4890 neighbor solic limit 5,10"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=136:0-255 \
    hop-limit=equal:255 limit=5,10:packet \
    comment="defconf: rfc4890 neighbor advert limit 5,10"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=141:0-255 \
    hop-limit=equal:255 in-interface-list=LAN limit=5,10:packet \
    comment="defconf: rfc4890 inverse ND solic limit 5,10 only LAN"
add chain=icmp6 action=accept protocol=icmpv6 icmp-options=142:0-255 \
    hop-limit=equal:255 in-interface-list=LAN limit=5,10:packet \
    comment="defconf: rfc4890 inverse ND advert limit 5,10 only LAN"
add chain=icmp6 action=drop protocol=icmpv6 \
    comment="defconf: drop other icmp"
```

## 检查防火墙 {#check-the-firewall}

丢弃规则的计数器显示防火墙拦截了哪些流量。在此输出中，WAN 侧的一台主机向路由器发送了源地址为私有地址的数据包，并发送了发往 LAN 网络地址的数据包：

```ros
[admin@MikroTik] > /ip/firewall/raw/print stats where action=drop and packets>0
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION  BYTES  PACKETS
;;; defconf: drop non global from WAN
0 prerouting  drop      168        3
;;; defconf: drop forward to local lan from WAN
1 prerouting  drop      168        3
```

`/ip/firewall/filter/print stats`、`/ipv6/firewall/raw/print stats` 和 `/ipv6/firewall/filter/print stats` 显示其他表的计数器。还要确认 LAN 设备可以访问互联网，并且路由器不会响应来自 WAN 侧对其管理端口的连接。

如果 RAW 规则拦截了你需要的流量，请启用第一条 RAW 规则。该规则接受所有数据包，因此其他 RAW 规则不会被使用，而 filter 规则仍会保护路由器和客户端。IPv6 RAW 表有自己的一条规则，带有相同的注释。

```ros
/ip/firewall/raw
enable [find comment="defconf: enable for transparent firewall"]
```

以下规则对正常流量的影响：

- `icmp4` 和 `icmp6` 链中的 echo 规则将路由器接收到的所有 echo request 和 echo reply（包括转发的）限制为每秒 5 个数据包，突发值为 10。间隔较短的 Ping，或同时来自多台设备的 Ping，会丢失数据包。该限制由所有发送方共享，包括路由器自身发出的 Ping（例如用于检查网关的 Ping）。
- LAN 中的 IPv6 主机会应答来自 WAN 侧的 Ping，因为 forward 链接受 ICMPv6。它还接受发往 LAN 主机的 IKE、AH、ESP 和 HIP。来自 WAN 侧到 LAN 主机的其他新连接会被丢弃。
