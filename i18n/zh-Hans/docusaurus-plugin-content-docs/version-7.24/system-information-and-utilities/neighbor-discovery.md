---
title: "Neighbor discovery"
description: 'Neighbor discovery protocols enable detection of devices using MNDP, CDP, or LLDP in Layer2 domains, displaying connected neighbors'' IP/MAC addresses and interfaces. Configuration options include protocol selection, discovery interval adjustments, and LLDP TLVs for QoS and VLAN sharing.'
tags:
  - 'neighbor-discovery'
  - 'lldp'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/neighbor-discovery
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:36:41.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

邻居发现协议支持在二层广播域中发现与 MNDP（MikroTik Neighbor Discovery Protocol）、CDP（Cisco Discovery Protocol）或 LLDP（Link Layer Discovery Protocol）兼容的设备。这些协议可用于绘制网络拓扑。

## 邻居列表 {#neighbor-list}

邻居列表显示二层广播域中所有已发现的邻居，包括邻居所连接的接口、其 IP/MAC 地址及其他相关参数。该列表为只读。邻居列表示例如下：

```ros
[admin@MikroTik] /ip/neighbor/print 
 # INTERFACE ADDRESS         MAC-ADDRESS       IDENTITY   VERSION    BOARD      
 0 ether13   192.168.33.2    00:0C:42:00:38:9F MikroTik   5.99       RB1100AHx2
 1 ether11   1.1.1.4         00:0C:42:40:94:25 test-host  5.8        RB1000   
 2 Local     10.0.11.203     00:02:B9:3E:AD:E0 c2611-r1   Cisco I...                    
 3 Local     10.0.11.47      00:0C:42:84:25:BA 11.47-750  5.7        RB750  
 4 Local     10.0.11.254     00:0C:42:70:04:83 tsys-sw1   5.8        RB750G    
 5 Local     10.0.11.202     00:17:5A:90:66:08 c7200      Cisco I...
```

**子菜单：** `/ip/neighbor`

| 属性 | 描述 |
| :-- | :-- |
| **address** (*IP*) | 已发现设备上配置的最高 IP 地址 |
| **address6** (*IPv6*) | 已发现设备上配置的 IPv6 地址 |
| **add-dns-entries** (*yes \| no*) | 指定是否为此特定邻居创建动态 DNS 条目，并将 identity 用作域名 |
| **add-dns-entries-suffix** (*string*) | 为每个邻居创建的动态 DNS 条目添加的后缀。 |
| **age** (*time*) | 距上一个发现数据包的时间间隔 |
| **discovered-by** (*cdp\|lldp\|mndp*) | 显示发现该邻居所依据的协议列表。该属性自 RouterOS 7.7 版本起可用。 |
| **board** (*string*) | RouterBoard 型号。仅对已安装 RouterOS 的设备显示 |
| **identity** (*string*) | 已配置的系统 identity |
| **interface** (*string*) | 已发现设备所连接的接口名称 |
| **interface-name** (*string*) | 邻居设备上连接到 L2 广播域的接口名称。适用于 CDP。 |
| **ipv6** (*yes \| no*) | 显示设备是否已启用 IPv6。 |
| **mac-address** (*MAC*) | 远程设备的 MAC 地址。可用于通过 mac-telnet 连接。 |
| **platform** (*string*) | 平台名称。例如 “MikroTik”、“cisco” 等。 |
| **software-id** (*string*) | 远程设备上的 RouterOS 软件 ID。仅适用于已安装 RouterOS 的设备。 |
| **system-caps** (*string*) | 链路层发现协议（LLDP）报告的系统能力。 |
| **system-caps-enabled** (*string*) | 链路层发现协议（LLDP）报告的已启用系统能力。 |
| **unpack** (*none\|simple\|uncompressed-headers\|uncompressed-all*) | 显示发现数据包的压缩类型。 |
| **uptime** (*time*) | 远程设备的运行时间。仅对已安装 RouterOS 的设备显示。 |
| **version** (*string*) | 远程设备上已安装软件的版本号 |
| **running** (string array) | 报告邻居设备上运行的“功能”列表。目前仅列出“CAPsMAN”功能。 |

:::warning
每个接口的邻居条目数量限制为（总 RAM 的兆字节数）\*16，以避免内存耗尽。
:::

### LLDP 邻居 {#lldp-neighbors}

通过 LLDP 发现的邻居显示在 `/ip/neighbor/lldp` 下的单独只读菜单中。该菜单显示从邻居设备接收的详细 LLDP 类型-长度-值（TLV）。

与汇总所有发现协议（MNDP、CDP 和 LLDP）邻居的通用 `/ip/neighbor` 菜单不同，`/ip/neighbor/lldp` 仅显示通过 LLDP 发现的条目。

示例输出：

```ros
[admin@Switch] > /ip/neighbor/lldp/print
Columns: INTERFACE, ADDRESS4, ADDRESS6, MAC-ADDRESS, LLDP-CHASSIS-ID, LLDP-PORT-ID, LLDP-PORT-DESCRIPTION, LLDP-SYSTEM-NAME, LLDP-SYSTEM-DESCRIPTION
#  INTERFACE  ADDRESS4        ADDRESS6                   MAC-ADDRESS        LLDP-CHASSIS-ID    LLDP-PORT-ID  LLDP-PORT-DESCRIPTION  LLDP-SYSTEM-NAME  LLDP-SYSTEM-DESCRIPTION                                                     
0  ether2     192.168.88.128  fe80::f61e:57ff:fe13:d794  F4:1E:57:13:D7:94  F4:1E:57:13:D7:94  ether1        ether1                 Tested_CRS812     MikroTik RouterOS 7.24rc1 (testing) 2026-07-01 13:53:30 CRS812-8DS-2DQ-2DDQ 
   bridge1                                                                                                                                                                                                                        
1  ether3     192.168.88.127  fe80::f61e:57ff:fe47:9255  F4:1E:57:47:92:55  F4:1E:57:47:92:55  ether1        ether1                 Tested_CRS520     MikroTik RouterOS 7.24rc1 (testing) 2026-07-01 13:53:30 CRS520-4XS-16XQ     
   bridge1                                                                                                                                                                                                                        
2  ether4     192.168.88.9    fe80::1afd:74ff:fe81:9a    18:FD:74:81:00:9A  18:FD:74:81:00:86  ether1        ether1                 Tester6           MikroTik RouterOS 7.24rc1 (testing) 2026-07-01 13:53:30 CCR2216-1G-12XS-2XQ 
   bridge1                                                                                                                                                                                                                        
3  ether5     192.168.88.132  fe80::d601:c3ff:fe43:c035  D4:01:C3:43:C0:35  D4:01:C3:43:C0:35  ether1        ether1                 Tested_L009       MikroTik RouterOS 7.24rc1 (testing) 2026-07-01 13:53:30 L009UiGS            
   bridge1                                                                                                                                                                                                                        
4  ether8     192.168.88.129  fe80::f61e:57ff:fec2:8a3d  F4:1E:57:C2:8A:3D  F4:1E:57:C2:8A:2B  ether17       ether17                Tested_CRS418     MikroTik RouterOS 7.24rc1 (testing) 2026-07-01 13:53:30 CRS418-8P-8G-2S+    
   bridge1   
```

:::note
`lldpRemTable` SNMP 表仅报告通过 LLDP 发现的邻居。仅由 CDP 或 MNDP 发现的条目不会包含在 SNMP LLDP-MIB 中。
:::

## 发现配置 {#discovery-configuration}

It is possible to change whether an interface participates in neighbor discovery or not using an Interface list. If the interface is included in the discovery interface list, it will send out basic information about the system and process received discovery packets broadcasted in the Layer2 network. Removing an interface from the interface list will disable both the discovery of neighbors on this interface and the possibility of discovering this device itself on that interface.

**Sub-menu:** `/ip/neighbor/discovery-settings`

| Property | Description |
| :-- | :-- |
| **discover-interface-list** (*string*; Default: **static**) | Interface list whose members the discovery protocol will run on. |
| **discover-interval** (*time: 5s..9h6m8s*; Default: **30s**) | Adjusts the frequency at which neighbor discovery packets are transmitted. It also adjusts the Time-to-Live (TTL) TLV value for CDP and LLDP packets using the formula: (`discover-interval` \* 4) + 1. The setting is available since RouterOS version 7.16. |
| **lldp-dcbx** (*yes \| no*; Default: **no**) | Whether to send Data Center Bridging Capabilities Exchange Protocol (DCBX) TLVs, which allows to communicate switch <a href="/docs/bridging-and-switching/quality-of-service">QoS settings</a> and capabilities with other neighboring devices using LLDP. Only applies to MikroTik devices with a Marvell Prestera switch (e.g. CRS3xx). <br/> Enabled DCBX includes the following TLVs: <br/><ol><li><strong>ETS (Enhanced Transmission Selection) Configuration TLV</strong>. This TLV is used to share the switch's ETS configuration. It includes:<ol><li>The willingness bit, which indicates whether the device is willing to accept QoS configuration from neighboring devices. In RouterOS, the willing bit is set to disabled, meaning the switch will not accept remote configurations and instead uses its own settings.</li><li>The priority assignment table, which maps priorities to specific traffic-class.</li><li>The bandwidth allocation table, where RouterOS calculates the percentage of bandwidth allocated to each queue based on the <span className="ros-background-accent-green-bolder"><code>weight</code></span> property. This applies to queues using the <span className="ros-background-accent-green-bolder"><code>high-priority-group</code></span> in the <code><code>/interface/ethernet/switch/qos/tx-manager/queue</code></code> settings.</li><li>The Transmission Selection Algorithm (TSA) table, where <span className="ros-background-accent-green-bolder"><code>high-priority-group</code></span> queues are assigned to ETS, <span className="ros-background-accent-green-bolder"><code>strict-priority</code></span> queues to Strict Priority, and <span className="ros-background-accent-green-bolder"><code>low-priority-group</code></span> or non-hardware offloaded queues to the Vendor Specific Algorithm.</li></ol></li><li><strong>ETS Recommendation TLV</strong>. This provides a recommendation on how neighboring devices should configure ETS. RouterOS uses the same data as in the ETS Configuration TLV to give its recommendation.</li><li><strong>Priority-based Flow Control Configuration TLV</strong>. This TLV is used to share PFC configuration. Similar to the ETS TLV, the willingness bit is set to disabled, meaning the switch does not accept remote PFC configurations. PFC is enabled for specific priorities based on settings configured under <code><code>/interface/ethernet/switch/qos/priority-flow-control</code></code>, and <code><code>/interface/ethernet/switch/qos/port</code></code>.</li><li><strong>Application Priority TLV</strong>. This TLV is used to communicate how different applications are prioritized in the network.</li><li><strong>Application VLAN TLV</strong>. This TLV is used to share VLAN configurations for applications. RouterOS currently does not support sending values in this TLV and will send an empty VLAN table instead.</li></ol> |
| **lldp-mac-phy-config**(*yes \| no*; Default: **no**) | Whether to send MAC/PHY Configuration/Status TLV in LLDP, which indicates the interface capabilities, current setting of the duplex status, bit rate, and auto-negotiation. Only applies to Ethernet interfaces. While the TLV is optional in LLDP, it is mandatory when sending LLDP-MED, meaning this TLV will be included when necessary even though the property is configured as disabled. |
| **lldp-max-frame-size** (*yes \| no*; Default: **no**) | Whether to send Maximum Frame Size TLV in LLDP, which indicates the maximum frame size capability of the interface in bytes (`l2mtu` + 18). Only applies to Ethernet interfaces. |
| **lldp-med** (*yes \| no*; Default: **yes**) | Specifies whether to advertise the LLDP-MED Media Capabilities TLV. This option must be enabled when `lldp-med-net-policy-vlan` is used. The setting is available since RouterOS version 7.23. |
| **lldp-poe-power** (*yes \| no*; Default: **yes**) | Two specific TLVs facilitate Power over Ethernet (PoE) management between Power Sourcing Equipment (PSE) and Powered Devices (PD): <br/><ul><li>IEEE 802.3 Organizationally Specific <strong>Power Via MDI</strong> TLV</li><li>TIA-1057 (LLDP-MED) Organizationally Specific <strong>Extended Power via MDI</strong> TLV</li></ul> The <code>lldp-poe-power</code> attribute determines whether to transmit the IEEE 802.3 Organizationally Specific Power Via MDI TLV in LLDP messages. <br/> The transmission of LLDP-MED Organizationally Specific Extended Power via MDI TLV is not configurable. It is automatically included in outgoing LLDP-MED packets when the remote device has transmitted the LLDP-MED capability of receiving power. <br/> These TLVs are relevant only for Ethernet interfaces that support <a href="/docs/hardware/poe-out">PoE-Out</a>. The setting is available since RouterOS version 7.15, and it replaces PoE-out port <code>poe-lldp-enabled</code> setting. |
| **lldp-med-net-policy-vlan** (*integer 0..4094*; Default: **disabled**) | Advertised VLAN ID for LLDP-MED Network Policy TLV. This allows assigning a VLAN ID for LLDP-MED capable devices, such as VoIP phones. The TLV will only be added to interfaces where LLDP-MED capable devices are discovered and <code>lldp-med</code> is enabled. Other TLV values are predefined and cannot be changed: <br/><ul><li>Application Type - Voice</li><li>VLAN Type - Tagged</li><li>L2 Priority - 0</li><li>DSCP Priority - 0</li></ul> When used together with the bridge interface, the (R/M)STP protocol should be enabled with the <code>protocol-mode</code> setting. <br/> Additionally, other neighbor discovery protocols (e.g. CDP) should be excluded using the <code>protocol</code> setting to avoid LLDP-MED misconfiguration. |
| **lldp-vlan-info** (*yes \| no;* Default: **no**) | Whether to send IEEE 802.1 Organizationally Specific TLVs in LLDP related to VLANs. <br/> When this setting is enabled, three TLVs are advertised: <br/><ul><li>Port VLAN ID. This applies to the bridge port's <span className="ros-background-accent-green-bolder"><code>pvid</code></span> property.</li><li>Port And Protocol VLAN ID. This TLV is not used and always indicates "not supported" and "not enabled".</li><li>VLAN Name. This includes up to 10 active VLANs from the "<code><code>/interface/bridge/vlan</code></code>" table.</li></ul> These TLVs are relevant to interfaces that are added to a <a href="/docs/bridging-and-switching#bridge-vlan-filtering">vlan-filtering</a> bridge, and the setting is available since RouterOS version 7.16. |
| **mode** (*rx-only \| tx-only \| tx-and-rx*; Default: **tx-and-rx**) | Selects the neighbor discovery packet sending and receiving mode. The setting is available since RouterOS version 7.7. |
| **protocol** (*cdp \| lldp \| mndp*; Default: **cdp,lldp,mndp**) | List of used discovery protocols. |

Since RouterOS v6.44, neighbor discovery works on individual slave interfaces. Whenever a master interface (e.g. bonding or bridge) is included in the discovery interface list, all its slave interfaces will automatically participate in neighbor discovery. It is possible to allow neighbor discovery only on some slave interfaces. To do that, include the particular slave interface in the list and make sure that the master interface is not included.

```ros
/interface/bonding
add name=bond1 slaves=ether5,ether6
/interface/list
add name=only-ether5
/interface/list/member
add interface=ether5 list=only-ether5
/ip/neighbor/discovery-settings
set discover-interface-list=only-ether5
```

Now the neighbor list shows a master interface and an actual slave interface on which a discovery message was received.

```ros
[admin@R2] > ip neighbor print
 # INTERFACE ADDRESS                                           MAC-ADDRESS       IDENTITY   VERSION    BOARD         
 0 ether5    192.168.88.1                                      CC:2D:E0:11:22:33 R1         6.45.4 ... CCR1036-8G-2S+
   bond1    
```

## LLDP

Depending on RouterOS configuration, different type-length-values (TLVs) can be sent in the LLDP message. This includes:

- Chassis ID (MAC address).
- Port ID (interface name).
- Time To Live.
- System Name (system identity).
- System Description (platform - MikroTik, software version - RouterOS version,  hardware name - RouterBoard name).
- Management Address (all IP addresses configured on the port).
- System Capabilities (enabled system capabilities, e.g. bridge or router).
- Port Description (combined interface name like "bridge/ether1" if the sending interface is part of bridge or bond, or interface name the same as Port ID).
- IEEE 802.1 Port VLAN ID.
- IEEE 802.1 Port And Protocol VLAN ID.
- IEEE 802.1 VLAN Name.
- IEEE 802.3 MAC/PHY Configuration/Status.
- IEEE 802.3 Power Via MDI.
- IEEE 802.3 Maximum Frame Size.
- LLDP-MED Media Capabilities (list of MED capabilities).
- LLDP-MED Network Policy (assigned VLAN ID for voice traffic).
- LLDP-MED Extended Power via MDI.
- Port Extension (Port Extender and Controller Bridge advertisement).
- End of LLDPDU.
