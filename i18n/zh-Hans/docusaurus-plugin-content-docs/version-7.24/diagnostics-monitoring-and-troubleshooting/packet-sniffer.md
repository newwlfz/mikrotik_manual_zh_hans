---
title: "数据包嗅探器"
description: "Packet Sniffer 是 MikroTik RouterOS 的一款工具，用于捕获和分析网络数据包，以诊断问题或检测安全威胁。它支持按 IP、MAC、端口、协议等条件过滤，并可将数据包保存为 PCAPNG 格式，或将其流式传输到 PC 进行分析。"
tags:
  - 'packet-sniffer'
  - 'filtering'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/packet-sniffer
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "数据包嗅探器"
translated_at: "2026-12-13T06:13:20.119Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

数据包嗅探器是一种工具，可捕获并分析发往路由器、从路由器发出或经过路由器的数据包。在诊断网络或防御网络攻击时，数据包嗅探非常有用。

:::warning
启用 client-to-client forwarding 时，无线客户端之间的单播流量对嗅探工具不可见。

**警告：** 在网桥上启用硬件卸载时处理的数据包将不可见（未知单播、广播和组播等泛洪数据包可能可见）。

**提示：** 嗅探器在数据包进入防火墙之前（direction=rx）或离开防火墙之后（direction=tx）捕获数据包。
:::

## 数据包嗅探器配置 {#packet-sniffer-configuration}

RouterOS 内置嗅探器可根据各种协议捕获数据包。

在以下示例中，我们将配置嗅探器，使其匹配经过 ether1 接口的数据包：

```ros
[admin@MikroTik] > /tool/sniffer/start interface=ether1           
[admin@MikroTik] > /tool/sniffer/stop                             
[admin@MikroTik] > /tool/sniffer/save file-name=/flash/test.pcap            
MikroTik] > /file/print where name~"test" 
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME        TYPE  SIZE  CREATION-TIME       
9  flash/test.pcap  file  3696  2019-12-04 10:48:16
```

你可以从文件区下载捕获的数据包。然后使用 [Wireshark](https://www.wireshark.org/) 等数据包分析器分析文件：

![](/img/51eba29d22b6b595.webp)

如果你将数据包流式传输到 PC 并使用 Wireshark，为确保只查看流式传输的数据，需要应用与嗅探器所用端口匹配的过滤器；默认使用 37008。此外，建议使用 `filter-stream=yes`。

![](/img/8c085953276cc99e.png)

:::warning
请注意，嗅探到的数据包仅保留 10 分钟。如需永久保留，请设置 “file-name” 直接保存，或按前述说明执行 “save” 命令。

**重要提示：** 从 RouterOS 7.20 开始，嗅探工具以 PCAPNG 格式保存捕获的数据包。[traffic-generator inject-pcap](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) 功能从 RouterOS 7.21 起支持 PCAPNG 格式。
:::

**子菜单：** `/tool/sniffer`

| 属性 | 描述 |
| :-- | :-- |
| **file-limit**（*整数 10..4294967295[KiB]*；默认值：**1000KiB**） | 文件大小限制。达到限制后，嗅探器将停止。 |
| **file-name**（*字符串*；默认值：） | 保存嗅探到的数据包的文件名。 |
| **filter-cpu**（*整数*；默认值：） | 用作过滤条件的 CPU 核心。 |
| **filter-ip-address**（*ip/mask[,ip/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的 IP 地址。 |
| **filter-dst-ip-address**（*ip/mask[,ip/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的目标 IP 地址。 |
| **filter-src-ip-address**（*ip/mask[,ip/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的源 IP 地址。 |
| **filter-ipv6-address**（*ipv6/mask[,ipv6/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的 IPv6 地址。 |
| **filter-dst-ipv6-address**（*ipv6/mask[,ipv6/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的目标 IPv6 地址。 |
| **filter-src-ipv6-address**（*ipv6/mask[,ipv6/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的源 IPv6 地址。 |
| **filter-mac-address**（*mac/mask[,mac/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的 MAC 地址和 MAC 地址掩码。 |
| **filter-dst-mac-address**（*mac/mask[,mac/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的目标 MAC 地址和 MAC 地址掩码。 |
| **filter-src-mac-address**（*mac/mask[,mac/mask]（最多 16 项）*；默认值：） | 最多 16 个用作过滤条件的源 MAC 地址和 MAC 地址掩码。 |
| **filter-port**（*[!]port[,port]（最多 16 项）*；默认值：） | 最多 16 个以逗号分隔的用作过滤条件的端口。也可使用预定义端口名列表，例如 ssh 和 telnet。 |
| **filter-dst-port**（*[!]port[,port]（最多 16 项）*；默认值：） | 最多 16 个以逗号分隔的用作过滤条件的目标端口。也可使用预定义端口名列表，例如 ssh 和 telnet。 |
| **filter-src-port**（*[!]port[,port]（最多 16 项）*；默认值：） | 最多 16 个以逗号分隔的用作过滤条件的源端口。也可使用预定义端口名列表，例如 ssh 和 telnet。 |
| **filter-ip-protocol**（*[!]protocol[,protocol]（最多 16 项）*；默认值：） | 最多 16 个以逗号分隔的用作过滤条件的 IP/IPv6 协议。IP 协议（可使用协议编号代替协议名称）：<ul><li><strong>ipsec-ah</strong> - IPsec AH 协议</li><li><strong>ipsec-esp</strong> - IPsec ESP 协议</li><li><strong>ddp</strong> - 数据报投递协议</li><li><strong>egp</strong> - 外部网关协议</li><li><strong>ggp</strong> - 网关到网关协议</li><li><strong>gre</strong> - 通用路由封装</li><li><strong>hmp</strong> - 主机监控协议</li><li><strong>idpr-cmtp</strong> - idpr 控制消息传输</li><li><strong>icmp</strong> - 互联网控制消息协议</li><li><strong>icmpv6</strong> - 互联网控制消息协议 v6</li><li><strong>igmp</strong> - 互联网组管理协议</li><li><strong>ipencap</strong> - IP 中封装 IP</li><li><strong>ipip</strong> - IP 封装</li><li><strong>encap</strong> - IP 封装</li><li><strong>iso-tp4</strong> - ISO 传输协议第 4 类</li><li><strong>ospf</strong> - 开放式最短路径优先</li><li><strong>pup</strong> - parc 通用数据包协议</li><li><strong>pim</strong> - 协议无关组播</li><li><strong>rspf</strong> - 无线最短路径优先</li><li><strong>rdp</strong> - 可靠数据报协议</li><li><strong>st</strong> - st 数据报模式</li><li><strong>tcp</strong> - 传输控制协议</li><li><strong>udp</strong> - 用户数据报协议</li><li><strong>vmtp</strong> - 通用消息传输</li><li><strong>vrrp</strong> - 虚拟路由器冗余协议</li><li><strong>xns-idp</strong> - xerox XNS IDP</li><li><strong>xtp</strong> - xpress 传输协议</li></ul> |
| **filter-mac-protocol**（*[!]protocol[,protocol]（最多 16 项）*；默认值：） | 最多 16 个以逗号分隔的用作过滤条件的条目。MAC 协议（可使用协议编号代替协议名称）：<ul><li><strong>802.2</strong> - 802.2 帧（0x0004）</li><li><strong>arp</strong> - 地址解析协议（0x0806）</li><li><strong>capsman</strong> - CAPsMAN 与 CAP 之间的 MAC 层连接（0x88BB）</li><li><strong>dot1x</strong> - EAPoL IEEE 802.1X（0x888E）</li><li><strong>homeplug-av</strong> - HomePlug AV MME（0x88E1）</li><li><strong>ip</strong> - 互联网协议第 4 版（0x0800）</li><li><strong>ipv6</strong> - 互联网协议第 6 版（0x86DD）</li><li><strong>ipx</strong> - 互联网数据包交换（0x8137）</li><li><strong>lacp</strong> - 链路聚合控制协议（0x8809）</li><li><strong>lldp</strong> - 链路层发现协议（0x88CC）</li><li><strong>loop-protect</strong> - Loop Protect 协议（0x9003）</li><li><strong>macsec</strong> - MAC 安全 IEEE 802.1AE（0x88E5）</li><li><strong>mpls-multicast</strong> - MPLS 组播（0x8848）</li><li><strong>mpls-unicast</strong> - MPLS 单播（0x8847）</li><li><strong>mvrp</strong> - 多 VLAN 注册协议（0x88F5）</li><li><strong>packing-compr</strong> - 使用压缩 <a href="/docs/system-information-and-utilities/ip-packing">IP packing</a> 封装的数据包（0x9001）</li><li><strong>packing-simple</strong> - 使用简单 <a href="/docs/system-information-and-utilities/ip-packing">IP packing</a> 封装的数据包（0x9000）</li><li><strong>pppoe</strong> - PPPoE 会话阶段（0x8864）</li><li><strong>pppoe-discovery</strong> - PPPoE 发现阶段（0x8863）</li><li><strong>rarp</strong> - 反向地址解析协议（0x8035）</li><li><strong>romon</strong> - 路由器管理覆盖网络 RoMON（0x88BF）</li><li><strong>service-vlan</strong> - 运营商桥接（IEEE 802.1ad）&amp; 最短路径桥接 IEEE 802.1aq（0x88A8）</li><li><strong>vlan</strong> - 带 VLAN 标记的帧（IEEE 802.1Q）以及具有 NNI 兼容性的最短路径桥接 IEEE 802.1aq（0x8100）</li></ul> |
| **filter-stream**（*yes \| no*；默认值：**yes**） | 发往嗅探服务器的嗅探数据包将被忽略。 |
| **filter-size**（*整数[-整数]:0..65535*；默认值：） | 按指定的数据包大小或大小范围（字节）进行过滤。 |
| **filter-direction**（*any \| rx \| tx*；默认值：） | 指定应用过滤的方向。 |
| **filter-interface**（*all \| name*；默认值：**all**） | 嗅探器运行所在的接口名称。**all** 表示嗅探器将在所有接口上嗅探数据包。 |
| **filter-operator-between-entries**（*and \| or*；默认值：**or**） | 更改具有多个条目的过滤器的逻辑运算方式。 |
| **filter-vlan**（*整数[,整数]:0..4095*；默认值：） | 最多 16 个用作过滤条件的 VLAN ID。 |
| **memory-limit**（*整数 10..4294967295[KiB]*；默认值：**100KiB**） | 用于存储嗅探数据的内存大小。 |
| **memory-scroll**（*yes \| no*；默认值：**yes**） | 达到内存限制时是否覆盖较早的嗅探数据。 |
| **only-headers**（*yes \| no*；默认值：**no**） | 在内存中仅保存数据包的头部，而非整个数据包。 |
| **show-frame（*yes \| no*；默认值：no）** | 在命令行中运行快速嗅探时是否查看帧的内容。 |
| **streaming-enabled**（*yes \| no*；默认值：**no**） | 定义是否将嗅探到的数据包发送到流服务器。 |
| **streaming-server**（*IP*；默认值：**0.0.0.0**） | Tazmen Sniffer Protocol（TZSP）流接收端。 |
| **streaming-port**（*port*；默认值：**37008**） | 将 TZSP 数据包流式发送到的端口。 |

:::danger
`file-size` 限制不应配置为超过可用空闲内存的值！
:::

### 数据包嗅探快速模式 {#packet-sniffer-quick-mode}

快速模式会在数据包被过滤时显示结果，并使用大小受限的数据包缓冲区。可为过滤设置多个属性。如果未设置任何属性，将使用当前配置。

```ros
[admin@MikroTik] > /tool/sniffer/quick ip-protocol=icmp
Columns: INTERFace, TIME, NUm, DIr, SRC-MAC, DST-MAC, SRC-ADDRESS, DST-ADDRESS, PROTOCOl, SIze, Cpu, FP
INTERF  TIME    NU  DI  SRC-MAC            DST-MAC            SRC-ADDRESS     DST-ADDRESS     PROTOCO  SI  C  FP
ether7  35.472  79  <-  6C:3B:6B:ED:83:69  6C:3B:6B:ED:81:83  10.155.126.252  10.155.126.253  ip:icmp  70  7  no
ether7  35.472  80  ->  6C:3B:6B:ED:81:83  6C:3B:6B:ED:83:69  10.155.126.253  10.155.126.252  ip:icmp  70  7  no
ether1  35.595  81  <-  6C:3B:6B:ED:83:63  6C:3B:6B:ED:81:7D  172.24.24.2     172.24.24.1     ip:icmp  70  4  no
ether1  35.595  82  ->  6C:3B:6B:ED:81:7D  6C:3B:6B:ED:83:63  172.24.24.1     172.24.24.2     ip:icmp  70  4  no
ether7  36.457  83  <-  6C:3B:6B:ED:83:69  6C:3B:6B:ED:81:83  10.155.126.252  10.155.126.253  ip:icmp  70  7  no
ether7  36.457  84  ->  6C:3B:6B:ED:81:83  6C:3B:6B:ED:83:69  10.155.126.253  10.155.126.252  ip:icmp  70  7  no
ether1  36.6    85  <-  6C:3B:6B:ED:83:63  6C:3B:6B:ED:81:7D  172.24.24.2     172.24.24.1     ip:icmp  70  4  no
ether1  36.6    86  ->  6C:3B:6B:ED:81:7D  6C:3B:6B:ED:83:63  172.24.24.1     172.24.24.2     ip:icmp  70  4  no
```

:::warning
除非设置了 *fast-path* 参数，否则在同一接口上使用数据包嗅探器时不会显示 Traffic-Generator 数据包。
:::

### 数据包嗅探协议 {#packet-sniffer-protocols}

在此子菜单中，可以查看所有已嗅探的协议及其在总嗅探量中的占比。

```ros
[admin@MikroTik] /tool/sniffer/protocol> print 
 # PROTOCOL IP-PROTOCOL PORT                                     PACKETS      BYTES        SHARE
 0 802.2                                                              1         60        0.05%
 1 ip                                                               215     100377       99.04%
 2 arp                                                                2        120        0.11%
 3 ipv6                                                               6        788        0.77%
 4 ip       tcp                                                     210      99981       98.65%
 5 ip       udp                                                       3        228        0.22%
 6 ip       ospf                                                      2        168        0.16%
 7 ip       tcp         8291 (winbox)                               210      99981       98.65%
 8 ip       tcp         36771                                       210      99981       98.65%
 9 ip       udp         646                                           3        228        0.22%
```

### Packet Sniffer 主机 {#packet-sniffer-host}

该子菜单列出了参与你所嗅探的数据交换的主机。

```ros
[admin@MikroTik] /tool/sniffer/host> print 
 # ADDRESS         RATE                PEEK-RATE           TOTAL            
 0 10.5.101.3      0bps/0bps           0bps/720bps         0/90             
 1 10.5.101.10     0bps/0bps           175.0kbps/19.7kbps  61231/7011       
 2 10.5.101.13     0bps/0bps           0bps/608bps         0/76             
 3 10.5.101.14     0bps/0bps           0bps/976bps         0/212            
 4 10.5.101.15     0bps/0bps           19.7kbps/175.0kbps  7011/61231       
 5 224.0.0.2       0bps/0bps           608bps/0bps         76/0             
 6 224.0.0.5       0bps/0bps           1440bps/0bps        302/0 
```

### Packet Sniffer 连接 {#packet-sniffer-connections}

在此处可获取嗅探期间所监视连接的列表。

```ros
[admin@MikroTik] /tool/sniffer/connection> print
Flags: A - active
  #   SRC-ADDRESS       DST-ADDRESS             BYTES     RESENDS   MSS
  0 A 10.0.0.241:1839   10.0.0.181:23 (telnet)  6/42      60/0      0/0
  1 A 10.0.0.144:2265   10.0.0.181:22 (ssh)     504/252   504/0     0/0
```
