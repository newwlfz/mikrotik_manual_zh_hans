---
title: "Multi-chassis Link Aggregation Group"
description: 'MLAG in RouterOS enables physical redundancy by configuring LACP bonds across two devices, allowing the client to perceive a single connection while ensuring failover. It uses ICCP for peer communication, supports STP protocols, and requires careful VLAN configuration on dedicated ports. MLAG is CPU-intensive for large networks and is not compatible with L3 hardware offloading'
tags:
  - 'mlag'
  - 'bridge-configuration'
  - 'stp'
source: https://manual.mikrotik.com/docs/7.25/high-availability-solutions/multi-chassis-link-aggregation-group
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T07:54:45.636Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

## 简介 {#introduction}

RouterOS 中的 MLAG（Multi-chassis Link Aggregation Group，多机箱链路聚合组）实现允许在两台独立设备上配置 LACP 聚合，而客户端设备仍认为自己连接的是同一台机器。这样在交换机发生故障时可提供物理冗余。

两个对等端建立 MLAG 接口，并使用 ICCP（Inter Chassis Control Protocol，机箱间控制协议）通过 `mlag-peer-port` 更新网桥主机表。RouterOS 的 ICCP 不需要 IP 配置；它发送未打标签的二层数据包，EtherType 为 0x88B5，目的 MAC 地址为 01:80:C2:00:00:0E。ICCP 数据包属于链路本地（link-local），即它们总是由 MLAG 设备自身接收和处理，绝不会转发到网络的其他部分。每台 MLAG 设备上的 peer 端口必须相互直连。另外建议将 peer 端口使用的未打标签 VLAN 与网络的其他部分隔离：可以分配一个专用的未打标签 VLAN（使用 `pvid`），也可以将 peer 端口设置为仅允许带 VLAN 标签的帧（使用 `frame-types=admit-only-vlan-tagged`）。peer 端口可以配置为单个以太网接口，也可以配置为聚合接口。不过建议使用聚合接口，因为这样有助于避免单个接口故障影响连通性，尤其是在两个 MLAG 节点都仍在正常运行的情况下。

当 mlag-peer-port 运行且 ICCP 建立后，就会进行主设备选举并选定 system-id。优先级最低的对等端将作为主设备。如果优先级相同，则网桥 MAC 地址最低的对等端成为主设备。该 system-id 用于 STP BPDU 的网桥标识符和 LACP 系统 ID。MLAG 支持 STP、RSTP 或 MSTP 协议。在两个节点上双连接的网桥端口上，使用相同的 STP 优先级和相同的 STP 配置。当 MLAG 网桥被选举为 STP 根桥时，在网桥监控下两台设备都会显示为根网桥。

:::info
MLAG is configured per bridge interface. Any RouterOS device (including virtual CHR instances) can be used as an MLAG node.

Bridge hardware offloaded MLAG is only available on [MikroTik devices with Marvell Prestera switch](/docs/bridging-and-switching/marvell-prestera-switch-chip-features). All other devices support MLAG only in software.

:::

:::info
The MLAG is not compatible with [L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading). When using MLAG, the L3 hardware offloading must be disabled.

:::

:::danger
MLAG host synchronization can be CPU and memory intensive in networks with many hosts and VLANs. For switches with a single-core **MIPSBE CPU** (for example, CRS326-24S+2Q+RM, CRS354-48P-4S+2Q+RM, CRS518-16XS-2XQ-RM), it is recommended to use MLAG only in networks with up to 1,000 hosts.

In networks with a larger number of hosts, MLAG on these switches may lead to unexpected behavior.

:::

![](/img/5b5134db602c21b1.png)

### Packet forwarding and load balancing

The BUM (broadcast, unknown unicast, multicast) packet forwarding happens in two stages.

#### Stage 1 - local forwarding  

When a node receives BUM traffic, it floods the packet locally to all ports that are members of the same VLAN - just like in a traditional (non-MLAG) setup. Additionally, it forwards the traffic over the peer-port to the other MLAG node.

:::info
Forwarding over peer-port only happens if the peer-port is also a member of the VLAN. This is why the documentation emphasizes that the peer-port should be included in all VLANs that span both MLAG nodes.

:::

#### Stage 2 - remote forwarding by peer  

When the peer node receives the BUM traffic over the peer-port, it floods the traffic to all regular bridge ports that are members of the same VLAN. These are ports that do not have an `mlag-id` specified (i.e., standalone Ethernet or bond interfaces). For `mlag-id` bond interfaces, the peer node makes a decision based on link status:

- If both links (local and remote) are active, it does not flood the traffic to its own MLAG bond port - this avoids sending duplicate packets since the first node has already handled that.
- If the remote peer’s link is inactive, and the local is active, the peer node will flood the traffic to the MLAG bond to ensure delivery.

The unicast traffic behaves similarly, but there is one key difference when comparing regular LAG with MLAG. In a regular LAG setup, outgoing packets are load-balanced across all active links based on the transmit hash policy. In MLAG setups with both links active, traffic is not load-balanced across the peer-port between the two switches. Instead, traffic is forwarded only through the local member links of the MLAG - it always takes the shortest path. The peer-port is used only if the local MLAG link fails. In that case, traffic is forwarded to the other node via the peer-port to reach the destination. When this happens, the host table also updates the MAC address entries learned on MLAG bonds to indicate that the destination is now reachable via the peer-port. In setups where MLAG bonds consist of 2 + 2 active links (2 links per node), the transmit hashing is performed only among the two local links - not across all four links. Load balancing can be achieved when an MLAG pair is used for multiple dual-connected bonds and the incoming traffic is already distributed across both pairs.

## Quick setup

In this example, CRS317 and CRS309 devices are used as MLAG peers, and any device with two SFP+ interfaces can be used as an LACP client. The SFP+1 interface is used on both peer nodes to create `mlag-peer-port`, and it is used for ICCP, see a network scheme below.

![](/img/bd07685ca17e6836.png)Configure bonding interfaces for MLAG on **Peer1** and **Peer2** devices, use a matching `mlag-id` setting on both peer devices, and set the 1-second LACPDU transmission rate:

```ros
# Peer1
/interface/bonding
add mlag-id=10 mode=802.3ad name=client-bond slaves=sfp-sfpplus2 lacp-rate=1sec

# Peer2
/interface/bonding
add mlag-id=10 mode=802.3ad name=client-bond slaves=sfp-sfpplus2 lacp-rate=1sec
```

Set up the bridge interface with `vlan-filtering` enabled. Specify `mlag-peer-port` to enable MLAG. To control which device becomes the primary MLAG node, set a lower `mlag-priority` value on the preferred device. In this example, we want Peer1 to be the primary, so we set its `priority=50`. Peer2 keeps the default priority of 128, making it the secondary.

In this example, we want both MLAG nodes to act as the root bridge, so we assign a better (lower) bridge priority using `priority=0x1000`. Make sure both MLAG nodes use the same priority value.

Optionally, you can set `frame-types=admit-only-vlan-tagged` on the bridge interface to disable the default untagged VLAN 1 (`pvid=1`).

```routeros
# Peer1
/interface/bridge
add name=bridge1 vlan-filtering=yes mlag-peer-port=sfp-sfpplus1 mlag-priority=50 priority=0x1000 frame-types=admit-only-vlan-tagged

# Peer2
/interface/bridge
add name=bridge1 vlan-filtering=yes mlag-peer-port=sfp-sfpplus1 priority=0x1000 frame-types=admit-only-vlan-tagged
```

Next, add the necessary interfaces to the bridge. In this example, only the peer port (sfp-sfpplus1) and the client-bond interface need to be added.

For the peer port, we disable the default untagged VLAN 1 (`pvid=1`) by configuring it to accept only VLAN-tagged traffic (`frame-types=admit-only-vlan-tagged`).

For the client-bond interface, we want untagged traffic to belong to VLAN 10, so we set `pvid=10` on that interface.

```ros
# Peer1
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=client-bond pvid=10

# Peer2
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=client-bond pvid=10
```

:::danger
The MLAG supports STP, RSTP or MSTP protocols. Use the same STP priority and the same STP configuration (e.g. path-cost, priority, edge) on dual-connected bridge ports on both nodes.

:::

:::info
If the dual-connected bond interface is not connected to any other RSTP/MSTP bridges or switches, you can set `edge=yes` on that interface on both MLAG nodes.

This setting allows the bond port to quickly enter the forwarding state, which helps reduce packet loss when one side of the MLAG becomes available again.

:::

In this example, client-bond interfaces use VLAN 10 for untagged traffic (set with `pvid=10`), and we also want to allow tagged VLAN 20. To make sure traffic for both VLANs can pass between the MLAG devices, we need to add the peer ports as tagged members of VLANs 10 and 20 on both MLAG nodes. It is important to include the peer ports in all VLANs that are used on other bridge ports. This includes the untagged and tagged VLANs. Below are configuration commands for both peer devices:

```ros
# Peer1
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1,client-bond vlan-ids=20

# Peer2
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1,client-bond vlan-ids=20
```

:::danger
All VLANs used for bridge slave ports must also be configured as tagged VLANs for peer-port, so that peer-port is a member of those VLANs and can forward data.

:::

Last, check MLAG status on peer devices and make sure that Client LACP has both interfaces active.

```ros
# Peer1
[admin@Peer1] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: B8:69:F4:1B:B0:7C       
              bridge-id: 0x1000.B8:69:F4:1B:B0:7C
            root-bridge: yes                     
         root-bridge-id: 0x1000.B8:69:F4:1B:B0:7C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: primary  

# Peer2
[admin@Peer2] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: B8:69:F4:1B:B0:7C       
              bridge-id: 0x1000.B8:69:F4:1B:B0:7C
            root-bridge: yes                     
         root-bridge-id: 0x1000.B8:69:F4:1B:B0:7C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 1                       
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: secondary    

# Client
[admin@Client] > /interface/bonding/monitor bond1 
                    mode: 802.3ad
            active-ports: sfp-sfpplus1,sfp-sfpplus2
          inactive-ports: 
          lacp-system-id: 74:4D:28:7B:7F:96
    lacp-system-priority: 65535
  lacp-partner-system-id: B8:69:F4:1B:B0:7C

```

If the **Client** device is RouterOS, below is the configuration command to create a regular [LACP bonding](/docs/high-availability-solutions/bonding#8023ad). To speed up LACP link establishment, use a 1-second LACPDU transmission rate:

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=sfp-sfpplus1,sfp-sfpplus2 lacp-rate=1sec 
```

## MLAG settings and monitoring

There are several MLAG related settings and monitoring options: [`mlag-heartbeat`](/docs/cli-reference/interface/bridge#mlag-heartbeat), [`mlag-init-delay`](/docs/cli-reference/interface/bridge#mlag-init-delay), [`mlag-lacp-fallback`](/docs/cli-reference/interface/bridge#mlag-lacp-fallback), [`mlag-peer-port`](/docs/cli-reference/interface/bridge#mlag-peer-port), [`mlag-priority`](/docs/cli-reference/interface/bridge#mlag-priority) from `interface/bridge` menu and [`mlag-id`](/docs/high-availability-solutions/bonding#mlag-id) from `interface/bonding` menu.

By default, MLAG uses the elected primary node's system ID as the shared system ID for both the RSTP bridge ID and the LACP system ID of dual-connected bonds. If the primary node reboots, the remaining secondary node reverts its bonds to its own LACP system IDs (see [`mlag-lacp-fallback`](/docs/cli-reference/interface/bridge#mlag-lacp-fallback)). The LACP partner must then renegotiate the bond, causing brief packet loss.

Consider setting `mlag-lacp-fallback=no` to keep the shared MLAG system ID after the peer link is lost, avoiding LACP renegotiation. The primary node must rejoin the cluster to restore the shared system ID.

When a node joins or rejoins the cluster, its dual-connected bond slaves stay out of the 802.3ad bond until the MLAG system ID syncs with the peer. [`mlag-init-delay`](/docs/cli-reference/interface/bridge#mlag-init-delay) controls how long the slaves stay excluded after reboot, preventing the bond from briefly activating with a local system ID.

Use the `/interface/bridge/monitor` commands to see the current MLAG state and active role. The `mlag-state` field shows `connected` after ICCP is established, `connecting` while the peers establish or re-establish the connection, or an error such as `peer port not running` when the configured peer port is unavailable.

```ros
 [admin@Peer1] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: B8:69:F4:1B:B0:7C       
              bridge-id: 0x1000.B8:69:F4:1B:B0:7C
            root-bridge: yes                     
         root-bridge-id: 0x1000.B8:69:F4:1B:B0:7C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: primary   
```

LACP bonding interface and bonding slave ports can be monitored with `monitor` and `monitor-slaves` commands. See more details on [Bonding monitoring](/docs/high-availability-solutions/bonding#bonding-monitoring).
