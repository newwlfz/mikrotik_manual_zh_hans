---
sidebar_key: "firewall-and-quality-of-service/user-guides/building-advanced-firewall"
sidebar_position: 2
title: "Building Advanced Firewall"
description: 'This page guides building an advanced firewall on MikroTik RouterOS by configuring interface lists, filtering rules for IPv4 and IPv6, accepting ICMP/DHCPv6 while blocking invalid addresses, and managing traffic flows between WAN and LAN interfaces.'
tags:
  - 'firewall'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/user-guides/building-advanced-firewall
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

The devices of the local network need source NAT to reach the Internet. The example uses `masquerade`, which works with a WAN address that changes. See [NAT](/docs/firewall-and-quality-of-service/firewall/nat) for the difference between `masquerade` and `src-nat`.

```ros
/ip/firewall/nat
add chain=srcnat action=accept ipsec-policy=out,ipsec disabled=yes \
    comment="defconf: accept all that matches IPSec policy"
add chain=srcnat action=masquerade out-interface-list=WAN \
    comment="defconf: masquerade"
```

The disabled policy matcher rule has the same purpose as in the filter rules. IPsec traffic must be excluded from NAT, except when the IPsec policy is configured to match the NATed address. Enable this rule when the router uses IPsec tunnels.

## RAW filtering

### IPv4 address lists

The RAW rules need several address lists. RFC 6890 is the reference.

The first list has the IPv4 addresses that cannot be used as a source or destination address at all. A packet with such an address is dropped.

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

The second list has the IPv4 addresses that are not routed globally.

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

The last two lists have the addresses that cannot be used as a source address (`bad_src_ipv4`) and the addresses that cannot be used as a destination address (`bad_dst_ipv4`).

```ros
/ip/firewall/address-list
add list=bad_src_ipv4 address=224.0.0.0/4 comment="defconf: multicast"
add list=bad_src_ipv4 address=255.255.255.255/32 \
    comment="defconf: RFC6890"
add list=bad_dst_ipv4 address=0.0.0.0/8 comment="defconf: RFC6890"
add list=bad_dst_ipv4 address=224.0.0.0/4 comment="defconf: RFC6890"
```

:::warning
The `bad_dst_ipv4` list contains the multicast range, so the RAW rules drop all packets with a multicast destination, also the ones that are sent to the router itself. If the router runs a service that receives multicast, for example OSPF, VRRP, IGMP proxy, UPnP or mDNS, or if the network needs multicast forwarding, disable this entry or accept the packets of the service before the drop rule.
:::

### IPv4 RAW rules

The IPv4 RAW rules do the following:

- A disabled accept rule at the start, with the comment "enable for transparent firewall". Enable it to switch the RAW filtering off without disabling all RAW rules.
- Accept DHCP discover packets. Most DHCP packets are not seen by the IP firewall, but some of them are, so make sure that they are accepted.
- Drop packets with bogon addresses.
- Drop packets with invalid source and destination addresses.
- Drop packets from the WAN with a source address that is not globally routable.
- Drop packets from the WAN that are sent to the 192.168.88.0/24 network. This protects the clients if somebody on the WAN side knows the internal network.
- Drop packets from the LAN with a source address that is not in 192.168.88.0/24.
- Drop bad ICMP, UDP and TCP.
- Accept everything else that comes from the WAN and the LAN.
- Accept local traffic between the interfaces of the router.
- Drop everything else, so that an interface that is added later (for example, a PPPoE connection to the service provider) and is not in a list is protected.

:::warning
If the WAN network of the router uses private addresses, for example behind another router that does NAT or with an ISP that uses carrier-grade NAT (100.64.0.0/10), the rule "drop non global from WAN" drops all packets that come from the addresses of that network, for example the DNS replies of the upstream router. Disable the rule in such a network, or remove the range of the WAN network from the `not_global_ipv4` list.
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

The rules use two more chains. The `bad_tcp` chain drops TCP packets that are known to be invalid:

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

The `icmp4` chain accepts only the listed ICMP types and limits the echo requests and echo replies. Such strict ICMP filtering is for a very strict firewall. In most cases it is not necessary, and it adds load to the CPU of the router.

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

### IPv6 address lists

The IPv6 addresses that are dropped at once:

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

The IPv6 addresses that are not globally routable:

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

The addresses that are invalid as a destination address and as a source address:

```ros
/ipv6/firewall/address-list
add list=bad_dst_ipv6 address=::/128 comment="defconf: unspecified"
add list=bad_src_ipv6 address=::/128 comment="defconf: unspecified"
add list=bad_src_ipv6 address=ff00::/8 comment="defconf: multicast"
```

### IPv6 RAW rules

The IPv6 RAW rules do the following:

- A disabled accept rule at the start. Enable it to switch the RAW filtering off without disabling all RAW rules.
- Accept the neighbor solicitation that a host sends from the unspecified address to check that its address is not in use.
- Drop packets with bogon addresses.
- Drop packets with invalid source and destination addresses.
- Drop packets from the WAN with a source address that is not globally routable.
- Drop bad ICMPv6.
- Accept the link-local multicast scope and drop other multicast destinations.
- Accept everything else that comes from the WAN and the LAN.
- Drop everything else, so that an interface that is added later (for example, a PPPoE connection to the service provider) and is not in a list is protected.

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

The `icmp6` chain is as strict as the `icmp4` chain: in most cases it is not necessary, and it adds load to the CPU of the router. The first rule of the chain drops ICMPv6 packets to link-local addresses with a hop limit other than 255. Operating systems send packets with different default hop limits, so this rule also drops a ping to the link-local address of the router when the sender does not use 255. Neighbor solicitations, neighbor advertisements and router advertisements are accepted on every interface, because the router needs them to reach its neighbors on the WAN side too. Router solicitations and inverse neighbor discovery are accepted only from the LAN.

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

## Check the firewall

The counters of the drop rules show what the firewall stops. In this output, a host on the WAN side has sent packets with a private source address to the router, and packets to an address of the LAN network:

```ros
[admin@MikroTik] > /ip/firewall/raw/print stats where action=drop and packets>0
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION  BYTES  PACKETS
;;; defconf: drop non global from WAN
0 prerouting  drop      168        3
;;; defconf: drop forward to local lan from WAN
1 prerouting  drop      168        3
```

`/ip/firewall/filter/print stats`, `/ipv6/firewall/raw/print stats` and `/ipv6/firewall/filter/print stats` show the counters of the other tables. Check also that a LAN device reaches the Internet, and that the router does not answer a connection to its management ports from the WAN side.

If the RAW rules stop traffic that you need, enable the first RAW rule. It accepts every packet, so the other RAW rules are not used, and the filter rules still protect the router and the clients. The IPv6 RAW table has its own rule with the same comment.

```ros
/ip/firewall/raw
enable [find comment="defconf: enable for transparent firewall"]
```

What the rules mean for normal traffic:

- The echo rules of the `icmp4` and `icmp6` chains limit all echo requests and all echo replies that the router receives, also the forwarded ones, to 5 packets per second with a burst of 10. A ping with a short interval, or pings from several devices at the same time, lose packets. The limit is shared by all senders, also by the pings that the router sends itself, for example to check a gateway.
- IPv6 hosts in the LAN answer pings from the WAN side, because the forward chain accepts ICMPv6. It also accepts IKE, AH, ESP and HIP to the LAN hosts. Other new connections from the WAN side to the LAN hosts are dropped.
