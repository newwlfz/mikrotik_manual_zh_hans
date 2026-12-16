---
title: "Ping"
description: 'The RouterOS ping tool: check that a host or the internet is reachable, read the status of each reply, find the path MTU, ping from a chosen address, interface or VRF, reach hosts that block ICMP with ARP and ND ping, discover IPv6 hosts, ping MAC addresses and use ping in scripts.'
tags:
  - 'icmp'
  - 'ping'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/ping
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T03:36:19.340Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

Ping 检查主机是否应答，以及应答耗时。路由器向主机发送 Internet Control Message Protocol (ICMP) 回显请求 (type 8)，主机逐一以回显回复 (type 0) 应答。请求与其回复之间的时间即往返时间。若回复未在 `interval` 时间内到达（默认 1 秒），则该请求报告为超时。

每条回复还显示其生存时间 (TTL)。每个转发数据包的路由器都会将 TTL 减 1，TTL 耗尽的数据包将被丢弃。TTL 列显示回复到达时的 TTL，因此可大致判断该回复经过了多少个路由器：大多数系统发送时使用 TTL 64、128 或 255，因此到达时 TTL 为 62 的回复经过了两个路由器。路由器发送自身请求时使用 TTL 255 (IPv4) 或跳数限制 64 (IPv6)。

`/ping` 是 `/tool/ping` 的简写形式。使用 [Traceroute](/docs/diagnostics-monitoring-and-troubleshooting/traceroute) 查找数据包在路径中停止的位置。

## 检查主机是否可达 {#check-that-a-host-is-reachable}

检查互联网连接时，先 Ping 公网地址，再 Ping 域名：

```ros
/ping 1.1.1.1 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 1.1.1.1                                    56  60 1ms45us
    1 1.1.1.1                                    56  60 1ms89us
    2 1.1.1.1                                    56  60 1ms163us
    sent=3 received=3 packet-loss=0% min-rtt=1ms45us avg-rtt=1ms99us max-rtt=1ms163us
```

```ros
/ping mikrotik.com count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 159.148.172.205                            56  55 1ms582us
    1 159.148.172.205                            56  55 1ms450us
    2 159.148.172.205                            56  55 1ms513us
    sent=3 received=3 packet-loss=0% min-rtt=1ms450us avg-rtt=1ms515us max-rtt=1ms582us
```

路由器使用自身的 [DNS](/docs/network-management/dns) 设置解析名称。当地址有响应而名称无响应时，说明连接正常，故障出在 DNS 配置。名称无法解析时，将返回 `failure: resolve failed`；请参阅 DNS 页面中的 [检查与故障排除](/docs/network-management/dns#check-and-troubleshoot)。在 [WinBox](/docs/management-tools/winbox) 4 和 [WebFig](/docs/management-tools/webfig) 中，Tools > Ping 会将名称发送至路由器，由路由器使用其 DNS 进行解析；WinBox 3 则在运行它的计算机上解析名称。

每行对应一条回复：

- `SEQ` - 该行对应的请求编号。
- `HOST` - 回复来源地址：目标主机，或路径中发送错误信息的路由器。
- `SIZE` - 接收数据包的大小，以字节为单位。
- `TTL` - 接收数据包的 TTL。
- `TIME` - 往返时间。
- `STATUS` - IPv4 回复时为空，IPv6 回复时为 `echo reply`；否则显示错误原因。

最后一行汇总本次运行结果：已发送的请求数、已收到的回复数、丢失请求的比例，以及最短、平均和最长往返时间。未指定 `count` 时，Ping 将持续运行，直到用 <kbd>Control</kbd>+<kbd>C</kbd> 停止。

## 读取状态列 {#read-the-status-column}

| 状态 | 含义 |
| :-- | :-- |
| `timeout` | 在 `interval` 时间内未收到任何回复。主机停机、未响应 Ping、路径上的防火墙丢弃请求或回复，或往返时间超过 `interval`。 |
| `net unreachable` | `HOST` 中显示的路由器没有到目标网络的路由，或者该路由器上的防火墙规则以默认的 `reject` 动作拒绝了该数据包。 |
| `host unreachable` | `HOST` 中显示的路由器报告无法到达该主机，或该路由器上的防火墙规则以 `reject-with=icmp-host-unreachable` 拒绝了该数据包。 |
| `admin prohibited` | `HOST` 中显示的路由器上的防火墙规则以 `reject-with=icmp-admin-prohibited` 拒绝了该数据包。Traceroute 将同一响应显示为 `packet filtered`。 |
| `TTL exceeded` | `HOST` 中显示的路由器上 TTL 已耗尽。通常是路由环路。 |
| `fragmentation needed and DF set` | `HOST` 中显示的路由器必须通过 MTU 更小的链路转发该数据包，而 Don't Fragment 标志阻止了转发。 |
| `packet too large and cannot be fragmented` | 该数据包大于出接口的 MTU，或大于该路由器已学习的路径 MTU，且已设置 Don't Fragment 标志。 |
| `no route to host` | 该路由器没有到该地址的路由。对于 ND Ping，该地址不在直连子网中。 |
| `echo reply` | IPv6 回显回复。IPv4 回复的状态为空。 |

路由环路会在两台路由器之间来回发送数据包，直到 TTL 耗尽。TTL 首次耗尽的路由器会报告这一错误：

```ros
/ping 198.51.100.10 count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 203.0.113.1                                84  64 20ms894us  TTL exceeded
    1 203.0.113.1                                84  64 20ms404us  TTL exceeded
    sent=2 received=0 packet-loss=100%
```

## 查找路径 MTU {#find-the-path-mtu}

若路径中某条链路的最大传输单元（MTU）小于其前后链路，例如 PPPoE 连接或隧道中的链路，小数据包可以通过，大数据包会被丢失：Ping 正常，但网页只能部分加载，文件传输停滞。查找能够通过该路径的最大数据包时，使用 Don't Fragment 标志执行 Ping。从 1500 开始，对于 PPPoE 连接从 1492 开始，并减小 `size`，直至收到回复：收到回复的最大值即为路径 MTU。

`size` 为整个 IP 数据包的大小，包括 IP 头部。`size=1500` 是 Ethernet 链路上的完整数据包，与 Windows 上的 `ping -l 1472` 和 Linux 上的 `ping -s 1472` 对应，后两者仅计算数据部分。对于 IPv6，头部为 40 字节，因此 `size=1500` 对应 `ping -s 1452`。

```ros
/ping 198.51.100.10 size=1500 do-not-fragment count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 203.0.113.6                               576  63 893us      fragmentation needed and DF set
    1                                                              packet too large and cannot be fragmented
    sent=2 received=0 packet-loss=100%
```

203.0.113.6 处的路由器拥有 MTU 较小的链路，并对第一个请求回复 `fragmentation needed and DF set`；`SIZE` 576 是该错误消息的大小，不是 MTU。该消息告知路由器该链路的 MTU，路由器会暂时记住该值，并将其保存为到达此目标地址的路径 MTU：此后发送更大的 Ping 时，数据包不会离开路由器，而是立即返回 `packet too large and cannot be fragmented`。当 `size` 大于出接口的 MTU 时，也会出现相同状态。

```ros
/ping 198.51.100.10 size=1401 do-not-fragment count=1
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0                                                              packet too large and cannot be fragmented
    sent=1 received=0 packet-loss=100%
```

```ros
/ping 198.51.100.10 size=1400 do-not-fragment count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 198.51.100.10                            1400  62 1ms347us
    1 198.51.100.10                            1400  62 1ms41us
    sent=2 received=2 packet-loss=0% min-rtt=1ms41us avg-rtt=1ms194us max-rtt=1ms347us
```

1400 是仍能收到回复的最大尺寸：路径 MTU 为 1400 字节。不使用 `do-not-fragment` 时，较大的 Ping 数据包会被分片并收到回复，因此无法显示 MTU 问题。当路径上的防火墙丢弃分片所需的消息时，超过路径 MTU 的 Ping 只会超时。

若要查看路径上哪台路由器的链路 MTU 较小，可运行 [带 `do-not-fragment` 的 Traceroute](/docs/diagnostics-monitoring-and-troubleshooting/traceroute#find-the-hop-with-the-smaller-mtu)。若要保持 TCP 连接通过此类链路正常工作，请使用 [Mangle 规则](/docs/firewall-and-quality-of-service/firewall/mangle#change-mss) 限制 TCP MSS。

## 从指定地址、接口或 VRF 发起 Ping {#ping-from-a-specific-address-interface-or-vrf}

默认情况下，路由器按照与其他流量相同的方式选择源地址：路由设置了 `pref-src` 时使用该地址，否则使用出接口地址。不过，测试所需的源地址并不总是该地址。例如，[IPsec](/docs/virtual-private-networks/ipsec) 站点到站点隧道仅承载两个 LAN 之间的流量：从路由器的 WAN 地址向远程 LAN 发送 Ping 时，该流量不符合 IPsec 策略，不会进入隧道。要测试该隧道，请从路由器的 LAN 地址发送 Ping：

```ros
/ping 192.168.2.10 src-address=192.168.88.1 count=3
```

`interface=` sets the interface the requests leave through. When no route through that interface covers the destination, the router treats the destination as directly connected there and sends ARP requests for it. ARP ping, ND ping to a global address and pings to IPv6 link-local addresses need `interface=`.

`vrf=` sends the ping in a [VRF](/docs/user-guides/routing-and-networking-protocols/vrf):

```ros
/ping 10.0.0.1 vrf=customer1 count=3
```

Only VRFs are accepted. A routing table that exists for policy routing is not a VRF, and the ping is refused with `input does not match any value of vrf`. To test such a table, set `src-address` to an address that a [routing rule](/docs/user-guides/routing-and-networking-protocols/policy-routing) sends to that table: the rules apply to the router's own pings.

## Find a host that does not answer ping

Many hosts drop ICMP echo requests, for example computers with their firewall turned on, so a working host can look like it is down:

```ros
/ping 192.168.88.20 count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.88.20                                                timeout
    1 192.168.88.20                                                timeout
    sent=2 received=0 packet-loss=100%
```

A host on the same subnet as the router must still answer ARP, or it cannot receive any traffic. With `arp-ping=yes`, the router sends ARP requests instead of ICMP echo requests, and `HOST` shows the MAC address of the host that answered. ARP ping works for IPv4 addresses on a directly connected subnet and needs `interface=`, the interface that has the router's address on that subnet (`bridge` in the default configuration); without it, the ping fails with `interface needs to be specified for arp ping`.

```ros
/ping 192.168.88.20 arp-ping=yes interface=bridge count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 FE:14:80:BE:47:5B                                 386us
    1 FE:14:80:BE:47:5B                                 346us
    sent=2 received=2 packet-loss=0% min-rtt=346us avg-rtt=366us max-rtt=386us
```

To find out which device has that MAC address, look it up in the [DHCP server leases](/docs/network-management/dhcp/server#leases) or on the device's label.

For IPv6, `nd-ping=yes` does the same with Neighbor Discovery: the router sends Neighbor Solicitations (NS) instead of ICMPv6 echo requests and counts a Neighbor Advertisement (NA) as a reply. It confirms that a host is present and that Neighbor Discovery works, even when ICMPv6 echo is filtered or turned off on the host. ND ping works only for addresses on a directly connected IPv6 subnet; an address on another subnet returns a `no route to host` error. A global address needs `interface=`, otherwise the ping fails with `interface needs to be specified for ND ping`; a link-local address carries the interface in its `%interface` suffix:

```ros
/ping fe80::fc14:80ff:febe:475b%ether1 nd-ping=yes count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 fe80::fc14:80ff:febe:475b                         622us
    1 fe80::fc14:80ff:febe:475b                         581us
    sent=2 received=2 packet-loss=0% min-rtt=581us avg-rtt=601us max-rtt=622us
```

```ros
/ping 2001:db8:0:1::2 nd-ping=yes interface=ether1
```

In WinBox, Tools > Ping has an ND Ping checkbox next to ARP Ping, with an interface selector.

## Discover IPv6 hosts on a link

Most IPv6 hosts answer an echo request sent to the all-nodes multicast address `ff02::1`; hosts whose firewall drops such requests do not. Ping it on an interface to list the IPv6 hosts on that link:

```ros
/ping ff02::1%ether1 count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 fe80::fc89:f0ff:fe95:7d86                  56  64 395us      echo reply
    0 fe80::fc14:80ff:febe:475b                  56  64 1ms87us    echo reply
    sent=1 received=2 packet-loss=-100% min-rtt=395us avg-rtt=741us max-rtt=1ms87us
```

All hosts answer the same request, so several rows share one `SEQ`, and the list includes the router's own address on that interface. Each answer counts toward `count` and toward the summary line, which therefore shows more replies than requests.

## Ping a MAC address

MAC ping reaches a MikroTik device by its MAC address, without IP configuration, on the same layer-2 segment. The target answers when its MAC ping server is enabled, which it is by default (see [MAC server](/docs/management-tools/mac-server)):

```ros
/tool/mac-server/ping/set enabled=yes
```

Ping the MAC address and name the interface after `%`:

```ros
/ping FE:14:80:BE:47:5B%ether1 count=2
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 FE:14:80:BE:47:5B                          70     775us
    1 FE:14:80:BE:47:5B                          70     579us
    sent=2 received=2 packet-loss=0% min-rtt=579us avg-rtt=677us max-rtt=775us
```

Without the `%interface` suffix, the router sends each request out of every interface. This adds traffic to all of them and returns duplicate replies when the target is reachable through more than one.

## Use ping in a script

In a script, ping returns the number of replies it received:

```ros
:if ([/ping 198.51.100.10 count=3] = 0) do={
    :log warning "Server 198.51.100.10 does not answer"
}
```

When the address is a name that does not resolve, ping fails with `resolve failed` and stops the script; put it in `:do { ... } on-error={ ... }` to handle that case. To run the check regularly, add the script to the [scheduler](/docs/system-information-and-utilities/scheduler).

With `as-value`, ping returns one entry per reply, with the `host`, `seq`, `size`, `ttl` and `time` of the reply, or its `status` when it failed. To watch a host continuously and run scripts when it goes down or comes back, use [Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch) instead of a scheduled ping.

## Technical details

### Packet size

`size` sets the size of the whole packet, IP header included: 28 to 65535 bytes for IPv4 and 48 to 65535 bytes for IPv6 (a smaller IPv6 size fails with `packet size is too small`), 56 by default. A packet larger than the MTU of the outgoing interface is fragmented, unless `do-not-fragment` is set. The `SIZE` column shows the size of the received packet, which for an error message from a router is the size of that message (576 and 84 in the examples on this page).

### Interval and count

The router sends one request per `interval`, 10 ms to 5 s, 1 s by default. A reply that arrives later than `interval` counts as a timeout, so on links with long round-trip times, such as satellite or congested mobile links, raise `interval` above the round-trip time. Without `count`, it sends requests until you stop it.

### TTL and hop limit

`ttl` sets the TTL of IPv4 requests and the hop limit of IPv6 requests, 1 to 255. Without it, IPv4 requests leave with TTL 255 and IPv6 requests with hop limit 64.

### DSCP

`dscp` sets the Differentiated Services Code Point in the IP header of the requests, 0 to 63. `dscp=46` (Expedited Forwarding) gives a ToS byte of `0xb8`. Use it to check how the path treats traffic of a QoS class.

### Link-local addresses

An IPv6 link-local address (`fe80::/10`) exists on every link, so it needs the interface as a suffix: `fe80::1%ether1`.

For all parameters, see the [`/tool/ping` CLI reference](/docs/cli-reference/tool/ping).
