---
sidebar_key: "bridging-and-switching/user-guides/bridge-igmp-mld-snooping"
sidebar_position: 2
title: "Bridge IGMP/MLD snooping"
description: "本页介绍 MikroTik RouterOS 网桥的 IGMP/MLD 侦听功能：通过将组播流过滤到已订阅端口，实现高效的组播流量转发。内容涵盖 IGMP/MLD 版本配置选项、查询器检测、组播路由器状态，以及用于管理组播数据库条目的监控工具。"
tags:
  - 'igmp'
  - 'mld'
  - 'sdvoe'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

IGMP（Internet Group Management Protocol）和 MLD（Multicast Listener Discovery）侦听使网桥能够监听网络中的 IGMP 和 MLD 消息，并利用这些消息转发组播流量。默认情况下，网桥会将所有组播流量泛洪到每个网桥端口，与处理广播流量的方式相同。这并不适合组播视频流或 SDVoE（Software Defined Video over Ethernet）等应用。启用 IGMP/MLD 侦听后，网桥仅将组播流量转发到有订阅客户端的端口，如下图所示。

RouterOS 网桥支持 IGMP 版本 1、2 和 3 以及 MLD 版本 1 和 2。其实现遵循 RFC 4541。这些协议分别定义于 RFC 1112（IGMPv1）、RFC 2236（IGMPv2）、RFC 3376（IGMPv3）、RFC 2710（MLDv1）和 RFC 3810（MLDv2）。

:::warning
IGMPv3 和 MLDv2 不支持源特定组播转发。
:::

![IGMP/MLD querier router sends queries through a snooping bridge to three clients, which answer with membership reports (join, leave)](/img/bda205876bdd0bb4.webp)

网桥仅在启用 [`igmp-snooping`](../../cli-reference/interface/bridge.md#igmp-snooping) 时才处理 IGMP/MLD 消息。要处理 MLD 数据包，网桥还需要一个有效的 IPv6 地址。初始时，网桥不限制任何组播流量，会泛洪所有组播数据包。当它检测到 IGMP/MLD 查询器时（通过接收来自外部组播路由器的 IGMP/MLD 查询，或来自启用了 `multicast-querier` 的网桥接口本身的查询），网桥开始限制未知的 IP 组播流量，并仅转发来自组播数据库（MDB）的已知组播流。IGMP 和 MLD 查询器检测相互独立：IGMP 查询器不影响 IPv6 组播转发，反之亦然。查询器检测也不会限制非 IP 组播、子网以及全节点组 224.0.0.0/24 和 ff02::1 的转发。

:::danger
配备 Marvell-98DX3236、Marvell-98DX224S 或 Marvell-98DX226S 交换芯片的 CRS3xx 系列设备在检测到 IGMP 或 MLD 查询器后，无法区分非 IP、IPv4 和 IPv6 组播数据包。检测到查询器后，交换芯片会停止转发所有未知组播流量，无论其使用何种协议。这不适用于某些链路本地组播范围，例如 224.0.0.0/24 或 ff02::1。
:::

## 配置示例 {#configuration-examples}

部分示例使用启用了 VLAN 过滤的网桥，因此请先了解过滤原理：[网桥 VLAN 过滤](../../bridging-and-switching.md#bridge-vlan-filtering) 和 [网桥 VLAN 表](./bridge-vlan-table.md)。

### 基本 IGMP snooping 配置 {#basic-igmp-snooping-configuration}

第一个示例包含一个启用 IGMP snooping 的网桥、一个组播源和若干组播客户端：

![IGMP snooping bridge with a multicast server on ether2 and IGMP clients on ether3, ether4 and ether5](/img/33992ed3c8365049.webp)

创建启用了 IGMP snooping 的网桥接口。在本示例中，网络中没有活动的 IGMP 查询器（没有组播路由器或代理），因此请通过 [`multicast-querier`](../../cli-reference/interface/bridge.md#multicast-querier) 设置在同一网桥上启用本地 IGMP 查询器。如果 LAN 中没有活动的 IGMP 查询器，网桥会泛洪未注册的 IP 组播，并且组播条目会不断从组播数据库中因超时被删除。

```ros
/interface/bridge
add igmp-snooping=yes multicast-querier=yes name=bridge1
```

将接口添加为网桥端口：

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

基本 IGMP snooping 配置已完成。使用 `/interface/bridge/mdb/print` 命令查看活动的组播组（请参阅“监控和故障排除”）。如有需要，在同一网桥接口上添加 IP 地址和 [DHCP Server](../../network-management/dhcp/server.md#configuration-examples)。

### 使用 VLAN 的 IGMP snooping 配置 {#igmp-snooping-configuration-with-vlans}

第二个示例包含两个 IGMP snooping 网桥，组播流量隔离在其各自的 VLAN 中：

![Two IGMP snooping bridges linked on sfp-sfpplus1, Bridge1 is the querier, multicast server and IGMP clients in untagged VLAN 10, PC1 and PC2 in VLAN 20, the link carries VLAN 10 untagged and VLANs 20 and 99 tagged](/img/106ab87a1a96eb99.webp)

在两台设备上创建网桥，并将接口添加为网桥端口。`pvid` 设置用于更改网桥端口的未标记 VLAN。Bridge1 是 IGMP 查询器。Bridge1 的命令：

```ros
/interface/bridge
add igmp-snooping=yes multicast-querier=yes name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 pvid=10
add bridge=bridge1 interface=ether3 pvid=10
add bridge=bridge1 interface=ether4 pvid=10
add bridge=bridge1 interface=ether5 pvid=20
add bridge=bridge1 interface=sfp-sfpplus1 pvid=10
```

Bridge2 的命令：

```ros
/interface/bridge
add igmp-snooping=yes name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether3 pvid=10
add bridge=bridge1 interface=ether4 pvid=10
add bridge=bridge1 interface=ether5 pvid=20
add bridge=bridge1 interface=sfp-sfpplus1 pvid=10
```

:::warning
网桥 IGMP querier 仅发送不带标签的 IGMP 查询。如需发送带标签的 IGMP 查询，或在多个 VLAN 中生成 IGMP 查询，请使用带 [IGMP Proxy](../../user-guides/routing-and-networking-protocols/multicast/igmp-proxy.md) 或 [PIM-SM](../../user-guides/routing-and-networking-protocols/multicast/pim-sm.md) 的 VLAN 接口。IGMP Proxy 的下游接口和 PIM-SM 接口均可用作 IGMP querier。
:::

为设备配置[管理访问](../../bridging-and-switching.md#management-access-configuration)。在启用 VLAN filtering 的网桥上，这是必需的。在本示例中，向网桥添加一个带 IP 地址的 VLAN 99 接口，并在带标签的 sfp-sfpplus1 端口上允许 VLAN 99。Bridge1 的命令：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=99
```

Bridge2 的命令：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=MGMT
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=99
```

添加包含带标签端口和不带标签端口的网桥 VLAN 条目。VLAN 99 条目已在管理访问步骤中创建，因此只需添加 VLAN 10 和 VLAN 20。Bridge1 的命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 untagged=ether2,ether3,ether4,sfp-sfpplus1 \
    vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=ether5 vlan-ids=20
```

Bridge2 的命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 untagged=ether3,ether4,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=ether5 vlan-ids=20
```

最后，启用 VLAN filtering。在 Bridge1 和 Bridge2 上执行此命令：

```ros
/interface/bridge/set [find name=bridge1] vlan-filtering=yes
```

VLAN 和 IGMP snooping 现已配置完成，设备可以通过端口通信。还应启用 `ingress-filtering` 并在网桥端口上设置 `frame-types`。Bridge1 的命令：

```ros
/interface/bridge/port
set [find interface=ether2] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether3] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether4] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether5] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=sfp-sfpplus1] ingress-filtering=yes
```

Bridge2 的命令：

```ros
/interface/bridge/port
set [find interface=ether3] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether4] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether5] ingress-filtering=yes \
    frame-types=admit-only-untagged-and-priority-tagged
set [find interface=sfp-sfpplus1] ingress-filtering=yes
```

在 Bridge2 上，网桥 `monitor` 命令显示 Bridge1 是 sfp-sfpplus1 上的 IGMP 和 MLD 查询器。

### 静态 MDB 条目 {#static-mdb-entries}

可以在 [`/interface/bridge/mdb`](../../cli-reference/interface/bridge/mdb.md) 中为 IPv4 和 IPv6 组播组创建静态 MDB 条目。例如，为 VLAN 10 中端口 ether2 和 ether3 上的组播组 229.10.10.10 创建静态 MDB 条目：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=229.10.10.10 interface=ether2,ether3 vid=10
```

使用 `print` 命令查看结果：

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=229.10.10.10
Columns: GROUP, VID, ON-INTERFACE, BRIDGE
# GROUP         VID  ON-INTERFACE  BRIDGE
0 229.10.10.10   10  ether3        bridge1
                     ether2
```

当某个 IPv6 组播组不得被侦听，且必须泛洪到所有端口和 VLAN 时，为所有端口（包括网桥接口本身）创建不带 `vid` 的静态 MDB 条目。该条目随后适用于所有 VLAN。为组播组 ff02::2 创建静态 MDB 条目（根据实际环境修改 `interface` 列表）：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=ff02::2 \
    interface=bridge1,ether2,ether3,ether4,ether5
```

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=ff02::2
Flags: D - DYNAMIC
Columns: GROUP, VID, ON-INTERFACE, BRIDGE
#   GROUP    VID  ON-INTERFACE  BRIDGE
1   ff02::2                     bridge1
2 D ff02::2    1  bridge1       bridge1
3 D ff02::2   10  ether3        bridge1
                  ether4
                  ether2
4 D ff02::2   20  ether5        bridge1
5 D ff02::2   99  bridge1       bridge1
```

静态条目没有 VLAN ID。动态条目显示该组被转发到的各 VLAN 的端口。

## 监控与故障排查 {#monitor-and-troubleshoot}

以下输出来自在端口 ether2 至 ether5 上启用 IGMP snooping 的网桥。ether2 上的组播路由器是 IGMP 查询器，ether3 上的客户端订阅了组 239.255.255.250。

使用 `print` 命令打印学习到的组播数据库（MDB）条目：

```ros
[admin@MikroTik] > /interface/bridge/mdb/print
Flags: D - DYNAMIC
Columns: GROUP, ON-INTERFACE, BRIDGE
#   GROUP            ON-INTERFACE  BRIDGE
0 D 239.255.255.250  ether3        bridge1
```

网桥 `monitor` 命令显示检测到的 IGMP 和 MLD 查询器，以及查询的端口和源地址：

```ros
[admin@MikroTik] > /interface/bridge/monitor bridge1 once
                  state: enabled
    current-mac-address: 06:43:1A:D3:AC:7F
              bridge-id: 0x8000.06:43:1A:D3:AC:7F
            root-bridge: yes
         root-bridge-id: 0x8000.06:43:1A:D3:AC:7F
         root-path-cost: 0
              root-port: none
             port-count: 4
  designated-port-count: 4
       topology-changes: 0
                max-age: 20s
             hello-time: 2s
          forward-delay: 15s
           fast-forward: no
       multicast-router: no
           igmp-querier: ether2 10.0.0.2
            mld-querier: none
```

网桥端口的 `monitor` 命令会显示哪些端口是组播路由器端口。在此输出中，ether2 是组播路由器端口，因为查询器连接在该端口上。[bridge port monitor CLI 参考](/docs/bridging-and-switching/user-guides/docs/cli-reference/interface/bridge/port/monitor#multicast-router)介绍了 [`multicast-router`](/docs/bridging-and-switching/user-guides/docs/cli-reference/interface/bridge/port/monitor#multicast-router) 字段。

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find] once
               interface: ether2                   ether3                   ether4                   ether5
                  status: in-bridge                in-bridge                in-bridge                in-bridge
                 port-id: 0x80.1                   0x80.2                   0x80.3                   0x80.4
                    role: designated-port          designated-port          designated-port          designated-port
               edge-port: yes                      yes                      yes                      yes
     edge-port-discovery: yes                      yes                      yes                      yes
     point-to-point-port: yes                      yes                      yes                      yes
            external-fdb: no                       no                       no                       no
            sending-rstp: yes                      yes                      yes                      yes
                learning: yes                      yes                      yes                      yes
              forwarding: yes                      yes                      yes                      yes
        actual-path-cost: 20000                    20000                    20000                    20000
    designated-bridge-id: 0x8000.06:43:1A:D3:AC:7F 0x8000.06:43:1A:D3:AC:7F 0x8000.06:43:1A:D3:AC:7F 0x8000.06:43:1A:D3:AC:7F
         designated-cost: 0                        0                        0                        0
      designated-port-id: 0x80.1                   0x80.2                   0x80.3                   0x80.4
  designated-message-age: 0s                       0s                       0s                       0s
      designated-max-age: 20s                      20s                      20s                      20s
              tx-rx-bpdu: 298/0                    298/0                    298/0                    298/0
     discard-transitions: 0                        0                        0                        0
     forward-transitions: 1                        1                        1                        1
                tx-rx-tc: 0/0                      0/0                      0/0                      0/0
        topology-changes: 0                        0                        0                        0
              host-moves: 0                        0                        0                        0
        multicast-router: yes                      no                       no                       no
```

## 配置选项 {#configuration-options}

IGMP/MLD snooping 的网桥设置（例如 [`igmp-snooping`](../../cli-reference/interface/bridge.md#igmp-snooping)、[`multicast-querier`](../../cli-reference/interface/bridge.md#multicast-querier)、[`multicast-router`](../../cli-reference/interface/bridge.md#multicast-router)、[`igmp-version`](../../cli-reference/interface/bridge.md#igmp-version)、[`mld-version`](../../cli-reference/interface/bridge.md#mld-version) 以及查询计时器）在 [bridge CLI 参考](../../cli-reference/interface/bridge.md)中有介绍。[`fast-leave`](../../cli-reference/interface/bridge/port.md#fast-leave)、[`multicast-router`](../../cli-reference/interface/bridge/port.md#multicast-router) 和 [`unknown-multicast-flood`](../../cli-reference/interface/bridge/port.md#unknown-multicast-flood) 端口属性在 [bridge port CLI 参考](../../cli-reference/interface/bridge/port.md)中有介绍。
