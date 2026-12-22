---
sidebar_key: "cli-reference/routing/route"
sidebar_position: 14
title: "route"
source: https://manual.mikrotik.com/docs/cli-reference/routing/route
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/route
**类型：** 目录

该只读表列出所有地址族的路由，以及带有所有可能路由属性的全部已过滤路由。

包含各种路由类型的表的默认示例输出：

```ros
[admin@MikroTik] /routing/route> print
Flags: A - ACTIVE; c, s, a, l, y - COPY; H - HW-OFFLOADED
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE, IMMEDIATE-GW
    DST-ADDRESS                 GATEWAY           AFI    D  SCOPE  TA  IMMEDIATE-GW
 lH 10.0.0.0/8                                    ip     0
;;; defconf
As  10.0.0.0/8                  10.155.130.1      ip     1     30  10  10.155.130.1%ether1
 lH 10.155.130.0/25                               ip     0
Ac  10.155.130.0/25             ether1            ip     0     10      ether1
 aH 10.155.130.12/32                              ip     0
 lH 111.13.0.0/24                                 ip     0
Ac  111.13.0.0/24               ether2            ip     0     10      ether2
 aH 111.13.0.1/32                                 ip     0
Ac  111.111.111.2/32            loopback@vrfTest  ip     0     10      loopback
Ac  2111:4::/64                 ether2            ipv6   0     10      ether2
Ac  fe80::%ether1/64            ether1            ipv6   0     10      ether1
Ac  fe80::%ether2/64            ether2            ipv6   0     10      ether2
Ac  fe80::%ether3/64            ether3            ipv6   0     10      ether3
Ac  fe80::%ether4/64            ether4            ipv6   0     10      ether4
Ac  3333::2/128                 loopback@vrfTest  ipv6   0     10      loopback
Ac  fe80::%loopback/64          loopback@vrfTest  ipv6   0     10      loopback
Ay  111.111.111.2/32&65530:100  loopback@vrfTest  vpnv4  0     10   5  loopback
Ay  3333::2/128&65530:100       loopback@vrfTest  vpnv6  0     10   5  loopback
A H ether1                                        link   0
A H ether2                                        link   0
A H ether3                                        link   0
A H ether4                                        link   0
A H loopback                                      link   0
```

包含部分 BGP、OSPF 及其他路由的详细示例输出：

```ros
[admin@MikroTik] /routing/route> print detail
Flags: X - disabled, F - filtered, U - unreachable, A - active;
c - connect, s - static, r - rip, b - bgp, o - ospf, d - dhcp, v - vpn, m - modem, a - ldp-address, l - ldp-mapping, y - copy; H - hw-offloaded;
+ - ecmp, B - blackhole
  o   afi=ip4 contribution=best-candidate dst-address=0.0.0.0/0 routing-table=main gateway=10.155.101.1%ether1 immediate-gw=10.155.101.1%ether1
       distance=110 scope=20 target-scope=10 belongs-to="OSPF route"
       ospf.metric=2 .tag=111 .type=ext-type-1
       debug.fwp-ptr=0x203425A0

 Ad + afi=ip4 contribution=active dst-address=0.0.0.0/0 routing-table=main pref-src="" gateway=10.155.101.1 immediate-gw=10.155.101.1%ether1
       distance=1 scope=30 target-scope=10 vrf-interface=ether1 belongs-to="DHCP route"
       debug.fwp-ptr=0x20342060

 As + afi=ip4 contribution=active dst-address=0.0.0.0/0 routing-table=main pref-src="" gateway=10.155.101.1 immediate-gw=10.155.101.1%ether1
       distance=1 scope=30 target-scope=10 belongs-to="Static route"
       debug.fwp-ptr=0x20342060

 Fb   afi=ip4 contribution=filtered dst-address=1.0.0.0/24 routing-table=main gateway=10.155.101.1 immediate-gw=10.155.101.1%ether1 distance=20
       scope=40 target-scope=10 belongs-to="BGP IP routes from 10.155.101.217" rpki=valid rpki-aspa=valid
       bgp.peer-cache-id=*B000002 .aggregator="13335:172.68.180.1" .as-path="65530,100,9002,13335" .atomic-aggregate=yes .origin=igp
       debug.fwp-ptr=0x20342960

```

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="F" typ="filtered">A 标志表示该路由是否已被路由过滤器过滤，并被排除在最佳路由之外。</ArgTableRow>
<ArgTableRow arg="U" typ="unreachable">A 标志表示该路由的下一跳是否不可达。</ArgTableRow>
<ArgTableRow arg="A" typ="active">A 标志表示该路由是否被选为 Active，并有资格添加到 FIB。</ArgTableRow>
<ArgTableRow arg="c" typ="connect">connect</ArgTableRow>
<ArgTableRow arg="s" typ="static">static</ArgTableRow>
<ArgTableRow arg="r" typ="rip">rip</ArgTableRow>
<ArgTableRow arg="b" typ="bgp">A 标志表示该路由是否由 [BGP](./bgp.md) 协议添加。</ArgTableRow>
<ArgTableRow arg="n" typ="bgp-net">bgp-net</ArgTableRow>
<ArgTableRow arg="o" typ="ospf">ospf</ArgTableRow>
<ArgTableRow arg="i" typ="isis">isis</ArgTableRow>
<ArgTableRow arg="d" typ="dhcp">标志表示该路由是否由 DHCP 服务添加。</ArgTableRow>
<ArgTableRow arg="v" typ="vpn">标志表示该路由是否由某一 VPN 协议（PPPoE、L2TP、SSTP 等）添加。</ArgTableRow>
<ArgTableRow arg="m" typ="modem">标志表示该路由是否由 LTE 或 3g 调制解调器添加。</ArgTableRow>
<ArgTableRow arg="a" typ="ldp-address">标志表示该路由条目是否为 LDP 地址。</ArgTableRow>
<ArgTableRow arg="l" typ="ldp-mapping">该标志表示该路由条目是否为 LDP 映射。</ArgTableRow>
<ArgTableRow arg="g" typ="slaac">slaac</ArgTableRow>
<ArgTableRow arg="y" typ="bgp-mpls-vpn">该标志表示该路由的副本是否作为 L3VPN 路由重分发。VPNv4/6 相关属性会附加到该路由上。</ArgTableRow>
<ArgTableRow arg="e" typ="evpn">evpn</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">表示该路由是否有资格在受支持的硬件上进行硬件卸载。</ArgTableRow>
<ArgTableRow arg="+" typ="ecmp">该标志表示该路由是否作为[等价多路径](../../user-guides/routing-and-networking-protocols/routing-decision.md#multipath-ecmp-routes)路由添加到 FIB 中。</ArgTableRow>
<ArgTableRow arg="B" typ="blackhole">该标志指示是否为 blackhole 路由。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="afi" typ="enum (bad | ip | ipv6 | l2vpn | vpnv4 | vpnv6 | l2vpn-cisco | mip4 | mip6 | link | l2vpn-link | evpn)" unset="1">该路由所属的地址族。</ArgTableRow>
<ArgTableRow arg="contribution" typ="enum (filtered | unreachable | candidate | best-candidate | active)">显示参与选举过程的路由状态，例如“filtered, active, candidate”。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="address (flags=46i/SR)"></ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum">该路由所属的路由表。</ArgTableRow>
<ArgTableRow arg="ve-id" typ="num"></ArgTableRow>
<ArgTableRow arg="ve-block-offset" typ="num"></ArgTableRow>
<ArgTableRow arg="ve-block-size" typ="num"></ArgTableRow>
<ArgTableRow arg="label" typ="num"></ArgTableRow>
<ArgTableRow arg="pref-src" typ="address (flags=46)" unset="1"></ArgTableRow>
<ArgTableRow arg="gateway" typ="address (flags=46ivL)">已配置的网关；实际解析出的网关请参阅 `immediate-gw` 参数。</ArgTableRow>
<ArgTableRow arg="nexthop-id" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="immediate-gw" typ="multi { gw: address (flags=46i)
 }">显示将用于数据包转发的实际（已解析）网关和接口。显示格式为 `[ip%interface]`。</ArgTableRow>
<ArgTableRow arg="check-gateway" typ="enum (none | arp | ping | bfd)" unset="1">当前使用的 check-gateway 选项。</ArgTableRow>
<ArgTableRow arg="distance" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="scope" typ="num" unset="1">下一跳查找过程中使用的范围。[详情>>](../../user-guides/routing-and-networking-protocols/routing-decision.md#nexthop-lookup)</ArgTableRow>
<ArgTableRow arg="target-scope" typ="num" unset="1">下一跳查找过程中使用的目标范围。[了解更多>>](../../user-guides/routing-and-networking-protocols/routing-decision.md#nexthop-lookup)。</ArgTableRow>
<ArgTableRow arg="vrf-interface" typ="iface_enum" unset="1">仅供内部使用的参数，用于标识路由应添加到哪个 VRF。由动态添加路由的服务使用，例如 DHCP client。仅为调试目的显示。</ArgTableRow>
<ArgTableRow arg="belongs-to" typ="string">描述性信息，显示路由的接收来源。</ArgTableRow>
<ArgTableRow arg="local-address" typ="address (flags=46iv)">所连接网络的本地 IP 地址。</ArgTableRow>
<ArgTableRow arg="route-cost" typ="num"></ArgTableRow>
<ArgTableRow arg="total-cost" typ="num"></ArgTableRow>
<ArgTableRow arg="rpki" typ="enum (unknown | valid | invalid)" unset="1">来自 [RPKI](./rpki.md) 进程的前缀源验证状态。</ArgTableRow>
<ArgTableRow arg="rpki-aspa" typ="enum (unknown | valid | invalid)" unset="1">来自 [RPKI](./rpki.md#aspa-validation) 进程的路由 AS 路径的 ASPA 验证状态。`valid` 表示 ASPA 数据授权该 AS 路径在路由来源方向上的每一跳，`invalid` 表示 ASPA 数据证明该路径是路由泄漏（某个 AS 在路径必须向上游走的位置并非经过授权的提供商，或者来自提供商但先向下游再向上游走的路径），`unknown` 表示由于该路径中的 AS 没有 ASPA 对象，既无法证明该路径有效，也无法证明其无效。如果尚未运行 ASPA 验证，则不显示该属性。</ArgTableRow>
<ArgTableRow arg="bgp.session" typ="enum">安装该路由的 [BGP](./bgp.md) 会话。参阅 `/routing/bgp/session` 菜单。</ArgTableRow>
<ArgTableRow arg="bgp.aggregator" typ="string"></ArgTableRow>
<ArgTableRow arg="bgp.as-path" typ="string">**`AS_PATH`** BGP 属性的值。</ArgTableRow>
<ArgTableRow arg="bgp.cluster-list" typ="string"></ArgTableRow>
<ArgTableRow arg="bgp.communities" typ="multi { value: string
 }">**`COMMUNITIES`** BGP 属性的值。</ArgTableRow>
<ArgTableRow arg="bgp.ext-communities" typ="multi { value: string
 }">**`EXTENDED_COMMUNITIES`** BGP 属性的值。</ArgTableRow>
<ArgTableRow arg="bgp.large-communities" typ="multi { value: string
 }">**`LARGE_COMMUNITIES`** BGP 属性的值。</ArgTableRow>
<ArgTableRow arg="bgp.unknown" typ="multi { value: string
 }">未知 [BGP](./bgp.md) 属性的十六进制数据块。</ArgTableRow>
<ArgTableRow arg="bgp.originator-id" typ="address (flags=4)"></ArgTableRow>
<ArgTableRow arg="bgp.nexthop" typ="multi { gw: address (flags=4)
 }"></ArgTableRow>
<ArgTableRow arg="bgp.out-nexthop" typ="multi { gw: address (flags=4iv)
 }"></ArgTableRow>
<ArgTableRow arg="bgp.weight" typ="num"></ArgTableRow>
<ArgTableRow arg="bgp.local-pref" typ="num">**`LOCAL_PREF`** BGP 属性的值。</ArgTableRow>
<ArgTableRow arg="bgp.igp-metric" typ="num">**`IGP_METRIC`** BGP 属性的值</ArgTableRow>
<ArgTableRow arg="bgp.pmsi" typ="string"></ArgTableRow>
<ArgTableRow arg="bgp.med" typ="num">**`MED`** BGP 属性的值。</ArgTableRow>
<ArgTableRow arg="bgp.atomic-aggregate" typ="bool"></ArgTableRow>
<ArgTableRow arg="bgp.origin" typ="enum (igp | egp | incomplete) { igp:0, egp:1, incomplete:2 }"></ArgTableRow>
<ArgTableRow arg="bgp.esi" typ="string"></ArgTableRow>
<ArgTableRow arg="bgp.otc" typ="num"></ArgTableRow>
<ArgTableRow arg="route-distinguisher" typ="string"></ArgTableRow>
<ArgTableRow arg="rip.tag" typ="num"></ArgTableRow>
<ArgTableRow arg="rip.metric" typ="num"></ArgTableRow>
<ArgTableRow arg="ospf.metric" typ="num"></ArgTableRow>
<ArgTableRow arg="ospf.tag" typ="num"></ArgTableRow>
<ArgTableRow arg="ospf.type" typ="enum (intra | inter | ext-type-1 | ext-type-2 | nssa-type-1 | nssa-type-2) { intra:0, inter:1, ext-type-1:2, ext-type-2:3, nssa-type-1:4, nssa-type-2:5 }"></ArgTableRow>
<ArgTableRow arg="isis.type" typ="enum (l1 | l2 | l1-inter | l1-ext | l2-ext | l1-inter-ext) { l1:0, l2:1, l1-inter:2, l1-ext:3, l2-ext:4, l1-inter-ext:5 }"></ArgTableRow>
<ArgTableRow arg="isis.metric" typ="num"></ArgTableRow>
<ArgTableRow arg="mpls.labels" typ="multi { label: num
 }"></ArgTableRow>
<ArgTableRow arg="mpls.in-label" typ="num">映射的 MPLS 入标签。</ArgTableRow>
<ArgTableRow arg="mpls.out-label" typ="num">映射的 MPLS 出标签。</ArgTableRow>
<ArgTableRow arg="ldp.peer-id" typ="num"></ArgTableRow>
<ArgTableRow arg="ldp.label" typ="num">LDP 映射的 MPLS 标签。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="hoplimit" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.fwp-ptr" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.route-ptr" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.input.refs" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.input.size" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.input.ptr" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.input.raw" typ="string"></ArgTableRow>
<ArgTableRow arg="debug.merge.refs" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.merge.size" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.merge.ptr" typ="num"></ArgTableRow>
<ArgTableRow arg="debug.merge.raw" typ="string"></ArgTableRow>
</ArgTable>
