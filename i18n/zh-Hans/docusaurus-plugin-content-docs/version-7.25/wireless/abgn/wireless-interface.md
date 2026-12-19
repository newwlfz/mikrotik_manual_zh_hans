---
title: "Wireless Interface"
description: 'RouterOS wireless interface supports IEEE 802.11 standards with comprehensive features including multiple modes (client, AP, bridge), encryption protocols, channel width adjustments, and advanced transmission settings for optimal wireless network performance.'
tags:
  - 'wireless'
  - 'arp'
  - 'channel-width'
source: https://manual.mikrotik.com/docs/7.25/wireless/abgn/wireless-interface
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-19T02:49:38.525Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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
| **adaptive-noise-immunity** (*ap-and-client-mode \| client-mode \| none*; Default: **none**) | This property is only effective for cards based on Atheros chipset. |
| **allow-sharedkey** (*yes \| no*; Default: **no**) | Allow WEP Shared Key clients to connect. Note that no authentication is done for these clients (WEP Shared keys are not compared to anything) - they are just accepted at once (if access list allows that) |
| **ampdu-priorities** (*list of integer [0..7]*; Default: **0**) | Frame priorities for which AMPDU sending (aggregating frames and sending using block acknowledgment) should get negotiated and used. Using AMPDUs will increase throughput, but may increase latency, therefore, may not be desirable for real-time traffic (voice, video). Due to this, by default AMPDUs are enabled only for best-effort traffic. |
| **amsdu-limit** (*integer [0..8192]*; Default: **8192**) | Max AMSDU that device is allowed to prepare when negotiated. AMSDU aggregation may significantly increase throughput especially for small frames, but may increase latency in case of packet loss due to retransmission of aggregated frame. Sending and receiving AMSDUs will also increase CPU usage. |
| **amsdu-threshold** (*integer [0..8192]*; Default: **8192**) | Max frame size to allow including in AMSDU. |
| **antenna-gain** (*integer [0..4294967295]*; Default: **0**) | Antenna gain in dBi, used to calculate maximum transmit power according to **country** regulations. |
| **antenna-mode** (*ant-a \| ant-b \| rxa-txb \| txa-rxb*; Default: ) | Select antenna to use for transmitting and for receiving<ul><li><em>ant-a</em> - use only 'a' antenna</li><li><em>ant-b</em> - use only 'b' antenna</li><li><em>txa-rxb</em> - use antenna 'a' for transmitting, antenna 'b' for receiving</li><li><em>rxa-txb</em> - use antenna 'b' for transmitting, antenna 'a' for receiving</li></ul> |
| **area** (*string*; Default: ) | Identifies group of wireless networks. This value is announced by AP, and can be matched in  [connect-list](/docs/wireless/abgn/wireless-interface#connect-list)  by **area-prefix**. This is a proprietary extension. |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled**) | [ARP](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together) |
| **arp-timeout** (*auto \| integer*; Default: **auto**) | ARP timeout is time how long ARP record is kept in ARP table after no packets are received from IP. Value **auto** equals to the value of **arp-timeout** in **/ip/settings**, default is 30s |
| **band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn \| 5ghz-a/n/ac \| 5ghz-onlyac \| 5ghz-n/ac*; Default: ) | Defines set of used data rates, channel frequencies and widths. |
| **basic-rates-a/g** (*12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps \| 6Mbps \| 9Mbps*; Default: **6Mbps**) | Similar to the **basic-rates-b** property, but used for 5ghz, 5ghz-10mhz, 5ghz-5mhz, 5ghz-turbo, 2.4ghz-b/g, 2.4ghz-onlyg, 2ghz-10mhz, 2ghz-5mhz and 2.4ghz-g-turbo bands. |
| **basic-rates-b** (*11Mbps \| 1Mbps \| 2Mbps \| 5.5Mbps*; Default: **1Mbps**) | List of basic rates, used for 2.4ghz-b, 2.4ghz-b/g and 2.4ghz-onlyg bands. Client will connect to AP only if it supports all basic rates announced by the AP. AP will establish WDS link only if it supports all basic rates of the other AP. <br/>This property has effect only in AP modes, and when value of <strong>rate-set</strong> is configured. |
| **bridge-mode** (*disabled \| enabled*; Default: **enabled**) | Allows to use station-bridge mode.  [Wireless Station Modes](/docs/wireless/user-guides/wireless-station-modes) |
| **burst-time** (*integer \| disabled*; Default: **disabled**) | Time in microseconds which will be used to send data without stopping. Note that no other wireless cards in that network will be able to transmit data during burst-time microseconds. This setting is available only for AR5000, AR5001X, and AR5001X+ chipset based cards. |
| **channel-width** (*20/40/80/160mhz-Ceeeeeee \| 20/40/80/160mhz-XXXXXXXX \| 20/40/80/160mhz-eCeeeeee \| 20/40/80/160mhz-eeCeeeee \| 20/40/80/160mhz-eeeCeeee \| 20/40/80/160mhz-eeeeCeee \| 20/40/80/160mhz-eeeeeCee \| 20/40/80/160mhz-eeeeeeCe \| 20/40/80/160mhz-eeeeeeeC \| 20/40/80mhz-Ceee \| 20/40/80mhz-eCee \| 20/40/80mhz-eeCe \| 20/40/80mhz-eeeC \| 20/40/80mhz-XXXX \| 20/40mhz-Ce \| 20/40mhz-eC \| 20/40mhz-XX \| 40mhz-turbo \| 20mhz \| 10mhz \| 5mhz*; Default: **20mhz**) | Use of extension channels (e.g. Ce, eC etc) allows additional 20MHz extension channels and if it should be located below or above the control (main) channel. Extension channel allows 802.11n devices to use up to 40MHz (802.11ac up to 160MHz) of spectrum in total thus increasing max throughput. Channel widths with XX and XXXX extensions automatically scan for a less crowded control channel frequency based on the number of concurrent devices running in every frequency and chooses the “C” - Control channel frequency automatically. |
| **comment** (*string*; Default: ) | Short description of the interface |
| **compression** (*yes \| no*; Default: **no**) | Setting this property to *yes* will allow the use of the hardware compression. Wireless interface must have support for hardware compression. Connections with devices that do not use compression will still work. |
| **country** (*name of the country \| no\_country\_set*; Default: **etsi**) | Limits available bands, frequencies and maximum transmit power for each frequency. Also specifies default value of **scan-list**. Value *no\_country\_set* is an FCC compliant set of channels. |
| **default-ap-tx-limit** (*integer [0..4294967295]*; Default: **0**) | This is the value of **ap-tx-limit** for clients that do not match any entry in the  [access-list](/docs/wireless/abgn/wireless-interface#access-list). 0 means no limit. |
| **default-authentication** (*yes \| no*; Default: **yes**) | For AP mode, this is the value of **authentication** for clients that do not match any entry in the  [access-list](/docs/wireless/abgn/wireless-interface#access-list). For station mode, this is the value of **connect** for APs that do not match any entry in the  [connect-list](/docs/wireless/abgn/wireless-interface#connect-list) |
| **default-client-tx-limit** (*integer [0..4294967295]*; Default: **0**) | This is the value of **client-tx-limit** for clients that do not match any entry in the  [access-list](/docs/wireless/abgn/wireless-interface#access-list). 0 means no limit |
| **default-forwarding** (*yes \| no*; Default: **yes**) | This is the value of **forwarding** for clients that do not match any entry in the  [access-list](/docs/wireless/abgn/wireless-interface#access-list) |
| **disable-running-check** (*yes \| no*; Default: **no**) | When set to **yes** interface will always have running flag. If value is set to **no**, the router determines whether the card is up and running - for AP one or more clients have to be registered to it, for station, it should be connected to an AP. |
| **disabled** (*yes \| no*; Default: **yes**) | Whether interface is disabled |
| **disconnect-timeout** (*time [0s..15s]*; Default: **3s**) | This interval is measured from third sending failure on the lowest data rate. At this point 3 \* (**hw-retries** + 1) frame transmits on the lowest data rate had failed. During **disconnect-timeout** packet transmission will be retried with **on-fail-retry-time** interval. If no frame can be transmitted successfully during **disconnect-timeout**, the connection is closed, and this event is logged as "extensive data loss". Successful frame transmission resets this timer. |
| **distance** (*integer \| dynamic \| indoors*; Default: **dynamic**) | How long to wait for confirmation of unicast frames (<strong>ACKs</strong>) before considering transmission unsuccessful, or in short <strong>ACK-Timeout</strong>. Distance value has these behaviors:<ul><li><em>Dynamic</em> - causes AP to detect and use the smallest timeout that works with all connected clients.</li><li><em>Indoor</em> - uses the default ACK timeout value that the hardware chip manufacturer has set.</li><li><em>Number</em> - uses the input value in formula: ACK-timeout = ((<strong>distance</strong> * 1000) + 299) / 300 us;</li></ul>Acknowledgments are not used in Nstreme/Nv2 protocols. |
| **frame-lifetime** (*integer [0..4294967295]*; Default: **0**) | Discard frames that have been queued for sending longer than **frame-lifetime**. By default, when value of this property is *0*, frames are discarded only after connection is closed. |
| **frequency** (*integer [0..4294967295]*; Default: ) | Channel frequency value in MHz on which AP will operate. Allowed values depend on the selected band, and are restricted by <strong>country</strong> setting and wireless card capabilities. This setting has <strong>no effect</strong> if interface is in any of <strong>station</strong> modes, or in <em>wds-slave</em> mode, or if DFS is active. <br/><em>Note</em>: If using mode "superchannel", any frequency supported by the card will be accepted, but on the RouterOS client, any non-standard frequency must be configured in the <a href="/docs/wireless/abgn/wireless-interface#scan-list">scan-list</a>, otherwise it will not be scanning in non-standard range. In WinBox, scanlist frequencies are in <em>bold</em>, any other frequency means the clients will need scan-list configured. |
| **frequency-mode** (*manual-txpower \| regulatory-domain \| superchannel*; Default: **regulatory\_domain**) | Three frequency modes are available:<ul><li><em>regulatory-domain</em> - Limit available channels and maximum transmit power for each channel according to the value of <strong>country</strong></li><li><em>manual-txpower</em> - Same as above, but do not limit maximum transmit power.</li><li><em>superchannel</em> - Conformance Testing Mode. Allow all channels supported by the card.</li></ul>List of available channels for each band can be seen in <strong>/interface/wireless/info/allowed-channels</strong>. This mode allows you to test wireless channels outside the default scan-list and/or regulatory domain. This mode should only be used in controlled environments, or if you have special permission to use it in your region. |
| **frequency-offset** (*integer [-2147483648..2147483647]*; Default: **0**) | Allows to specify offset if the used wireless card operates at a different frequency than is shown in RouterOS, in case a frequency converter is used in the card. So if your card works at 4000MHz but RouterOS shows 5000MHz, set offset to 1000MHz and it will be displayed correctly. The value is in MHz and can be positive or negative. |
| **guard-interval** (*any \| long*; Default: **any**) | Whether to allow use of short guard interval (refer to 802.11n MCS specification to see how this may affect throughput). "any" will use either short or long, depending on data rate, "long" will use long. |
| **hide-ssid** (*yes \| no*; Default: **no**) | <ul><li><em>yes</em> - AP does not include SSID in the beacon frames, and does not reply to probe requests that have broadcast SSID.</li><li><em>no</em> - AP includes SSID in the beacon frames, and replies to probe requests that have broadcast SSID.</li></ul>This property has an effect only in AP mode. Setting it to <em>yes</em> can remove this network from the list of wireless networks that are shown by some client software. Changing this setting does not improve the security of the wireless network, because SSID is included in other frames sent by the AP. |
| **ht-basic-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7**) | [Modulation and Coding Schemes](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates) that every connecting client must support. Refer to 802.11n for MCS specification. |
| **ht-supported-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7; mcs-8; mcs-9; mcs-10; mcs-11; mcs-12; mcs-13; mcs-14; mcs-15; mcs-16; mcs-17; mcs-18; mcs-19; mcs-20; mcs-21; mcs-22; mcs-23**) | [Modulation and Coding Schemes](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates) that this device advertises as supported. Refer to 802.11n for MCS specification. |
| **hw-fragmentation-threshold** (*integer[256..3000] \| disabled*; Default: **disabled**) | Specifies maximum fragment size in bytes when transmitted over the wireless medium. 802.11 standard packet (MSDU in 802.11 terminologies) fragmentation allows packets to be fragmented before transmitting over a wireless medium to increase the probability of successful transmission (only fragments that did not transmit correctly are retransmitted). Note that transmission of a fragmented packet is less efficient than transmitting unfragmented packet because of protocol overhead and increased resource usage at both - transmitting and receiving party. |
| **hw-protection-mode** (*cts-to-self \| none \| rts-cts*; Default: **none**) | Frame protection support property  [Frame protection support](/docs/wireless/abgn/wireless-interface#frame-protection-support-rtscts) |
| **hw-protection-threshold** (*integer [0..65535]*; Default: **0**) | Frame protection support property [Frame protection support](/docs/wireless/abgn/wireless-interface#frame-protection-support-rtscts) |
| **hw-retries** (*integer [0..15]*; Default: **7**) | Number of times sending frame is retried without considering it a transmission failure. Data-rate is decreased upon failure and the frame is sent again. Three sequential failures on the lowest supported rate suspend transmission to this destination for the duration of **on-fail-retry-time**. After that, the frame is sent again. The frame is being retransmitted until transmission success, or until the client is disconnected after **disconnect-timeout**. The frame can be discarded during this time if **frame-lifetime** is exceeded. |
| **installation** (*any \| indoor \| outdoor*; Default: **any**) | Adjusts scan-list to use indoor, outdoor or all frequencies for the country that is set. |
| **interworking-profile** (*enabled \| disabled*; Default: **disabled**) |  |
| **keepalive-frames** (*enabled \| disabled*; Default: **enabled**) | Applies only if wireless interface is in mode=**ap-bridge**. If a client has not communicated for around 20 seconds, AP sends a "keepalive-frame".  **Note:** disabling the feature can lead to "ghost" clients in registration-table. |
| **l2mtu** (*integer [0..65536]*; Default: **1600**) |  |
| **mac-address** (*MAC*; Default: ) |  |
| **master-interface** (*string*; Default: ) | Name of wireless interface that has *virtual-ap* capability. Virtual AP interface will only work if master interface is in *ap-bridge*, *bridge*, *station* or *wds-slave* mode. This property is only for virtual AP interfaces. |
| **max-station-count** (*integer [1..2007]*; Default: **2007**) | Maximum number of associated clients. WDS links also count toward this limit. |
| **mode** (*station \| station-wds \| ap-bridge \| bridge \| alignment-only \| nstreme-dual-slave \| wds-slave \| station-pseudobridge \| station-pseudobridge-clone \| station-bridge*; Default: **station**) | Selection between different station and access point (AP) modes. <a href="/docs/wireless/user-guides/wireless-station-modes">Station modes</a>: <br/><ul><li><em>station</em> - Basic station mode. Find and connect to acceptable AP.</li><li><em>station-wds</em> - Same as <em>station</em>, but create WDS link with AP, using proprietary extension. AP configuration has to allow WDS links with this device. Note that this mode does not use entries in wds.</li><li><em>station-pseudobridge</em> - Same as <em>station</em>, but additionally perform MAC address translation of all traffic. Allows interface to be bridged.</li><li><em>station-pseudobridge-clone</em> - Same as <em>station-pseudobridge</em>, but use <strong>station-bridge-clone-mac</strong> address to connect to AP.</li><li>station-bridge - Provides support for transparent protocol-independent L2 bridging on the station device. RouterOS AP accepts clients in station-bridge mode when enabled using bridge-mode parameter. In this mode, the AP maintains a forwarding table with information on which MAC addresses are reachable over which station device. Only works with RouterOS APs. With station-bridge mode, it is not possible to connect to CAPsMAN controlled CAP.</li></ul><br/>🛈 <strong>Important:</strong> The <code>wireless</code> station-bridge mode is incompatible with APs running the newer <code>wifi</code> package and vice versa. <br/><br/> AP modes: <br/><ul><li><em>ap-bridge</em> - Basic access point mode.</li><li><em>bridge</em> - Same as <em>ap-bridge</em>, but limited to one associated client.</li><li><em>wds-slave</em> - Same as <em>ap-bridge</em>, but scan for AP with the same <strong>ssid</strong> and establishes WDS link. If this link is lost or cannot be established, then continue scanning. If <strong>dfs-mode</strong> is <em>radar-detect</em>, then APs with enabled <strong>hide-ssid</strong> will not be found during scanning.</li></ul> Special modes: <br/><ul><li><em>alignment-only</em> - Put the interface in a continuous transmit mode that is used for aiming the remote antenna.</li><li><em>nstreme-dual-slave</em> - allow this interface to be used in nstreme-dual setup.</li></ul> MAC address translation in pseudobridge modes works by inspecting packets and building a table of corresponding IP and MAC addresses. All packets are sent to AP with the MAC address used by pseudobridge, and MAC addresses of received packets are restored from the address translation table. There is a single entry in the address translation table for all non-IP packets, hence more than one host in the bridged network cannot reliably use non-IP protocols. <strong>Note:</strong> IPv6 does not work over pseudobridge <br/> |
| **mtu** (*integer [0..65536]*; Default: **1500**) |  |
| **multicast-buffering** (*disabled \| enabled*; Default: **enabled**) | For a client that has power saving, buffer multicast packets until next beacon time. A client should wake up to receive a beacon, by receiving beacon it sees that there are multicast packets pending, and it should wait for multicast packets to be sent. |
| **multicast-helper** (*default \| disabled \| full*; Default: **default**) | When set to <strong>full</strong>, multicast packets will be sent with a unicast destination MAC address, resolving multicast problems on the wireless link. This option should be enabled only on the access point, clients should be configured in <strong>station-bridge</strong> mode.<ul><li>disabled - disables the helper and sends multicast packets with multicast destination MAC addresses</li><li>dhcp - dhcp packet mac addresses are changed to unicast mac addresses prior to sending them out</li><li>full - all multicast packet mac address are changed to unicast mac addresses prior to sending them out</li><li>default - default choice that currently is set to <em>dhcp</em>. Value can be changed in future releases.</li></ul> |
| **name** (*string*; Default: ) | name of the interface |
| **noise-floor-threshold** (*default \| integer [-128..127]*; Default: **default**) | For advanced use only, as it can badly affect the performance of the interface. It is possible to manually set noise floor threshold value. By default, it is dynamically calculated. This property also affects received signal strength. This property is only effective on non-AC chips. |
| **nv2-cell-radius** (*integer [10..200]*; Default: **30**) | Setting affects the size of contention time slot that AP allocates for clients to initiate connection and also size of time slots used for estimating distance to client. When setting is too small, clients that are farther away may have trouble connecting and/or disconnect with "ranging timeout" error. Although during normal operation the effect of this setting should be negligible, in order to maintain maximum performance, it is advised to not increase this setting if not necessary, so AP is not reserving time that is actually never used, but instead allocates it for actual data transfer.<ul><li>on AP: distance to farthest client in km</li><li>on station: no effect</li></ul> |
| **nv2-noise-floor-offset** (*default \| integer [0..20]*; Default: **default**) |  |
| **nv2-preshared-key** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* |  |
| **nv2-qos** (*default \| frame-priority*; Default: **default**) | Sets the packet priority mechanism, firstly data from high priority queue is sent, then lower queue priority data until 0 queue priority is reached. When link is full with high priority queue data, lower priority data is not sent. Use it very carefully, setting works on AP<ul><li><strong>frame-priority</strong> - manual setting that can be tuned with Mangle rules.</li><li><strong>default</strong> - default setting where small packets receive priority for best latency</li></ul> |
| **nv2-queue-count** (*integer [2..8]*; Default: **2**) |  |
| **nv2-security** (*disabled \| enabled*; Default: **disabled**) |  |
| **on-fail-retry-time** (*time [100ms..1s]*; Default: **100ms**) | After third sending failure on the lowest data rate, wait for specified time interval before retrying. |
| **periodic-calibration** (*default \| disabled \| enabled*; Default: **default**) | Setting *default* enables periodic calibration if  [info](/docs/wireless/abgn/wireless-interface#info)  **default-periodic-calibration** property is *enabled*. Value of that property depends on the type of wireless card. This property is only effective for cards based on Atheros chipset. |
| **periodic-calibration-interval** (*integer [1..10000]*; Default: **60**) | This property is only effective for cards based on Atheros chipset. |
| **preamble-mode** (*both \| long \| short*; Default: **both**) | Short preamble mode is an option of 802.11b standard that reduces per-frame overhead.<ul><li>On AP:<ul><li><em>long</em> - Do not use short preamble.</li><li><em>short</em> - Announce short preamble capability. Do not accept connections from clients that do not have this capability.</li><li><em>both</em> - Announce short preamble capability.</li></ul></li><li>On station:<ul><li><em>long</em> - do not use short preamble.</li><li><em>short</em> - do not connect to AP if it does not support short preamble.</li><li><em>both</em> - Use short preamble if AP supports it.</li></ul></li></ul> |
| **prism-cardtype** (*100mW \| 200mW \| 30mW*; Default: ) | Specify type of the installed Prism wireless card. |
| **proprietary-extensions** (*post-2.9.25 \| pre-2.9.25*; Default: **post-2.9.25**) | RouterOS includes proprietary information in an information element of management frames. This parameter controls how this information is included.<ul><li><em>pre-2.9.25</em> - This is older method. It can interoperate with newer versions of RouterOS. This method is incompatible with some clients, for example, Centrino based ones.</li><li><em>post-2.9.25</em> - This uses standardized way of including vendor specific information, that is compatible with newer wireless clients.</li></ul> |
| **radio-name** (*string*; Default: **MAC address of an interface**) | Descriptive name of the device, that is shown in registration table entries on the remote devices. This is a proprietary extension. |
| **rate-selection** (*advanced \| legacy*; Default: **advanced**) | The default value is **advanced**; the **legacy** mode is inefficient and is kept only for backward compatibility. |
| **rate-set** (*configured \| default*; Default: **default**) | Two options are available:<ul><li><em>default</em> - default basic and supported rate sets are used. Values from <strong>basic-rates</strong> and <strong>supported-rates</strong> parameters have no effect.</li><li><em>configured</em> - use values from <strong>basic-rates</strong>, <strong>supported-rates</strong>, <strong>basic-mcs</strong>, <strong>mcs</strong>. <a href="/docs/wireless/abgn/wireless-interface#basic-and-mcs-rate-table">Basic and MCS rate table</a>.</li></ul> |
| **rx-chains** (*list of integer [0..3]*; Default: **0**) | Which antennas to use for receive. In current MikroTik routers, both RX and TX chain must be enabled, for the chain to be enabled. |
| scan-list <br/>(<em>Comma separated list of frequencies and frequency ranges &#124; default. The type also supports the range:step option</em>; Default: <strong>default</strong>) | The <em>default</em> value is all channels from selected band that are supported by card and allowed by the <strong>country</strong> and <strong>frequency-mode</strong> settings (this list can be seen in <a href="/docs/wireless/abgn/wireless-interface#info">info</a>. For default scan list in <em>5ghz</em> band channels are taken with 20MHz step, in <em>5ghz-turbo</em> band - with 40MHz step, for all other bands - with 5MHz step. If <strong>scan-list</strong> is specified manually, then all matching channels are taken. (Example: <strong>scan-list</strong>=<em>default,5200-5245,2412-2427</em> - This will use the default value of scan list for current band, and add to it supported frequencies from 5200-5245 or 2412-2427 range.) In WinBox or Webfig, enter each frequency or range of frequencies as a separate scan-list entry; a comma-separated list is not supported there. <br/>The scan-list also supports a step, where you can manually specify the scan step. Example: <strong>scan-list</strong>=<em>5500-5600:20</em> will generate such scan-list values <em>5500,5520,5540,5560,5580,5600</em> |
| **security-profile** (*string*; Default: **default**) | Name of profile from  [security profiles](/docs/wireless/abgn/wireless-interface#security-profiles) |
| **secondary-channel** (*integer*; Default: **""**) | Specifies secondary channel, required to enable 80+80MHz transmission. To disable 80+80MHz functionality, set secondary-channel to "" or unset the value via CLI/GUI. |
| **ssid** (*string (0..32 chars)*; Default: **value of [/system/identity](/docs/system-information-and-utilities/identity)**) | SSID (service set identifier) is a name that identifies wireless network. |
| **skip-dfs-channels** (*string \| 10min-cac \| all \| disabled*; Default: **disabled**) | These values are used to skip all DFS channels or specifically skip DFS CAC channels in range 5600-5650MHz which detection could go up to 10min. |
| **station-bridge-clone-mac** (*MAC*; Default: ) | This property has effect only in the <em>station-pseudobridge-clone</em> mode. Use this MAC address when connection to AP. If this value is <em>00:00:00:00:00:00</em>, station will initially use MAC address of the wireless interface. <br/>As soon as packet with MAC address of another device needs to be transmitted, station will reconnect to AP using that address. |
| **station-roaming** (*disabled \| enabled*; Default: **disabled**) | Station Roaming feature is available only for 802.11 wireless protocol and only for station modes.  [Station Roaming](/docs/wireless/abgn/wireless-interface#station-roaming) |
| **supported-rates-a/g** (*list of rates [12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps \| 6Mbps \| 9Mbps]*; Default: **6Mbps; 9Mbps; 12Mbps; 18Mbps; 24Mbps; 36Mbps; 48Mbps; 54Mbps**) | List of supported rates, used for all bands except *2ghz-b*. |
| **supported-rates-b** (*list of rates [11Mbps \| 1Mbps \| 2Mbps \| 5.5Mbps]*; Default: **1Mbps; 2Mbps; 5.5Mbps; 11Mbps**) | List of supported rates, used for *2ghz-b*, *2ghz-b/g* and *2ghz-b/g/n* bands. Two devices will communicate only using rates that are supported by both devices. This property has effect only when value of **rate-set** is *configured*. |
| **tdma-period-size** (*integer [1..10]*; Default: **2**) | Specifies TDMA period in milliseconds. It could help on the longer distance links, it could slightly increase bandwidth, while latency is increased too. |
| **tx-chains** (*list of integer [0..3]*; Default: **0**) | Which antennas to use for transmitting. In current MikroTik routers, both RX and TX chain must be enabled, for the chain to be enabled. |
| **tx-power** (*integer [-30..40]*; Default: ) | For 802.11ac wireless interface it's total power but for 802.11a/b/g/n it's power per chain. |
| **tx-power-mode** (*default, card-rates, all-rates-fixed, manual-table*; Default: **default**) | sets up tx-power mode for wireless card<ul><li>default - use values stored in the card</li><li>all-rates-fixed - use same transmit power for all data rates. Can damage the card if transmit power is set above rated value of the card for used rate.</li><li>manual-table - define transmit power for each rate separately. Can damage the card if transmit power is set above rated value of the card for used rate.</li><li>card-rates - use transmit power calculated for each rate based on value of <strong>tx-power</strong> parameter. Legacy mode only compatible with currently discontinued products.</li></ul> |
| **update-stats-interval** (; Default: ) | How often to request update of signals strength and ccq values from clients. Access to <a href="/docs/wireless/abgn/wireless-interface#registration-table">registration-table</a> also triggers update of these values. <br/>This is proprietary extension. |
| **vht-basic-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **MCS 0-7**) | <a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">Modulation and Coding Schemes</a> that every connecting client must support. Refer to 802.11ac for MCS specification. You can set MCS interval for each of Spatial Stream <br/><ul><li><em>none</em> - will not use selected Spatial Stream</li><li><em>MCS 0-7</em> - client must support MCS-0 to MCS-7</li><li><em>MCS 0-8</em> - client must support MCS-0 to MCS-8</li><li><em>MCS 0-9</em> - client must support MCS-0 to MCS-9</li></ul> |
| **vht-supported-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **MCS 0-9**) | <a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">Modulation and Coding Schemes</a> that this device advertises as supported. Refer to 802.11ac for MCS specification. You can set MCS interval for each of Spatial Stream <br/><ul><li><em>none</em> - will not use selected Spatial Stream</li><li><em>MCS 0-7</em> - devices will advertise as supported MCS-0 to MCS-7</li><li><em>MCS 0-8</em> - devices will advertise as supported MCS-0 to MCS-8</li><li><em>MCS 0-9</em> - devices will advertise as supported MCS-0 to MCS-9</li></ul> |
| **wds-cost-range** (*start [-end] integer[1..200000000]*; Default: **50-150**) | Bridge port cost of WDS links are automatically adjusted, depending on measured link throughput. Port cost is recalculated and adjusted every 5 seconds if it has changed by more than 10%, or if more than 20 seconds have passed since the last adjustment. Setting this property to <em>0</em> disables automatic cost adjustment. <br/>Automatic adjustment does not work for WDS links that are manually configured as a bridge port. |
| **wds-default-bridge** (*string \| none*; Default: **none**) | When WDS link is established and status of the wds interface becomes *running*, it will be added as a bridge port to the bridge interface specified by this property. When WDS link is lost, wds interface is removed from the bridge. If wds interface is already included in a bridge setup when WDS link becomes active, it will not be added to bridge specified by , and will (needs editing) |
| **wds-default-cost** (*integer [1..200000000]*; Default: **100**) | Initial bridge port cost of the WDS links. |
| **wds-ignore-ssid** (*yes \| no*; Default: **no**) | By default, WDS link between two APs can be created only when they work on the same frequency and have the same SSID value. If this property is set to *yes*, then SSID of the remote AP will not be checked. This property has no effect on connections from clients in *station-wds* mode. It also does not work if **wds-mode** is *static-mesh* or *dynamic-mesh*. |
| **wds-mode** (*disabled \| dynamic \| dynamic-mesh \| static \| static-mesh*; Default: **disabled**) | Controls how WDS links with other devices (APs and clients in <em>station-wds</em> mode) are established.<ul><li><em>disabled</em> does not allow WDS links.</li><li><em>static</em> only allows WDS links that are manually configured in WDS</li><li><em>dynamic</em> also allows WDS links with devices that are not configured in WDS, by creating required entries dynamically. Such dynamic WDS entries are removed automatically after the connection with the other AP is lost.</li></ul> -mesh modes use different (better) method for establishing link between AP, that is not compatible with APs in non-mesh mode. This method avoids one-sided WDS links that are created only by one of the two APs. Such links cannot pass any data.When AP or station is establishing WDS connection with another AP, it uses connect-list to check whether this connection is allowed. If station in station-wds mode is establishing connection with AP, AP uses access-list to check whether this connection is allowed.If mode is station-wds, then this property has no effect. |
| **wireless-protocol** (*802.11 \| any \| nstreme \| nv2 \| nv2-nstreme \| nv2-nstreme-802.11 \| unspecified*; Default: **any**) | Specifies protocol used on wireless interface;<ul><li><em>unspecified</em> - protocol mode used on previous RouterOS versions (v3.x, v4.x). Nstreme is enabled by old enable-nstreme setting, Nv2 configuration is not possible.</li><li><em>any</em> : on AP - regular 802.11 Access Point or Nstreme Access Point; on station - selects Access Point without specific sequence, it could be changed by connect-list rules.</li><li><em>nstreme</em> - enables Nstreme protocol (the same as old enable-nstreme setting).</li><li><em>nv2</em> - enables Nv2 protocol.</li><li><em>nv2 nstreme</em> : on AP - uses first wireless-protocol setting, always Nv2; on station - searches for Nv2 Access Point, then for Nstreme Access Point.</li><li><em>nv2 nstreme 802.11</em> - on AP - uses first wireless-protocol setting, always Nv2; on station - searches for Nv2 Access Point, then for Nstreme Access Point, then for regular 802.11 Access Point.</li></ul>⚠️ <strong>Warning:</strong> Nv2 doesn't have support for Virtual AP |
| **wmm-support** (*disabled \| enabled \| required*; Default: **disabled**) | Specifies whether to enable  [WMM](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority).  Only applies to bands B and G. Other bands will have it enabled regardless of this setting |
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

Access point uses the following RADIUS attributes from the Access-Accept server response:

- Class - If present, the value of this attribute is saved and included in Accounting-Request messages.
- Session-Timeout - Time, after which the client will be disconnected. Additionally, the access point will remember the authentication result, and if during this time the client reconnects, it will be authorized immediately, without repeating EAP authentication.
- Acct-Interim-Interval - Overrides the value of **interim-update**.

#### Statically configured WEP keys

Different algorithms require different lengths of keys:

- *40bit-wep* - 10 hexadecimal digits (40 bits). If the key is longer, only the first 40 bits are used.
- *104bit-wep* - 26 hexadecimal digits (104 bits). If the key is longer, only the first 104 bits are used.
- *tkip* - At least 64 hexadecimal digits (256 bits).
- *aes-ccm* - At least 32 hexadecimal digits (128 bits).

The key must contain an even number of hexadecimal digits.

#### WDS security configuration

WDS links can use all available security features. However, they require careful configuration of security parameters.

It is possible to use one security profile for all clients, and different security profiles for WDS links. The security profile for a WDS link is specified in [connect-list](/docs/wireless/abgn/wireless-interface#connect-list). The access point always checks the connect list before establishing a WDS link with another access point, and uses security settings from the matching connect list entry. The WDS link will work when each access point has a connect list entry that matches the other device, has **connect**=*yes* and specifies a compatible **security-profile**.

**WDS and WPA/WPA2:**

If an access point uses security profile with **mode**=*dynamic-keys*, then encryption will be used for all WDS links. Since WPA authentication and key exchange is not symmetrical, one of the access points will act as a client for the purpose of establishing a secure connection. This is similar to how *static-mesh* and *dynamic-mesh* WDS modes work. Some problems, like a single sided WDS link between two incorrectly configured access points that use non-*mesh* mode, are not possible if WPA encryption is enabled. However, non-*mesh* modes with WPA still have other issues (like constant reconnection attempts in case of configuration mismatch) that are solved by use of the *-mesh* WDS modes.

In general, WPA properties on both access points that establish a WPA protected WDS link have to match. These properties are **authentication-types**, **unicast-ciphers**, **group-ciphers**. For non-*mesh* WDS mode these properties need to have the same values on both devices. In *mesh* WDS mode each access point has to support the other one as a client.

Theoretically it is possible to use RADIUS MAC authentication and other RADIUS services with WDS links. However, only one access point will interact with the RADIUS server, the other access point will behave as a client.

Implementation of the *eap-tls* EAP method in RouterOS is particularly well suited for WDS link encryption. **tls-mode**=*no-certificates* requires no additional configuration, and provides very strong encryption.

**WDS and WEP:**

**mode**, **static-sta-private-key** and **static-sta-private-algo** parameters in the security profile assigned to the WDS link need to have the same values on both access points that establish a WDS link with WEP encryption.

#### Security profile and access point matching in the connect list

Client uses value of [connect-list](/docs/wireless/abgn/wireless-interface#connect-list) **security-profile** property to match only those access points that support necessary security.

- **mode**=*static-keys-required* and **mode**=*static-keys-optional* match only access points with the same **mode** in the interface **security-profile**.
- If **mode**=*dynamic-keys*, then the connect list entry matches if all of the **authentication-types**, **unicast-ciphers** and **group-ciphers** contain at least one value that is advertised by the access point.

## Virtual interfaces

### Virtual AP

It is possible to create virtual access points using the *add* command in the wireless menu. You must specify the *master-interface* which the virtual interface will belong to. If "master-interface" mode is "station", Virtual AP will work only when "master-interface" is active. The Virtual AP can have its own SSID and Security Profile.

The Virtual AP interface will only work if the master interface is in *ap-bridge*, *bridge*, *station* or wds-slave mode. It works only with 802.11 protocol, but Nv2 is not supported.

This feature is useful for separating access for different types of users. You can assign different bandwidth levels and passwords and instruct users to connect to the specific virtual network. It will appear to wireless clients as a different SSID or a different device. For example, when using QuickSet to configure a guest network, the VirtualAP feature is used in the background.

**To create a new virtual-ap:** `/interface> wireless add mode=ap-bridge master-interface=wlan1 ssid=guests security-profile=guests` (*such a security profile first needs to be created*)

:::note
You can create up to 127 virtual interfaces per physical interface. It is not recommended to create more than 30, since the performance will start to degrade.
:::

### Virtual clients

It is also possible to create virtual clients and have both an AP and a Client on the same physical interface. This allows you to make a repeater setup with only using one hardware card. The process of configuration is exactly the same as above, but use mode **station**:

**To create a new virtual-client:** `/interface> wireless add mode=station master-interface=wlan1 ssid=where-to-connect security-profile=your-profile` (*such a security profile first needs to be created*)

:::note
 Virtual interfaces will always use the Master interface wireless frequency. If the master interface has `auto` frequency enabled they will use the wireless frequency that the Master interface selected.
:::

## Sniffer

**Sub-menu:** `/interface/wireless/sniffer`

Wireless sniffer allows capturing frames including Radio header, 802.11 header and other wireless-related information.

| Property | Description |
| :-- | :-- |
| **channel-time** (; Default: **200ms**) | How long to sniff each channel. Used only if **multiple-channels=yes** |
| **file-limit** (*integer [10..4294967295]*; Default: **10**) | Allocated file size in bytes which will be used to store captured data. Applicable if **file-name** is specified. |
| **file-name** (*string*; Default: ) | Name of the file where to store captured data. |
| **memory-limit** (*integer [10..4294967295]*; Default: **10**) | Allocated memory buffer in kilobytes used to store captured data. |
| **multiple-channels** (*yes \| no*; Default: **no**) | Whether to sniff multiple channels or a single channel. **No** means that all channel settings will be taken from **/interface/wireless**. **Yes** means that all channel settings will be taken from **scan-list** under **/interface/wireless**. |
| **only-headers** (*yes \| no*; Default: **no**) | If set to yes, then the sniffer will capture only information stored in frame headers. |
| **receive-errors** (*yes \| no*; Default: **no**) | Whether to process packets which have been received with errors as judged by their FCS. |
| **streaming-enabled** (*yes \| no*; Default: **no**) | Whether to stream captured data to the specified streaming server |
| **streaming-max-rate** (*integer [0..4294967295]*; Default: **0**) | Maximum packets per second allowed. **0** equals unlimited |
| **streaming-server** (*IPv4*; Default: **0.0.0.0**) | IP address of the streaming server. |

:::note
Use the `/interface/wireless/info/scan-list` command to verify the `scan-list` defined under `/interface/wireless/channels` when `multiple-channels=yes`.
:::

### Packets

**Sub-menu:** `/interface/wireless/sniffer/packet`

Sub-menu shows captured packets.

## Scan

Scan command allows you to see available APs in the frequency range defined in the scan-list. Using the scan command, the interface operation is disabled (wireless link is disconnected during the scan operation). Background scan is also supported and can be used during wireless interface operation without disconnecting the wireless link. Background scan is supported only using the 802.11 wireless protocol.

The scan tool will continue scanning for APs until the user stops the scan process. It is possible to use the `rounds` setting for the scan tool to do a scan through the scan-list entries specific times. It is useful when running the scan tool using scripts. Example of a scan command for one round:

```
/interface/wireless/scan wlan1 rounds=1
```

The `save-file` option allows doing scripted/scheduled scans and save the results in a file for future analysis. Also this feature together with the rounds setting allows getting scan results from the remote wireless clients - executing that command will start the scan tool which disconnects the wireless link, does the scan through the scan-list frequencies and saves the results to file, exits the scan and connects the wireless link back. Example:

```
/interface/wireless/scan wlan1 rounds=1 save-file=scan1
```

To use the background wireless scan, the `background=yes` setting should be provided. Example:

```
/interface/wireless/scan wlan1 background=yes
```

The background scan feature is working in such conditions:

- Wireless interface should be enabled.
- For a wireless interface in AP mode - when it is operating in 802.11 protocol mode and is on a fixed channel (that is - channel selection and initial radar checking is over).
- For a wireless interface in Station mode - when it is connected to an 802.11 protocol AP.

Scan command is also supported on the Virtual wireless interfaces with such limitations:

- It is possible when a virtual interface and its master are fixed on a channel (master AP is running or master station is connected to an AP).
- Scan is only performed on the channel the master interface is on.
- It does not matter if background=yes|no - on a virtual interface scan does not disconnect clients/AP, so it is always "background".

## Snooper

This tool monitors surrounding frequency usage, and displays which devices occupy each frequency. It's available both in console and in WinBox.  Snooper will use frequencies from scan-list.

**Sub-menu:** `/interface/wireless/snooper`

![](/img/4f1988b92537fbed.webp)

![](/img/fd8ec072bb88c200.webp)

### Settings

![](/img/e9bdf175bc8c36cd.webp)

## Spectral scan

- See the separate document [Spectral scan](/docs/wireless/abgn/spectral-scan).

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

The Wireless interface supports both WPS Server and WPS Client.

### WPS Server

WPS Server allows connecting wireless clients that support WPS to an AP protected with the Pre-Shared Key without specifying that key in the clients' configuration.

WPS Server can be enabled by changing the WPS Mode setting for the wireless interface. Example:

```
 /interface/wireless/set wlan1 wps-mode=push-button
```

Wps-mode has 3 options

- disabled
- push-button - WPS is activated by pushing a physical button on the board (few boards have such a button marked on the board case/label)
- push-button-virtual-only - WPS is activated by pushing the "WPS Accept" button from the RouterOS wireless interface menu

By pushing the WPS physical/virtual button the AP enables the WPS functionality. If within 2 minutes the WPS process isn't initiated, the WPS Accept Function is stopped.

WPS Server is enabled by default on a few boards that have a physical WPS button marked. For example, hap lite, hap, hap ac lite, hap ac, map lite.

WPS Server is active only when the wireless AP interface has Pre-Shared Key Authentication (PSK) enabled. It is possible to configure this mode for the Virtual AP interfaces as well.

### WPS Client

The WPS Client function allows the wireless client to get the Pre-Shared Key configuration of the AP that has WPS Server enabled. WPS Client can be enabled by such a command:

```
 /interface/wireless/wps-client/wlan1
```

WPS Client command outputs all the information about the WPS Enabled AP on the screen. Example:

```
[admin@MikroTik] /interface/wireless> wps-client wlan1
          status: disconnected, success
            ssid: MikroTik
     mac-address: E4:8D:8C:D6:E0:AC
      passphrase: presharedkey
  authentication: wpa2-psk
      encryption: aes-ccm
```

It is possible to specify additional settings for the WPS-Client command:

- create-profile - creates a wireless security profile with the specified name, configures it with security details received from the WPS AP, specifies the wireless interface to use the newly created security profile.
- ssid - gets WPS information only from an AP with the specified SSID.
- mac-address - gets WPS information only from an AP with the specified mac-address.

## Repeater

A wireless repeater will allow receiving the signal from the AP and repeat the signal using the same physical interface locally for connecting other clients. This will allow extending the wireless service for the wireless clients. The wireless repeater function will configure the wireless interface to connect to the AP with the station-bridge or station-pseudobridge option, create a virtual AP interface, create a bridge interface and add both (the main and the virtual) interfaces to the bridge ports.

If your AP **supports button-enabled WPS** mode, you can use the automatic setup command:

```
/interface/wireless/setup-repeater wlan1
```

The setup-repeater does the following steps:

- Searches for WPS AP with button pushed.
- Acquires SSID, key, channel from AP.
- Resets main master interface config (same as reset-configuration).
- Removes all bridge ports that were added for virtual interfaces added to this master (so there are no dangling invalid bridge ports later).
- Removes all virtual interfaces added to this master.
- Creates security profile with name "`<interfacename>-<ssid>-repeater`", if such a security profile already exists, does not create a new one, just updates settings.
- Configures master interface, interface mode is selected like this: if AP supports bridge mode, use station-bridge, else if AP supports WDS, use station-wds, else use station-pseudobridge.
- Creates virtual AP interface with the same SSID and security profile as master.
- If master interface is not in some bridge, creates new bridge interface and adds master interface to it.
- Adds virtual AP interface to the same bridge master interface is in.

If your AP **does not support WPS**, it is possible to specify the settings manually, using these parameters:

- **address** - MAC address of the AP to set up a repeater for (optional)
- **ssid** - SSID of the AP to set up a repeater for (optional)
- **passphrase** - key to use for the AP - if this IS specified, command will just scan for the AP and create a security profile based on info in the beacon and with this passphrase. If this IS NOT specified, command will do WPS to find out the passphrase.

## Roaming

### Station Roaming

Station Roaming feature is available only for the 802.11 wireless protocol and only for station modes. When a RouterOS wireless client is connected to the AP using the 802.11 wireless protocol it will periodically perform the background scan with specific time intervals. When the background scan finds an AP with better signal it will try to roam to that AP. The time intervals between the background scans will become shorter when the wireless signal becomes worse and the background scan interval will become longer when the wireless client signal gets better.

## VLAN tagging

**Sub-menu:** `/interface/wireless`

With VLAN tagging it is possible to separate Virtual AP traffic on the Ethernet side of "locally forwarding" AP (the one on which wireless interfaces are bridged with Ethernet). This is necessary to separate e.g. "management" and "guest" network traffic on the Ethernet side of APs.

VLAN is assigned to a wireless interface and as a result all data coming from wireless gets tagged with this tag and only data with this tag will be sent out over wireless. This works for all wireless protocols except that on Nv2 there's no Virtual AP support.

You can configure your RADIUS authentication server to assign users or groups of users to a specific VLAN when they authenticate to the network. To use this option you will need to use [RADIUS attributes](/docs/authentication-authorization-accounting/radius).

| Property | Description |
| :-- | :-- |
| **vlan-mode** (*no-tag \| use-service-tag \| use-tag*; Default: **no-tag**) | Three VLAN modes are available:<ul><li><em>no-tag</em> - AP doesn't use VLAN tagging</li><li><em>use-service-tag</em> - VLAN ID uses 802.1ad tag type</li><li><em>use-tag</em> - VLAN ID uses 802.1q tag type</li></ul> |
| **vlan-id** (*integer [1..4095]*; Default: **1**) | VLAN identification number |

### VLAN tag override

Per-interface VLAN tag can be overridden on a per-client basis by means of access-list and RADIUS attributes (for both - regular wireless and wireless controller).

This way traffic can be separated between wireless clients even on the same interface, but must be used with care - only "interface VLAN" broadcast/multicast traffic will be sent out. If working broadcast/multicast is necessary for other (overridden) VLANs as well, multicast-helper can be used for now (this changes every multicast packet to unicast and then it is only sent to clients with matching VLAN ids).

## WinBox

[WinBox](/docs/management-tools/winbox) is a small utility that allows the administration of MikroTik RouterOS using a fast and simple GUI.

:::note
 Current Tx Power shows the transmit power used at a specific data rate. It is not supported for Atheros 802.11ac chips (e.g. QCA98xx).
:::

## Interworking Realms setting

For more information about interworking profiles, see [Interworking Profiles](/docs/wireless/abgn/interworking-profiles).

**realms-raw** - a list of strings with hex values. Each string specifies the contents of "NAI Realm Tuple", excluding the "NAI Realm Data Field Length" field.

Each hex encoded string must consist of the following fields:

```
- NAI Realm Encoding (1 byte)
- NAI Realm Length (1 byte)
- NAI Realm (variable)
- EAP Method Count (1 byte)
- EAP Method Tuples (variable)
```

For example, the value "00045465737401020d00" decodes as:

```
- NAI Realm Encoding: 0 (rfc4282)
- NAI Realm Length: 4
- NAI Realm: Test
- EAP Method Count: 1
- EAP Method Length: 2
- EAP Method Tuple: TLS, no EAP method parameters
```

Setting "realms-raw=00045465737401020d00" produces the same advertisement contents as setting "realms=Test:eap-tls".

Refer to 802.11-2016, section 9.4.5.10 for full NAI Realm encoding.

## Migration notes

The following terminology and packaging changed in older RouterOS releases. This is kept only as a reference for anyone migrating a very old configuration — on current RouterOS none of it requires any action.

- **Superchannel / `frequency-mode`.** The `superchannel` frequency mode was previously called *Custom Frequency Upgrade* and required a special license key. It has been available on all installations without a key since RouterOS v4.3.
- **Wireless driver packages.** RouterOS v6 split wireless features across separate `wireless-rep`, `wireless-cm2`, and `wireless-fp` packages. RouterOS v7 consolidates these into a single `wireless` package, so features that once required one of those packages — virtual clients, background scan, WPS client, RADIUS VLAN assignment, and the `scan-list` step option — are part of the standard `wireless` package.
