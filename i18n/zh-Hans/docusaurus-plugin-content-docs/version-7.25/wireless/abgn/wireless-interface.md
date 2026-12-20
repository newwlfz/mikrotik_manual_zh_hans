---
title: "无线接口"
description: "RouterOS 无线接口支持 IEEE 802.11 标准，具备全面的功能，包括多种模式（client、AP、bridge）、加密协议、信道宽度调整以及高级传输设置，可实现最佳的无线网络性能。"
tags:
  - 'wireless'
  - 'arp'
  - 'channel-width'
source: https://manual.mikrotik.com/docs/7.25/wireless/abgn/wireless-interface
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-20T11:29:26.667Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "无线接口"
---

---

## 概述 {#overview}

**软件包：** wireless

RouterOS 无线功能遵循 IEEE 802.11 标准。它完整支持 802.11a、802.11b、802.11g、802.11n 和 802.11ac，并提供 WPA、WEP、AES 加密、无线分布式系统（WDS）、动态频率选择（DFS）、虚拟接入点、Nstreme 和 Nv2 专有协议等附加功能，以及更多特性。

无线功能可工作于多种模式：客户端（station）、接入点、无线网桥等。客户端/station 也可工作于不同模式。支持的完整模式列表请参阅[无线站点模式](/docs/wireless/user-guides/wireless-station-modes)。

## 通用接口属性 {#general-interface-properties}

**Sub-menu:** `/interface/wireless`

| Property | Description |
| :-- | :-- |
| **adaptive-noise-immunity** (*ap-and-client-mode \| client-mode \| none*; Default: **none**) | 该属性仅对基于 Atheros 芯片组的无线网卡有效。 |
| **allow-sharedkey** (*yes \| no*; Default: **no**) | 允许 WEP Shared Key 客户端连接。请注意，这些客户端不进行任何身份验证（WEP 共享密钥不与任何内容比对）——它们会立即被接受（如果访问列表允许）。 |
| **ampdu-priorities** (*list of integer [0..7]*; Default: **0**) | 需要协商并使用 AMPDU 发送（聚合帧并使用块确认发送）的帧优先级。使用 AMPDU 可提高吞吐量，但可能增加延迟，因此对实时流量（语音、视频）可能并不理想。正因如此，默认仅为 best-effort 流量启用 AMPDU。 |
| **amsdu-limit** (*integer [0..8192]*; Default: **8192**) | 协商后允许设备准备的最大 AMSDU。AMSDU 聚合可显著提高吞吐量，尤其是对小帧，但在发生丢包时，由于需重传聚合帧，可能增加延迟。发送和接收 AMSDU 也会增加 CPU 占用。 |
| **amsdu-threshold** (*integer [0..8192]*; Default: **8192**) | 允许包含在 AMSDU 中的最大帧大小。 |
| **antenna-gain** (*integer [0..4294967295]*; Default: **0**) | 天线增益，单位为 dBi，用于根据 **country** 规定计算最大发射功率。 |
| **antenna-mode** (*ant-a \| ant-b \| rxa-txb \| txa-rxb*; Default: ) | 选择用于发送和接收的天线<ul><li><em>ant-a</em> - 仅使用“a”天线</li><li><em>ant-b</em> - 仅使用“b”天线</li><li><em>txa-rxb</em> - 使用“a”天线发送，“b”天线接收</li><li><em>rxa-txb</em> - 使用“b”天线发送，“a”天线接收</li></ul> |
| **area** (*string*; Default: ) | 标识无线网络组。该值由 AP 通告，可在 [connect-list](/docs/wireless/abgn/wireless-interface#connect-list) 中通过 **area-prefix** 匹配。这是一项专有扩展。 |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled**) | [ARP](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together) |
| **arp-timeout** (*auto \| integer*; Default: **auto**) | ARP 超时是指不再收到来自该 IP 的数据包后，ARP 记录在 ARP 表中保留的时间。值 **auto** 等于 **/ip/settings** 中 **arp-timeout** 的值，默认值为 30s。 |
| **band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn \| 5ghz-a/n/ac \| 5ghz-onlyac \| 5ghz-n/ac*; Default: ) | 定义所使用的数据速率、信道频率和信道宽度的集合。 |
| **basic-rates-a/g** (*12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps \| 6Mbps \| 9Mbps*; Default: **6Mbps**) | 与 **basic-rates-b** 属性类似，但用于 5ghz、5ghz-10mhz、5ghz-5mhz、5ghz-turbo、2.4ghz-b/g、2.4ghz-onlyg、2ghz-10mhz、2ghz-5mhz 和 2.4ghz-g-turbo 频段。 |
| **basic-rates-b** (*11Mbps \| 1Mbps \| 2Mbps \| 5.5Mbps*; Default: **1Mbps**) | List of basic rates, used for 2.4ghz-b, 2.4ghz-b/g and 2.4ghz-onlyg bands. Client will connect to AP only if it supports all basic rates announced by the AP. AP will establish WDS link only if it supports all basic rates of the other AP. <br/>This property has effect only in AP modes, and when value of <strong>rate-set</strong> is configured. |
| **bridge-mode** (*disabled \| enabled*; Default: **enabled**) | 允许使用 station-bridge 模式。[Wireless Station Modes](/docs/wireless/user-guides/wireless-station-modes) |
| **burst-time** (*integer \| disabled*; Default: **disabled**) | 以微秒为单位的时间，用于在不停止的情况下发送数据。请注意，在 burst-time 微秒期间，该网络中的其他无线网卡将无法发送数据。该设置仅适用于基于 AR5000、AR5001X 和 AR5001X+ 芯片组的网卡。 |
| **channel-width** (*20/40/80/160mhz-Ceeeeeee \| 20/40/80/160mhz-XXXXXXXX \| 20/40/80/160mhz-eCeeeeee \| 20/40/80/160mhz-eeCeeeee \| 20/40/80/160mhz-eeeCeeee \| 20/40/80/160mhz-eeeeCeee \| 20/40/80/160mhz-eeeeeCee \| 20/40/80/160mhz-eeeeeeCe \| 20/40/80/160mhz-eeeeeeeC \| 20/40/80mhz-Ceee \| 20/40/80mhz-eCee \| 20/40/80mhz-eeCe \| 20/40/80mhz-eeeC \| 20/40/80mhz-XXXX \| 20/40mhz-Ce \| 20/40mhz-eC \| 20/40mhz-XX \| 40mhz-turbo \| 20mhz \| 10mhz \| 5mhz*; Default: **20mhz**) | 扩展信道（如 Ce、eC 等）用于添加额外的 20MHz 扩展信道，并指定其位于控制（主）信道的下方还是上方。扩展信道使 802.11n 设备可使用总计最多 40MHz（802.11ac 最多 160MHz）的频谱，从而提高最大吞吐量。带 XX 和 XXXX 扩展的信道宽度会根据每个频率上同时运行的设备数量，自动扫描较不拥挤的控制信道频率，并自动选择“C”——控制信道频率。 |
| **comment** (*string*; Default: ) | 接口的简短描述 |
| **compression** (*yes \| no*; Default: **no**) | 将该属性设置为 *yes* 将允许使用硬件压缩。无线接口必须支持硬件压缩。与不使用压缩的设备之间的连接仍可正常工作。 |
| **country** (*name of the country \| no\_country\_set*; Default: **etsi**) | 限制可用的频段、频率以及每个频率的最大发射功率。同时指定 **scan-list** 的默认值。值 *no\_country\_set* 是符合 FCC 的信道集合。 |
| **default-ap-tx-limit** (*integer [0..4294967295]*; Default: **0**) | 对于不匹配 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中任何条目的客户端所使用的 **ap-tx-limit** 值。0 表示不限制。 |
| **default-authentication** (*yes \| no*; Default: **yes**) | 在 AP 模式下，这是不匹配 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中任何条目的客户端的 **authentication** 值。在 station 模式下，这是不匹配 [connect-list](/docs/wireless/abgn/wireless-interface#connect-list) 中任何条目的 AP 的 **connect** 值。 |
| **default-client-tx-limit** (*integer [0..4294967295]*; Default: **0**) | 对于不匹配 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中任何条目的客户端所使用的 **client-tx-limit** 值。0 表示不限制。 |
| **default-forwarding** (*yes \| no*; Default: **yes**) | 对于不匹配 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中任何条目的客户端所使用的 **forwarding** 值。 |
| **disable-running-check** (*yes \| no*; Default: **no**) | 设置为 **yes** 时，接口始终带有 running 标志。设置为 **no** 时，路由器会判断网卡是否处于工作状态——对 AP 而言，需要有一个或多个客户端注册到它；对 station 而言，需要已连接到 AP。 |
| **disabled** (*yes \| no*; Default: **yes**) | 接口是否被禁用 |
| **disconnect-timeout** (*time [0s..15s]*; Default: **3s**) | 该时间间隔从最低数据速率上第三次发送失败开始计算。此时，最低数据速率上已有 3 \* (**hw-retries** + 1) 次帧发送失败。在 **disconnect-timeout** 期间，数据包将按 **on-fail-retry-time** 间隔重试发送。如果在 **disconnect-timeout** 期间仍无法成功发送任何帧，则连接关闭，并将此事件记录为“extensive data loss”。帧成功发送会重置该计时器。 |
| **distance** (*integer \| dynamic \| indoors*; Default: **dynamic**) | 在判定发送失败之前等待单播帧确认（<strong>ACK</strong>）的时长，即 <strong>ACK-Timeout</strong>。distance 值有以下行为：<ul><li><em>Dynamic</em> - 使 AP 检测并使用对所有已连接客户端都有效的最小超时值。</li><li><em>Indoor</em> - 使用硬件芯片制造商设置的默认 ACK 超时值。</li><li><em>Number</em> - 使用输入值按公式计算：ACK-timeout = ((<strong>distance</strong> * 1000) + 299) / 300 us；</li></ul>Nstreme/Nv2 协议不使用确认机制。 |
| **frame-lifetime** (*integer [0..4294967295]*; Default: **0**) | 丢弃排队等待发送时间超过 **frame-lifetime** 的帧。默认情况下，当该属性值为 *0* 时，帧仅在连接关闭后才被丢弃。 |
| **frequency** (*integer [0..4294967295]*; Default: ) | Channel frequency value in MHz on which AP will operate. Allowed values depend on the selected band, and are restricted by <strong>country</strong> setting and wireless card capabilities. This setting has <strong>no effect</strong> if interface is in any of <strong>station</strong> modes, or in <em>wds-slave</em> mode, or if DFS is active. <br/><em>Note</em>: If using mode "superchannel", any frequency supported by the card will be accepted, but on the RouterOS client, any non-standard frequency must be configured in the <a href="/docs/wireless/abgn/wireless-interface#scan-list">scan-list</a>, otherwise it will not be scanning in non-standard range. In WinBox, scanlist frequencies are in <em>bold</em>, any other frequency means the clients will need scan-list configured. |
| **frequency-mode** (*manual-txpower \| regulatory-domain \| superchannel*; Default: **regulatory\_domain**) | 提供三种频率模式：<ul><li><em>regulatory-domain</em> - 根据 <strong>country</strong> 的值限制可用信道及每个信道的最大发射功率</li><li><em>manual-txpower</em> - 同上，但不限制最大发射功率。</li><li><em>superchannel</em> - 合规性测试模式。允许使用网卡支持的所有信道。</li></ul>每个频段的可用信道列表可在 <strong>/interface/wireless/info/allowed-channels</strong> 中查看。该模式允许测试默认 scan-list 和/或法规域之外的无线信道。该模式只应在受控环境中使用，或在你所在地区拥有特殊使用许可时使用。 |
| **frequency-offset** (*integer [-2147483648..2147483647]*; Default: **0**) | 当所使用无线网卡的工作频率与 RouterOS 显示的频率不同（例如网卡使用了变频器）时，可指定偏移量。因此，如果网卡工作在 4000MHz 但 RouterOS 显示 5000MHz，将偏移量设置为 1000MHz，即可正确显示。该值单位为 MHz，可为正数或负数。 |
| **guard-interval** (*any \| long*; Default: **any**) | 是否允许使用短保护间隔（关于其对吞吐量的影响，请参阅 802.11n MCS 规范）。"any" 将根据数据速率使用短或长保护间隔，"long" 将使用长保护间隔。 |
| **hide-ssid** (*yes \| no*; Default: **no**) | <ul><li><em>yes</em> - AP 不在 beacon 帧中包含 SSID，也不响应使用广播 SSID 的 probe 请求。</li><li><em>no</em> - AP 在 beacon 帧中包含 SSID，并响应使用广播 SSID 的 probe 请求。</li></ul>该属性仅在 AP 模式下有效。将其设置为 <em>yes</em> 可使某些客户端软件不再将该网络显示在无线网络列表中。更改该设置不会提高无线网络的安全性，因为 AP 发送的其他帧中仍包含 SSID。 |
| **ht-basic-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7**) | 每个连接客户端都必须支持的[调制与编码方案](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。 |
| **ht-supported-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7; mcs-8; mcs-9; mcs-10; mcs-11; mcs-12; mcs-13; mcs-14; mcs-15; mcs-16; mcs-17; mcs-18; mcs-19; mcs-20; mcs-21; mcs-22; mcs-23**) | 该设备通告为支持的[调制与编码方案](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。 |
| **hw-fragmentation-threshold** (*integer[256..3000] \| disabled*; Default: **disabled**) | 指定通过无线介质传输时的最大分片大小（字节）。802.11 标准数据包（在 802.11 术语中为 MSDU）分片允许在通过无线介质传输之前对数据包分片，以提高传输成功的概率（仅正确传输的分片才需重传）。请注意，由于协议开销以及收发双方资源占用的增加，传输分片数据包的效率低于传输未分片的数据包。 |
| **hw-protection-mode** (*cts-to-self \| none \| rts-cts*; Default: **none**) | 帧保护支持属性 [Frame protection support](/docs/wireless/abgn/wireless-interface#frame-protection-support-rtscts) |
| **hw-protection-threshold** (*integer [0..65535]*; Default: **0**) | 帧保护支持属性 [Frame protection support](/docs/wireless/abgn/wireless-interface#frame-protection-support-rtscts) |
| **hw-retries** (*integer [0..15]*; Default: **7**) | 在未视为传输失败的情况下重试发送帧的次数。失败时数据速率降低并再次发送该帧。在最低支持速率上连续三次失败后，将暂停向该目标传输，暂停时长为 **on-fail-retry-time**。之后再次发送该帧。该帧会被持续重传，直至传输成功，或客户端在 **disconnect-timeout** 后被断开。在此期间，如果超过 **frame-lifetime**，该帧可能被丢弃。 |
| **installation** (*any \| indoor \| outdoor*; Default: **any**) | 调整 scan-list，以使用所设置国家/地区的室内、室外或全部频率。 |
| **interworking-profile** (*enabled \| disabled*; Default: **disabled**) |  |
| **keepalive-frames** (*enabled \| disabled*; Default: **enabled**) | 仅在无线接口处于 mode=**ap-bridge** 时适用。如果客户端约 20 秒内没有通信，AP 会发送“keepalive-frame”。**注意：**禁用该功能可能导致 registration-table 中出现“幽灵”客户端。 |
| **l2mtu** (*integer [0..65536]*; Default: **1600**) |  |
| **mac-address** (*MAC*; Default: ) |  |
| **master-interface** (*string*; Default: ) | 具有 *virtual-ap* 能力的无线接口名称。仅当 master 接口处于 *ap-bridge*、*bridge*、*station* 或 *wds-slave* 模式时，Virtual AP 接口才能工作。该属性仅用于 Virtual AP 接口。 |
| **max-station-count** (*integer [1..2007]*; Default: **2007**) | 关联客户端的最大数量。WDS 链路也计入该限制。 |
| **mode** (*station \| station-wds \| ap-bridge \| bridge \| alignment-only \| nstreme-dual-slave \| wds-slave \| station-pseudobridge \| station-pseudobridge-clone \| station-bridge*; Default: **station**) | 在不同的 station 模式和接入点（AP）模式之间进行选择。<a href="/docs/wireless/user-guides/wireless-station-modes">Station 模式</a>：<br/><ul><li><em>station</em> - 基本 station 模式。查找并连接到可接受的 AP。</li><li><em>station-wds</em> - 与 <em>station</em> 相同，但使用专有扩展与 AP 建立 WDS 链路。AP 的配置必须允许与该设备建立 WDS 链路。请注意，该模式不使用 wds 中的条目。</li><li><em>station-pseudobridge</em> - 与 <em>station</em> 相同，但额外对所有流量进行 MAC 地址转换。允许将接口加入网桥。</li><li><em>station-pseudobridge-clone</em> - 与 <em>station-pseudobridge</em> 相同，但使用 <strong>station-bridge-clone-mac</strong> 地址连接 AP。</li><li>station-bridge - 在 station 设备上提供透明的、与协议无关的 L2 网桥支持。当通过 bridge-mode 参数启用时，RouterOS AP 接受 station-bridge 模式的客户端。在此模式下，AP 维护一张转发表，记录哪些 MAC 地址可通过哪个 station 设备到达。仅适用于 RouterOS AP。在 station-bridge 模式下，无法连接到由 CAPsMAN 控制的 CAP。</li></ul><br/>🛈 <strong>重要：</strong><code>wireless</code> 的 station-bridge 模式与运行较新 <code>wifi</code> 软件包的 AP 不兼容，反之亦然。<br/><br/> AP 模式：<br/><ul><li><em>ap-bridge</em> - 基本接入点模式。</li><li><em>bridge</em> - 与 <em>ap-bridge</em> 相同，但仅限一个关联客户端。</li><li><em>wds-slave</em> - 与 <em>ap-bridge</em> 相同，但会扫描具有相同 <strong>ssid</strong> 的 AP 并建立 WDS 链路。如果该链路丢失或无法建立，则继续扫描。如果 <strong>dfs-mode</strong> 为 <em>radar-detect</em>，则扫描期间无法发现启用了 <strong>hide-ssid</strong> 的 AP。</li></ul> 特殊模式：<br/><ul><li><em>alignment-only</em> - 将接口置于持续发送模式，用于对准远端天线。</li><li><em>nstreme-dual-slave</em> - 允许该接口用于 nstreme-dual 配置。</li></ul> 伪桥模式下的 MAC 地址转换通过检查数据包并建立 IP 与 MAC 地址对应表来实现。所有数据包都以伪桥使用的 MAC 地址发送到 AP，而收到的数据包的 MAC 地址则从地址转换表中还原。所有非 IP 数据包在地址转换表中只有单个条目，因此在桥接网络中若有多个主机，则无法可靠地使用非 IP 协议。<strong>注意：</strong>IPv6 无法通过伪桥工作 <br/> |
| **mtu** (*integer [0..65536]*; Default: **1500**) |  |
| **multicast-buffering** (*disabled \| enabled*; Default: **enabled**) | 对于具有省电功能的客户端，将组播数据包缓冲到下一个 beacon 时间。客户端应唤醒以接收 beacon，通过接收 beacon 得知有待发送的组播数据包，并应等待组播数据包被发送。 |
| **multicast-helper** (*default \| disabled \| full*; Default: **default**) | 设置为 <strong>full</strong> 时，组播数据包将以单播目标 MAC 地址发送，从而解决无线链路上的组播问题。该选项只应在接入点上启用，客户端应配置为 <strong>station-bridge</strong> 模式。<ul><li>disabled - 禁用 helper，并以组播目标 MAC 地址发送组播数据包</li><li>dhcp - 在发送之前将 DHCP 数据包的 MAC 地址改为单播 MAC 地址</li><li>full - 在发送之前将所有组播数据包的 MAC 地址改为单播 MAC 地址</li><li>default - 默认选择，当前设置为 <em>dhcp</em>。该值可能在未来版本中更改。</li></ul> |
| **name** (*string*; Default: ) | 接口名称 |
| **noise-floor-threshold** (*default \| integer [-128..127]*; Default: **default**) | 仅供高级使用，因为它可能严重影响接口性能。可以手动设置噪声底限阈值。默认情况下为动态计算。该属性还会影响接收信号强度。该属性仅对非 AC 芯片有效。 |
| **nv2-cell-radius** (*integer [10..200]*; Default: **30**) | 该设置影响 AP 为客户端发起连接所分配的竞争时隙大小，以及用于估计到客户端距离的时隙大小。设置值过小时，距离较远的客户端可能难以连接，和/或出现“ranging timeout”错误而断开。虽然在正常运行期间该设置的影响应可忽略，但为保持最大性能，建议非必要不增大该设置，以免 AP 预留实际从未使用的时间，而应将其分配给实际数据传输。<ul><li>在 AP 上：到最远客户端的距离，单位 km</li><li>在 station 上：无影响</li></ul> |
| **nv2-noise-floor-offset** (*default \| integer [0..20]*; Default: **default**) |  |
| **nv2-preshared-key** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* |  |
| **nv2-qos** (*default \| frame-priority*; Default: **default**) | 设置数据包优先级机制：先发送高优先级队列的数据，再发送较低优先级队列的数据，直至 0 优先级队列。当链路被高优先级队列数据占满时，低优先级数据不再发送。请非常谨慎地使用，该设置在 AP 上生效<ul><li><strong>frame-priority</strong> - 可手动设置，可通过 Mangle 规则调整。</li><li><strong>default</strong> - 默认设置，小数据包获得优先权以获得最佳延迟</li></ul> |
| **nv2-queue-count** (*integer [2..8]*; Default: **2**) |  |
| **nv2-security** (*disabled \| enabled*; Default: **disabled**) |  |
| **on-fail-retry-time** (*time [100ms..1s]*; Default: **100ms**) | 在最低数据速率上第三次发送失败后，等待指定的时间间隔后再重试。 |
| **periodic-calibration** (*default \| disabled \| enabled*; Default: **default**) | 设置为 *default* 时，如果 [info](/docs/wireless/abgn/wireless-interface#info) 的 **default-periodic-calibration** 属性为 *enabled*，则启用周期性校准。该属性的值取决于无线网卡的类型。该属性仅对基于 Atheros 芯片组的网卡有效。 |
| **periodic-calibration-interval** (*integer [1..10000]*; Default: **60**) | 该属性仅对基于 Atheros 芯片组的网卡有效。 |
| **preamble-mode** (*both \| long \| short*; Default: **both**) | 短前导码模式是 802.11b 标准的一个选项，可减少每帧开销。<ul><li>在 AP 上：<ul><li><em>long</em> - 不使用短前导码。</li><li><em>short</em> - 通告短前导码能力。不接受不具备该能力的客户端连接。</li><li><em>both</em> - 通告短前导码能力。</li></ul></li><li>在 station 上：<ul><li><em>long</em> - 不使用短前导码。</li><li><em>short</em> - 如果 AP 不支持短前导码则不连接。</li><li><em>both</em> - 如果 AP 支持则使用短前导码。</li></ul></li></ul> |
| **prism-cardtype** (*100mW \| 200mW \| 30mW*; Default: ) | 指定所安装的 Prism 无线网卡的类型。 |
| **proprietary-extensions** (*post-2.9.25 \| pre-2.9.25*; Default: **post-2.9.25**) | RouterOS 在管理帧的信息元素中包含专有信息。该参数控制这些信息的包含方式。<ul><li><em>pre-2.9.25</em> - 这是较旧的方法。它可以与较新版本的 RouterOS 互通。该方法与某些客户端不兼容，例如基于 Centrino 的客户端。</li><li><em>post-2.9.25</em> - 使用标准化的方式包含厂商特定信息，与较新的无线客户端兼容。</li></ul> |
| **radio-name** (*string*; Default: **MAC address of an interface**) | 设备的描述性名称，显示在远端设备的 registration table 条目中。这是一项专有扩展。 |
| **rate-selection** (*advanced \| legacy*; Default: **advanced**) | 默认值为 **advanced**；**legacy** 模式效率较低，仅为向后兼容而保留。 |
| **rate-set** (*configured \| default*; Default: **default**) | 有两个选项可用：<ul><li><em>default</em> - 使用默认的基本速率集和支持速率集。<strong>basic-rates</strong> 和 <strong>supported-rates</strong> 参数的值无效。</li><li><em>configured</em> - 使用 <strong>basic-rates</strong>、<strong>supported-rates</strong>、<strong>basic-mcs</strong>、<strong>mcs</strong> 的值。<a href="/docs/wireless/abgn/wireless-interface#basic-and-mcs-rate-table">基本速率与 MCS 速率表</a>。</li></ul> |
| **rx-chains** (*list of integer [0..3]*; Default: **0**) | 用于接收的天线。在当前 MikroTik 路由器中，必须同时启用 RX 和 TX 链，该链才会被启用。 |
| scan-list <br/>(<em>Comma separated list of frequencies and frequency ranges &#124; default. The type also supports the range:step option</em>; Default: <strong>default</strong>) | <em>default</em> 值为所选频段中网卡支持且被 <strong>country</strong> 和 <strong>frequency-mode</strong> 设置允许的所有信道（该列表可在 <a href="/docs/wireless/abgn/wireless-interface#info">info</a> 中查看）。在 <em>5ghz</em> 频段中，默认 scan list 的信道以 20MHz 为步长；在 <em>5ghz-turbo</em> 频段中以 40MHz 为步长；其他所有频段以 5MHz 为步长。如果手动指定 <strong>scan-list</strong>，则采用所有匹配的信道。（示例：<strong>scan-list</strong>=<em>default,5200-5245,2412-2427</em> - 将使用当前频段的 scan list 默认值，并向其中添加 5200-5245 或 2412-2427 范围内的受支持频率。）在 WinBox 或 Webfig 中，请将每个频率或频率范围作为单独的 scan-list 条目输入；那里不支持逗号分隔的列表。<br/>scan-list 还支持步长，可手动指定扫描步长。示例：<strong>scan-list</strong>=<em>5500-5600:20</em> 将生成如下 scan-list 值 <em>5500,5520,5540,5560,5580,5600</em> |
| **security-profile** (*string*; Default: **default**) | [安全配置文件](/docs/wireless/abgn/wireless-interface#security-profiles)中的配置文件名称 |
| **secondary-channel** (*integer*; Default: **""**) | 指定辅助信道，用于启用 80+80MHz 传输。要禁用 80+80MHz 功能，请将 secondary-channel 设置为 "" 或通过 CLI/GUI 取消该值。 |
| **ssid** (*string (0..32 chars)*; Default: **value of [/system/identity](/docs/system-information-and-utilities/identity)**) | SSID（服务集标识符）是用于标识无线网络的名称。 |
| **skip-dfs-channels** (*string \| 10min-cac \| all \| disabled*; Default: **disabled**) | 这些值用于跳过所有 DFS 信道，或专门跳过 5600-5650MHz 范围内检测可能需要长达 10min 的 DFS CAC 信道。 |
| **station-bridge-clone-mac** (*MAC*; Default: ) | 该属性仅在 <em>station-pseudobridge-clone</em> 模式下有效。连接到 AP 时使用该 MAC 地址。如果该值为 <em>00:00:00:00:00:00</em>，station 最初将使用无线接口的 MAC 地址。<br/>一旦需要发送带有另一设备 MAC 地址的数据包，station 将使用该地址重新连接到 AP。 |
| **station-roaming** (*disabled \| enabled*; Default: **disabled**) | Station Roaming 功能仅适用于 802.11 无线协议，且仅适用于 station 模式。[Station Roaming](/docs/wireless/abgn/wireless-interface#station-roaming) |
| **supported-rates-a/g** (*list of rates [12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps \| 6Mbps \| 9Mbps]*; Default: **6Mbps; 9Mbps; 12Mbps; 18Mbps; 24Mbps; 36Mbps; 48Mbps; 54Mbps**) | 支持的速率列表，用于除 *2ghz-b* 之外的所有频段。 |
| **supported-rates-b** (*list of rates [11Mbps \| 1Mbps \| 2Mbps \| 5.5Mbps]*; Default: **1Mbps; 2Mbps; 5.5Mbps; 11Mbps**) | 支持的速率列表，用于 *2ghz-b*、*2ghz-b/g* 和 *2ghz-b/g/n* 频段。两个设备仅使用双方都支持的速率进行通信。该属性仅在 **rate-set** 的值为 *configured* 时生效。 |
| **tdma-period-size** (*integer [1..10]*; Default: **2**) | 指定 TDMA 周期，单位为毫秒。它可能对较远距离的链路有帮助，可略微提高带宽，但同时也会增加延迟。 |
| **tx-chains** (*list of integer [0..3]*; Default: **0**) | 用于发送的天线。在当前 MikroTik 路由器中，必须同时启用 RX 和 TX 链，该链才会被启用。 |
| **tx-power** (*integer [-30..40]*; Default: ) | 对于 802.11ac 无线接口，它是总功率；对于 802.11a/b/g/n，它是每条链的功率。 |
| **tx-power-mode** (*default, card-rates, all-rates-fixed, manual-table*; Default: **default**) | 设置无线网卡的发射功率模式<ul><li>default - 使用存储在网卡中的值</li><li>all-rates-fixed - 对所有数据速率使用相同的发射功率。如果发射功率设置高于网卡在所用速率下的额定值，可能损坏网卡。</li><li>manual-table - 分别为每个速率定义发射功率。如果发射功率设置高于网卡在所用速率下的额定值，可能损坏网卡。</li><li>card-rates - 根据 <strong>tx-power</strong> 参数的值，使用为每个速率计算的发射功率。旧版模式，仅与目前已停产的产品兼容。</li></ul> |
| **update-stats-interval** (; Default: ) | 向客户端请求更新信号强度和 ccq 值的频率。访问 <a href="/docs/wireless/abgn/wireless-interface#registration-table">registration-table</a> 也会触发这些值的更新。<br/>这是一项专有扩展。 |
| **vht-basic-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **MCS 0-7**) | 每个连接客户端都必须支持的<a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">调制与编码方案</a>。MCS 规范请参阅 802.11ac。可为每个空间流设置 MCS 区间 <br/><ul><li><em>none</em> - 不使用所选空间流</li><li><em>MCS 0-7</em> - 客户端必须支持 MCS-0 至 MCS-7</li><li><em>MCS 0-8</em> - 客户端必须支持 MCS-0 至 MCS-8</li><li><em>MCS 0-9</em> - 客户端必须支持 MCS-0 至 MCS-9</li></ul> |
| **vht-supported-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **MCS 0-9**) | 该设备通告为支持的<a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">调制与编码方案</a>。MCS 规范请参阅 802.11ac。可为每个空间流设置 MCS 区间 <br/><ul><li><em>none</em> - 不使用所选空间流</li><li><em>MCS 0-7</em> - 设备通告支持 MCS-0 至 MCS-7</li><li><em>MCS 0-8</em> - 设备通告支持 MCS-0 至 MCS-8</li><li><em>MCS 0-9</em> - 设备通告支持 MCS-0 至 MCS-9</li></ul> |
| **wds-cost-range** (*start [-end] integer[1..200000000]*; Default: **50-150**) | WDS 链路的网桥端口开销会根据测得的链路吞吐量自动调整。如果开销变化超过 10%，或距上次调整已超过 20 秒，则每 5 秒重新计算并调整端口开销。将该属性设置为 <em>0</em> 会禁用自动开销调整。<br/>自动调整对已手动配置为网桥端口的 WDS 链路不起作用。 |
| **wds-default-bridge** (*string \| none*; Default: **none**) | 当 WDS 链路建立且 wds 接口状态变为 *running* 时，该接口将作为网桥端口添加到该属性指定的网桥接口。当 WDS 链路丢失时，wds 接口会从网桥中移除。如果 WDS 链路激活时 wds 接口已包含在某个网桥配置中，则不会将其添加到 指定的网桥，并且将（需要编辑） |
| **wds-default-cost** (*integer [1..200000000]*; Default: **100**) | WDS 链路的初始网桥端口开销。 |
| **wds-ignore-ssid** (*yes \| no*; Default: **no**) | 默认情况下，两个 AP 之间只有在工作于同一频率且具有相同的 SSID 值时才能创建 WDS 链路。如果该属性设置为 *yes*，则不检查远端 AP 的 SSID。该属性对来自 *station-wds* 模式客户端的连接没有影响。如果 **wds-mode** 为 *static-mesh* 或 *dynamic-mesh*，它也不起作用。 |
| **wds-mode** (*disabled \| dynamic \| dynamic-mesh \| static \| static-mesh*; Default: **disabled**) | 控制如何与其他设备（AP 和处于 <em>station-wds</em> 模式的客户端）建立 WDS 链路。<ul><li><em>disabled</em> 不允许 WDS 链路。</li><li><em>static</em> 仅允许在 WDS 中手动配置的 WDS 链路</li><li><em>dynamic</em> 还允许与未在 WDS 中配置的设备建立 WDS 链路，并动态创建所需条目。此类动态 WDS 条目在与另一 AP 的连接丢失后会自动移除。</li></ul> -mesh 模式使用不同（更好）的方法在 AP 之间建立链路，与处于非 mesh 模式的 AP 不兼容。该方法可避免仅由两个 AP 之一创建的单向 WDS 链路，此类链路无法传递任何数据。当 AP 或 station 与另一 AP 建立 WDS 连接时，它会使用 connect-list 检查该连接是否被允许。如果处于 station-wds 模式的 station 正与 AP 建立连接，则 AP 使用 access-list 检查该连接是否被允许。如果模式为 station-wds，则该属性不起作用。 |
| **wireless-protocol** (*802.11 \| any \| nstreme \| nv2 \| nv2-nstreme \| nv2-nstreme-802.11 \| unspecified*; Default: **any**) | 指定无线接口上使用的协议；<ul><li><em>unspecified</em> - 先前 RouterOS 版本（v3.x、v4.x）使用的协议模式。Nstreme 由旧的 enable-nstreme 设置启用，无法配置 Nv2。</li><li><em>any</em> ：在 AP 上 - 常规 802.11 接入点或 Nstreme 接入点；在 station 上 - 在没有特定顺序的情况下选择接入点，可由 connect-list 规则更改。</li><li><em>nstreme</em> - 启用 Nstreme 协议（与旧的 enable-nstreme 设置相同）。</li><li><em>nv2</em> - 启用 Nv2 协议。</li><li><em>nv2 nstreme</em> ：在 AP 上 - 使用第一个 wireless-protocol 设置，始终为 Nv2；在 station 上 - 先搜索 Nv2 接入点，再搜索 Nstreme 接入点。</li><li><em>nv2 nstreme 802.11</em> - 在 AP 上 - 使用第一个 wireless-protocol 设置，始终为 Nv2；在 station 上 - 先搜索 Nv2 接入点，然后搜索 Nstreme 接入点，再搜索常规 802.11 接入点。</li></ul>⚠️ <strong>警告：</strong>Nv2 不支持 Virtual AP |
| **wmm-support** (*disabled \| enabled \| required*; Default: **disabled**) | 指定是否启用 [WMM](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority)。仅适用于频段 B 和 G。其他频段无论该设置如何都会启用。 |
| **wps-mode** (*disabled \| push-button \| push-button-virtual-only*; Default: **depending on the device model**) | [WPS Server](/docs/wireless/abgn/wireless-interface#wps-server) |

### 重置物理接口 MAC 地址 {#reset-physical-interface-mac-address}

可使用命令 `reset-mac-address` 将物理接口的 MAC 地址重置为默认值。

```ros
/interface/wireless/reset-mac-address wlan1
```

### 发射功率的表示 {#transmit-power-representation}

802.11n 无线芯片组的发射功率按每条链路计算。802.11ac 无线芯片组的发射功率按总功率计算。

| 无线芯片组 | 启用的链路数 | 每条链路的功率 | 总功率 |
| :-- | --: | :-- | :-- |
| 802.11n | 1 | 等于所选的 Tx Power | 等于所选的 Tx Power |
| 802.11n | 2 | 等于所选的 Tx Power | +3dBm |
| 802.11n | 3 | 等于所选的 Tx Power | +5dBm |
| 802.11ac | 1 | 等于所选的 Tx Power | 等于所选的 Tx Power |
| 802.11ac | 2 | -3dBm | 等于所选的 Tx Power |
| 802.11ac | 3 | -5dBm | 等于所选的 Tx Power |
| 802.11ac | 4 | -6dBm | 等于所选的 Tx Power |

### 基础速率和 MCS 速率表 {#basic-and-mcs-rate-table}

默认的基础速率和支持速率取决于所选频段

| band | basic rates | basic-HT-mcs | basic-VHT-mcs | VHT-mcs | HT-mcs | supported rates |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 2.4ghz-b | 1 | - | - | - | - | 1-11 |
| 2.4ghz-onlyg | 6 | - | - | - | - | 1-11,6-54 |
| 2.4ghz-onlyn | 6 | 0-7 | - | - | 0-23 | 1-11,6-54 |
| 2.4ghz-b/g | 1-11 | - | - | - | - | 1-11,6-54 |
| 2.4ghz-b/g/n | 1-11 | none | - | - | 0-23 | 1-11,6-54 |
| 2.4ghz-g/n | 6 | none | - | - | 0-23 | 6-54 |
| 2.4ghz-g-turbo | 6 | - | - | - | - | 6-54 |
| 5ghz-a | 6 | - | - | - | - | 6-54 |
| 5ghz-a/n | 6 | none | - | - | 0-23 | 6-54 |
| 5ghz-onlyn | 6 | 0-7 | - | - | 0-23 | 6-54 |
| 5ghz-a/n/ac | 6 | none | none | 0-9 | 0-23 | 6-54 |
| 5ghz-onlyac | 6 | none | 0-7 | 0-9 | 0-23 | 6-54 |

使用 **rate-set=configured** 时的设置

| band | used settings |
| :-- | :-- |
| 2.4ghz-b | basic-b, supported-b |
| 2.4ghz-b/g, 2.4ghz-onlyg | basic-b, supported-b, basic-a/g, supported-a/g |
| 2.4ghz-onlyn, 2.4ghz-b/g/n | basic-b, supported-b, basic-a/g, supported-a/g, ht-basic-mcs, ht-supported-mcs |
| 2.4ghz-g/n | basic-a/g,supported-a/g,ht-basic-mcs,ht-supported-mcs |
| 5ghz-a | basic-a/g,supported-a/g |
| 5ghz-a/n, 5ghz-onlyn | basic-a/g,supported-a/g,ht-basic-mcs,ht-supported-mcs |
| 5ghz-a/n/ac, 5ghz-onlyac | basic-a/g,supported-a/g,ht-basic-mcs,ht-supported-mcs,vht-basic-mcs,vht-supported-mcs |

独立于 **rate-set** 的设置：

1. 根据链数确定允许的 MCS：
   - 1 条链：0-7
   - 2 条链：0-15
   - 3 条链：0-23
2. 如果未使用标准信道宽度（20MHz），则 2GHz 模式（2.4GHz-b 除外）不使用 b 速率（1-11）

### 帧保护支持（RTS/CTS） {#frame-protection-support-rtscts}

802.11 标准提供了一种通过 RTS/CTS 协议保护传输免受其他设备传输干扰的方法。帧保护有助于解决“隐藏节点”问题。保护类型有以下几种：

- 基于 RTS/CTS 的保护：准备发送帧的设备首先发送 RequestToSend 帧，并等待来自目标接收方的 ClearToSend 帧。通过“看到” RTS 或 CTS 帧，符合 802.11 标准的设备便知道有设备即将传输，因此不会自行发起传输。
- 基于“CTS to self”的保护：准备发送帧的设备向“自身”发送 CTS 帧。与 RTS/CTS 协议中一样，每个接收到该帧且符合 802.11 标准的设备都会知道不要传输。基于“CTS to self”的保护开销更小，但必须考虑到它仅能防护接收到该 CTS 帧的设备（例如，如果有 2 个“隐藏”站点，它们使用“CTS to self”保护没有作用，因为它们无法接收到另一站点发送的 CTS——在这种情况下，站点必须使用 RTS/CTS，以便另一站点通过看到 AP 发送的 CTS 而知道不要传输）。

保护模式由无线接口的 **hw-protection-mode** 设置控制。可选值：**none**——不启用保护（默认）；**rts-cts**——基于 RTS/CTS 的保护；**cts-to-self**——基于“CTS to self”的保护。

应启用保护的帧大小阈值由无线接口的 **hw-protection-threshold** 设置控制。

例如，要在 AP 上为所有帧启用基于“CTS-to-self”的帧保护，而不取决于帧大小，请使用以下命令：

```
[admin@MikroTik] /interface/wireless> set 0 hw-protection-mode=cts-to-self hw-protection-threshold=0
```

要在客户端上启用基于 RTS/CTS 的保护，请使用以下命令：

```
[admin@MikroTik] /interface/wireless> set 0 hw-protection-mode=rts-cts hw-protection-threshold=0
```

### Nv2

MikroTik 开发了一种基于 TDMA 技术（时分多址，Time Division Multiple Access）的新无线协议——Nstreme version 2。请参阅 Nv2 文档：[Nv2](/docs/wireless/abgn/nv2)

TDMA 是一种用于共享介质网络的信道接入方法。它允许多个用户将信号划分为不同的时隙，从而共享同一频率信道。用户依次快速连续传输，各自使用自己的时隙。这样，多个站点可以共享同一传输介质（例如射频信道），同时仅使用其信道容量的一部分。

Nv2 的主要优势如下：

- 提升速度。
- 在 PTM 环境中支持更多客户端连接。
- 降低延迟。
- 无距离限制。
- 远距离无性能损失。

Nv2 协议的上限为 511 个客户端。

:::warning
Nv2 不支持 Virtual AP
:::

#### Nv2 Troubleshooting

使用 **tdma-period-size** 提高长距离链路的吞吐量。在每个“周期”中，接入点会留出一部分时间不用于数据传输（该时间等于*往返时间*，即帧能够发送到客户端并由客户端接收所需的时间），这部分时间用于确保客户端在向接入点发送自身数据包之前，能够接收到来自接入点的最后一个帧。距离越长，未被使用的时间越长。

例如，接入点与客户端之间的距离为 30km。帧在一个方向上的发送时间为 100us，因此往返时间约为 200us。**tdma-period-size** 的默认值为 2ms，这意味着有 10% 的时间未被使用。当 tdma-period-size 增大到 4ms 时，只有 5% 的时间未被使用。对于 60km 的无线链路，往返时间为 400us，在默认的 tdma-period-size 为 2ms 时未使用的时间占 20%，为 4ms 时占 10%。tdma-period-size 的值越大，链路时延越高。

## 访问列表 {#access-list}

**Sub-menu:** `/interface/wireless/access-list`

接入点使用访问列表来限制其他设备允许的连接，并控制连接参数。

访问列表规则会逐条处理，直到找到匹配的规则。然后执行匹配规则中的操作。如果操作指定应接受该客户端，则接受该客户端，并可能使用访问列表规则中指定的参数覆盖其默认连接参数。

访问列表规则包含以下参数：

- 客户端匹配参数：
  - address - 客户端的 MAC 地址。
  - interface - 可选接口，用于与客户端实际连接的接口进行比较。
  - time - 规则匹配的时段和日期。
  - signal-range - 客户端信号必须落入该范围，规则才会匹配。
  - allow-signal-out-of-range - 允许客户端信号始终或在一段时间内超出该范围的选项。
- 连接参数：
  - ap-tx-limit - 发往客户端方向的 TX 速率限制。
  - client-tx-limit - 发往 AP 方向的 TX 速率限制（仅适用于 RouterOS 客户端）。
  - private-passphrase - 如果使用某种 PSK 认证算法，则为该客户端使用的 PSK 密码短语。
  - vlan-mode - VLAN 标记模式，指定来自客户端的流量是否应添加标记（发往客户端时去除标记）。
  - vlan-id - 进行 VLAN 标记时使用的 VLAN ID。

Operation:

- 访问列表规则按顺序检查。
- 禁用的规则始终被忽略。
- 仅应用第一个匹配的规则。
- 如果远程连接没有匹配的规则，则使用无线接口配置中的默认值。
- 如果远程设备匹配的规则具有 **authentication**=*no* 值，则来自该远程设备的连接会被拒绝。

:::warning
如果 ACL 中没有关于连接到 AP 的客户端的条目（wireless,debug wlan2: A0:0B:BA:D7:4D:B2 not in local ACL, by default accept），则针对该客户端的 ACL 在整个连接期间都会被忽略。
:::

例如，如果客户端连接时的信号为 -41，并且有一条 ACL 规则

```
/interface/wireless/access-list
add authentication=yes forwarding=yes interface=wlan2 signal-range=-55..0
```

那么该连接会匹配到该 ACL 规则，但如果信号低于 -55，客户端不会被断开。

如果在无线接口上设置 `default-authentication=yes`，即使没有匹配的 access-list 条目，客户端也可以加入。  
要正常运作，客户端必须匹配其中一条 ACL 规则。

如果将上一示例中的 ACL 规则修改为：

```
/interface/wireless/access-list
add interface=wlan2 signal-range=-55..0
add authentication=no forwarding=no interface=wlan2 signal-range=-120..-56
```

如果信号降至 -56，客户端将被断开连接。

### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **ap-tx-limit** (*integer [0..4294967295]*; Default: **0**) | 限制向该客户端传输数据的速率。值 *0* 表示不限制。数值单位为比特每秒。 |
| **authentication** (*yes \| no*; Default: **yes**) | <ul><li><em>no</em> - 客户端关联将始终失败。</li><li><em>yes</em> - 使用接口 <a href="/docs/wireless/abgn/wireless-interface#security-profiles"><strong>security-profile</strong></a> 中指定的认证流程。</li></ul> |
| **client-tx-limit** (*integer [0..4294967295]*; Default: **0**) | 要求客户端限制数据传输速率。值 <em>0</em> 表示不限制。这是专有扩展，RouterOS 客户端支持该扩展。<br/>数值单位为比特每秒。 |
| **comment** (*string*; Default: ) | 条目的简短描述 |
| **disabled** (*yes \| no*; Default: **no**) |  |
| **forwarding** (*yes \| no*; Default: **yes**) | <ul><li><em>no</em> - 客户端无法向连接到同一接入点的其他站点发送帧。</li><li><em>yes</em> - 客户端可以向同一接入点上的其他站点发送帧。</li></ul> |
| **interface** (*string \| any \| all*; Default: **any**) | **interface**=*any* 的规则适用于所有无线接口，**interface**=*all* 则指定名为“all”的 [interface list](/docs/cli-reference/interface/list)。若要创建仅适用于某一个无线接口的规则，请将该接口指定为此属性的值。 |
| **mac-address** (*MAC*; Default: **00:00:00:00:00:00**) | 规则匹配具有指定 MAC 地址的客户端。值 *00:00:00:00:00:00* 始终匹配。 |
| **management-protection-key** (*string*; Default: **""**) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* |  |
| **private-algo** (*104bit-wep \| 40bit-wep \| aes-ccm \| none \| tkip*; Default: **none**) | 仅适用于 WEP 模式。 |
| **private-key** (*string*; Default: **""**) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 仅适用于 WEP 模式。 |
| **private-pre-shared-key** (*string*; Default: **""**) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 WPA PSK 模式。 |
| **signal-range** (*NUM..NUM - both NUM are numbers in the range -120..120*; Default: **-120..120**) | 当站点的信号强度处于该范围内时，规则匹配。若站点的信号强度超出规则中指定的范围，接入点将断开该站点的连接。 |
| **time** (*TIME-TIME,sun,mon,tue,wed,thu,fri,sat - TIME is time interval 0..86400 seconds; all day names are optional; value can be unset*; Default: ) | 规则仅在指定的时间内匹配。指定的时间结束后，站点将被断开连接。开始时间和结束时间均以自午夜 00:00 起经过的时间表示。<br/>规则仅在指定的星期几内匹配。 |

## Align

**Sub-menu:** `/interface/wireless/align`

Align 工具用于协助对齐运行该工具的设备。

| 属性 | 描述 |
| :-- | :-- |
| **active-mode** (*yes \| no*; Default: **yes**) | 若处于主动模式，将发送用于对齐的帧。 |
| **audio-max** (*integer [-2147483648..2147483647]*; Default: **-20**) | 蜂鸣器的最大信号强度 |
| **audio-min** (*integer [-2147483648..2147483647]*; Default: **-100**) | 蜂鸣器的最小信号强度 |
| **audio-monitor** (*MAC*; Default: **00:00:00:00:00:00**) | 用于音频监听的目标 MAC 地址 |
| **filter-mac** (*MAC*; Default: **00:00:00:00:00:00**) | 被过滤掉的 MAC 地址，该地址不会显示在监控界面中。 |
| **frame-size** (*integer [200..1500]*; Default: **300**) | 监控所使用的帧的大小。 |
| **frames-per-second** (*integer [1..100]*; Default: **25**) | 帧发送间隔 |
| **receive-all** (*yes \| no*; Default: **no**) | 若设置为“yes”，监控将发现所有可用设备。 |
| **ssid-all** (*yes \| no*; Default: **no**) | 在监控中是显示所有 SSID，还是仅显示无线设置中配置的那一个。 |

### Menu-specific commands

| 属性 | 描述 |
| :-- | :-- |
| **monitor** (*interface name*) | 开始对齐监控 |
| **test-audio** (*integer [-2147483648..2147483647]*) | 测试蜂鸣器 |

## 连接列表 {#connect-list}

**Sub-menu:** `/interface/wireless/connect-list`

connect-list 用于为与远程接入点的连接分配优先级和安全设置，并限制允许的连接。connect-list 是一个有序的规则列表。connect-list 中的每条规则都附加到特定的无线接口，由该规则的 `interface` 属性指定（这与 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 不同，后者中的规则可应用于所有接口）。该规则可匹配远程接入点的 MAC 地址、信号强度以及许多其他参数。

Operation:

- connect-list 规则始终按顺序检查，从第一条开始。
- 禁用的规则始终被忽略。
- 仅应用第一条匹配的规则。
- 如果无线接口配置中指定了 SSID 或精确的无线协议，则无线接口配置未涵盖的 Connect List SSID 或无线协议将被忽略。
- 如果 connect-list 中没有任何与远程接入点匹配的规则，则使用无线接口配置中的默认值。
- 如果接入点匹配的规则具有 **connect**=*no* 值，则不会尝试与该接入点建立连接。
- 如果接入点匹配的规则具有 **connect**=*yes* 值，则会尝试与该接入点建立连接。
  - 在 station 模式下，如果多个远程接入点匹配具有 **connect**=*yes* 值的 connect-list 规则，则会尝试与 connect-list 中位置更靠前的规则所匹配的接入点建立连接。
  - 如果没有远程接入点匹配具有 **connect**=*yes* 值的 connect-list 规则，则由接口属性 **default-authentication** 的值决定 station 是否尝试连接到任何接入点。如果 **default-authentication**=*yes*，station 将选择信号最佳且安全设置兼容的接入点。
- 在 access point 模式下，在建立与远程设备的 WDS 链路之前会检查 connect-list。如果接入点未匹配 connect list 中的任何规则，则由 **default-authentication** 的值决定是否建立 WDS 链路。

### 属性 {#properties-1}

| 属性 | 描述 |
| :-- | :-- |
| **3gpp**（*string*；默认值：） |  |
| **area-prefix**（*string*；默认值：） | 如果 AP 的 area 值（专有扩展）以指定值开头，则规则匹配。**area** 值为专有扩展。 |
| **comment**（*string*；默认值：） | 条目的简短描述 |
| **connect**（*yes \| no*；默认值：**yes**） | 可用选项：<ul><li><em>yes</em> - 连接到与该规则匹配的接入点。</li><li><em>no</em> - 不连接到任何与该规则匹配的接入点。</li></ul> |
| **disabled**（*yes \| no*；默认值：**no**） |  |
| **mac-address**（*MAC*；默认值：**00:00:00:00:00:00**） | 规则仅匹配具有指定 MAC 地址的 AP。值 *00:00:00:00:00:00* 始终匹配。 |
| **security-profile**（*string \| none*；默认值：**none**） | 连接到匹配的接入点时使用的[安全配置文件](/docs/wireless/abgn/wireless-interface#security-profiles)名称。如果该属性值为 *none*，则使用接口配置中指定的安全配置文件。在 station 模式下，规则仅匹配支持指定安全配置文件的接入点。值 *none* 将匹配支持接口配置中所指定安全配置文件的接入点。在 access point 模式下，该属性的值不用于匹配远程设备。 |
| **signal-range**（*NUM..NUM - both NUM are numbers in the range -120..120*；默认值：**-120..120**） | 如果接入点的信号强度在指定范围内，则规则匹配。如果 station 与匹配该规则的接入点建立了连接，当信号强度超出指定范围时，它将断开与该接入点的连接。 |
| **ssid**（*string*；默认值：**""**） | 规则匹配具有该 SSID 的接入点。空值匹配任何 SSID。仅当 station 模式接口的 **ssid** 为空，或 access point 模式接口的 **wds-ignore-ssid**=*yes* 时，该属性才起作用。 |
| **wireless-protocol**（*802.11 \| any \| nstreme \| tdma*；默认值：**any**） |  |
| **interface**（*string*；默认值：） | connect list 中的每条规则仅适用于此设置所指定的一个无线接口。 |

### 用法 {#usage}

#### 将 station 连接限制为仅限特定接入点 {#restrict-station-connections-only-to-specific-access-points}

- 将接口属性 **default-authentication** 的值设置为 *no*。

```ros
/interface/wireless/set station-wlan default-authentication=no
```

- 创建匹配允许的接入点的规则。这些规则必须具有 **connect**=*yes*，且 **interface** 等于站点无线接口的名称。

```ros
/interface/wireless/connect-list/add interface=station-wlan connect=yes mac-address=00:11:22:33:00:01
/interface/wireless/connect-list/add interface=station-wlan connect=yes mac-address=00:11:22:33:00:02
```

#### 禁止连接到特定接入点 {#disallow-connections-to-specific-access-points}

- 将接口的 **default-authentication** 属性值设置为 *yes*。

```ros
/interface/wireless/set station-wlan default-authentication=yes
```

- 创建 **connect**=*no* 规则，匹配站点不应连接到的接入点。这些规则必须具有 **connect**=*no*，且 **interface** 等于站点无线接口的名称。

```ros
/interface/wireless/connect-list/add interface=station-wlan connect=no mac-address=00:11:22:33:44:55
```

#### 选择首选接入点 {#select-preferred-access-points}

- 创建匹配首选接入点的规则。这些规则必须具有 **connect**=*yes*，且 **interface** 等于 station 无线接口的名称。
- 将匹配首选接入点的规则按优先级顺序放在 connect-list 中更高的位置。

#### 限制 WDS 链路建立 {#restrict-wds-link-establishment}

- 将匹配允许接入点的规则放在顶部。
- 在连接列表末尾添加拒绝全部规则。

## Info

**Sub-menu:** `/interface/wireless/info`

| 属性 | 说明 |
| :-- | :-- |
| **2ghz-10mhz-power-channels** () |  |
| **2ghz-11n-channels** () |  |
| **2ghz-5mhz-power-channels** () |  |
| **2ghz-b-channels** () |  |
| **2ghz-g-channels** () |  |
| **2ghz-g-turbo-channels** () |  |
| **5ghz-10mhz-power-channels** () |  |
| **5ghz-11n-channels** () |  |
| **5ghz-5mhz-power-channels** () |  |
| **5ghz-channels** () |  |
| **5ghz-turbo-channels** () |  |
| **allowed-channels** | 每个频段可用信道的列表 |
| **capabilities** () |  |
| **country-info**() | 以国家名称为参数，显示可用的频段、频率以及每个频率的最大发射功率。 |
| **chip-info** () |  |
| **default-periodic-calibration** () |  |
| **firmware** () |  |
| **ht-chains** () |  |
| **interface-type** () |  |
| **name** () |  |
| **pci-info** () |  |
| **supported-bands** () |  |

## 手动发射功率表 {#manual-tx-power-table}

**Sub-menu:** `/interface/wireless/manual-tx-power-table`

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*; Default: ) | 条目的简短描述 |
| <strong>manual-tx-powers</strong> (<em>list of [Rate:TxPower];</em> Rate ::= 11Mbps &#124; 12Mbps &#124; 18Mbps &#124; 1Mbps &#124; 24Mbps &#124; ... <br/><em>TxPower ::= integer [-30..30]</em>; Default: ) |  |
| **name** (*string*) | 将应用发射功率的无线接口名称。 |

## 无线硬件表 {#wireless-hardware-table}

:::danger
必须遵守所在国家/地区的法规域要求。如果允许使用其他频率，请注意：天线增益和发射功率可能因主板和频率而异。设备仅针对法规频率进行校准。使用非标准频率的风险由您自行承担。该列表仅列出无线芯片可接受的频率；由于产品内置天线、设备设计、滤波器和其他因素，这些频率可能并不总能正常工作。使用时请严格自行承担风险
:::
可以从产品页面推断受支持的信道宽度。为此，需要检查以下参数：**链数量**和**最大数据速率**。了解这些参数后，需要检查调制与编码方案（MCS）表，例如：https://mcsindex.com/。

以 hAP ac 为例，可以看到链数量为 3，最大数据速率为 1300，见 MCS 表。在 MCS 表中，需要找到 3 个空间流（链）的条目及相应数据速率。本例中，这表明最大支持的信道宽度为 80MHz。

**集成无线接口频率表：**

| Board name | Wireless interfaces | Frequency range [MHz] | Supported channel widths [MHz] |
| :-- | --: | :-- | :-- |
| 2011UAS-2HnD | 1 | 2312-2732 | 20,40 |
| 751G-2HnD | 1 | 2200-2700 | 20,40 and advanced channel support |
| 751U-2HnD | 1 | 2200-2700 | 20,40 and advanced channel support |
| 911-2Hn | 1 | 2312-2732 | 20,40 |
| 911-5HacD | 1 | 4920-6100 | 20,40,80 |
| 911-5Hn | 1 | 4920-6100 | 5,10,20,40 |
| 911-5HnD | 1 | 4920-6100 | 20,40 |
| 911G-2HPnD | 1 | 2312-2732 | 20,40 |
| 911G-5HPacDr2 /-NB /-QRT | 1 | 4920-6100 | 5,10,20,40,80 |
| 911G-5HPnD /-QRT | 1 | 4920-6100 | 5,10,20,40 |
| 912UAG-2HPnD /-OUT | 1 | 2312-2732 | 20,40 |
| 912UAG-5HPnD /-OUT | 1 | 4920-6100 | 5,10,20,40 |
| 912UAG-6HPnD /-OUT | 1 | 5500-6500 | 20,40 |
| 921GS-5HPacD-15S /-19S | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| 22UGS-5HPacD2HnD | 2 | 4920-5925,2412-2482 | 20,40,80 and 20,40 |
| 921UAGS-5SHPacD-NM | 1 | 4920-6100 | 20,40,80 |
| 921UAGS-5SHPacT-NM | 1 | 4920-6100 | 20,40,80 |
| 922UAGS-5HPacD /-NM | 1 | 4920-6100 | 20,40,80 |
| 922UAGS-5HPacT /-NM | 1 | 4920-6100 | 20,40,80 |
| 941-2nD /-TC | 1 | 2312-2732 | 20,40 |
| 951G-2HnD | 1 | 2312-2732 | 20,40 |
| 951Ui-2HnD | 1 | 2312-2732 | 20,40 |
| 951Ui-2nD | 1 | 2312-2732 | 20,40 |
| 952Ui-5ac2nD /-TC | 2 | 2312-2732,4920-6100 | 20,40 and 20,40,80 |
| 953GS-5HnT /-RP | 1 | 4920-6100 | 5,10,20,40 |
| 962UiGS-5HacT2HnT | 2 | 2312-2732,4920-6100 | 20,40 and 20,40,80 |
| cAP2n | 1 | 2312-2732 | 20,40 |
| cAP2nD | 1 | 2312-2732 | 20,40 |
| cAPL-2nD | 1 | 2312-2732 | 20,40 |
| CRS109-8G-1S-2HnD-IN | 1 | 2312-2732 | 20,40 |
| CRS125-24G-1S-2HnD-IN | 1 | 2312-2732 | 20,40 |
| Disc-5nD | 1 | 4920-6100 | 20,40 |
| DynaDishG-5HacD | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| DynaDishG-6HnD | 1 | 5500-6500 | 20,40 |
| Groove52HPn | 1 | 4920-6100,2312-2732 | 5,10,20,40 and 5,10,20,40 |
| GrooveA-52HPn | 1 | 4920-6100,2312-2732 | 5,10,20,40 and 5,10,20,40 |
| GrooveG-52HPacn | 1 | 4920-6100,2312-2732 | 20,40,80 and 20,40 |
| GrooveGA-52HPacn | 1 | 4920-6100,2312-2732 | 20,40,80 and 20,40 |
| LDF-5nD | 1 | 4920-6100 | 20,40 |
| LHG-5nD | 1 | 4920-6100 | 20,40 |
| mAP2n | 1 | 2312-2732 | 20,40 |
| mAP2nD | 1 | 2312-2732 | 20,40 |
| mAPL-2nD | 1 | 2312-2732 | 20,40 |
| Metal2SHPn | 1 | 2200-2700 | 20,40 and advanced channel support |
| Metal5SHPn | 1 | 4800-6100 | 5,10,20,40 and advanced channel support |
| Metal9HPn | 1 | 902-928 | 5,10,20 |
| MetalG-52SHPacn | 1 | 4920-6100,2312-2732 | 20,40,80 and 20,40 |
| OmniTikG-5HacD | 1 | 4920-6100 | 20,40,80 |
| OmniTikPG-5HacD | 1 | 4920-6100 | 20,40,80 |
| OmniTIKU-5HnD | 1 | 4800-6100 | 5,10,20,40 |
| OmniTIKUPA-5HnD | 1 | 4800-6100 | 5,10,20,40 |
| QRTG-2SHPnD | 1 | 2312-2732 | 20,40 |
| SEXTANTG-5HPnD | 1 | 4920-6100 | 20,40 |
| SXT2nDr2 | 1 | 2312-2732 | 20,40 |
| SXT5HacD2n | 2 | 2312-2732,4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40 and 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| SXT5HPnDr2 | 1 | 4920-6100 | 20,40 |
| SXT5nDr2 | 1 | 4920-6100 | 20,40 |
| SXTG-2HnD | 1 | 2200-2700 | 20,40 |
| SXTG-2HnDr2 | 1 | 2300-2700 | 20,40 |
| SXTG-5HPacD | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| SXTG-5HPacD-HG /-SA | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| SXTG-5HPnD-HGr2 /-SAr2 | 1 | 4920-6100 | 20,40 |
| SXTG-6HPnD | 1 | 5500-6500 | 20,40 |
| SXTsq2nD | 1 | 2312-2484 | 20,40 |
| wAP2nD /-BE | 1 | 2312-2732 | 20,40 |
| wAPG-5HacT2HnD /-BE | 2 | 2312-2732,4920-6100 | 20,40 and 20,40,80 |
| R11e-2HnD | 1 | 2312-2732 | 20,40 |
| R11e-2HPnD | 1 | 2312-2732 | 20,40 |
| R11e-5HacD | 1 | 4920-6100 | 20,40,80 |
| R11e-5HacT | 1 | 4920-6100 | 20,40,80 |
| R11e-5HnD | 1 | 4920-6100 | 20,40 |
| R2SHPn | 1 | 2200-2700 | 20,40 and advanced channel support |
| R52H | 1 | 4920-6100,2192-2507 | 20 and 20 |
| R52HnD | 1 | 4800-6100,2200-2700 | 20,40 and 20,40 |
| R52nM | 1 | 4800-6100,2200-2700 | 20,40 and 20,40 and advanced channel support |
| R5SHPn | 1 | 4800-6100 | 20,40 and advanced channel support |

**Notes:**

仅适用于 802.11a/n 标准。

## 高级信道 {#advanced-channels}

高级信道功能为无线接口配置提供更多扩展选项：

- scan-list 可覆盖多个频段和信道宽度。
- 对于支持该功能的硬件，可指定非标准信道中心频率（以 kHz 为粒度）。
- 对于支持该功能的硬件，可指定非标准信道宽度（以 kHz 为粒度）。

### 硬件支持 {#hardware-support}

非标准中心频率和信道宽度只能用于支持这些参数的接口。

只有基于 **Atheros AR92xx** 的芯片支持非标准中心频率和宽度，范围如下：

- 中心频率范围：2200 MHz-2500 MHz，步长 0.5 MHz（500 kHz），宽度范围：2.5 MHz-30 MHz，步长 0.5 MHz（500 kHz）。
- 中心频率范围：4800 MHz-6100 MHz，步长 0.5 MHz（500 kHz），宽度范围：2.5 MHz-30 MHz，步长 0.5 MHz（500 kHz）。

AR93xx 不支持此功能。

## 配置高级信道 {#configuring-advanced-channels}

高级信道在 **interface wireless channels** 菜单中配置。该菜单包含一个有序的用户定义信道列表，可通过 **list** 属性进行分组。信道具有以下属性：

- **name** - 用于引用此信道的名称。添加信道时如果未指定 **name**，则将根据信道频率和宽度自动生成。
- **list** - 此信道所属列表的名称。列表可用于对信道进行分组。
- **frequency** - 信道中心频率，单位为 MHz，允许指定小数部分的 MHz 值，例如 **5181.5**。
- **width** - 信道宽度，单位为 MHz，允许指定小数部分的 MHz 值，例如 **14.5**。
- **band** - 定义使用此信道时的默认数据速率集合。
- **extension-channel** - 指定 11n 扩展信道的位置。

## 使用高级信道 {#using-advanced-channels}

要在无线接口配置中使用高级信道，若干接口设置可将信道名称或列表名称作为参数。可以将接口配置为其不支持的信道。此时接口将无法运行。管理员须自行负责以正确方式配置信道。

### frequency

要为无线接口使用特定的高级信道（适用于使用接口 **frequency** 设置的模式），请在接口 **frequency** 设置中指定信道名称。例如，要将接口配置为以中心频率 5500MHz 和信道宽度 14MHz 运行，请使用以下命令：

```
[admin@MikroTik] /interface/wireless> channels add name=MYCHAN frequency=5500 width=14 band=5ghz-onlyn
 list=MYLIST
[admin@MikroTik] /interface/wireless> set wlan1 frequency=MYCHAN 
```

### scan-list

接口 **scan-list** 用于多种模式，这些模式要么收集信道列表的信息（如交互式 **scan** 命令），要么选择要使用的信道（如任一 **station** 模式或执行 DFS 的 AP 模式）。接口 **scan-list** 可配置为以下项目的逗号分隔列表：

- **default** - 给定国家、接口频段和信道宽度下的默认 .11 信道列表。
- 以 MHz 为单位的数字频率范围。
- Advanced Channel，通过名称引用。
- Advanced Channel list，通过列表名称引用。

例如，要将接口配置为先使用 20MHz 信道宽度扫描 5180MHz、5200MHz 和 5220MHz，然后使用 10MHz 信道宽度，可执行以下命令：

```
[admin@MikroTik] /interface/wireless> channels add frequency=5180 width=20 band=5ghz-a list=20MHz-list
[admin@MikroTik] /interface/wireless> channels add frequency=5200 width=20 band=5ghz-a list=20MHz-list
[admin@MikroTik] /interface/wireless> channels add frequency=5220 width=20 band=5ghz-a list=20MHz-list
[admin@MikroTik] /interface/wireless> channels add frequency=5180 width=10 band=5ghz-a list=10MHz-list
[admin@MikroTik] /interface/wireless> channels add frequency=5200 width=10 band=5ghz-a list=10MHz-list
[admin@MikroTik] /interface/wireless> channels add frequency=5220 width=10 band=5ghz-a list=10MHz-list
[admin@MikroTik] /interface/wireless> set wlan1 scan-list=20MHz-list,10MHz-list
```

## Nstreme

**Sub-menu:** `/interface/wireless/nstreme`

此菜单可将无线网卡切换至 nstreme 模式。此时，该网卡仅与 nstreme 客户端配合工作。

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*; Default: ) | 条目的简短说明 |
| **disable-csma** (*yes \| no*; Default: **no**) | 使用轮询时禁用 CSMA/CA（性能更佳） |
| **enable-nstreme** (*yes \| no*; Default: **no**) | 是否将网卡切换至 nstreme 模式 |
| **enable-polling** (*yes \| no*; Default: **yes**) | 是否对客户端使用轮询 |
| **framer-limit** (*integer [100..4000]*; Default: **3200**) | 最大帧大小 |
| **framer-policy** (*best-fit \| dynamic-size \| exact-size \| none*; Default: **none**) | 组合帧的方法。可将多个帧组合成一个更大的帧，以减少协议开销（从而提高速度）。网卡不会等待帧，但如果多个数据包已排队等待发送，则可将它们组合起来。有多种成帧方法：<ul><li><strong>none</strong> - 不进行特殊处理，不组合数据包（禁用成帧）</li><li><strong>best-fit</strong> - 在不进行数据包分片的前提下，尽可能将更多数据包放入一个帧中，直到达到 framer-limit 上限</li><li><strong>exact-size</strong> - 尽可能将更多数据包放入一个帧中，直到达到 framer-limit 上限，即使需要分片（性能最佳）</li><li><strong>dynamic-size</strong> - 动态选择最佳帧大小</li></ul> |
| **name** (*string*) | 将应用该设置的接口名称。只读。 |

:::note
除启用 Nstreme 外，此处的设置仅与接入点相关，对客户端设备会被忽略。客户端会自动适配 AP 的设置。  
Nstreme 协议使用 WDS 时，需要在对端之一使用 station-wds 模式。在 AP 模式（bridge 和 ap-bridge）之间使用 WDS 的配置将无法工作。
:::

## Nstreme Dual

**Sub-menu:** `/interface/wireless/nstreme-dual`

处于 nstreme-dual-slave 模式的两个无线模块可以组合在一起，构成 nstreme2 点对点连接。要将无线接口加入 nstreme2 组，应将其模式设置为 nstreme-dual-slave。使用 nstreme2 时，/interface/wireless 菜单中的许多参数会被忽略，但以下参数除外：

- frequency-mode
- country
- antenna-gain
- tx-power
- tx-power-mode
- antenna-mode

| 属性 | 说明 |
| :-- | :-- |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled**) | [ARP](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together) |
| **comment** (*string*; Default: ) | 条目的简短描述 |
| **disable-csma** (*yes \| no*; Default: **no**) | 禁用 CSMA/CA（性能更好） |
| **disable-running-check** (*yes \| no*; Default: **no**) | 即使未连接远程对端，是否也应始终将该接口视为运行中 |
| **disabled** (*yes \| no*; Default: **yes**) |  |
| **framer-limit** (*integer [64..4000]*; Default: **2560**) | 最大帧大小 |
| **framer-policy** (*best-fit \| exact-size \| none*; Default: **none**) | 组合帧的方法。可以将多个帧组合成一个更大的帧，以减少协议开销（从而提高速度）。网卡不会等待帧，但如果多个数据包排队等待发送，则可以将它们组合起来。有以下几种成帧方法：<ul><li><strong>none</strong> - 不进行特殊处理，不组合数据包</li><li><strong>best-fit</strong> - 在达到 framer-limit 限制之前，尽可能多地将数据包放入一个帧中，但不拆分数据包</li><li><strong>exact-size</strong> - 在达到 framer-limit 限制之前，尽可能多地将数据包放入一个帧中，即使需要分片（性能最佳）</li></ul> |
| **ht-channel-width** (*2040mhz \| 20mhz \| 40mhz*; Default: **20mhz**) |  |
| **ht-guard-interval** (*both \| long \| short*; Default: **long**) |  |
| **ht-rates** (*list of rates [1,2,3,4,5,6,7,8]*; Default: **1,2,3,4,5,6,7,8**) |  |
| **ht-streams** (*both \| double \| single*; Default: **single**) |  |
| **l2mtu** (*integer [0..65536]*; Default: ) |  |
| **mtu** (*integer [0..65536]*; Default: **1500**) |  |
| **name** (*string*; Default: ) | 条目名称 |
| **rates-a/g** (*list of rates [6Mbps,9Mbps, 12Mbps, 18Mbps, 24Mbps, 36Mbps, 48Mbps, 54Mbps]*; Default: **6Mbps,9Mbps,12Mbps, 18Mbps, 24Mbps, 36Mbps, 48Mbps, 54Mbps**) | 802.11a 或 802.11g 标准中支持的速率 |
| **rates-b** (*list of rates [1Mbps, 2Mbps, 5.5Mbps, 11Mbps]*; Default: **1Mbps, 2Mbps, 5.5Mbps, 11Mbps**) | 802.11b 标准中支持的速率 |
| **remote-mac** (*MAC*; Default: **00:00:00:00:00:00**) | 要连接的 MAC 地址（即远程接收网卡的 MAC 地址） |
| **rx-band** (*2ghz-b \| 2ghz-g \| 2ghz-n \| 5ghz-a \| 5ghz-n*; Default: ) | 接收无线模块的工作频段 |
| **rx-channel-width** (*20mhz \| 40mhz \| 10mhz \| 5mhz*; Default: **20mhz**) |  |
| **rx-frequency** (*integer [0..4294967295]*; Default: ) | RX 网卡的工作频率，单位为 Mhz。 |
| **rx-radio** (*string*; Default: ) | 用于接收的接口名称。 |
| **tx-band** (*2ghz-b \| 2ghz-g \| 2ghz-n \| 5ghz-a \| 5ghz-n*; Default: ) | 发送无线模块的工作频段 |
| **tx-channel-width** (*20mhz \| 40mhz \| 10mhz \| 5mhz*; Default: **20mhz**) |  |
| **tx-frequency** (*integer [0..4294967295]*; Default: ) | TX 网卡的工作频率，单位为 Mhz。 |
| **tx-radio** (*string*; Default: ) | 用于发送的接口名称。 |

:::warning
在 Nstreme-dual 链路上不能使用 WDS。
:::

:::note
由于可能存在干扰，**tx-freq** 与 **rx-freq** 之间的差值应在 200 MHz 或以上。
:::

:::note
RX 和 TX 链路可以使用不同的频段。例如，在 2ghz-g 频段发送数据，并使用 2ghz-b 频段接收数据。
:::

## 注册表 {#registration-table}

**Sub-menu:** `/interface/wireless/registration-table`

在注册表中，可以查看当前已连接客户端的各项信息。该表仅用于 Access Points。

所有属性均为只读。

| Property | Description |
| :-- | :-- |
| **802.1x-port-enabled** (*yes \| no*) | 是否允许与对端交换数据（即按需判断 802.1x 认证是否已完成） |
| **ack-timeout** (*integer*) | ack-timeout 的当前值 |
| **ap** (*yes \| no*) | 显示已注册设备是否配置为接入点。 |
| **ap-tx-limit** (*integer*) | AP 上的发送速率限制，单位为比特每秒 |
| **authentication-type** () | 用于对端的认证方法 |
| **bridge** (*yes \| no*) |  |
| **bytes** (*integer , integer*) | 发送和接收的数据包字节数 |
| **client-tx-limit** (*integer*) | 客户端上的发送速率限制，单位为比特每秒 |
| **comment** (*string*) | 条目的描述。如果已指定，注释取自相应的 [Access List](/docs/wireless/abgn/wireless-interface#access-list) 条目。 |
| **compression** (*yes \| no*) | 该对端是否使用数据压缩 |
| **distance** (*integer*) |  |
| **eap-identity**(*string*) | 客户端向 RADIUS 服务器认证时使用的 EAP 身份。 |
| **encryption** (*aes-ccm \| tkip*) | 使用的单播加密算法 |
| **evm-ch0** () |  |
| **evm-ch1** () |  |
| **evm-ch2** () |  |
| **frame-bytes** (*integer,integer*) | 不包含头部信息的发送和接收数据字节数 |
| **frames** (*integer,integer*) | 需要通过无线链路发送的帧数。可将该值与 **hw-frames** 比较，以检查无线重传。  |
| **framing-current-size** (*integer*) | 合并帧的当前大小 |
| **framing-limit** (*integer*) | 合并帧的最大大小 |
| **framing-mode** () | 合并帧的方式 |
| **group-encryption** () | 使用的组加密算法 |
| **hw-frame-bytes** (*integer,integer*) | 包含头部信息的发送和接收数据字节数 |
| **hw-frames** (*integer,integer*) | 驱动程序通过无线链路发送的帧数。可将该值与 **frames** 比较，以检查无线重传。  |
| **interface** (*string*) | 无线客户端所关联的无线接口名称 |
| **last-activity** (*time*) | 接口最后一次数据发送/接收活动 |
| **last-ip** (*IP Address*) | 从已注册客户端收到的最后一个 IP 数据包中的 IP 地址 |
| **mac-address** (*MAC*) | 已注册客户端的 MAC 地址 |
| **management-protection** (*yes \| no*) |  |
| **nstreme** (*yes \| no*) | 显示是否启用 [Nstreme](/docs/wireless/abgn/wireless-interface#nstreme) |
| **p-throughput** (*integer*) | 考虑实际发送速率和硬件重试后，预期到指定对端的估算近似吞吐量。每 5 秒计算一次 |
| **packed-bytes** (*integer, integer*) | 为发送/接收（成帧）而打包进更大帧的字节数 |
| **packed-frames** (*integer, integer*) | 为发送/接收（成帧）而打包进更大帧的帧数 |
| **packets** (*integer,integer*) | 发送和接收的网络层数据包数 |
| **radio-name** (*string*) | 对端的 radio name |
| **routeros-version** (*string*) | 已注册客户端的 RouterOS 版本 |
| **rx-ccq** () | 接收方向的客户端连接质量（CCQ）。  |
| **rx-rate** (*integer*) | 接收数据速率 |
| **signal-strength** (*integer*) | AP 接收到的客户端信号平均强度 |
| **signal-strength-ch0** () |  |
| **signal-strength-ch1** () |  |
| **signal-strength-ch2** () |  |
| **signal-to-noise** () |  |
| **strength-at-rates** () | 不同速率下的信号强度级别，以及使用这些速率的时间 |
| **tdma-retx** () |  |
| **tdma-rx-size** () |  |
| **tdma-timing-offset** () | tdma-timing-offset 与 **distance** 成正比，约为传播延迟的两倍。AP 测量该值，以便告知客户端其发送时应使用的偏移量；客户端随后从目标发送时间中减去该偏移量，从而计入传播延迟，使发送在预期时刻到达 AP。对于近距离客户端，有时可能会看到很小的负值（如几 usec），这是由于发射器或接收器硬件中可能产生额外的未计入延迟，且该延迟因芯片组而异。 |
| **tdma-tx-size** (*integer*) | 以字节为单位的值，指定设备发送的可检测丢失的数据单元（即在其上计算 CRC 的数据单元）的大小。一般而言，该值越大越好，因为开销更少。另一方面，该设置值较小并不总能说明连接质量差：如果设备没有足够的待发送数据以便使用更大的数据单元（例如仅通过链路执行 ping），该值不会增大。 |
| **tdma-windfull** () |  |
| **tx-ccq** () | 发送方向的客户端连接质量（CCQ）。  |
| **tx-evm-ch0** () |  |
| **tx-evm-ch1** () |  |
| **tx-evm-ch2** () |  |
| **tx-frames-timed-out** () |  |
| **tx-rate** () |  |
| **tx-signal-strength** () |  |
| **tx-signal-strength-ch0** () |  |
| **tx-signal-strength-ch1** () |  |
| **tx-signal-strength-ch2** () |  |
| **uptime** (*time*) | 客户端与接入点关联的时间 |
| **wds** (*yes \| no*) | 已连接客户端是否使用 wds |
| **wmm-enabled** (*yes \| no*) | 显示是否启用 [WMM](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority)。 |

## 安全配置文件 {#security-profiles}

**Sub-menu:** `/interface/wireless/security-profiles`

安全配置文件可在控制台的 **/interface/wireless/security-profiles** 路径下配置，也可在 WinBox 的“Wireless”窗口的“Security Profiles”选项卡中配置。安全配置文件由 Wireless 接口的 [security-profile](/docs/wireless/abgn/wireless-interface#general-interface-properties) 属性和 Connect Lists 的 [security-profile](/docs/wireless/abgn/wireless-interface#general-interface-properties) 属性引用。

### 基本属性 {#basic-properties}

| 属性 | 描述 |
| :-- | :-- |
| **mode** (*none \| static-keys-optional \| static-keys-required \| dynamic-keys*；默认值：**none**) | 安全配置文件的加密模式。<ul><li>none - 不使用加密。不接受加密帧。</li><li>static-keys-required - WEP 模式。不接受也不发送未加密帧。处于 <em>static-keys-required</em> 模式的站点不会连接到处于 <em>static-keys-optional</em> 模式的接入点。</li><li>static-keys-optional - WEP 模式。支持加密和解密，但也允许接收和发送未加密帧。如果加密算法指定为 <em>none</em>，设备将发送未加密帧。处于 <em>static-keys-optional</em> 模式的站点不会连接到处于 <em>static-keys-required</em> 模式的接入点。另请参阅：<a href="/docs/wireless/abgn/wireless-interface#properties">static-sta-private-algo</a>、<a href="/docs/wireless/abgn/wireless-interface#properties">static-transmit-key</a>。</li><li>dynamic-keys - WPA 模式。</li></ul> |
| **name** (*text*；默认值：) | 安全配置文件的名称 |

### WPA properties

这些属性仅在 **mode** 设置为 *dynamic-keys* 时生效。

| Property | Description |
| :-- | :-- |
| **authentication-types** (*wpa-psk \| wpa2-psk \| wpa-eap \| wpa2-eap*; Default: ) | Set of supported authentication types, multiple values can be selected. Access Point will advertise supported authentication types, and client will connect to Access Point only if it supports any of the advertised authentication types. |
| **disable-pmkid** (*no \| yes*; Default: **no**) | Whether to include PMKID into the EAPOL frame sent out by the Access Point. Disabling PMKID can cause compatibility issues with devices that use the PMKID to connect to an Access Point.<ul><li>yes - removes PMKID from EAPOL frames (improves security, reduces compatibility).</li><li>no - includes PMKID into EAPOL frames (reduces security, improves compatibility).</li></ul>This property only has effect on Access Points. |
| **unicast-ciphers** (*tkip \| aes-ccm*; Default: **aes-ccm**) | Access Point advertises that it supports specified ciphers, multiple values can be selected. Client attempts connection only to Access Points that support at least one of the specified ciphers. One of the ciphers will be used to encrypt unicast frames that are sent between Access Point and Station. |
| **group-ciphers** (*tkip \| aes-ccm*; Default: **aes-ccm**) | Access Point advertises one of these ciphers, multiple values can be selected. Access Point uses it to encrypt all broadcast and multicast frames. Client attempts connection only to Access Points that use one of the specified group ciphers.<ul><li>tkip - Temporal Key Integrity Protocol - encryption protocol, compatible with legacy WEP equipment, but enhanced to correct some of the WEP flaws.</li><li>aes-ccm - more secure WPA encryption protocol, based on the reliable AES (Advanced Encryption Standard). Networks free of WEP legacy should use only this cipher.</li></ul> |
| **group-key-update** (*time: 30s..1d*; Default: **5m**) | Controls how often Access Point updates the group key. This key is used to encrypt all broadcast and multicast frames. This property only has effect for Access Points. |
| **wpa-pre-shared-key** (*text*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | WPA pre-shared key mode requires all devices in a BSS to have a common secret key. Value of this key can be an arbitrary text. Commonly referred to as the network password for WPA mode. This property only has effect when *wpa-psk* is added to **authentication-types**. |
| **wpa2-pre-shared-key** (*text*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | WPA2 pre-shared key mode requires all devices in a BSS to have a common secret key. Value of this key can be an arbitrary text. Commonly referred to as the network password for WPA2 mode. This property only has effect when *wpa2-psk* is added to **authentication-types**. |

:::note
 RouterOS 还允许为特定客户端覆盖预共享密钥值，可使用 [private-pre-shared-key](/docs/wireless/abgn/wireless-interface#access-list) 属性，或 RADIUS MAC 身份验证响应中的 [Mikrotik-Wireless-Psk](/docs/wireless/abgn/wireless-interface#radius-mac-authentication) 属性。这是一项扩展。
:::

#### WPA EAP properties

这些属性仅在 **authentication-types** 包含 *wpa-eap* 或 *wpa2-eap*，且 **mode** 设置为 *dynamic-keys* 时生效。

| Property | Description |
| :-- | :-- |
| **eap-methods** (*eap-tls \| eap-ttls-mschapv2 \| passthrough \| peap*; Default: **passthrough**) | Allowed types of authentication methods, multiple values can be selected. This property only has effect on Access Points.<ul><li>eap-tls - Use built-in EAP TLS authentication. Both client and server certificates are supported. See description of <strong>tls-mode</strong> and <strong>tls-certificate</strong> properties.</li><li>eap-ttls-mschapv2 - Use EAP-TTLS with MS-CHAPv2 authentication.</li><li>passthrough - Access Point will relay the authentication process to the RADIUS server.</li><li>peap - Use Protected EAP authentication.</li></ul> |
| **supplicant-identity** (*text*; Default: **[Identity](/docs/system-information-and-utilities/identity)**) | EAP identity that is sent by the client at the beginning of EAP authentication. This value is used as a value for the User-Name attribute in RADIUS messages sent by RADIUS EAP accounting and RADIUS EAP pass-through authentication. |
| **mschapv2-username** (*text*; Default: ) | Username to use for authentication when *eap-ttls-mschapv2* or *peap* authentication method is being used. This property only has effect on Stations. |
| **mschapv2-password** (*text*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Password to use for authentication when *eap-ttls-mschapv2* or *peap* authentication method is being used. This property only has effect on Stations. |
| **tls-mode** (*verify-certificate \| dont-verify-certificate \| no-certificates \| verify-certificate-with-crl*; Default: **no-certificates**) | This property has effect only when <strong>eap-methods</strong> contains <em>eap-tls</em>.<ul><li>verify-certificate - Require the remote device to have a valid certificate. Check that it is signed by a known certificate authority. No additional identity verification is done. The certificate may include information about the time period during which it is valid. If the router has incorrect time and date, it may reject a valid certificate because the router's clock is outside that period. See also the <a href="/docs/authentication-authorization-accounting/certificates">Certificates</a> configuration.</li><li>dont-verify-certificate - Do not check the certificate of the remote device. Access Point will not require client to provide certificate.</li><li>no-certificates - Do not use certificates. TLS session is established using 2048 bit anonymous Diffie-Hellman key exchange.</li><li>verify-certificate-with-crl - Same as <em>verify-certificate</em> but also checks if the certificate is valid by checking the Certificate Revocation List.</li></ul> |
| **tls-certificate** (*none \| name*; Default: **none**) | Access Point always needs a certificate when configured and **tls-mode** is set to *verify-certificate*, or is set to *dont-verify-certificate*. Client needs a certificate only if Access Point is configured with **tls-mode** set to *verify-certificate*. In this case client needs a valid certificate that is signed by a CA known to the Access Point. This property only has effect when **tls-mode** is not set to *no-certificates* and **eap-methods** contains *eap-tls*. |

:::note
`eap-methods` 中允许的认证方法的顺序很重要，发送给 Station 的认证方法提议将使用相同的顺序。示例：Access Point 使用安全配置文件，其中 **eap-methods** 设置为 *eap-tls*、*passthrough*；1) Access Point 向客户端提议 EAP-TLS 方法；2) 客户端拒绝；3) Access Point 开始将 EAP 通信中继到 RADIUS 服务器。
:::
:::note
 当 AP 用于 passthrough 时，AP 本身不需要证书，AP 设备作为透明网桥工作，将 EAP-TLS 关联数据从 RADIUS 服务器转发到终端客户端。
:::
:::note
 当 `tls-mode` 使用 `verify-certificate` 或 `dont-verify-certificate` 时，远程设备必须支持 *RC4-MD5*、*RC4-SHA* 或 *DES-CBC3-SHA* TLS 密码套件之一。使用 `no-certificates` 模式时，远程设备必须支持 “ADH-DES-CBC3-SHA” 密码套件。
:::

#### RADIUS properties

| Property | Description |
| :-- | :-- |
| **radius-mac-authentication** (*yes \| no*; Default: **no**) | This property affects the way the Access Point processes clients that are not found in the <a href="/docs/wireless/abgn/wireless-interface#access-list">Access List</a>.<ul><li>no - allow or reject client authentication based on the value of <a href="/docs/wireless/abgn/wireless-interface#general-interface-properties">default-authentication</a> property of the Wireless interface.</li><li>yes - Query the RADIUS server using the MAC address of the client as user name. With this setting the value of <a href="/docs/wireless/abgn/wireless-interface#general-interface-properties">default-authentication</a> has no effect.</li></ul> |
| **radius-mac-accounting** (*yes \| no*; Default: **no**) |  |
| **radius-eap-accounting** (*yes \| no*; Default: **no**) |  |
| **radius-called-format** (*mac \| mac:ssid \| ssid*; Default: **mac:ssid**) |  |
| **interim-update** (*time*; Default: **0**) | When RADIUS accounting is used, the Access Point periodically sends accounting information updates to the RADIUS server. This property specifies the default update interval that can be overridden by the RADIUS server using [Acct-Interim-Interval](/docs/wireless/abgn/wireless-interface#radius-mac-authentication) attribute. |
| **radius-mac-format** (*XX:XX:XX:XX:XX:XX \| XXXX:XXXX:XXXX \| XXXXXX:XXXXXX \| XX-XX-XX-XX-XX-XX \| XXXXXX-XXXXXX \| XXXXXXXXXXXX \| XX XX XX XX XX XX \| lower case;* Default: **XX:XX:XX:XX:XX:XX**) | Controls how the MAC address of the client is encoded by the Access Point in the User-Name attribute of the MAC authentication and MAC accounting RADIUS requests. |
| **radius-mac-mode** (*as-username \| as-username-and-password*; Default: **as-username**) | By default the Access Point uses an empty password when sending Access-Request during MAC authentication. When this property is set to *as-username-and-password*, the Access Point will use the same value for the User-Password attribute as for the User-Name attribute. |
| **radius-mac-caching** (*disabled \| time*; Default: **disabled**) | If this value is set to a time interval, the Access Point will cache RADIUS MAC authentication responses for a specified time, and will not contact the RADIUS server if a matching cache entry already exists. Value *disabled* will disable cache, Access Point will always contact RADIUS server. |

#### WEP properties

这些属性仅在 **mode** 设置为 *static-keys-required* 或 *static-keys-optional* 时生效。

| 属性 | 描述 |
| :-- | :-- |
| **static-key-0 \| static-key-1 \| static-key-2 \| static-key-3**（*hex*；默认值：）*[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 密钥的十六进制表示形式。密钥长度必须与所选算法相匹配。请参阅[静态配置的 WEP 密钥](/docs/wireless/abgn/wireless-interface#statically-configured-wep-keys) 一节。 |
| **static-algo-0 \| static-algo-1 \| static-algo-2 \| static-algo-3**（*none \| 40bit-wep \| 104bit-wep \| tkip \| aes-ccm*；默认值：**none**） | 与对应密钥配合使用的加密算法。 |
| **static-transmit-key**（*key-0 \| key-1 \| key-2 \| key-3*；默认值：**key-0**） | 对于未使用私有密钥的客户端，Access Point 将使用指定的密钥为其加密帧。Access Point 还将使用该密钥加密广播帧和组播帧。如果 **static-sta-private-algo** 设置为 *none*，客户端将使用指定的密钥加密帧。如果对应的 **static-algo-N** 属性值为 *none*，则帧将被未加密发送（当 **mode** 设置为 *static-keys-optional* 时），或者完全不发送（当 **mode** 设置为 *static-keys-required* 时）。 |
| **static-sta-private-key**（*hex*；默认值：）*[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 密钥长度必须与所选算法相匹配，请参阅[静态配置的 WEP 密钥](/docs/wireless/abgn/wireless-interface#statically-configured-wep-keys) 一节。该属性仅在 Station 上使用。Access Point 使用来自 [private-key](/docs/wireless/abgn/wireless-interface#access-list) 属性或 [Mikrotik-Wireless-Enc-Key](/docs/wireless/abgn/wireless-interface#radius-mac-authentication) 属性的对应密钥。 |
| **static-sta-private-algo**（*none \| 40bit-wep \| 104bit-wep \| tkip \| aes-ccm*；默认值：**none**） | 与 Station 私有密钥配合使用的加密算法。值为 *none* 时禁用私有密钥。该属性仅在 Station 上使用。Access Point 必须从 [private-algo](/docs/wireless/abgn/wireless-interface#access-list) 属性或 [Mikrotik-Wireless-Enc-Algo](/docs/wireless/abgn/wireless-interface#radius-mac-authentication) 属性获取对应的值。Station 私有密钥会替代密钥 0 用于单播帧。Station 不会使用私有密钥解密广播帧。 |

### 管理帧保护 {#management-frame-protection}

***用于**：防止取消认证攻击、解决 MAC 地址克隆问题。*

RouterOS 实现了一种基于共享密钥的专有管理帧保护算法。管理帧保护意味着 RouterOS 无线设备能够验证管理帧的来源，并确认特定帧不是恶意的。该功能使基于 RouterOS 的无线设备能够抵御取消认证和解除关联攻击。

管理保护模式在 security-profile 中通过 **management-protection** 设置进行配置。可选值包括：**disabled** - 禁用管理保护（默认）；**allowed** - 如果对端支持则使用管理保护（对于 AP，允许未启用管理保护的客户端和启用管理保护的客户端接入；对于客户端，可连接到启用或未启用管理保护的 AP）；**required** - 仅与支持管理保护的远程设备建立关联（对于 AP，仅接受支持管理保护的客户端；对于客户端，仅连接到支持管理保护的 AP）。

管理保护共享密钥通过 security-profile 的 **management-protection-key** 设置进行配置。

当接口处于 AP 模式时，默认的管理保护密钥（在 security-profile 中配置）可以由 access-list 或 RADIUS 属性中指定的密钥覆盖。

```
[admin@mikrotik] /interface/wireless/security-profiles> print 
 0 name="default" mode=none authentication-types="" unicast-ciphers="" 
  group-ciphers="" wpa-pre-shared-key="" wpa2-pre-shared-key="" 
  supplicant-identity="n-str-p46" eap-methods=passthrough 
  tls-mode=no-certificates tls-certificate=none static-algo-0=none 
  static-key-0="" static-algo-1=none static-key-1="" static-algo-2=none 
  static-key-2="" static-algo-3=none static-key-3="" 
  static-transmit-key=key-0 static-sta-private-algo=none 
  static-sta-private-key="" radius-mac-authentication=no 
  radius-mac-accounting=no radius-eap-accounting=no interim-update=0s 
  radius-mac-format=XX:XX:XX:XX:XX:XX radius-mac-mode=as-username 
  radius-mac-caching=disabled group-key-update=5m 
  management-protection=disabled management-protection-key=""  
```

```
[admin@mikrotik] /interface/wireless/security-profiles> set default management-protection=    
                                                        allowed  disabled  required  
```

![](/img/b5298b7432544ff5.webp)

### 运行细节 {#operation-details}

#### RADIUS MAC authentication

:::note
RADIUS MAC 认证由接入点用于处理未在 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中找到的客户端，其作用类似于无线接口的 **default-authentication** 属性。它控制是否允许客户端继续认证，还是立即拒绝。
:::
当 **radius-mac-authentication**=*yes* 时，接入点通过发送携带以下属性的 Access-Request 向 RADIUS 服务器查询：

- User-Name - 客户端 MAC 地址。按 **radius-mac-format** 设置指定的格式编码。默认编码为 "XX:XX:XX:XX:XX:XX"。
- Nas-Port-Id - 无线接口的 **name**。
- User-Password - 当 **radius-mac-mode**=*as-username-and-password* 时，该值设置为与 User-Name 相同。否则该属性为空。
- Calling-Station-Id - 客户端 MAC 地址，编码为 "XX-XX-XX-XX-XX-XX"。
- Called-Station-Id - 接入点的 MAC 地址和 SSID，编码为 "XX-XX-XX-XX-XX-XX:SSID"（以连字符分隔的 MAC 地址数字对，后跟冒号，再接 SSID 值）。
- Acct-Session-Id - 当 **radius-mac-accounting**=*yes* 时添加。

当接入点收到 RADIUS 服务器返回的 Access-Accept 或 Access-Reject 响应时，会存储该响应，并允许或拒绝该客户端。接入点使用 Access-Accept 响应中的以下 RADIUS 属性：

- Ascend-Data-Rate。
- Ascend-Xmit-Rate。
- Mikrotik-Wireless-Forward - 与 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中的 **forwarding** 相同。
- Mikrotik-Wireless-Enc-Algo - 与 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中的 **private-algo** 相同。
- Mikrotik-Wireless-Enc-Key - 与 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中的 **private-key** 相同。
- Mikrotik-Wireless-Psk - 与 [access-list](/docs/wireless/abgn/wireless-interface#access-list) 中的 **private-pre-shared-key** 相同。
- Mikrotik-Wireless-Mpkey - 与 Access list 中的 Management-protection-key 相同。
- Session-Timeout - 超过该时间后客户端将被断开连接。
- Acct-Interim-Interval - 覆盖 **interim-update** 的值。
- Class - 如果存在，则保存该属性的值，并将其包含在 Accounting-Request 消息中。

**Caching**:

新增 RADIUS MAC 认证缓存，以支持需要接入点对关联请求作出快速响应的客户端进行 RADIUS 认证。此类客户端会在收到 RADIUS 服务器响应之前超时。接入点会在一段时间内缓存认证响应，从而能够立即回复来自同一客户端的重复关联请求。

#### RADIUS EAP pass-through authentication

使用 WPA EAP 认证类型时，已通过 MAC 认证的客户端必须先执行 EAP 认证，之后才能获得在无线网络上传输数据的授权。使用透传 EAP 方法时，接入点会将认证转发至 RADIUS 服务器，并在 RADIUS Access-Request 消息中使用以下属性：

- User-Name - EAP 请求者身份。该值在客户端安全配置文件的 **supplicant-identity** 属性中配置。
- Nas-Port-Id - 无线接口的 **name**。
- Calling-Station-Id - 客户端 MAC 地址，编码为“XX-XX-XX-XX-XX-XX”。
- Called-Station-Id - 接入点的 MAC 地址和 SSID，编码为“XX-XX-XX-XX-XX-XX:SSID”（MAC 地址数字成对，以减号分隔，后跟冒号，再跟 SSID 值）。
- Acct-Session-Id - 当 **radius-eap-accounting**=*yes* 时添加。
- Acct-Multi-Session-Id - 接入点和客户端的 MAC 地址，以及一个唯一的 8 字节值；共享同一 EAP 认证的所有计费会话均共用该值。编码为 *AA-AA-AA-AA-AA-AA-CC-CC-CC-CC-CC-CC-XX-XX-XX-XX-XX-XX-XX-XX.* 当 radius-eap-accounting=yes 时添加。

接入点使用 Access-Accept 服务器响应中的以下 RADIUS 属性：

- Class - 如果存在，将保存该属性的值，并将其包含在 Accounting-Request 消息中。
- Session-Timeout - 客户端在此时间后被断开连接。此外，接入点会记住认证结果，如果在此期间客户端重新连接，将立即获得授权，无需重复 EAP 认证。
- Acct-Interim-Interval - 覆盖 **interim-update** 的值。

#### 静态配置的 WEP 密钥 {#statically-configured-wep-keys}

不同算法需要不同长度的密钥：

- *40bit-wep* - 10 个十六进制数字（40 位）。如果密钥更长，仅使用前 40 位。
- *104bit-wep* - 26 个十六进制数字（104 位）。如果密钥更长，仅使用前 104 位。
- *tkip* - 至少 64 个十六进制数字（256 位）。
- *aes-ccm* - 至少 32 个十六进制数字（128 位）。

密钥必须包含偶数个十六进制数字。

#### WDS 安全配置 {#wds-security-configuration}

WDS 链路可以使用所有可用的安全功能。但是，需要仔细配置安全参数。

可以为所有客户端使用一个安全配置文件，并为 WDS 链路使用不同的安全配置文件。WDS 链路的安全配置文件在 [connect-list](/docs/wireless/abgn/wireless-interface#connect-list) 中指定。接入点在与其他接入点建立 WDS 链路之前，始终会检查连接列表，并使用匹配的连接列表条目中的安全设置。当每个接入点都有一个与另一台设备匹配、包含 **connect**=*yes* 并指定了兼容 **security-profile** 的连接列表条目时，WDS 链路才能正常工作。

**WDS and WPA/WPA2:**

如果接入点使用 **mode**=*dynamic-keys* 的安全配置文件，则所有 WDS 链路都将使用加密。由于 WPA 认证和密钥交换不是对称的，其中一个接入点将充当客户端以建立安全连接。这与 *static-mesh* 和 *dynamic-mesh* WDS 模式的工作方式类似。如果启用了 WPA 加密，就不会出现某些问题，例如两个配置不正确且使用非 *mesh* 模式的接入点之间出现单向 WDS 链路。但是，使用 WPA 的非 *mesh* 模式仍然存在其他问题（例如配置不匹配时持续尝试重新连接），这些问题可通过使用 *-mesh* WDS 模式解决。

通常，建立受 WPA 保护的 WDS 链路的两个接入点上的 WPA 属性必须匹配。这些属性是 **authentication-types**、**unicast-ciphers**、**group-ciphers**。对于非 *mesh* WDS 模式，这些属性在两台设备上必须具有相同的值。在 *mesh* WDS 模式下，每个接入点都必须支持将另一个接入点作为客户端。

理论上，可以将 RADIUS MAC 认证和其他 RADIUS 服务用于 WDS 链路。但是，只有一个接入点会与 RADIUS 服务器交互，另一个接入点将充当客户端。

RouterOS 中 *eap-tls* EAP 方法的实现特别适合 WDS 链路加密。**tls-mode**=*no-certificates* 无需额外配置，即可提供非常强的加密。

**WDS and WEP:**

在使用 WEP 加密建立 WDS 链路的两个接入点上，分配给该 WDS 链路的安全配置文件中的 **mode**、**static-sta-private-key** 和 **static-sta-private-algo** 参数必须具有相同的值。

#### 连接列表中的安全配置文件与接入点匹配 {#security-profile-and-access-point-matching-in-the-connect-list}

客户端使用 [connect-list](/docs/wireless/abgn/wireless-interface#connect-list) 的 **security-profile** 属性值，仅匹配支持所需安全性的接入点。

- **mode**=*static-keys-required* 和 **mode**=*static-keys-optional* 仅匹配接口 **security-profile** 中具有相同 **mode** 的接入点。
- 如果 **mode**=*dynamic-keys*，则连接列表条目会在 **authentication-types**、**unicast-ciphers** 和 **group-ciphers** 均包含至少一个由接入点通告的值时匹配。

## 虚拟接口 {#virtual-interfaces}

### Virtual AP

可以在 wireless 菜单中使用 *add* 命令创建虚拟接入点。必须指定虚拟接口所属的 *master-interface*。如果“master-interface”的模式为“station”，则 Virtual AP 仅在“master-interface”处于活动状态时工作。Virtual AP 可以拥有自己的 SSID 和 Security Profile。

Virtual AP 接口仅在主接口处于 *ap-bridge*、*bridge*、*station* 或 wds-slave 模式时工作。它仅适用于 802.11 协议，不支持 Nv2。

此功能适用于为不同类型的用户划分访问权限。可以为用户分配不同的带宽级别和密码，并引导用户连接到特定的虚拟网络。对无线客户端而言，它会显示为不同的 SSID 或不同的设备。例如，使用 QuickSet 配置访客网络时，后台使用的就是 VirtualAP 功能。

**创建新的 virtual-ap：** `/interface> wireless add mode=ap-bridge master-interface=wlan1 ssid=guests security-profile=guests`（需先创建好这样的安全配置文件）

:::note
每个物理接口最多可创建 127 个虚拟接口。不建议创建超过 30 个，因为性能会开始下降。
:::

### 虚拟客户端 {#virtual-clients}

也可以创建虚拟客户端，并在同一物理接口上同时运行 AP 和 Client。这样仅使用一块硬件卡即可实现中继（repeater）设置。配置过程与上文完全相同，只是使用 **station** 模式：

**创建新的虚拟客户端：** `/interface> wireless add mode=station master-interface=wlan1 ssid=where-to-connect security-profile=your-profile`（*此类安全配置文件需要先创建*）

:::note
虚拟接口始终使用主接口的无线频率。如果主接口启用了 `auto` 频率，它们将使用主接口所选定的无线频率。
:::

## Sniffer

**Sub-menu:** `/interface/wireless/sniffer`

无线嗅探器（sniffer）可捕获帧，包括 Radio header、802.11 header 及其他与无线相关的信息。

| 属性 | 描述 |
| :-- | :-- |
| **channel-time** (; Default: **200ms**) | 嗅探每个信道的时间长度。仅在 **multiple-channels=yes** 时使用 |
| **file-limit** (*integer [10..4294967295]*; Default: **10**) | 用于存储捕获数据的已分配文件大小，单位为字节。在指定 **file-name** 时适用。 |
| **file-name** (*string*; Default: ) | 用于存储捕获数据的文件名。 |
| **memory-limit** (*integer [10..4294967295]*; Default: **10**) | 用于存储捕获数据的已分配内存缓冲区，单位为千字节。 |
| **multiple-channels** (*yes \| no*; Default: **no**) | 是嗅探多个信道还是单个信道。**No** 表示所有信道设置均取自 **/interface/wireless**。**Yes** 表示所有信道设置均取自 **/interface/wireless** 下的 **scan-list**。 |
| **only-headers** (*yes \| no*; Default: **no**) | 设置为 yes 时，嗅探器仅捕获帧头中存储的信息。 |
| **receive-errors** (*yes \| no*; Default: **no**) | 是否处理根据 FCS 判定为接收时出错的数据包。 |
| **streaming-enabled** (*yes \| no*; Default: **no**) | 是否将捕获的数据流式传输到指定的流服务器 |
| **streaming-max-rate** (*integer [0..4294967295]*; Default: **0**) | 每秒允许的最大数据包数。**0** 表示不受限制 |
| **streaming-server** (*IPv4*; Default: **0.0.0.0**) | 流服务器的 IP 地址。 |

:::note
使用 `/interface/wireless/info/scan-list` 命令验证 `multiple-channels=yes` 时在 `/interface/wireless/channels` 下定义的 `scan-list`。
:::

### Packets

**Sub-menu:** `/interface/wireless/sniffer/packet`

子菜单显示已捕获的数据包。

## Scan

scan 命令允许查看 scan-list 中定义频率范围内的可用 AP。使用 scan 命令时，接口操作会被禁用（扫描操作期间无线链路断开）。也支持后台扫描，可在无线接口运行期间使用而无需断开无线链路。后台扫描仅在使用 802.11 无线协议时受支持。

扫描工具会持续扫描 AP，直到用户停止扫描过程。可以使用扫描工具的 `rounds` 设置，对 scan-list 条目执行指定次数的扫描。使用脚本运行扫描工具时，该设置很有用。单轮扫描命令示例：

```
/interface/wireless/scan wlan1 rounds=1
```

`save-file` 选项允许执行脚本化/计划扫描，并将结果保存到文件中以供日后分析。此外，该功能与 rounds 设置结合使用时，可从远程无线客户端获取扫描结果——执行该命令将启动扫描工具，它会断开无线链路，对 scan-list 中的频率进行扫描并将结果保存到文件，然后退出扫描并重新连接无线链路。示例：

```
/interface/wireless/scan wlan1 rounds=1 save-file=scan1
```

要使用后台无线扫描，应提供 `background=yes` 设置。示例：

```
/interface/wireless/scan wlan1 background=yes
```

后台扫描功能在以下条件下工作：

- 无线接口应处于启用状态。
- 对于处于 AP 模式的无线接口，当其工作在 802.11 协议模式且固定在某信道上时（即信道选择和初始雷达检查已完成）。
- 对于处于 Station 模式的无线接口，当其连接到 802.11 协议 AP 时。

Scan 命令也支持在虚拟无线接口上使用，但存在以下限制：

- 当虚拟接口及其主接口固定在某信道时可以执行（主 AP 正在运行，或主 Station 已连接到 AP）。
- 扫描仅在主接口所在信道上执行。
- 无论 background=yes|no 为何值，在虚拟接口上执行扫描都不会断开客户端/AP，因此始终为“background”。

## Snooper

该工具监视周围的频率使用情况，并显示哪些设备占用各个频率。该工具可在控制台和 WinBox 中使用。Snooper 将使用 scan-list 中的频率。

**Sub-menu:** `/interface/wireless/snooper`

![](/img/4f1988b92537fbed.webp)

![](/img/fd8ec072bb88c200.webp)

### 设置 {#settings}

![](/img/e9bdf175bc8c36cd.webp)

## 频谱扫描 {#spectral-scan}

- 请参阅单独文档 [Spectral scan](/docs/wireless/abgn/spectral-scan)。

## WDS

**Sub-menu:** `/interface/wireless/wds`

**Properties:**

| Property | Description |
| :-- | :-- |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled**) |  |
| **comment** (*string*; Default: ) |  |
| **disable-running-check** (*yes \| no*; Default: **no**) |  |
| **disabled** (*yes \| no*; Default: **yes**) |  |
| **l2mtu** (*integer [0..65536]*; Default: ) |  |
| **master-interface** (*string*; Default: ) |  |
| **mtu** (*integer [0..65536]*; Default: **1500**) |  |
| **name** (*string*; Default: ) |  |
| **wds-address** (*MAC*; Default: **00:00:00:00:00:00**) |  |

**Read-only properties:**

| Property | Description |
| :-- | :-- |
| **dynamic** (*yes \| no*) |  |
| **mac-address** (*MAC*) |  |
| **running** (*yes \| no*) |  |

## WPS

Wireless 接口同时支持 WPS Server 和 WPS Client。

### WPS Server

WPS Server 允许将支持 WPS 的无线客户端连接到使用 Pre-Shared Key 保护的 AP，而无需在客户端配置中指定该密钥。

可通过更改无线接口的 WPS Mode 设置启用 WPS Server。示例：

```
 /interface/wireless/set wlan1 wps-mode=push-button
```

Wps-mode 有 3 个选项

- disabled
- push-button - 通过按下板上的物理按钮激活 WPS（少数板卡在机壳/标签上标有此类按钮）
- push-button-virtual-only - 通过按下 RouterOS wireless 菜单中的“WPS Accept”按钮激活 WPS

按下 WPS 物理/虚拟按钮后，AP 会启用 WPS 功能。如果 2 分钟内未启动 WPS 流程，WPS Accept 功能将停止。

在少数标有物理 WPS 按钮的板卡上，WPS Server 默认启用。例如 hap lite、hap、hap ac lite、hap ac、map lite。

WPS Server 仅在无线 AP 接口启用预共享密钥认证（PSK）时处于活动状态。也可以为 Virtual AP 接口配置此模式。

### WPS Client

WPS Client 功能允许无线客户端获取已启用 WPS Server 的 AP 的预共享密钥配置。可通过以下命令启用 WPS Client：

```
 /interface/wireless/wps-client/wlan1
```

WPS Client 命令会在屏幕上输出已启用 WPS 的 AP 的全部信息。示例：

```
[admin@MikroTik] /interface/wireless> wps-client wlan1
          status: disconnected, success
            ssid: MikroTik
     mac-address: E4:8D:8C:D6:E0:AC
      passphrase: presharedkey
  authentication: wpa2-psk
      encryption: aes-ccm
```

可以为 WPS-Client 命令指定其他设置：

- create-profile - 使用指定的名称创建无线安全配置文件，用从 WPS AP 接收的安全信息对其进行配置，并指定使用新建安全配置文件的无线接口。
- ssid - 仅从具有指定 SSID 的 AP 获取 WPS 信息。
- mac-address - 仅从具有指定 mac-address 的 AP 获取 WPS 信息。

## Repeater

无线中继器可从 AP 接收信号，并使用同一物理接口在本地重发该信号，以供其他客户端连接。这样即可为无线客户端扩展无线服务。无线中继功能会将无线接口配置为以 station-bridge 或 station-pseudobridge 选项连接到 AP，创建虚拟 AP 接口，创建网桥接口，并将两个接口（主接口和虚拟接口）添加到网桥端口中。

如果您的 AP **支持按键式 WPS** 模式，可使用自动设置命令：

```
/interface/wireless/setup-repeater wlan1
```

setup-repeater 执行以下步骤：

- 搜索已按下按钮的 WPS AP。
- 从 AP 获取 SSID、密钥和信道。
- 重置主接口配置（与 reset-configuration 相同）。
- 移除为添加到该主接口的虚拟接口所添加的所有网桥端口（这样之后不会出现悬空无效的网桥端口）。
- 移除添加到该主接口的所有虚拟接口。
- 创建名为“`<interfacename>-<ssid>-repeater`”的安全配置文件；如果该安全配置文件已存在，则不创建新的，仅更新设置。
- 配置主接口，接口模式按如下方式选择：如果 AP 支持 bridge 模式，则使用 station-bridge；否则，如果 AP 支持 WDS，则使用 station-wds；否则使用 station-pseudobridge。
- 创建与主接口具有相同 SSID 和安全配置文件的虚拟 AP 接口。
- 如果主接口未加入任何网桥，则创建新的网桥接口并将主接口添加到其中。
- 将虚拟 AP 接口添加到主接口所在的同一网桥。

如果 AP **不支持 WPS**，可以使用以下参数手动指定设置：

- **address** - 要为其设置中继的 AP 的 MAC 地址（可选）
- **ssid** - 要为其设置中继的 AP 的 SSID（可选）
- **passphrase** - 用于 AP 的密钥 - 如果指定了此项，命令将仅扫描 AP，并根据信标中的信息以及此 passphrase 创建安全配置文件。如果未指定此项，命令将通过 WPS 获取 passphrase。

## Roaming

### 站点漫游 {#station-roaming}

Station Roaming 功能仅适用于 802.11 无线协议，且仅适用于 station 模式。当 RouterOS 无线客户端使用 802.11 无线协议连接到 AP 时，它会按特定时间间隔定期执行后台扫描。当后台扫描发现信号更好的 AP 时，它会尝试漫游到该 AP。无线信号变差时，后台扫描之间的时间间隔会变短；无线客户端信号变好时，后台扫描间隔会变长。

## VLAN tagging

**Sub-menu:** `/interface/wireless`

使用 VLAN 标记，可以在“本地转发”AP（即无线接口与以太网桥接的 AP）的以太网侧分离 Virtual AP 流量。当需要分离 AP 以太网侧的“管理”和“访客”网络流量时，这是必需的。

VLAN 被分配给无线接口，因此来自无线的所有数据都会打上该标记，并且只有带有该标记的数据才会通过无线发送。这适用于所有无线协议，但在 Nv2 上不支持 Virtual AP。

可以配置 RADIUS 认证服务器，在用户认证到网络时将其或用户组分配给特定 VLAN。要使用此选项，需要使用 [RADIUS 属性](/docs/authentication-authorization-accounting/radius)。

| Property | Description |
| :-- | :-- |
| **vlan-mode** (*no-tag \| use-service-tag \| use-tag*; Default: **no-tag**) | Three VLAN modes are available:<ul><li><em>no-tag</em> - AP doesn't use VLAN tagging</li><li><em>use-service-tag</em> - VLAN ID uses 802.1ad tag type</li><li><em>use-tag</em> - VLAN ID uses 802.1q tag type</li></ul> |
| **vlan-id** (*integer [1..4095]*; Default: **1**) | VLAN identification number |

### VLAN 标签覆盖 {#vlan-tag-override}

可通过 access-list 和 RADIUS 属性按客户端覆盖每个接口的 VLAN 标签（普通无线和无线控制器均适用）。

这样即使在同一接口上，也能在无线客户端之间隔离流量，但必须谨慎使用——只有“接口 VLAN”的广播/组播流量会被发送出去。如果其他（被覆盖的）VLAN 也需要正常的广播/组播功能，目前可使用 multicast-helper（它会将每个组播数据包改为单播，然后只发送给 VLAN ID 匹配的客户端）。

## WinBox

[WinBox](/docs/management-tools/winbox) 是一个小型实用工具，可通过快速、简洁的 GUI 管理 MikroTik RouterOS。

:::note
 Current Tx Power 显示在特定数据速率下使用的发射功率。Atheros 802.11ac 芯片（例如 QCA98xx）不支持该功能。
:::

## Interworking Realms 设置 {#interworking-realms-setting}

有关 interworking 配置文件的详细信息，请参阅 [Interworking Profiles](/docs/wireless/abgn/interworking-profiles)。

**realms-raw** - 十六进制值字符串列表。每个字符串指定“NAI Realm Tuple”的内容，不包括“NAI Realm Data Field Length”字段。

每个十六进制编码的字符串必须由以下字段组成：

```
- NAI Realm Encoding (1 byte)
- NAI Realm Length (1 byte)
- NAI Realm (variable)
- EAP Method Count (1 byte)
- EAP Method Tuples (variable)
```

例如，值“00045465737401020d00”解码为：

```
- NAI Realm Encoding: 0 (rfc4282)
- NAI Realm Length: 4
- NAI Realm: Test
- EAP Method Count: 1
- EAP Method Length: 2
- EAP Method Tuple: TLS, no EAP method parameters
```

设置“realms-raw=00045465737401020d00”与设置“realms=Test:eap-tls”会产生相同的通告内容。

有关完整的 NAI Realm 编码，请参阅 802.11-2016 第 9.4.5.10 节。

## 迁移说明 {#migration-notes}

以下术语和打包方式在较旧的 RouterOS 版本中发生了变化。此处仅作为参考，供迁移非常旧的配置时使用——在当前 RouterOS 中，这些都不需要采取任何操作。

- **Superchannel / `frequency-mode`。** `superchannel` 频率模式以前称为 *Custom Frequency Upgrade*，需要特殊许可证密钥。自 RouterOS v4.3 起，所有安装均可无需密钥使用该模式。
- **无线驱动软件包。** RouterOS v6 将无线功能拆分到独立的 `wireless-rep`、`wireless-cm2` 和 `wireless-fp` 软件包中。RouterOS v7 将这些软件包合并为单个 `wireless` 软件包，因此，曾经需要上述某个软件包的功能——虚拟客户端、后台扫描、WPS 客户端、RADIUS VLAN 分配和 `scan-list` 步骤选项——现已包含在标准 `wireless` 软件包中。
