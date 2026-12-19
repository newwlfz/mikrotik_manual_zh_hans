---
sidebar_key: "virtual-private-networks/ipsec/firewall-and-routing"
sidebar_position: 5
title: "IPsec 的防火墙与路由"
description: "RouterOS 中 IPsec 的防火墙和路由：允许 IKE 和 ESP，仅接受经由 IPsec 到达的流量，通过策略丢弃未加密流量，并让隧道使用指定的 WAN 链路或公网地址。"
tags:
  - 'ipsec'
  - 'firewall'
  - 'routing'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/firewall-and-routing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "IPsec 的防火墙与路由"
---

本页介绍 IPsec 所需的防火墙规则、仅接受加密流量的方法，以及路由器具有多条 WAN 链路或多个公网地址时的处理方式。

## 允许 IKE 和 ESP {#allow-ike-and-esp}

IPsec 在两台路由器之间使用以下数据包：

- 用于 IKE 的 UDP 端口 500。
- 用于 IKE 和加密流量的 UDP 端口 4500，当两侧之间存在 NAT 时使用（NAT 穿透）。
- 用于无 NAT 时加密流量的 IP 协议 50（ESP），或协议 51（AH）。

当这些数据包来自互联网时，默认防火墙会将其丢弃。请在默认丢弃规则之前接受它们：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=udp dst-port=500,4500 \
    in-interface-list=WAN comment="accept IKE" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept protocol=ipsec-esp \
    in-interface-list=WAN comment="accept IPsec ESP" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

对于通往一个已知路由器的隧道，请在两条规则中都添加 `src-address` 并填入该路由器的地址。

## 仅接受经过 IPsec 的流量 {#accept-only-traffic-that-came-through-ipsec}

有时某项服务只能通过 IPsec 访问。例如，启用 IPsec 的 L2TP 服务器不得接受未加密的 L2TP 连接。有以下三种方法：

- 防火墙的 IPsec 策略匹配器。
- 在动态策略之下添加一条动作为 `discard` 的 IPsec 策略。这适用于 road warrior 场景，其中的策略是动态生成的。
- 在 mangle 中于加密前设置、并在防火墙中于解密后匹配的 DSCP 值或优先级。

### IPsec 策略匹配器 {#ipsec-policy-matcher}

匹配器 `ipsec-policy` 包含方向和策略：`in,ipsec` 匹配通过 IPsec 到达且已解密的数据包，`in,none` 匹配未通过 IPsec 到达的数据包。防火墙看到的是解密之后的数据包，因此其他匹配器作用于内层数据包。

以下规则接受所有通过 IPsec 到达的数据包，并丢弃其余数据包：

```ros
/ip/firewall/filter
add chain=input action=accept in-interface-list=WAN \
    ipsec-policy=in,ipsec comment="accept IPsec traffic"
add chain=input action=drop in-interface-list=WAN log=yes \
    comment="drop all"
```

将 IKE 和 ESP 的规则放在这些规则之前，否则无法建立隧道。使用默认防火墙时，通过 `place-before=[find comment="defconf: drop all not coming from LAN"]` 添加接受规则；默认配置中的丢弃规则随后会执行丢弃。

要仅接受来自某一个地址并通过 IPsec 的 GRE 数据包，并丢弃其余数据包：

```ros
/ip/firewall/filter
add chain=input action=accept in-interface-list=WAN \
    ipsec-policy=in,ipsec protocol=gre src-address=192.168.33.1
add chain=input action=drop in-interface-list=WAN log=yes \
    comment="drop all"
```

对于 L2TP 服务器，服务器的 `use-ipsec=required` 无需防火墙规则即可实现此目的：请参阅 [L2TP](/docs/virtual-private-networks/l2tp)。若使用防火墙规则，要仅接受通过 IPsec 的 L2TP：

```ros
/ip/firewall/filter
add chain=input action=accept in-interface-list=WAN \
    ipsec-policy=in,ipsec protocol=udp dst-port=1701 \
    comment="accept L2TP over IPsec"
add chain=input action=drop in-interface-list=WAN protocol=udp \
    dst-port=1701 log=yes comment="drop L2TP without IPsec"
```

默认配置在 `forward` 链中具有相同的匹配器：其规则接受从 IPsec 隧道流出或流入 IPsec 隧道的转发流量。

### 丢弃策略 {#discard-policy}

`action=discard` 的策略会丢弃与之匹配的数据包。动态策略位于其上方并具有优先级，因此已连接客户端的流量会被加密，而没有隧道的同类流量会被丢弃。此示例适用于在公网地址 203.0.113.1 上启用 IPsec 的 L2TP 服务器。此时路由器会丢弃未加密的 L2TP 流量：

```ros
/ip/ipsec/policy/add src-address=203.0.113.1 dst-address=0.0.0.0/0 \
    sa-src-address=203.0.113.1 protocol=udp src-port=1701 \
    tunnel=yes action=discard
```

:::warning
策略顺序很重要。丢弃策略必须位于动态策略下方：如有必要，将其移到策略模板下方。
:::

当客户端连接时，其动态策略位于丢弃策略上方。以下输出来自地址为 1.1.1.1 的服务器：

```ros
[admin@rack2_10g1] /ip/ipsec/policy> print
Flags: T - template, X - disabled, D - dynamic, I - inactive, * - default
0 T * group=default src-address=::/0 dst-address=::/0 protocol=all
proposal=default template=yes

1 D src-address=1.1.1.1/32 src-port=1701 dst-address=10.5.130.71/32
dst-port=any protocol=udp action=encrypt level=require
ipsec-protocols=esp tunnel=no sa-src-address=1.1.1.1
sa-dst-address=10.5.130.71

2 src-address=1.1.1.1/32 src-port=1701 dst-address=0.0.0.0/0
dst-port=any protocol=udp action=discard level=unique
ipsec-protocols=esp tunnel=yes sa-src-address=1.1.1.1
sa-dst-address=0.0.0.0 proposal=default manual-sa=none
```

## 指定 WAN 链路或地址 {#use-a-certain-wan-link-or-address}

对等体的 `local-address` 设置隧道的源地址。它不用于选择路由：IPsec 与路由器的其他服务一样，使用主路由表。在具有多条 WAN 链路或多个地址的路由器上，需要更多配置。否则日志中会显示 `phase1 negotiation failed due to time up`。

### 使用其他路由表 {#another-routing-table}

在本示例中，路由器有两条默认路由，一条位于主路由表中，另一条位于 `backup` 表中，且隧道必须使用备份链路：

```ros
[admin@pair_r1] > /ip/route/print detail 
Flags: X - disabled, A - active, D - dynamic, C - connect, S - static, r - rip, b - bgp, o - ospf, m - mme, B - blackhole, U - unreachable, P - prohibit 
0 A S dst-address=0.0.0.0/0 gateway=10.155.107.1 gateway-status=10.155.107.1 reachable via ether1 distance=1 scope=30 target-scope=10 routing-mark=backup 

1 A S dst-address=0.0.0.0/0 gateway=172.22.2.115 gateway-status=172.22.2.115 reachable via ether2 distance=1 scope=30 target-scope=10 

2 ADC dst-address=10.155.107.0/25 pref-src=10.155.107.8 gateway=ether1 gateway-status=ether1 reachable distance=0 scope=10 

3 ADC dst-address=172.22.2.0/24 pref-src=172.22.2.114 gateway=ether2 gateway-status=ether2 reachable distance=0 scope=10 

4 ADC dst-address=192.168.1.0/24 pref-src=192.168.1.1 gateway=bridge-local gateway-status=ether2 reachable distance=0 scope=10 

[admin@pair_r1] > /ip/firewall/nat/print 
Flags: X - disabled, I - invalid, D - dynamic 
0 chain=srcnat action=masquerade out-interface=ether1 log=no log-prefix="" 

1 chain=srcnat action=masquerade out-interface=ether2 log=no log-prefix="" 
```

对端、策略和 NAT 绕过规则使用备用链路的地址：

```ros
/ip/ipsec/peer/add name=site2 address=10.155.130.136/32 \
    local-address=10.155.107.8
/ip/ipsec/identity/add peer=site2 secret=Example-psk-1
/ip/ipsec/policy/add peer=site2 tunnel=yes \
    src-address=192.168.1.0/24 dst-address=172.16.0.0/24
/ip/firewall/nat/add chain=srcnat action=accept place-before=0 \
    src-address=192.168.1.0/24 dst-address=172.16.0.0/24
```

路由器仍通过主表发送 IKE 数据包，其源地址与链路不匹配。使用 Mangle 规则将对端的 IKE 和 ESP 数据包打上标记，使其使用表 `backup`：

```ros
/ip/firewall/mangle
add chain=output action=mark-connection connection-mark=no-mark \
    dst-address=10.155.130.136 protocol=udp dst-port=500,4500 \
    new-connection-mark=ipsec passthrough=yes
add chain=output action=mark-connection connection-mark=no-mark \
    dst-address=10.155.130.136 protocol=ipsec-esp \
    new-connection-mark=ipsec passthrough=yes
add chain=output action=mark-routing connection-mark=ipsec \
    new-routing-mark=backup passthrough=no
```

### 一个接口上的多个地址 {#several-addresses-on-one-interface}

在此示例中，公网接口拥有同一网络的多个地址，并且有一条针对该接口的 masquerade 规则。隧道必须使用其中一个地址：

```ros
[admin@pair_r1] > /ip/address/print 
Flags: X - disabled, I - invalid, D - dynamic 
# ADDRESS NETWORK INTERFACE
0 192.168.1.1/24 192.168.1.0 bridge-local
1 172.22.2.1/24 172.22.2.0 ether1
2 172.22.2.2/24 172.22.2.0 ether1
3 172.22.2.3/24 172.22.2.0 ether1

[admin@pair_r1] > /ip/route/print 
Flags: X - disabled, A - active, D - dynamic, C - connect, S - static, r - rip, b - bgp, o - ospf, m - mme, B - blackhole, U - unreachable, P - prohibit 
# DST-ADDRESS PREF-SRC GATEWAY DISTANCE
1 A S 0.0.0.0/0 172.22.2.115 1
3 ADC 172.22.2.0/24 172.22.2.1 ether1 0
4 ADC 192.168.1.0/24 192.168.1.1 bridge-local 0

[admin@pair_r1] /ip/firewall/nat> print 
Flags: X - disabled, I - invalid, D - dynamic 
0 chain=srcnat action=masquerade out-interface=ether1 log=no log-prefix="" 
```

对端和策略使用该地址：

```ros
/ip/ipsec/peer/add name=site2 address=10.155.130.136/32 \
    local-address=172.22.2.3
/ip/ipsec/identity/add peer=site2 secret=Example-psk-1
/ip/ipsec/policy/add peer=site2 tunnel=yes \
    src-address=192.168.1.0/24 dst-address=172.16.0.0/24
/ip/firewall/nat/add chain=srcnat action=accept place-before=0 \
    src-address=192.168.1.0/24 dst-address=172.16.0.0/24
```

masquerade 规则会将 IKE 连接的源地址更改为已连接路由的首选源地址，该地址与 `local-address` 中的地址不同。不要对 IKE 数据包进行 masquerade：

```ros
/ip/firewall/nat/add chain=srcnat action=accept protocol=udp \
    src-port=500,4500 place-before=0
```

:::note
本节中的路由和地址输出采用较旧的打印格式。
:::

## 阅读更多 {#read-more}

- [IPsec](/docs/virtual-private-networks/ipsec)：IKE 的工作原理、菜单和算法
- [站点到站点隧道](/docs/virtual-private-networks/ipsec/site-to-site)：NAT 绕过和 FastTrack
- [过滤器](/docs/firewall-and-quality-of-service/firewall/filter)
- [故障排除](/docs/virtual-private-networks/ipsec/troubleshooting)
