---
title: "RoMON"
description: 'RoMON is a Router Management Overlay Network that establishes an independent MAC layer network for secure router management, using EtherType 0x88bf and DST-MAC 01:80:c2:00:88:bf. It allows ports to participate with configurable IDs and costs, supports dynamic ACL rules for packet forwarding, and uses MD5 hashing'
tags:
  - 'romon'
  - 'mac-layer'
  - 'management'
source: https://manual.mikrotik.com/docs/7.24/management-tools/romon
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T18:29:08.857Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

RoMON 代表“Router Management Overlay Network”（路由器管理覆盖网络）。RoMON 通过建立独立的 MAC 层对等发现和数据转发网络来工作。RoMON 数据包使用 EtherType 0x88bf 和 DST-MAC 01:80:c2:00:88:bf 进行封装，其网络独立于 L2 或 L3 转发配置运行。启用 RoMON 后，任何接收到的 RoMON 数据包都不会被 sniffer 或 torch 工具显示。

RoMON 网络上的每台路由器都会被分配其 RoMON ID。RoMON ID 可以从端口 MAC 地址中选择，也可以由用户指定。

RoMON 协议不提供加密服务。加密由“应用”层提供，例如使用 ssh 或使用安全的 WinBox。

:::info
除非对组播流量有特定限制，否则 RoMON 数据包可以通过网络交换机或网桥转发。使用带硬件卸载的 MikroTik 网桥时，这些数据包会被视为常规组播数据包，并在网络中泛洪。

自 RouterOS v7.17 起，如果启用了 RoMON 服务且交换机芯片支持 ACL 规则，则会自动创建动态规则，将这些数据包重定向到 CPU，RoMON 服务就在 CPU 上运行。但是，如果交换机不支持 ACL 规则且配置不匹配，例如 CPU 与 RoMON 未标记数据包不在同一 VLAN 中，则 RoMON 服务可能无法按预期工作。

**RB5009**（交换机芯片 88E6393X）不支持此路径。该芯片的 frame‑types=admit‑only‑vlan‑tagged 过滤器会在应用任何 ACL 规则之前丢弃 RoMON 帧，因此数据包永远不会到达 CPU。
:::

## 配置 {#configuration}

In order for a device to participate in the RoMON network, the RoMON feature must be enabled and ports that participate in the RoMON network must be specified.

**Sub-menu:** `/tool/romon`

| Property | Description |
| :-- | :-- |
| **enabled** (*yes \| no*; Default: **no**) | Disable or enable the RoMON feature. |
| **id** (*MAC address*; Default: **00:00:00:00:00:00**) | MAC address to use as the ID of this router. |
| **secrets** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | A list of global secrets used for RoMON message hashing. |

When RoMON is enabled without specifying an ID, the ID is automatically selected:

```routeros
[admin@MikroTik] /tool/romon> print 
     enabled: yes              
          id: 00:00:00:00:00:00
     secrets:                  
  current-id: DC:2C:6E:9E:11:27
```

Ports that participate in the RoMON network are configured in the `/tool/romon/port` menu. The port list is a list of entries that match either a specific interface or interface-list. Each entry defines whether the matched interface is allowed or forbidden to participate in the RoMON network. If participation is allowed, the entry also specifies the port's cost.

**Sub-menu:** `/tool/romon/port`

| Property | Description |
| :-- | :-- |
| **comment** (*string*; Default: ) | Short description of the entry. |
| **cost** (*integer: 0..4294967295*; Default: **100**) | Changes the port's cost. |
| **disabled** (*yes \| no*; Default: **no**) | Changes whether the entry is disabled. |
| **interface** (*name*; Default: ) | Interface name or interface-list used for RoMON. |
| **secrets** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | List of individual port secrets used for RoMON message hashing. |
| **forbid** (*yes \| no*; Default: **no**) | Changes whether the matched interface is allowed or forbidden to participate in the RoMON network.|

:::info
A default entry with the interface-list "all" is preconfigured. This means that when the RoMON service is enabled, all interfaces are allowed to participate in the RoMON network by default. This default entry cannot be removed or enabled/disabled, but you can still modify its `cost`, set it to `forbid` participation, or configure `secrets`.

:::

## Secrets

RoMON protocol secrets are used for message authentication, integrity check and replay prevention by means of hashing message contents with MD5.

For each interface, if the interface-specific secret list is empty, a global secret list is used. When sending out, messages are hashed with the first secret in the list if the list is not empty and the first is not "empty secret" (empty string = ""), otherwise, messages are sent unhashed. When received, unhashed messages are only accepted if a secret list is empty or contains "empty secret", hashed messages are accepted if they are hashed with any of the secrets in the list.

This design allows for the incremental introduction and/or change of secrets in-network without RoMON service interruption and can happen over RoMON itself, e.g.:

- Initially, all routers are without secrets.
- Configure each router one by one with secrets="","mysecret" - this will make all routers still send unprotected frames, but they all will be ready to accept frames protected with the secret "mysecret".
- Configure each router one by one with secrets="mysecret","" - this will make all routers use the secret "mysecret", but also still accept unprotected frames (from routers that have not yet been changed).
- Configure each router with secrets="mysecret" - this will make all routers use the secret "mysecret" and also only accept frames protected with "mysecret".

Changing of a secret in a network should be performed in a similar fashion where for some time both secrets are in use in the network.

## Peer discovery

In order to discover all routers on the RoMON network the RoMON discover command must be used:

```ros
[admin@MikroTik] > /tool/romon/discover 
Flags: A - active
Columns: ADDRESS, COST, HOPS, PATH, L2MTU, IDENTITY, VERSION, BOARD
   ADDRESS            COS  H  PATH               L2MT  IDENTITY   VERSION    BOARD              
A  6C:3B:6B:48:0E:8B  200  1  6C:3B:6B:48:0E:8B  1500  hEX        6.47beta7  RB750Gr3           
A  6C:3B:6B:ED:83:69  200  1  6C:3B:6B:ED:83:69  1500  CCR1009    6.47beta7  CCR1009-7G-1C-1S+  
A  B8:69:F4:B3:1B:D2  200  1  B8:69:F4:B3:1B:D2  1500  4K11       6.47beta7  RB4011iGS+5HacQ2HnD
A  CC:2D:E0:26:22:4D  200  1  CC:2D:E0:26:22:4D  1500  CCR1036    6.47beta7  CCR1036-8G-2S+     
A  CC:2D:E0:8D:01:88  200  1  CC:2D:E0:8D:01:88  1500  CRS328     6.47beta7  CRS328-24P-4S+     
A  E4:8D:8C:1C:D3:0E  200  1  E4:8D:8C:1C:D3:0E  1500  MikroTik   6.47beta7  RB2011iLS          
A  E4:8D:8C:49:49:DB  200  1  E4:8D:8C:49:49:DB  1500  hAP        6.47beta7  RB962UiGS-5HacT2HnT

```

## Configuration Examples

In order for a device to participate in the RoMON network, the RoMON feature must be enabled and ports that participate in the RoMON network must be specified.

```ros
/tool/romon/set enabled=yes secrets=testing
```

Ports that participate in the RoMON network are configured in **the RoMON port** menu. The port list is a list of entries that match either a specific port or all ports and specifies if matching port(s) is forbidden to participate in the RoMON network and in case the port is allowed to participate in the RoMON network, the entry also specifies the port cost. Note that all specific port entries have higher priority than the wildcard entry with **interface=all**.

For example, the following list specifies that all ports participate in the RoMON network with cost 100 and the ether7 interface with cost 200:

```ros
[admin@MikroTik] > /tool/romon/port/print
Flags: * - default
Columns: INTERFACE, FORBID, COST
#     INTERF  FO  COS
0  *  all     no  100
1     ether7  no  200
```

By default, one wildcard entry with **forbid=no** and **cost=100** is created.

### Applications

Multiple applications can be run over the RoMON network.

In order to test the reachability of a specific router on the RoMON network the RoMON ping command can be used:

```ros
[admin@MikroTik] > /tool/romon/ping id=6C:3B:6B:48:0E:8B count=5
  SEQ HOST                                    TIME  STATUS                                                    
    0 6C:3B:6B:48:0E:8B                       1ms                                                             
    1 6C:3B:6B:48:0E:8B                       0ms                                                             
    2 6C:3B:6B:48:0E:8B                       1ms                                                             
    3 6C:3B:6B:48:0E:8B                       0ms                                                             
    4 6C:3B:6B:48:0E:8B                       1ms                                                             
    sent=5 received=5 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=1ms
```

In order to establish a secure terminal connection to a router on a RoMON network the RoMON SSH command can be used:

```ros
[admin@MikroTik] > /tool/romon/ssh 6C:3B:6B:48:0E:8B
```

### Run RoMON in WinBox by using CLI

In order to establish the RoMON session directly by using the command line on a computer, you must specify RoMON agents and desired router addresses. The RoMON agent must be saved on the Managed routers list in WinBox in order to make a successful connection:

```ros
winbox.exe --romon 192.168.88.1 6C:3B:6B:48:0E:8B admin ""
```

### Connect to RoMON through WinBox GUI

Watch a video [here.](https://www.youtube.com/watch?v=Peg6UcSJ_eA)
