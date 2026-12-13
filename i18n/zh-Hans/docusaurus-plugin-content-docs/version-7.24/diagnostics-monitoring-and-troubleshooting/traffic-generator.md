---
title: "Traffic Generator"
description: 'Traffic Generator is a MikroTik RouterOS tool for evaluating device performance by generating and sending raw packets over ports, collecting latency, jitter, throughput, and packet loss data. It supports advanced features like OOO detection and PCAP injection, with configurable properties and commands for quick setup.'
tags:
  - 'traffic-generator'
  - 'packet-generation'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/traffic-generator
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T06:42:12.400Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Traffic Generator 是一种工具，可用于评估 DUT（被测设备）或 SUT（被测系统）的性能。

该工具可以在指定端口上生成并发送 RAW 数据包。它还会收集延迟和抖动值、TX/RX 速率，统计丢失的数据包数量，并检测乱序（OOO）数据包。

Traffic Generator 的用法与 [bandwidth test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) 工具类似，也可生成会被路由回数据包生成器的数据包，以便进行高级状态收集。

:::info
在生成数据包的设备上，无法使用嗅探工具、Torch 或出接口上的防火墙捕获 traffic-generator 生成的数据包。

由于此工具可能被恶意使用，可以通过输入命令 '/system/device-mode/update traffic-gen=no' 并在之后按住复位按钮来锁定此功能。
:::

## 通用 {#general}

**子菜单：** `/tool/traffic-generator`

该菜单用于设置流量生成器的通用属性，并包含快速启动和停止该工具的命令。

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **latency-distribution-max** (*time*; Default: **100us**) | 延迟分布测量的最大延迟范围。RouterOS 将根据此值决定使用哪个延迟范围作为 latency-distribution-measure-interval 属性。 |
| **measure-out-of-order** (*yes \| no*; Default: ) | 是否测量乱序（Out-of-Order）数据包。默认值取决于 CPU 类型（多核 CPU 默认为 **no**；单核 CPU 默认为 **yes**）。在多核设备上启用该属性时，单个流将仅使用一个 CPU 核心。 |
| **stats-samples-to-keep** (*integer*; Default: **100**) | 要收集多少个数据样本 |
| **test-id** (*integer [0..255]*; Default: **0**) |  |

### 只读属性 {#read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **latency-distribution-samples** (*integer*) | 显示 latency-distribution-measure-interval 被划分为多少个独立时间段 |
| **latency-distribution-measure-interval** (*time*) | 显示总延迟测量范围 |
| **running** (*yes \| no*) | 显示流量生成器工具是否已启动。 |

### 命令 {#commands}

| 属性 | 说明 |
| :-- | :-- |
| **quick** () | 该命令用于快速启动数据包生成器并将统计信息输出到终端。该命令还接受多个参数，用于覆盖 packet template 和 stream 设置中的配置。接受的参数包括 <strong>duration、entries-to-show、freeze-frame-interval、id、interface、mbps、measure-out-of-order、packet-count、packet-size、port、pps、stream、test-id、tx-template</strong><ul><li>tx-template - 用于生成流量的数据包模板（最多 16 个模板）</li><li>duration - 测试运行时长</li><li>entries-to-show - 向终端打印的状态行数</li><li>freeze-frame-interval - 向终端更新状态的频率</li></ul> 其余参数并非该命令专用，已在其他章节说明。 <br/>运行 quick 命令时指定的参数会覆盖已配置的值。如果某参数仅为一种报头指定，则该值会（在需要时）乘以所有其他报头。 |
| **start** () | 该命令在后台启动流量生成器工具。它接受一个参数 **test-id** |
| **stop** () | 该命令停止由 **start** 命令启动的流量生成器工具。 |
| **inject** () | 将原始数据注入接口。 |
| **inject-pcap** () | 直接从 PCAP 或 PCAPNG 文件注入原始数据。 <br/><br/><strong>重要提示：</strong>从 RouterOS 7.20 开始，<a href="/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer">嗅探工具</a>以 PCAPNG 格式保存捕获的数据包。 <br/> 从 RouterOS 7.21 开始，traffic-generator 的 inject-pcap 功能支持 PCAPNG 格式。 <br/> |

## 数据包模板 {#packet-template}

**子菜单：** `/tool/traffic-generator/packet-template`

该子菜单允许根据提供的参数构建数据包。根据这些参数，可以构建带 VLAN 标签的 IP 数据包并设置 UDP 端口。系统会根据提供的参数生成原始数据包模板。

如需更底层的数据包，或要充分利用流量生成器，请使用 raw-packet-template 构造器来构造数据包。

如果数据包中同一类型的头部出现多次，则头部字段值以逗号分隔列表的形式传入。（例如，如果有两个 IP 头部，则源地址写作 “IP-src=1.1.1.1,2.2.2.2”。）

为更快地构造头部，许多头部字段值都采用假定值。例如，如果头部栈为 “mac, IP”，则流量生成器可假定 mac-protocol 值为 “IP”。又如，如果指定了 “port” 或 “interface” 设置，流量生成器可假定 “mac-src” 为接口的 MAC 地址。假定值具有以 “assumed-” 开头的独特名称，且为只读。手动指定的值会覆盖假定值。

:::info
假定值不会自动更新。编辑模板后会假定新的值。“packet-template set 0” 足以触发新的假定值。
:::

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*; Default: ) | 对所构建数据包的简短描述。 |
| **compute-checksum-from-offset** (*no-checksum \| integer[0..4294967295]*; Default: ) | 指定从数据包的哪个字节偏移处开始计算 2 字节校验和（示例：设置为 14，以在计算校验和时跳过数据包的以太网头） |
| **data** (*incrementing \| random \| specific-byte \| uninitialized*; Default: **uninitialized**) | 指定数据包有效载荷的填充方式：<ul><li><strong>uninitialized</strong> - 数据包数据（头部之后）未初始化，但不为零。速度最快。</li><li><strong>specific-byte</strong> - 与 data-byte 设置配合使用</li><li><strong>incrementing</strong> - 数据包数据填充为“00 01 02 03”等</li><li><strong>random</strong> - 数据包数据填充为随机字节。速度最慢。</li></ul> |
| **data-byte** (*hex [0..FF]*; Default: **0**) | 用于填充数据包有效载荷的字节。 |
| **interface** (*string*; Default: ) | 数据包模板的可选参数。该参数与“port”设置互斥。指定“interface”可使用户无需在 port 菜单中为该接口创建 port 条目。实际上，port 条目是动态创建的。这在进行快速测试时很有用。 |
| **ip-dscp** (*list of integer[0..255] (max 16 times)*; Default: ) | 将设置在 IP 头中的单个或多个 DS Field（DS Field 包含 DSCP 值和 ECN 值） |
| **ip-dst** (*list of IP/Netmask (max 16 times)*; Default: ) | 生成 IP 头时将使用的目的 IP 地址列表。 |
| **ip-frag-off** (*list of integer[0..65535] (max 16 times)*; Default: ) | IP 头中的分片偏移列表。 |
| **ip-gateway** (*IP*; Default: ) | 当发送方和接收方为同一设备时，无法根据 **ip-dst** 自动确定下一跳。如果指定了 ip-gateway，数据包模板将根据解析得到的 ip-gateway 推定目的 MAC 地址。 |
| **ip-id** (*list of integer [0..65535]*; Default: ) |  |
| **ip-protocol** (*list of IP protocols (max 16 times)*; Default: ) |  |
| **ip-src** (*list of IP/Mask (max 16 times)*; Default: ) |  |
| **ip-ttl** (*list of integer [0..255] (max 16 times)*; Default: ) |  |
| **mac-dst** (*list of MAC/MASK (max 16 times)*; Default: ) |  |
| **mac-protocol** (*list of mac protocols (max 16 times)*; Default: ) |  |
| **mac-src** (*list of MAC/MASK (max 16 times)*; Default: ) |  |
| **name** (*string*; Default: ) | 模板的描述性名称。 |
| **port** (*string*; Default: ) | 数据包模板的可选参数。表示使用该模板生成的数据包应从哪个 port 发出。port 也可在其他位置指定，例如在 stream 设置中。该参数与 interface 设置互斥。 |
| **raw-header** (*string (max 16 times)*; Default: ) | 以十六进制字符串形式表示的原始数据包头。 |
| **udp-dst-port** (*list of port [0..65535]/mask [0..FFFF] (max 16 times)*; Default: ) |  |
| **udp-src-port** (*list of port [0..65535]/mask [0..FFFF] (max 16 times)*; Default: ) |  |
| **vlan-id** (; Default: ) |  |
| **vlan-priority** (; Default: ) |  |
| **vlan-protocol** (; Default: ) |  |
| **header-stack** (*list of ip \| mac \| raw \| udp \| vlan (max 16 times)*; Default: **ip**) | 生成的数据包应具有的头部序列。目前支持：<br/><ul><li><strong>mac</strong> - 以太网头（14 字节）</li><li><strong>vlan</strong> - 以太网 VLAN 标签（4 字节）</li><li><strong>ip</strong> - IPv4 头（20 字节）</li><li><strong>udp</strong> - UDP 头（8 字节）</li><li><strong>raw</strong> - 以十六进制字符串指定的任意字节</li></ul>大多数头部类型可在头部中多次出现。每个数据包最多只能有 2 个 IP 头和 1 个 UDP 头。根据我们在网络协议方面的实践经验，对可能的头部序列施加了一些限制（例如，VLAN 头只能跟在 mac 头或另一个 VLAN 头之后）。<br/>流量生成器会为数据包模板建议第一个头部（在 port 菜单中）。但这并非强制执行。 |

## 端口配置 {#port-configuration}

**子菜单：** `/tool/traffic-generator/port`

This menu allows configuring ports that will be associated with a specific interface and will be used to receive/send generated packets.

**Properties**

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Whether the port is disabled and does not participate in receiving/sending the packets |
| **name** (*string*; Default: ) | Descriptive name of the port |
| **interface** (*string*; Default: ) | Name of the interface associated with the port. |

### Read-Only Properties {#read-only-properties-1}

| Property | Description |
| :-- | :-- |
| **dynamic** (*yes \| no*) | Whether the port configuration is generated automatically. |
| **first-header** (*ip \| mac \| raw \| udp \| vlan*) | Shows the suggested first header for packets to be sent out of the specified interface. This information can be used when creating packet templates. |
| **inactive** (*yes \| no*) | Whether the port is inactive and can't participate in tx/rx of the packets. |

## Stats

**Sub-menu:** `/tool/traffic-generator/stats`

If the traffic generator is not running in **quick** mode then all statistics about the test are stored in this menu.

### Latency Distribution

**Sub-menu:** `/tool/traffic-generator/stats/latency-distribution`

This sub-menu shows how many packets are received in a specific latency range. The latency range can be viewed by streams or by sequences (for example, **print stream-num=3**, **print seq=10**)

Here is an example output of the latency graph:

```ros
[admin@test-host] /tool/traffic-generator/stats/latency-distribution> print            
 # LATENCY                 COUNT        SHARE GRAPH                                               
 0 0-15.5us                    0           0%
 1 15.5us-31us                 0           0%
 2 31us-46.5us                 0           0%
 3 46.5us-62.1us               0           0%
 4 62.1us-77.6us               0           0%
 5 77.6us-93.1us               0           0%
 6 93.1us-109us                0           0%
 7 109us-124us                 0           0%
 8 124us-140us                 0           0%
 9 140us-155us                 0           0%
10 155us-171us                 0           0%
11 171us-186us                 4           0% *                                                   
12 186us-202us                29           0% *                                                   
13 202us-217us                90       0.001% *                                                   
14 217us-233us               302       0.004% *                                                   
15 233us-248us               630       0.009% *                                                   
16 248us-264us               789       0.011% *                                                   
17 264us-279us             1 384       0.021% -*                                                  
18 279us-295us             1 990        0.03% --*                                                 
19 295us-310us             2 966       0.045% ---*                                                
20 310us-326us             4 089       0.062% -----*                                              
21 326us-341us             4 958       0.075% ------*                                             
22 341us-357us             6 059       0.091% -------*                                            
23 357us-372us             6 660       0.101% --------*                                           
24 372us-388us             8 320       0.126% ----------*                                         
25 388us-403us             9 988       0.151% -------------*                                      
26 403us-419us            11 781       0.178% ---------------*                                    
27 419us-434us            12 512       0.189% ----------------*                                   
28 434us-450us            13 836        0.21% -----------------*                                  
29 450us-465us            15 681       0.238% --------------------*                               
30 465us-481us            17 740       0.269% ----------------------*                             
31 481us-496us            19 913       0.302% --------------------------*                         
32 496us-512us            21 106        0.32% ---------------------------*                        
33 512us-528us            22 848       0.346% -----------------------------*                      
34 528us-543us            25 059        0.38% --------------------------------*                   
35 543us-559us            26 593       0.403% ----------------------------------*                 
36 559us-574us            27 663       0.419% -----------------------------------*                
37 574us-590us            29 351       0.445% -------------------------------------*              
38 590us-605us            31 265       0.474% ----------------------------------------*           
39 605us-621us            33 224       0.504% -------------------------------------------*        
40 621us-636us            34 464       0.523% --------------------------------------------*       
41 636us-652us            35 630        0.54% ----------------------------------------------*     
42 652us-667us            37 245       0.565% ------------------------------------------------*   
43 667us-683us            38 158       0.579% -------------------------------------------------*  
44 683us-698us            38 626       0.586% --------------------------------------------------* 
45 698us-714us            38 985       0.591% --------------------------------------------------* 
46 714us-729us            39 061       0.592% --------------------------------------------------* 
47 729us-745us            39 750       0.603% ---------------------------------------------------*
48 745us-760us            39 145       0.594% --------------------------------------------------* 
49 760us-776us            39 162       0.594% --------------------------------------------------* 
50 776us-791us            38 197       0.579% -------------------------------------------------*  
51 791us-807us            37 811       0.573% -------------------------------------------------*  
52 807us-822us            37 364       0.567% ------------------------------------------------*   
53 822us-838us            36 770       0.558% -----------------------------------------------*    
54 838us-853us            35 831       0.543% ----------------------------------------------*     
55 853us-869us            35 380       0.536% ----------------------------------------------*     
56 869us-884us            34 472       0.523% --------------------------------------------*       
57 884us-900us            33 672       0.511% -------------------------------------------*        
58 900us-915us            33 799       0.513% --------------------------------------------*       
59 915us-931us            32 754       0.497% ------------------------------------------*         
60 931us-946us            32 339        0.49% ------------------------------------------*         
61 946us-962us            32 419       0.492% ------------------------------------------*         
62 962us-977us            32 107       0.487% -----------------------------------------*          
63 977us-993us            31 552       0.478% -----------------------------------------*          
64 0-993us             1 221 523       18.54%
```

## Properties {#properties-1}

| Property | Description |
| :-- | :-- |
| **count** (*integer*) | Number of packets in the current latency range |
| **graph** (*string*) | graphical representation of share |
| **latency** (*string*) | latency range |
| **share** (*percent*) | Percentage of packets falling in this latency range. |

### Stream Stats

**Sub-menu:** `/tool/traffic-generator/stats/stream`

This sub-menu stores statistics sorted by streams. Output is the same as in **quick** mode.

```ros
[admin@test-host] /tool/traffic-generator/stats/stream> print 
 # SEQ    NUM     TX-PACKET   TX-RATE     RX-PACKET   RX-RATE   LOST-PACKET LOST-RATE
 0 1      3          43 064 499.5Mbps        25 180 292.0Mbps        17 884 207.4Mbps
 1 1      4          43 062 499.5Mbps        39 946 463.3Mbps         3 116  36.1Mbps
 2 1      TOT        86 126 999.0Mbps        65 126 755.4Mbps        21 000 243.6Mbps
 3 2      3          43 544 505.1Mbps        30 449 353.2Mbps        13 095 151.9Mbps
 4 2      4          43 543 505.0Mbps        42 982 498.5Mbps           561   6.5Mbps
 5 2      TOT        87 087 1010.2...        73 431 851.7Mbps        13 656 158.4Mbps

... 

59 20     TOT        87 277 1012.4...        73 755 855.5Mbps        13 522 156.8Mbps
60 21     3          43 546 505.1Mbps        30 605 355.0Mbps        12 941 150.1Mbps
61 21     4          43 546 505.1Mbps        42 682 495.1Mbps           864  10.0Mbps
62 21     TOT        87 092 1010.2...        73 287 850.1Mbps        13 805 160.1Mbps
63 TOT    3         913 942 504.8Mbps       629 210 347.5Mbps       284 732 157.2Mbps
64 TOT    4         913 939 504.8Mbps       898 374 496.2Mbps        15 565   8.5Mbps
65 TOT    TOT     1 827 881 1009.6...     1 527 584 843.8Mbps       300 297 165.8Mbps
```

### Port Stats

**Sub-menu:** `/tool/traffic-generator/stats/port`

This sub-menu stores statistics sorted by rx/tx ports.

```ros
[admin@test-host] /tool/traffic-generator/stats/port> print 
 # SEQ    PORT        RX-UNK-PACKET    RX-UNK-BYTE RX-UNK...     TX-PACKET   TX-RATE     RX-PACKET
 0 1      port0:et...             0              0      0bps        43 064 499.5Mbps        39 946
 1 1      port1:et...             0              0      0bps        43 062 499.5Mbps        25 180
 2 1      TOT                     0              0      0bps        86 126 999.0Mbps        65 126
 3 2      port0:et...             0              0      0bps        43 544 505.1Mbps        42 982
 4 2      port1:et...             0              0      0bps        43 543 505.0Mbps        30 449
 5 2      TOT                     0              0      0bps        87 087 1010.2...        73 431
 6 3      port0:et...             0              0      0bps        43 540 505.0Mbps        42 615
 7 3      port1:et...             0              0      0bps        43 540 505.0Mbps        30 191
 8 3      TOT                     0              0      0bps        87 080 1010.1...        72 806
```

### Raw Stats

**Sub-menu:** `/tool/traffic-generator/stats/raw`

This sub-menu stores raw statistics data.

```ros
[admin@test-host] /tool/traffic-generator/stats/raw> print 
 # SEQ    PORT       NUM     TX-PACKET   TX-RATE     RX-PACKET   RX-RATE   LOST-PACKET LOST-RATE
 0 1      port0:e... 3          43 064 499.5Mbps             0      0bps        43 064 499.5Mbps
 1 1      port1:e... 3               0      0bps        25 180 292.0Mbps       -25 180 292.0Mbps
 2 1      TOT        3          43 064 499.5Mbps        25 180 292.0Mbps        17 884 207.4Mbps
 3 1      port0:e... 4               0      0bps        39 946 463.3Mbps       -39 946 463.3Mbps
 4 1      port1:e... 4          43 062 499.5Mbps             0      0bps        43 062 499.5Mbps
 5 1      TOT        4          43 062 499.5Mbps        39 946 463.3Mbps         3 116  36.1Mbps
 6 1      port0:e... TOT        43 064 499.5Mbps        39 946 463.3Mbps         3 118  36.1Mbps
 7 1      port1:e... TOT        43 062 499.5Mbps        25 180 292.0Mbps        17 882 207.4Mbps
 8 2      port0:e... 3          43 544 505.1Mbps             0      0bps        43 544 505.1Mbps
 9 2      port1:e... 3               0      0bps        30 449 353.2Mbps       -30 449 353.2Mbps
10 2      TOT        3          43 544 505.1Mbps        30 449 353.2Mbps        13 095 151.9Mbps
```

## Streams

### Properties {#properties-2}

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Whether the stream is disabled |
| **mbps** (*integer [0..4294967295]*; Default: **0**) | Value in Megabits per second that the stream will try to generate. |
| **name** (*string*; Default: ) | Descriptive name of the stream. |
| **num** (*integer [0..15]*; Default: **0**) |  |
| **packet-size** (*integer[1..65535] [-integer[1..65535]]*; Default: **0**) | Generated size of the packets in bytes. Can be set as the range for random packet size generation. |
| **port** (*string*; Default: ) | Name of the port from the Port menu that will be used to transmit packets. |
| **pps** (*integer [0..4294967295]*; Default: **0**) | Packets per second that the stream will try to generate. |
| **tx-template** (*string*; Default: ) | Name of the packet template from packet-template or raw-packet-template menus used as the packet content source. |

## Configuration Examples

### IPsec tunnel performance test

Consider the following test setup

![](/img/5bae37f27f75c657.webp)

System Under Test (SUT) consists of two routers connected to a traffic generator server. The connection between both SUT routers is IPSec encrypted.

The traffic generator will run two streams:

- In a direction from 1.1.1.0/24 network to 2.2.2.0/24 network.
- In a direction from 2.2.2.0/24 network to 1.1.1.0/24 network.

#### R1 routing and IPsec setup

```ros
/ip/address
add address=192.168.33.1/30 interface=ether1
add address=1.1.1.2/24 interface=ether2

/ip/route 
add dst-address=2.2.2.0/24 gateway=192.168.33.2

/ip/ipsec/proposal
set default enc-algorithms=aes-128

/ip/ipsec/peer
add address=192.168.33.2 secret=123

/ip/ipsec/policy
add sa-src-address=192.168.33.1 sa-dst-address=192.168.33.2 \
    src-address=1.1.1.0/24 dst-address=2.2.2.0/24 tunnel=yes
```

#### R2 routing and IPsec setup

```ros
/ip/address
add address=192.168.33.2/30 interface=ether1
add address=2.2.2.2/24 interface=ether2

/ip/route 
add dst-address=1.1.1.0/24 gateway=192.168.33.1

/ip/ipsec/proposal
set default enc-algorithms=aes-128

/ip/ipsec/peer
add address=192.168.33.1 secret=123

/ip/ipsec/policy
add sa-src-address=192.168.33.2 sa-dst-address=192.168.33.1 \
    src-address=2.2.2.0/24 dst-address=1.1.1.0/24 tunnel=yes
```

#### Traffic generator server setup

```ros
/ip/address
add address=1.1.1.1/24 interface=ether2
add address=2.2.2.1/24 interface=ether3
```

First, we will define which ports will be used as traffic generator tx/rx ports.

```ros
/tool/traffic-generator/port
add disabled=no interface=ether2 name=port0
add disabled=no interface=ether3 name=port1
```

To construct the actual packet that will be generated, packet-template is used.

```ros
/tool/traffic-generator/packet-template
add header-stack=mac,ip,udp ip-dst=2.2.2.1/32 ip-gateway=1.1.1.2 ip-src=1.1.1.1/32 \
    name=routing-1 port=port0
add header-stack=mac,ip,udp ip-dst=1.1.1.1/32 ip-gateway=2.2.2.2 ip-src=2.2.2.1/32 \
    name=routing-2 port=port1
```

Notice that mac addresses were not specified since the template generator can assume the next-hop mac address automatically by sending ARP messages. Since we are doing routing and the destination IP is not directly reachable, we have set **the ip-gateway** parameter to determine the next-hop mac-address.

When running **print** you can see all assumed (detected) values including MAC addresses.

```ros
[admin@test-host] /tool/traffic-generator/packet-template> print 
 0 name="routing-1" header-stack=mac,ip,udp port=port0 
   assumed-mac-dst=00:0C:42:00:38:9D assumed-mac-src=00:0C:42:40:94:25 
   assumed-mac-protocol=ip assumed-ip-dscp=0 assumed-ip-id=0 
   assumed-ip-frag-off=0 assumed-ip-ttl=64 assumed-ip-protocol=udp 
   ip-src=1.1.1.1/32 ip-dst=2.2.2.1/32 assumed-udp-src-port=100 
   assumed-udp-dst-port=200 ip-gateway=1.1.1.2 data=uninitialized data-byte=0 

 1 name="routing-2" header-stack=mac,ip,udp port=port1 
   assumed-mac-dst=00:0C:42:00:38:D1 assumed-mac-src=00:0C:42:40:94:26 
   assumed-mac-protocol=ip assumed-ip-dscp=0 assumed-ip-id=0 
   assumed-ip-frag-off=0 assumed-ip-ttl=64 assumed-ip-protocol=udp 
   ip-src=2.2.2.1/32 ip-dst=1.1.1.1/32 assumed-udp-src-port=100 
   assumed-udp-dst-port=200 ip-gateway=2.2.2.2 data=uninitialized data-byte=0
```

For example, if any router in SUT were to change, the assumed mac-addresses would not be updated automatically. To update packet templates, simply issue the command:

```ros
/tool/traffic-generator/packet-template/set [find]
```

The last part is to configure streams

```ros
/tool/traffic-generator/stream
add disabled=no mbps=500 name=str1 id=3 packet-size=1450 port=port0 pps=0 \
    tx-template=routing-1
add disabled=no mbps=500 name=str3 id=4 packet-size=1450 port=port1 pps=0 \
    tx-template=routing-2
```

Notice that each stream has a unique **id** value. This value identifies stream packets, otherwise, the traffic generator will not work.

Now we are ready to run the test. In this case, **quick** mode will be used:

```ros
[admin@test-host] /tool/traffic-generator> quick mbps=450
SEQ    NUM     TX-PACKET   TX-RATE     RX-PACKET   RX-RATE        RX-OOO   LOST-PACKET LOST-RATE 
37     4          39 488 458.0Mbps        39 270 455.5Mbps        15 509           218   2.5Mbps 
37     TOT        78 976 916.1Mbps        76 485 887.2Mbps        22 529         2 491  28.8Mbps 
38     3          38 957 451.9Mbps        37 657 436.8Mbps         7 078         1 300  15.0Mbps 
38     4          38 958 451.9Mbps        38 402 445.4Mbps        14 763           556   6.4Mbps 
38     TOT        77 915 903.8Mbps        76 059 882.2Mbps        21 841         1 856  21.5Mbps 
39     3          38 816 450.2Mbps        37 893 439.5Mbps         7 307           923  10.7Mbps 
39     4          38 815 450.2Mbps        38 642 448.2Mbps        15 110           173   2.0Mbps 
39     TOT        77 631 900.5Mbps        76 535 887.8Mbps        22 417         1 096  12.7Mbps 
40     3          39 779 461.4Mbps        37 415 434.0Mbps         7 136         2 364  27.4Mbps 
40     4          39 780 461.4Mbps        39 567 458.9Mbps        15 908           213   2.4Mbps 
40     TOT        79 559 922.8Mbps        76 982 892.9Mbps        23 044         2 577  29.8Mbps 
41     3          39 218 454.9Mbps        37 089 430.2Mbps         7 075         2 129  24.6Mbps 
41     4          39 218 454.9Mbps        38 663 448.4Mbps        15 752           555   6.4Mbps 
41     TOT        78 436 909.8Mbps        75 752 878.7Mbps        22 827         2 684  31.1Mbps 
42     3          39 188 454.5Mbps        37 906 439.7Mbps         6 729         1 282  14.8Mbps 
42     4          39 187 454.5Mbps        38 954 451.8Mbps        15 565           233   2.7Mbps 
42     TOT        78 375 909.1Mbps        76 860 891.5Mbps        22 294         1 515  17.5Mbps 
TOT    3       1 645 468 454.4Mbps     1 568 201 433.1Mbps       280 174        77 267  21.3Mbps 
TOT    4       1 645 464 454.4Mbps     1 626 896 449.3Mbps       627 480        18 568   5.1Mbps 
TOT    TOT     3 290 932 908.9Mbps     3 195 097 882.4Mbps       907 654        95 835  26.4Mbps
```

Stats show throughput of each stream and total throughput of both streams, Out-of-order packet count, Loss rate, latency, and jitter.
