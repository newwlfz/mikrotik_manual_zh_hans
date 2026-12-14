---
title: "EoIP"
description: 'Ethernet over IP (EoIP) Tunneling in MikroTik RouterOS creates secure Layer 2 bridges over IP networks using GRE encapsulation, supporting flexible topologies like LAN extension and encrypted connections with IPsec.'
tags:
  - 'eoip'
  - 'bridging'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/eoip
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:22:59.878Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Ethernet over IP（EoIP）隧道是 MikroTik RouterOS 的一种协议，用于在 IP 网络上于两台路由器之间建立以太网隧道。它基于 GRE 封装（RFC 1701），可让以太网帧通过路由式 IP 基础设施传输，从而在远程站点之间有效扩展二层网络。

EoIP 隧道接口在 RouterOS 中表现为虚拟以太网接口，可与网桥功能配合使用。将其加入网桥后，所有以太网流量（包括广播和非 IP 协议）都会通过隧道转发，就像两端由物理以太网链路直接相连一样。

EoIP 隧道可运行在 IPIP、PPTP 或任何其他支持 GRE 封装的基于 IP 的传输之上。这为构建各种网络拓扑提供了灵活性。

EoIP 的典型用例包括：通过互联网桥接 LAN 网段、跨加密隧道扩展 LAN（与 IPsec 或其他安全传输结合使用时），以及通过无线点对点或 ad-hoc 链路连接网络。

EoIP 将以太网帧封装在 GRE（IP 协议 47）数据包中，并将其转发到远程隧道端点。接收端路由器会对数据包进行解封装，并将原始以太网帧注入本地网桥域。
**子菜单：** `/interface/eoip`

## 属性说明 {#property-description}

| Property | Description |
| :-- | :-- |
| **allow-fast-path** (*yes \| no*; Default: **yes**) | 是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。 |
| **arp (***disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled)** | 地址解析协议（ARP）模式。<ul class="bullets"><li>disabled - 接口不使用 ARP</li><li>enabled - 接口使用 ARP</li><li>proxy-arp - 接口使用 ARP 代理功能</li><li>reply-only - 接口只应答来自匹配 IP 地址/MAC 地址组合的请求，这些组合作为静态条目输入到 <code>/ip/arp</code> 表中。不会自动将动态条目存入 <code>/ip/arp</code> 表。因此，为确保通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout** (*integer[/time]*; Default: **auto**) | ARP 条目超时的时间间隔。 |
| **clamp-tcp-mss** (*yes \| no*; Default: **yes**) | 控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器将更改接收到的 TCP SYN 数据包的 MSS 大小。接收到的封装数据包仍包含原始 MSS，只有在解封装后才会更改 MSS。 |
| **comment** (*string*; Default: ) | 接口的简短描述。 |
| **disabled** (*yes \| no*; Default: **no**) | 条目是否被禁用。 |
| **dont-fragment** (*inherit \| no*; Default: **no**) | 是否在相关数据包中包含 DF 位：<br/><em>no</em> - 如有需要则分片，<em>inherit</em> - 使用原始数据包的“不分片”标志。<br/>（未设置“不分片”标志时：inherit - 数据包可能被分片）。 |
| **dscp** (*integer: 0-63*; Default: **inherit**) | 数据包的 DSCP 值。inherit 选项表示 dscp 值将从待封装的数据包继承。 |
| **ipsec-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 指定 secret 后，路由器会使用预共享密钥和策略向 remote-address 添加动态 IPsec 对等体（默认情况下 phase2 使用 sha1/aes128cbc）。 |
| **keepalive** (*integer[/time],integer 0..4294967295*; Default: **10s,10**) | 隧道 keepalive 参数设置隧道运行标志保持的时间间隔，即使隧道远端关闭也保持不变。如果配置的时间、重试次数失败，则移除接口运行标志。参数按以下格式书写：`KeepaliveInterval,KeepaliveRetries`，其中 `KeepaliveInterval` 是时间间隔，`KeepaliveRetries` 是重试次数。默认情况下，keepalive 设置为 10 秒和 10 次重试。 |
| **l2mtu** (*integer; read-only*) | 二层最大传输单元。EoIP 不可配置。[RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros) |
| **local-address** (*IP*; Default: ) | 隧道数据包的源地址，位于路由器本地。 |
| **loop-protect** |  |
| **loop-protect-disable-time** |  |
| **loop-protect-send-interval** |  |
| **mac-address** (*MAC*; Default: ) | 接口的媒体访问控制地址。地址编号管理机构 IANA 允许自由使用 **00:00:5E:80:00:00 - 00:00:5E:FF:FF:FF** 范围内的 MAC 地址。 |
| **mtu** (*integer*; Default: **auto**) | 三层最大传输单元 |
| **name** (*string*; Default: ) | 接口名称 |
| **remote-address** (*IP*; Default: ) | EoIP 隧道远端的 IP 地址 |
| **tunnel-id** (*integer: 0..65535*; Default: ) | 唯一的隧道标识符，必须与隧道另一端匹配 |

## 配置示例 {#configuration-examples}

tunnel-id 参数是一种标识隧道的方法。每个 EoIP 隧道的该参数必须唯一。

:::tip
EoIP 隧道至少增加 42 字节开销（8 字节 GRE + 14 字节 Ethernet + 20 字节 IP）。应将 MTU 设置为 1500，以消除隧道内的数据包分片（这样可以透明桥接类 Ethernet 网络，从而能够通过隧道传输完整大小的 Ethernet 帧）。
:::

桥接 EoIP 隧道时，强烈建议为每个隧道设置唯一的 MAC 地址，以便网桥算法正常工作。对于 EoIP 接口，可以使用 **00:00:5E:80:00:00 - 00:00:5E:FF:FF:FF** 范围内的 MAC 地址，IANA 已为这类情况保留该范围。或者，可以设置第一个字节的第二位，将自动分配的地址修改为网络管理员分配的“本地管理地址”，从而使用任意 MAC 地址。只需确保这些地址在连接到同一网桥的主机之间唯一即可。

### 示例 {#example}

假设需要桥接两个网络：“Station”和“AP”。通过 EoIP 进行配置，可使 Station 和 AP 的 LAN 处于同一二层广播域。

假设有以下设置：

![](/img/f10b94c88193db8a.webp)

众所周知，无线站点无法桥接；为克服此限制（不涉及 WDS），将在无线链路上创建 EoIP 隧道，并将其与连接本地网络的接口进行桥接。

We will not cover wireless configuration in this example, let's assume that the wireless link is already established.

首先，在 AP 上创建 EoIP 隧道：

```ros
/interface/eoip/add name="eoip-remote" tunnel-id=0 remote-address=10.0.0.2 disabled=no
```

验证接口是否已创建：

```ros
[admin@AP] > /interface/eoip/print
Flags: X - disabled; R - running 
 0  R name="eoip-remote" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=FE:A5:6C:3F:26:C5 arp=enabled 
      arp-timeout=auto loop-protect=default loop-protect-status=off loop-protect-send-interval=5s 
      loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.0.0.2 tunnel-id=0 
      keepalive=10s,10 dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes 
```

Station 路由器：

```ros
/interface/eoip/add name="eoip-main" tunnel-id=0 remote-address=10.0.0.1 disabled=no
```

验证接口已创建：

```ros
[admin@Station] >  /interface/eoip/print
Flags: X - disabled; R - running 
 0  R name="eoip-main" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=FE:4B:71:05:EA:8B arp=enabled 
      arp-timeout=auto loop-protect=default loop-protect-status=off loop-protect-send-interval=5s 
      loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.0.0.1 tunnel-id=0 
      keepalive=10s,10 dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes  
```

接下来，在 AP 上将本地接口与 EoIP 隧道进行桥接。如果已有本地网桥接口，只需把 EoIP 接口添加到其中：

```ros
/interface/bridge/port/add bridge=bridge1 interface=eoip-remote
```

网桥端口列表应包含所有本地 LAN 接口和 EoIP 接口：

```ros
[admin@AP] > /interface/bridge/port/print 
Flags: I - INACTIVE; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, PATH-COST, INTERNAL-PATH-COST, HORIZON
#    INTERFACE       BRIDGE   HW   PVID  PRIORITY  PATH-COST  INTERNAL-PATH-COST  HORIZON
0  H ether2          bridge1  yes     1  0x80             10                  10  none   
1  H ether3          bridge1  yes     1  0x80             10                  10  none    
2    eoip-remote     bridge1  yes     1  0x80             10                  10  none    
```

在 Station 路由器上，如果没有本地网桥接口，请新建一个网桥，并将 EoIP 和本地 LAN 接口都添加到该网桥中：

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add bridge=bridge1 interface=ether2
/interface/bridge/port/add bridge=bridge1 interface=eoip-main
```

验证网桥端口部分：

```ros
[admin@Station] > /interface/bridge/port/print 
Flags: I - INACTIVE; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, PATH-COST, INTERNAL-PATH-COST, HORIZON
#    INTERFACE     BRIDGE   HW   PVID  PRIORITY  PATH-COST  INTERNAL-PATH-COST  HORIZON
0  H ether2        bridge1  yes     1  0x80             10                  10  none    
2    eoip-main     bridge1  yes     1  0x80             10                  10  none    
```

现在两个站点处于同一个二层广播域中。可以在两个站点上配置同一网络中的 IP 地址。
