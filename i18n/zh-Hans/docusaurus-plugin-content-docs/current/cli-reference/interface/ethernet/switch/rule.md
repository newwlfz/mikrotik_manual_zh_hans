---
sidebar_key: "cli-reference/interface/ethernet/switch/rule"
title: "rule"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/rule
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/rule 
**系统能力：** rbswitch
**类型：** Directory

交换机规则表 (ACL)：交换机芯片对每个接收到的数据包依次检查的有序规则列表，直到有规则匹配。只有第一条匹配的规则会作用于数据包，不带动作参数的规则表示接受该数据包。规则数量和可用参数取决于交换机芯片，请参阅 [Switch chip features](/docs/bridging-and-switching/switch-chip-features) 和 [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled：该规则未被使用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">Invalid：该规则无法放入交换芯片，因此未被使用。条件更多的规则会占用更多硬件空间。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Dynamic：该规则由 DHCP snooping 等功能创建。其注释中写明了该功能的名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum" mandatory="1">匹配规则适用的交换机组。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id, port: enum
 }" syscap="!crs_prestera">匹配规则将应用于入站流量的交换机接口。可以选择多个端口和[硬件卸载的 bonding](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#bonding) 接口。`switch1-cpu` 端口无法选择。如果 `ports` 留空，规则适用于所有交换机接口。</ArgTableRow>
<ArgTableRow arg="src-mac-address" typ="super { address: macAddr
, [mask] /macAddr
 }">匹配源 MAC 地址和掩码。</ArgTableRow>
<ArgTableRow arg="dst-mac-address" typ="super { address: macAddr
, [mask] /macAddr
 }">匹配目标 MAC 地址和掩码。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="alt { protocol-name: enum ()
, protocol-number: num [ .. 65535]
 }">根据协议名称或编号匹配特定的 MAC 协议（跳过 VLAN 标签，如有）。取值：`802.2`、`arp`、`capsman`、`dot1x`、`homeplug-av`、`ip`、`ipv6`、`ipx`、`lacp`、`lldp`、`loop-protect`、`macsec`、`mpls-multicast`、`mpls-unicast`、`mvrp`、`packing-compr`、`packing-simple`、`pppoe`、`pppoe-discovery`、`rarp`、`romon`、`service-vlan`、`vlan`，或数字 `0..65535`（`0x0000-0xffff`）。</ArgTableRow>
<ArgTableRow arg="vlan-header" typ="enum (not-present | present)">匹配 VLAN 头，无论 VLAN 头是否存在。仅适用于 Marvell Prestera、Atheros8316、Atheros8327、QCA8337 和 88E6393X 交换芯片。在 Marvell Prestera 和 88E6393X 交换芯片上，需要在网桥上设置 `vlan-filtering=yes`。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">匹配 VLAN ID。仅适用于 Marvell Prestera、Atheros8316、Atheros8327、QCA8337 和 88E6393X 交换芯片。在 Marvell Prestera 和 88E6393X 交换芯片上，需要在网桥上设置 `vlan-filtering=yes`。范围：`0..4095`。</ArgTableRow>
<ArgTableRow arg="vlan-priority" typ="num">匹配 VLAN 优先级（优先级代码点）。范围：`0..7`。</ArgTableRow>
<ArgTableRow arg="src-address" typ="super { address: ipAddr
, [mask] /alt { bitmask: ipAddr
, netmask: num [ .. 32]
 }
 }">匹配源 IPv4 地址和掩码。如果指定 `mac-protocol=arp`，则匹配 ARP 数据包中的源 IP。未指定 `mac-protocol` 时，仅匹配 IPv4 数据包。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { address: ipAddr
, [mask] /alt { bitmask: ipAddr
, netmask: num [ .. 32]
 }
 }">匹配目标 IPv4 地址和掩码。如果指定 `mac-protocol=arp`，则匹配 ARP 数据包中的目标 IP。未指定 `mac-protocol` 时，仅匹配 IPv4 数据包。</ArgTableRow>
<ArgTableRow arg="protocol" typ="alt { protocol-name: enum ()
, protocol-number: num [ .. 255]
 }">匹配由协议名称或编号指定的特定 IP 协议。未指定 `mac-protocol` 时，仅适用于 IPv4 数据包。要匹配某些 IPv6 协议，请使用 `mac-protocol=ipv6` 设置。取值：`dccp`、`ddp`、`egp`、`encap`、`etherip`、`ggp`、`gre`、`hmp`、`icmp`、`icmpv6`、`idpr-cmtp`、`igmp`、`ipencap`、`ipip`、`ipsec-ah`、`ipsec-esp`、`ipv6`、`ipv6-frag`、`ipv6-nonxt`、`ipv6-opts`、`ipv6-route`、`iso-tp4`、`l2tp`、`ospf`、`pim`、`pup`、`rdp`、`rspf`、`rsvp`、`sctp`、`st`、`tcp`、`udp`、`udp-lite`、`vmtp`、`vrrp`、`xns-idp`、`xtp` 或数字 `0..255`。</ArgTableRow>
<ArgTableRow arg="src-port" typ="range">匹配源协议端口号（如果未指定 `mac-protocol`，则适用于 IPv4 和 IPv6 数据包）。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="range">匹配目标协议端口号或端口范围（未指定 `mac-protocol` 时，同时适用于 IPv4 和 IPv6 数据包）。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">匹配数据包的 DSCP 字段（仅适用于 IPv4 数据包）。范围：`0..63`。</ArgTableRow>
<ArgTableRow arg="src-address6" typ="super { address: ip6Addr
, [mask] /alt { bitmask: ip6Addr
, netmask: num
 }
 }">匹配源 IPv6 地址和掩码。</ArgTableRow>
<ArgTableRow arg="dst-address6" typ="super { address: ip6Addr
, [mask] /alt { bitmask: ip6Addr
, netmask: num
 }
 }">匹配目的 IPv6 地址和掩码。</ArgTableRow>
<ArgTableRow arg="traffic-class" typ="num">匹配 IPv6 流量类别。范围：`0..255`。</ArgTableRow>
<ArgTableRow arg="flow-label" typ="num">匹配 IPv6 流标签。范围：`0..1048575`。</ArgTableRow>
<ArgTableRow arg="copy-to-cpu" typ="bool">克隆匹配的数据包并将其发送到 CPU。默认：`no`。</ArgTableRow>
<ArgTableRow arg="redirect-to-cpu" typ="bool">将匹配数据包的目标端口更改为交换机 CPU。默认：`no`。</ArgTableRow>
<ArgTableRow arg="cpu-high-priority" typ="bool" syscap="crs_prestera">将匹配的数据包发送到 CPU 高优先级队列（`queue1`）。同一规则中需要设置 `copy-to-cpu=yes` 或 `redirect-to-cpu=yes`。DHCP snooping 的动态规则会使用该项。请参阅 [发往 CPU 的 QoS](/docs/bridging-and-switching/quality-of-service#to-cpu-qos)。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="mirror" typ="bool" syscap="switch-mirror-prestera">克隆匹配的数据包并将其发送到 `mirror-target` 端口。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="new-dst-ports" typ="multi { array-id, port: alt { port: enum
, bond: iface_enum
 }
 }">
更改匹配数据包的目标端口。
- 空值（`new-dst-ports=""`） - 丢弃该数据包。
- 端口或[硬件卸载 bond](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#bonding) 接口 - 将数据包发送到该端口。Marvell Prestera 交换芯片支持单个端口或 bond。其他交换芯片可接受多个端口，包括交换 CPU 端口。
- `all` - 让数据包进入出向处理而不丢弃。
未使用该参数时，数据包按原样接受。
</ArgTableRow>
<ArgTableRow arg="mirror-ports" typ="multi { array-id, port: enum
 }" syscap="switch-mv88e6xxx">选择多个镜像目标端口，仅在 **88E6393X** 交换机芯片上可用。ACL 规则中匹配的数据包将被复制并发送到所选端口。</ArgTableRow>
<ArgTableRow arg="new-qos-profile" typ="enum" syscap="crs_prestera">要分配给匹配数据包的 QoS 配置文件名称。如需将流量发送到 CPU 高优先级队列，请改用 `cpu-high-priority=yes`。详情请参阅 [To CPU QoS](/docs/bridging-and-switching/quality-of-service#to-cpu-qos)。</ArgTableRow>
<ArgTableRow arg="keep-qos-fields" typ="bool" syscap="crs_prestera">是否保留 QoS 字段（PCP、DSCP）的原始值（`yes`），还是将其替换为已分配 QoS 配置文件中的值（`no`）？仅在设置了 `new-qos-profile` 时相关。</ArgTableRow>
<ArgTableRow arg="new-vlan-id" typ="num">将 VLAN ID 更改为指定值，若数据包没有 VLAN 标签则添加 VLAN 标签。仅适用于 Marvell Prestera、Atheros8316 和 88E6393X 交换机芯片。在 Marvell Prestera 和 88E6393X 交换机芯片上，要求网桥上启用 `vlan-filtering=yes`。取值范围：`0..4095`。</ArgTableRow>
<ArgTableRow arg="new-vlan-priority" typ="num">更改 VLAN 优先级（优先级代码点）。在 Marvell Prestera 交换机芯片上，该选项要求启用 `vlan-filtering=yes`，且属于遗留选项，请改用 `new-qos-profile`。同样适用于 Atheros8327、QCA8337 和 Atheros8316 交换机芯片。取值范围：`0..7`。</ArgTableRow>
<ArgTableRow arg="new-vrf" typ="enum" syscap="crs_prestera">将入口流量分配给指定的 VRF。需要交换机芯片支持[硬件卸载 VRF](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-feature-support)。在不支持 VRF 的交换机（98DX3xxx 和 98DX2xxx 系列）上，将 `new-vrf` 设置为 `main` 以外的任何值都将被视为 `redirect-to-cpu=yes`。</ArgTableRow>
<ArgTableRow arg="rate" typ="num">为匹配的流量设置入口流量限制（比特/秒）。在 Atheros8327 和 QCA8337 交换芯片上，只有前 32 个规则槽位可以使用该功能。范围：`0..4294967295`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="packets" typ="num" syscap="crs_prestera">该规则匹配的数据包数量。使用 `print stats` 显示，使用 `reset-counters` 清除。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num" syscap="crs_prestera">该规则匹配的字节数。使用 `print stats` 显示，使用 `reset-counters` 清除。</ArgTableRow>
<ArgTableRow arg="internal-priority" typ="num"></ArgTableRow>
</ArgTable>
