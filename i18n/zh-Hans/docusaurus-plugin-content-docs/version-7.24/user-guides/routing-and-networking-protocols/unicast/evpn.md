---
title: "EVPN"
description: 'This page introduces EVPN technology for Layer 2 and 3 VPN services, detailing BGP control planes, MPLS/VXLAN encapsulations, and EVPN route types (Type-1 to Type-5). It explains NVO terminology like NVE, VNI, and MAC-VRF, describes BUM traffic handling via ingress replication, and outlines symmetric/asymmetric IR'
tags:
  - 'bgp'
  - 'evpn'
  - 'vxlan'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/evpn
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:45:15.804Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

以太网虚拟专用网络（EVPN）是一种在不同网段之间扩展二层和三层连通性的技术。MPLS 或 VXLAN 封装通过 MPLS 或基于 IP 的网络传输以太网帧。

BGP EVPN 用作多种数据平面封装（包括二层和三层 VPN 服务）的控制平面。MP-BGP 承载 MAC 地址、MAC/IP 绑定和 IP 前缀。

RFC7432 是最初的 EVPN 标准，它将 BGP 定义为 MPLS 数据平面的控制平面。RFC8365 扩展了对其他数据平面（VXLAN、NVGRE 和 MPLS over GRE）的支持，并将 EVPN 定义为网络虚拟化覆盖（NVO）。

## Terminology

- NVO：网络虚拟化覆盖，用于提供二层和三层 VPN 服务。
- NVE：网络虚拟化端点，是 NVO 环境中的提供商边缘（PE）节点。它负责 VPN 流量的封装/解封装。对于 VXLAN，它定义 VTEP（虚拟隧道端点）。
- VNI：虚拟网络标识符
- EVI：EVPN 实例
- RD：[路由区分符](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target#route-distinguisher) 是追加到 IP 前缀的 64 位前缀，用于使其唯一；多个租户可以使用重叠的 IP 范围。
- RT：[路由目标](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target#route-targets) 是用于控制路由导入和导出的 BGP 扩展团体。通常，RT 基于 AS 号和 MAC-VRF 的 VNI。
- MAC-VRF：PE（VTEP）上用于 MAC 地址的 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf) 表。需要 RD 和 RT。
- BUM：广播、未知单播和组播流量是 VXLAN 网络中的多目的地二层流量。
- Ingress replication：处理 BUM 流量的单播方法。它使用 IMET 路由自动发现远端对等体。入口设备将 BUM 流量复制到与二层 VNI 关联的所有 VTEP。
- ESI：以太网段标识符

为了让 MP-BGP 承载 EVPN，定义了新的 AFI/SAFI：25（L2 VPN）/70（EVPN）。NLRI 中的下一跳地址是通告该 EVPN 路由的 VTEP 的 IP 地址。

EVPN 有五种路由类型：

- Type‑1：（以太网 A‑D）通告多归属以太网段的可达性。
- Type‑2：（MAC 通告 / MACIP）通告特定 EVI 学习到的 MAC/IP 绑定中的 MAC 地址。
- Type‑3：（包含性组播 IMET）通告二层域的成员关系，从而允许自动发现 VTEP。
- Type‑4：（以太网段）用于为 EVPN 多归属模型（active‑active 或 active‑standby 转发）发现接入同一共享以太网段的 VTEP。
- Type‑5：（IP 前缀）将 IP 前缀通告到 EVPN 域中，可创建经典的三层 VPN（参见 [`/routing/bgp/vpn`](/docs/cli-reference/routing/bgp/vpn)）。

数据平面封装由封装扩展团体值定义：

- 8 - VXLAN (currently only one supported by ROS)
- 9 - NVGRE
- 10 - MPLS
- 11 - MPLSoGRE

There are two methods for supporting inter-subnet routing with EVPN: symmetric and asymmetric integrated routing and bridging (IRB). The main difference between the two methods is that the symmetric method supports both routing and bridged on both the ingress and egress VTEPs, where the asymmetric method supports routing on the ingress, but only bridging on the egress. Symmetric IRB requires a [VRF](/docs/user-guides/routing-and-networking-protocols/vrf) instance for the L3VNI.

## Route list

RouterOS will show local and received EVPN routes in the [`/routing/route`](/docs/cli-reference/routing/route) list

Locally generated routes will have the **e-evpn** flag. For example:

```routeros
[admin@ros_leaf_3] /routing/route> print where evpn
Flags: e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
  DST-ADDRESS                                     GATEWAY        AFI   DISTANCE  SCOPE  TARGET-SCOPE
e [10.155.101.133:1010]macip:0|0C:50:85:84:00:01  203.0.255.133  evpn       200     40            10
e [10.155.101.133:1010]imet:0|203.0.255.133       203.0.255.133  evpn       200     40            10
e [203.0.255.133:4]imet:0|203.0.255.133           203.0.255.133  evpn       200     40            10

```

EVPN data is encoded in `dst-address` parameter:

```
    Dst [rd]type:x|y
         ^  ^    ^
         |  |    + - where x - tag or ESI; y - type specific data (can show mac addresses, ip addresses, ethernet segments etc.)
         |  +------- name of the EVPN route type (macip, imet, es, ad, prefix)
         +---------- route distinguisher in square brackets

```

## Configuration Examples

### Basic Configuration Example

Basic Layer2 EVPN Vxlan configuration:

```routeros
/interface/bridge
add name=bridge1 vlan-filtering=yes pvid=40
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus3 pvid=40

/ip/address
add address=203.0.113.1 interface=lo

/interface/vxlan
add bridge=bridge1 bridge-pvid=40 local-address=203.0.113.1 name=vxlan1 vni=100040 learning=no

/routing/bgp/instance
add as=65000 name=evpn-inst

/routing/bgp/connection
add afi=evpn instance=evpn-inst local.address=203.0.113.1 .role=ebgp multihop=yes name=to-leaf-lo remote.address=203.0.113.2 .as=65001

/routing/bgp/evpn
add instance=evpn-inst name=bgp-evpn-1o vni=100040
```

For simple setups with only one VNI, there is no need to set a route distinguisher or [`import.route-targets`](/docs/cli-reference/routing/bgp/vpn#import.route-targets)/[`export.route-targets`](/docs/cli-reference/routing/bgp/vpn#export.route-targets).

:::info
When [RTs](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target#route-targets) or [RD](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target#route-distinguisher) are not specified, values are derived automatically. Route targets are set to `<PE ASN>:<VNI>`, route distinguishers `<PE address>:<num derived from config id>`).
:::

EVPN configuration is directly mapped to VXLAN configurations with matching VNIs

### Bridged EVPN VXLAN Overlay with Arista's Eos and ROS

#### Topology

For this example we will use the following topology:

![](/img/63c06c8d554b8099.jpg#gh-light-mode-only)
![](/img/f73b2ee3f50a5d80.png#gh-dark-mode-only)

- 203.0.255.0/24 address range is used for loopback addresses
- Subnets from the 172.16.0.0/16 range are used for underlay connectivity of leaf and spine routers
- Subnets from the 192.168.0.0/16 range are used for host addressing on VLANs.

#### Underlay Configuration

Underlay connectivity depends on the existing network; it can use eBGP, [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links), ISIS, or even static routing. In this example we use OSPF as the underlay routing protocol to advertise routes for loopback interface addresses.

**Ros\_Spine**

```routeros
/ip/address
add address=203.0.255.138 interface=lo
add address=172.16.1.1/30 interface=ether3
add address=172.16.2.1/30 interface=ether4
add address=172.16.3.1/30 interface=ether5
add address=172.16.4.1/30 interface=ether6
add address=172.16.5.1/30 interface=ether7

/routing/ospf/instance
add name=evpn_underlay
/routing/ospf/area
add disabled=no instance=evpn_underlay name=evpn-underlay-bb
/routing/ospf/interface-template
add area=evpn-underlay-bb disabled=no networks=172.16.0.0/16
add area=evpn-underlay-bb disabled=no interfaces=lo passive
```

**Ros\_Leaf\_3**

```routeros
/ip/address
add address=203.0.255.133 interface=lo
add address=172.16.3.2/30 interface=ether10

/routing/ospf/instance
add name=evpn_underlay
/routing/ospf/area
add disabled=no instance=evpn_underlay name=evpn-underlay-bb
/routing/ospf/interface-template
add area=evpn-underlay-bb disabled=no networks=172.16.0.0/16
add area=evpn-underlay-bb disabled=no interfaces=lo passive
```

**Eos\_Leaf**

```
interface Ethernet1
   no switchport
   ip address 172.16.5.2/30
!
interface Loopback0
   ip address 203.0.255.128/32
!
ip routing
!
router ospf 100
   router-id 203.0.255.135
   redistribute connected
   network 172.16.1.0/30 area 0.0.0.0
!

```

#### BGP EVPN Overlay

For the [BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp) overlay we use [`multihop`](/docs/cli-reference/routing/bgp/connection#multihop) eBGP with loopback addresses.

To simplify configuration, use a BGP [`/routing/bgp/template`](/docs/cli-reference/routing/bgp/template) to set common parameters and configure the [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) to listen on the entire loopback address range. This approach scales well: adding more leaf routers requires no changes on the spine routers.

Also it is recommended to set [`nexthop-choice`](/docs/user-guides/routing-and-networking-protocols/unicast/bgp) to propagate especially if there is more than one spine. In case if iBGP is used as overlay then spines should be route reflectors and nexthop propagation is happening by default.

**Ros\_Spine** — [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance)

```routeros
/routing/bgp/instance
add as=65000 name=bgp-instance-1
/routing/bgp/template
set default afi=evpn multihop=yes nexthop-choice=propagate
/routing/bgp/connection
add instance=bgp-instance-1 local.address=203.0.255.138 .role=ebgp name=evpn_leafs remote.address=\
    203.0.255.0/24 templates=default
```

**Ros\_Leaf\_3** — [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance), [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection)

```routeros
/routing/bgp/instance
add as=65003 disabled=no name=bgp-instance-1
/routing/bgp/connection
add afi=evpn instance=bgp-instance-1 local.address=203.0.255.133 .role=ebgp multihop=yes name=to_spine remote.address=\
    203.0.255.138
```

**Eos\_Leaf**

```
service routing protocols model multi-agent
!
router bgp 65005
   neighbor SPINE_EVPN peer group
   neighbor SPINE_EVPN remote-as 65000
   neighbor SPINE_EVPN update-source Loopback0
   neighbor SPINE_EVPN ebgp-multihop 10
   neighbor SPINE_EVPN send-community extended
   neighbor 203.0.255.138 peer group SPINE_EVPN
   !
   address-family evpn
      neighbor SPINE_EVPN activate
!
```

##### Verify BGP Connectivity

Check the [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) to verify the BGP peering status.

**Eos\_Leaf**

```
localhost#show bgp summary
BGP summary information for VRF default
Router identifier 203.0.255.128, local AS number 65005
Neighbor               AS Session State AFI/SAFI                AFI/SAFI State   NLRI Rcd   NLRI Acc
------------- ----------- ------------- ----------------------- -------------- ---------- ----------
203.0.255.138       65000 Established   IPv4 Unicast            Advertised              0          0
203.0.255.138       65000 Established   L2VPN EVPN              Negotiated              6          6
```

**Ros\_Leaf\_3**

```routeros
[admin@ros_leaf_3] /routing/bgp/session> print
Flags: E - established
 0 E name="to_spine-1" instance=bgp-instance-1
     remote.address=203.0.255.138 .as=65000 .id=203.0.255.138 .capabilities=mp,rr,gr,as4 .afi=evpn .messages=7 .bytes=682 .eor=""
     local.address=203.0.255.133 .as=65003 .id=203.0.255.133 .cluster-id=203.0.255.133 .capabilities=mp,rr,gr,as4 .afi=evpn .messages=7
     .bytes=698 .eor=""
     output.procid=20
     input.procid=20 ebgp
     multihop=yes hold-time=3m keepalive-time=1m uptime=1s620ms last-started=2025-05-29 11:01:38 prefix-count=0
```

#### VXLAN and EVPN configuration

**Ros\_Leaf\_3**

Just for demonstration purposes, on RouterOS leaf we will be sending vlan tagged traffic to the host.

VXLAN learning should be disabled as we are using [BGP EVPN](/docs/cli-reference/routing/bgp/evpn) for discovery. The EVPN configuration is done under [`/routing/bgp/evpn`](/docs/cli-reference/routing/bgp/evpn) menu.

```routeros
/interface/bridge
add name=bridge1 pvid=10 vlan-filtering=yes
/interface/vxlan
add bridge=bridge1 bridge-pvid=10 learning=no local-address=203.0.255.133 mac-address=C2:16:F6:B2:CC:D3 name=vxlan1 vni=1010
/interface/bridge/port
add bridge=bridge1 interface=ether11 pvid=10
/ip/address
add address=192.168.10.133/24 interface=bridge1
/routing/bgp/evpn
add disabled=no export.route-targets=1010:1010 import.route-targets=1010:1010 instance=bgp-instance-1 name=bgp-evpn-1 vni=1010
```

**Eos\_Leaf**

On the Arista router we are setting vlan trunk, untagged traffic will be sent to the host

```
vlan 10
!
interface Ethernet2
   switchport trunk allowed vlan 10
   switchport mode trunk
!
interface Vlan10
   ip address 192.168.10.128/24
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan vlan 10 vni 1010
!
router bgp 65501
   vlan 10
      rd 203.0.255.128:1010
      route-target both 1010:1010
      redistribute learned
```

**Host\_1**

```routeros
/ip/address
add address=192.168.10.132/24 interface=ether2
```

**Host\_3**

```routeros
/interface/vlan
add interface=ether2 name=vlan10 vlan-id=10
/ip/address
add address=192.168.10.129/24 interface=vlan10
```

#### Validate L2VPN Service

Let's verify that **IMET** routes are present on the leaf routers and that **VTEPs** are discovered.

```routeros
[admin@ros_leaf_3] /routing/route> print where dst-address~"imet"
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS                               GATEWAY        AFI   DISTANCE  SCOPE  TARGET-SCOPE  IMMEDIATE-GW
Ab [203.0.255.128:1010]imet:0|203.0.255.128  203.0.255.128  evpn        20     40            30  172.16.3.1%ether10
 e [203.0.255.133:256]imet:0|203.0.255.133   203.0.255.133  evpn       200     40            10

[admin@ros_leaf_3] /interface/vxlan/vteps> print
Flags: D - DYNAMIC
Columns: INTERFACE, REMOTE-IP
#   INTERFACE  REMOTE-IP
0 D vxlan1     203.0.255.128
```

On Arista:

```
localhost#show bgp evpn route-type imet
BGP routing table information for VRF default
Router identifier 203.0.255.135, local AS number 65501
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >      RD: 203.0.255.128:1010 imet 203.0.255.128
                                 -                     -       -       0       i
 * >      RD: 203.0.255.133:256 imet 203.0.255.133
                                 203.0.255.133         -       100     0       65000 65003 i

localhost#show interfaces vxlan1
Vxlan1 is up, line protocol is up (connected)
  Hardware is Vxlan
  Source interface is Loopback0 and is active with 203.0.255.128
  Listening on UDP port 4789
  Replication/Flood Mode is headend with Flood List Source: EVPN
  Remote MAC learning via EVPN
  VNI mapping to VLANs
  Static VLAN to VNI mapping is
    [10, 1010]
  Note: All Dynamic VLANs used by VCS are internal VLANs.
        Use 'show vxlan vni' for details.
  Static VRF to VNI mapping is not configured
  Headend replication flood vtep list is:
    10 203.0.255.133
  Shared Router MAC is 0000.0000.0000

localhost#show vxlan flood vtep vlan 10
          VXLAN Flood VTEP Table
--------------------------------------------------------------------------------

VLANS                            Ip Address
-----------------------------   ------------------------------------------------
10                              203.0.255.133

```

At this point we can try to ping **host\_3** from **host\_1**:

```routeros
[admin@host_1] /interface> print
...
1 R ether2  ether           1500  0C:50:85:84:00:01

[admin@host_1] /ip/address> /ping 192.168.10.129
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.129                             56  64 17ms26us
    1 192.168.10.129                             56  64 13ms119us
    2 192.168.10.129                             56  64 17ms192us
```

**host-3**

```routeros
[admin@host_1] /interface> print
...
1 R ether2  ether           1500  0C:74:39:88:00:01
```

Now we should be able to see that EVPN is used to learn remote MAC addresses by looking at MACIP routes.

If we look at routes on **ros\_leaf**, we can see that router 203.0.255.128 sent the macip route for 0C:74:39:88:00:01 mac address which is the **host\_1** mac address located behind **eos\_leaf**.

Eos also sends MAC/IP binding which is used for arp/nd suppression. Unfortunately at the time of writing this article RouterOS does not have this functionality.

```routeros
[admin@ros_leaf_3] /routing/route> print where dst-address~"macip"
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS                                                   GATEWAY        AFI   DISTANCE  SCOPE  TARGET-SCOPE  IMMEDIATE-GW
Ab [203.0.255.128:1010]macip:0|0C:74:39:88:00:01                 203.0.255.128  evpn        20     40            30  172.16.3.1%ether10
 e [203.0.255.133:256]macip:0|0C:50:85:84:00:01                  203.0.255.133  evpn       200     40            10
Ab [203.0.255.128:1010]macip:0|0C:74:39:88:00:01|192.168.10.129  203.0.255.128  evpn        20     40            30  172.16.3.1%ether10
```

Arista allows additionally to see remotely learned mac addresses in "vxlan mac table" and "vlan mac-address table" includes local mac addresses as well:

```
localhost#show bgp evpn route-type mac-ip detail
BGP routing table information for VRF default
Router identifier 203.0.255.128, local AS number 65005
BGP routing table entry for mac-ip 0c50.8584.0001, Route Distinguisher: 203.0.255.133:256
 Paths: 1 available
  65000 65003
    203.0.255.133 from 203.0.255.138 (203.0.255.138)
      Origin IGP, metric -, localpref 100, weight 0, tag 0, valid, external, best
      Extended Community: Route-Target-AS:1010:1010 TunnelEncap:tunnelTypeVxlan
      VNI: 0 ESI: 0000:0000:0000:0000:0000
BGP routing table entry for mac-ip 0c74.3988.0001, Route Distinguisher: 203.0.255.128:1010
 Paths: 1 available
  Local
    - from - (0.0.0.0)
      Origin IGP, metric -, localpref -, weight 0, tag 0, valid, local, best
      Extended Community: Route-Target-AS:1010:1010 TunnelEncap:tunnelTypeVxlan
      VNI: 1010 ESI: 0000:0000:0000:0000:0000
BGP routing table entry for mac-ip 0c74.3988.0001 192.168.10.129, Route Distinguisher: 203.0.255.128:1010
 Paths: 1 available
  Local
    - from - (0.0.0.0)
      Origin IGP, metric -, localpref -, weight 0, tag 0, valid, local, best
      Extended Community: Route-Target-AS:1010:1010 TunnelEncap:tunnelTypeVxlan
      VNI: 1010 ESI: 0000:0000:0000:0000:0000

localhost#show vxlan address-table vlan 10
          Vxlan Mac Address Table
----------------------------------------------------------------------

VLAN  Mac Address     Type      Prt  VTEP             Moves   Last Move
----  -----------     ----      ---  ----             -----   ---------
  10  0c50.8584.0001  EVPN      Vx1  203.0.255.133    1       1:30:49 ago
Total Remote Mac Addresses for this criterion: 1

localhost#show mac address-table vlan 10
          Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports      Moves   Last Move
----    -----------       ----        -----      -----   ---------
  10    0c50.8584.0001    DYNAMIC     Vx1        1       1:31:17 ago
  10    0c74.3988.0001    DYNAMIC     Et2        1       1 day, 23:45:18 ago
Total Mac Addresses for this criterion: 2

          Multicast Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       ----        -----
Total Mac Addresses for this criterion: 0
```

### Bridged EVPN Overlay with Arista ESI LAG

**ESI-LAG** (Ethernet Segment Identifier - Link Aggregation) or **EVPN-LAG**  is a networking concept that enables multihoming using **EVPN** (Ethernet Virtual Private Network) technology, where client devices (like access switches) can connect to core devices (like distribution switches) through multiple links, forming a logical **LAG** interface.

#### Topology

Let's extend the topology from the previous example. **Host\_2** is a RouterOS device with **LACP** enabled on links connecting to two Arista leafs, forming an active‑active multihoming setup.

![](/img/f668d4d418b4df89.jpg#gh-light-mode-only)
![](/img/cab72d55ae5e371e.png#gh-dark-mode-only)

#### Configuration Prerequisities

For details on setting up the underlay and EVPN overlay, refer to the example above. This section focuses on ESI LAG configuration and validation.

#### Port Channel configuration

Assuming that the underlay and overlay are configured and running, proceed to port‑channel configuration on the Arista switches:

**leaf\_2** and **leaf\_4** config is exactly the same

```
interface Port-Channel3
   switchport access vlan 10
   switchport trunk allowed vlan 10
   switchport mode trunk
   !
   evpn ethernet-segment
      identifier 0000:0000:0000:0333:3333
      route-target import 00:00:03:33:33:33
   lacp system-id 0000.0333.3333
!
interface Ethernet2
   channel-group 3 mode active
```

**ros\_host\_2**

```routeros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether2,ether3
/interface/vlan
add interface=bond1 mtu=1496 name=vlan10 vlan-id=10
/ip/address
add address=192.168.10.130/24 interface=vlan10
```

#### Validate setup

Now if we look at evpn routes we should see some new route types. Both Arista switches are advertising Type-1 AD routes and Type-4 Ethernet Segment (ES) routes to discover multihoming VTEPs

```routeros
[admin@gns3_spine1_ros] /routing/route>  print where afi=evpn dst-address~"(ad|es)"
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                                                      GATEWAY        AFI   DISTANCE  SCOPE  TA
Ab [203.0.255.127:1]ad:4294967295|00:00:00:00:00:00:03:33:33:33     203.0.255.127  evpn        20     40  30
Ab [203.0.255.127:1]es:00:00:00:00:00:00:03:33:33:33|203.0.255.127  203.0.255.127  evpn        20     40  30
Ab [203.0.255.127:1010]ad:0|00:00:00:00:00:00:03:33:33:33           203.0.255.127  evpn        20     40  30

Ab [203.0.255.134:1]ad:4294967295|00:00:00:00:00:00:03:33:33:33     203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1]es:00:00:00:00:00:00:03:33:33:33|203.0.255.134  203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1010]ad:0|00:00:00:00:00:00:03:33:33:33           203.0.255.134  evpn        20     40  30

```

If we check both Eos leafs, we will see that designated forwarder 203.0.255.127 (**eos\_leaf\_4**) is selected:

```
eos_leaf_2#show bgp evpn instance vlan 10
EVPN instance: VLAN 10
  Route distinguisher: 203.0.255.134:1010
  Route target import: Route-Target-AS:1010:1010
  Route target export: Route-Target-AS:1010:1010
  Service interface: VLAN-based
  Local VXLAN IP address: 203.0.255.134
  VXLAN: enabled
  MPLS: disabled
  Local ethernet segment:
    ESI: 0000:0000:0000:0333:3333
      Type: 0 (administratively configured)
      Interface: Port-Channel3
      Mode: all-active
      State: up
      ES-Import RT: 00:00:03:33:33:33
      DF election algorithm: modulus
      Designated forwarder: 203.0.255.127
      Non-Designated forwarder: 203.0.255.134

```

Let's suspend the link from **host2** to **eos\_leaf\_4** and observe the result:

```
eos_leaf_2#show bgp evpn instance vlan 10
EVPN instance: VLAN 10
  Route distinguisher: 203.0.255.134:1010
  Route target import: Route-Target-AS:1010:1010
  Route target export: Route-Target-AS:1010:1010
  Service interface: VLAN-based
  Local VXLAN IP address: 203.0.255.134
  VXLAN: enabled
  MPLS: disabled
  Local ethernet segment:
    ESI: 0000:0000:0000:0333:3333
      Type: 0 (administratively configured)
      Interface: Port-Channel3
      Mode: all-active
      State: up
      ES-Import RT: 00:00:03:33:33:33
      DF election algorithm: modulus
      Designated forwarder: 203.0.255.134

[admin@spine1_ros] /routing/route>  print interval=1 where dst-address~"ad|es"
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                                                      GATEWAY        AFI   DISTANCE  SCOPE  TA
Ab [203.0.255.134:1]ad:4294967295|00:00:00:00:00:00:03:33:33:33     203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1]es:00:00:00:00:00:00:03:33:33:33|203.0.255.134  203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1010]ad:0|00:00:00:00:00:00:03:33:33:33           203.0.255.134  evpn        20     40  30

[admin@host_2] /interface/bonding> /ping 192.168.10.132 interval=500ms
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.132                             56  64 2ms90us
    1 192.168.10.132                             56  64 2ms172us
    2 192.168.10.132                             56  64 2ms503us
    3 192.168.10.132                                               timeout
    4 192.168.10.132                                               timeout
    5 192.168.10.132                                               timeout
    6 192.168.10.132                             56  64 2ms191us
    7 192.168.10.132                             56  64 2ms31us
```

**eos\_leaf\_2** became forwarder, **eos\_leaf\_4** withdraw  ES and AD routes and traffic switched to other LACP link.
