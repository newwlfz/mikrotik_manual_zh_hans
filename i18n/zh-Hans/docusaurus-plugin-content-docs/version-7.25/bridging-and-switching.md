---
title: "Bridging and Switching"
tags:
  - 'bridging'
  - 'stp'
  - 'arp'
source: https://manual.mikrotik.com/docs/7.25/bridging-and-switching
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T02:27:47.223Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

---

![Bridge diagram](/img/341670d0f71b9c56.webp)

类以太网网络（Ethernet、Ethernet over IP、IEEE 802.11（ap-bridge 或 bridge 模式）、WDS、VLAN）可以使用 MAC 网桥连接在一起。网桥功能允许将连接到不同 LAN 的主机互连（使用 EoIP 时，如果地理上分散的网络之间存在任何类型的 IP 网络互连，也可以对这些网络进行桥接），如同它们连接在同一个 LAN 上。由于网桥是透明的，因此不会出现在 traceroute 列表中；如果这些 LAN 已桥接，任何工具都无法区分位于一个 LAN 中的主机与位于另一个 LAN 中的主机。但是，取决于 LAN 的互连方式，主机之间的延迟和数据速率可能会有所不同。

在复杂拓扑中，可能会出现网络环路（有意或无意）。如果不进行任何特殊处理，环路将阻止网络正常运行，因为它们会导致雪崩式数据包倍增。每个网桥都会运行一种算法，用于计算如何防止环路。(R/M)STP 允许网桥相互通信，从而协商出无环拓扑。所有其他原本会形成环路的备用连接都处于待命状态，这样一旦主连接发生故障，另一条连接就可以接替它。该算法定期交换配置消息（BPDUs - Bridge Protocol Data Unit），从而使所有网桥都获得有关网络拓扑变化的最新信息。(R/M)STP 会选择根网桥，根网桥负责网络重新配置，例如在其他网桥上阻塞和打开端口。根网桥是网桥 ID 最低的网桥。

## 网桥接口设置 {#bridge-interface-setup}

---

要将多个网络组合成一个网桥，应创建一个网桥接口。然后，将所有所需接口设置为其端口。默认情况下，网桥 MAC 地址将根据网桥端口配置自动选择。为避免不必要的 MAC 地址变更，建议禁用 `auto-mac`，并使用 `admin-mac` 手动指定 MAC 地址。

**子菜单：** `/interface/bridge`

| 属性 | 说明 |
| :-- | :-- |
| **add-dhcp-option82** (*yes* \| *no*; 默认值：**no**) | <strong>重要：</strong>自 <strong>RouterOS 版本 7.23</strong> 起，已移除该设置。现可使用预定义变量（如 BRIDGEMAC、HOSTNAME、INTERFACE、VID）配置自定义 Remote ID 和 Circuit ID 值。详见下文 <code>dhcp-agent-circuit-id</code> 和 <code>dhcp-agent-remote-id</code> 属性。如果早期版本（7.22 或更早版本）已启用该设置，升级时将自动把配置更新为新格式。<br/>是否将 DHCP Option 82 信息（Agent Remote ID 和 Agent Circuit ID）添加到 DHCP 数据包中。可与支持 Option 82 的 DHCP Server 一起使用，用于分配 IP 地址和实施策略。仅当 <code>dhcp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。<br/>在 RouterOS 7.22 或更早版本中，这些值为预定义值且不可修改：<br/><ul><li>对于 Agent Remote ID，RouterOS 使用网桥接口的 MAC 地址，格式为 “xx:xx:xx:xx:xx:xx”（小写、冒号分隔）。</li><li>对于 Agent Circuit ID，RouterOS 使用接口名称和 VLAN ID，以冒号分隔（interface:vlan-id），即 DHCP Client 连接的接口。仅当网桥启用 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时，才包含 VLAN ID。</li></ul>示例（<code>vlan-filtering=yes</code>）：<br/>Agent Remote ID - cc:2d:e0:01:6a:43 Agent Circuit ID - ether2:10 <br/> |
| **admin-mac** (*MAC address*; 默认值：**none**) | 网桥的静态 MAC 地址。仅当 `auto-mac` 设置为 `no` 时，该属性才生效。 |
| **ageing-time** (*time*; 默认值：**00:05:00**) | 主机信息在网桥数据库中保留的时间。 |
| **arp** (*disabled* \| *enabled* \| *local-proxy-arp \| proxy-arp \| reply-only*; 默认值：**enabled**) | 地址解析协议设置<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 接口不使用 ARP</li><li><span className="ros-icon-success"><code>enabled</code></span> - 接口使用 ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span> - 路由器在该接口执行代理 ARP，并向同一接口发送应答</li><li><span className="ros-icon-success"><code>proxy-arp</code></span> - 路由器在该接口执行代理 ARP，并向其他接口发送应答</li><li><span className="ros-icon-success"><code>reply-only</code></span> - 接口仅响应与 IP/ARP 表中静态条目匹配的 IP 地址/MAC 地址组合发出的请求。IP/ARP 表中不会自动存储动态条目。因此，为保证通信成功，必须已有有效的静态条目。</li></ul> |
| **arp-inspection** (*yes \| no*; 默认值：**no**) | 启用或禁用 ARP 检查。启用时，在非信任端口上收到的 ARP 数据包将根据 DHCP snooping 绑定数据库进行验证。发送方 MAC–IP 配对与绑定条目不匹配的数据包将被丢弃。在信任端口上，所有 ARP 数据包将不经验证直接转发。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **arp-timeout** (*auto \| integer*; 默认值：**auto**) | 收到 IP 地址的数据包停止后，ARP 记录在 ARP 表中保留的时间。值 `auto` 等于 `/ip/settings` 中 `arp-timeout` 的值，默认值为 30s。 |
| **auto-mac** (*yes \| no*; 默认值：**yes**) | 配置 <code>auto-mac=yes</code> 时，网桥将按以下优先级顺序自动为网桥接口选择 MAC 地址：<br/><ol><li>从网桥中某个以太网接口获取；</li><li>从网桥中的非以太网接口获取（例如 WiFi 或隧道接口）；</li><li>如果以上均不可用，则使用随机生成的地址。</li></ol>如果配置发生变化，例如将新端口添加到网桥，仅当出现优先级更高的地址来源时，才会更新网桥的 MAC 地址。例如，如果网桥最初使用随机生成的 MAC 地址，随后添加了以太网接口，则 MAC 地址将按最高可用优先级（本例中为以太网接口）更新。如果当前 MAC 地址关联的端口移至其他网桥，网桥也会更新 MAC 地址。<br/>当前 MAC 地址及其优先级等级将被保存，重启后复用。<br/>配置 <code>auto-mac=no</code> 时，可使用 <code>admin-mac</code> 属性手动设置静态 MAC 地址。 |
| **comment** (*string*; 默认值：) | 接口的简短说明。 |
| **dhcp-agent-circuit-id** (*string*; 默认值：**!dhcp-agent-circuit-id**) | 指定通过网桥的 DHCP 报文的 Option 82 中 <strong>Circuit ID</strong> 子选项值。字符串长度最多为 255 个字符。<br/>该设置取代已弃用的 <code>add-dhcp-option82</code> 属性。如果在早期版本（7.22 或更早版本）启用了 <code>add-dhcp-option82</code>，升级时将自动把配置更新为新格式：$(INTERFACE):$(VID)。通过 GUI 配置该设置时，也将显示此格式。<br/>支持以下变量：<br/><ul><li>$(BRIDGEMAC) - 当前网桥 MAC 地址，格式为 “xx:xx:xx:xx:xx:xx”（小写、冒号分隔）；</li><li>$(HOSTNAME) - 系统标识；</li><li>$(INTERFACE) - DHCP Client 连接的接口名称；</li><li>$(VID) - DHCP Client 使用的 VLAN ID。如果 DHCP Client 为不带标签，则 VID 对应端口的 <span className="ros-background-accent-green-bolder"><code>pvid</code></span>。仅当网桥启用 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时适用。</li></ul>变量语法规则<br/><ul><li>变量必须括在括号内，并以美元符号（$）为前缀。</li><li>在终端中配置时，美元符号必须用反斜杠（\）转义，否则将被解释为 RouterOS 脚本变量。</li></ul>示例：<br/><code>/interface/bridge</code><br/><code>add add-dhcp-option82=yes dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" dhcp-snooping=yes name=bridge1 vlan-filtering=yes</code> 仅当 <code>dhcp-snooping</code> 设置为 yes 时，该属性才生效。<br/> |
| **dhcpv6-agent-circuit-id** (*string*; 默认值：**!dhcpv6-agent-circuit-id**) | 指定通过网桥的 DHCPv6 报文的 Option 18 中 <strong>Interface ID</strong> 子选项值。<code>dhcpv6-agent-circuit-id</code> 属性遵循与 <code>dhcp-agent-circuit-id</code> 相同的规则。<br/> |
| **dhcp-agent-remote-id** (*string*; 默认值：**!dhcp-agent-remote-id**) | 指定通过网桥的 DHCP 报文的 Option 82 中 <strong>Remote ID</strong> 子选项值。字符串长度最多为 255 个字符。<br/>该设置取代已弃用的 <code>add-dhcp-option82</code> 属性。如果在早期版本（7.22 或更早版本）启用了 <code>add-dhcp-option82</code>，升级时将自动把配置更新为新格式：$(BRIDGEMAC)。通过 GUI 配置该设置时，也将显示此格式。<br/>支持以下变量：<br/><ul><li>$(BRIDGEMAC) - 当前网桥 MAC 地址，格式为 “xx:xx:xx:xx:xx:xx”（小写、冒号分隔）；</li><li>$(HOSTNAME) - 系统标识；</li><li>$(INTERFACE) - DHCP Client 连接的接口名称；</li><li>$(VID) - DHCP Client 使用的 VLAN ID。如果 DHCP Client 为不带标签，则 VID 对应端口的 <span className="ros-background-accent-green-bolder"><code>pvid</code></span>。仅当网桥启用 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时适用。</li></ul>变量语法规则<br/><ul><li>变量必须括在括号内，并以美元符号（$）为前缀。</li><li>在终端中配置时，美元符号必须用反斜杠（\）转义，否则将被解释为 RouterOS 脚本变量。</li></ul>示例：<br/><code>/interface/bridge</code><br/><code>add add-dhcp-option82=yes dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)" dhcp-snooping=yes name=bridge1 vlan-filtering=yes</code> 仅当 <code>dhcp-snooping</code> 设置为 yes 时，该属性才生效。<br/> |
| **dhcpv6-agent-remote-id** (*string*; 默认值：**!dhcpv6-agent-remote-id**) | 指定通过网桥的 DHCPv6 报文的 Option 37 中 <strong>Remote ID</strong> 子选项值。<code>dhcpv6-agent-remote-id</code> 属性遵循与 <code>dhcp-agent-remote-id</code> 相同的规则。<br/> |
| **dhcp-snooping** (*yes \| no*; 默认值：**no**) | 启用或禁用网桥上的 DHCP Snooping。<br/><br/><strong>注意：</strong>启用 DHCP snooping 功能将关闭网桥的 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path">fast-path</a>，进而影响通过该网桥的连接的 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack">fasttrack</a> 能力。<br/> |
| **dhcpv6-snooping**(*yes \| no*; 默认值：**no**) | 启用或禁用网桥上的 DHCPv6 Snooping。<br/><br/><strong>注意：</strong>启用 DHCP snooping 功能将关闭网桥的 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path">fast-path</a>，进而影响通过该网桥的连接的 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack">fasttrack</a> 能力。<br/> |
| **disabled** (*yes \| no*; 默认值：**no**) | 设置网桥是否禁用。 |
| **ether-type** (*0x9100 \| 0x8100 \| 0x88a8*; 默认值：**0x8100**) | 更改 EtherType，用于确定数据包是否带有 VLAN 标签。EtherType 匹配的数据包视为带标签的数据包。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **fast-forward** (*yes \| no*; 默认值：**yes**) | Fast Path 的特殊加速情形，仅适用于具有 2 个接口的网桥（仅对新网桥默认启用）。更多详情请参阅 Fast Forward 一节。 |
| **forward-delay** (*time*; 默认值：**00:00:15**) | 网桥接口初始化阶段（即路由器启动后或接口启用后）处于 listening/learning 状态的时间，此后网桥才开始正常工作。 |
| **forward-reserved-addresses** (*yes \| no*; 默认值：**no**) | 是否转发范围在 <strong>01:80:C2:00:00:0x</strong> 内的 IEEE 保留多播 MAC 地址。符合 R/M/STP 标准的网桥应避免转发这些数据包；仅当 <code>protocol-mode</code> 设置为 <code>none</code> 时，才可应用该属性。<br/>启用保留 MAC 地址转发可能会影响依赖这些地址的某些协议。建议仅在绝对必要时启用转发，例如透明网桥场景（如延长长链路、使用网桥作为媒体转换器或进行网络分析）。<br/>以下是 RouterOS 使用的一些常用 MAC 地址和协议：<br/><ul><li>01:80:C2:00:00:00 - <a href="/docs/bridging-and-switching#spanning-tree-protocol" rel="nofollow">Spanning Tree Protocol (STP)</a>；</li><li>01:80:C2:00:00:01 - <a href="/docs/wired-connections/ethernet" rel="nofollow">Ethernet</a> 流控制；</li><li>01:80:C2:00:00:02 - <a href="/docs/high-availability-solutions/bonding#8023ad" rel="nofollow">Link Aggregation Control Protocol (LACP)</a>；</li><li>01:80:C2:00:00:03 - <a href="/docs/authentication-authorization-accounting/dot1x" rel="nofollow">Dot1x</a> 客户端和服务器；</li><li>01:80:C2:00:00:08 - Spanning Tree Protocol（适用于 802.1ad 网桥，使用 <span className="ros-background-accent-green-bolder"><code>ether-type=0x88a8</code></span>）；</li><li>01:80:C2:00:00:0D - <a href="/docs/bridging-and-switching#mvrp" rel="nofollow">Multiple VLAN Registration protocol</a>（适用于 802.1ad 网桥，使用 <span className="ros-background-accent-green-bolder"><code>ether-type=0x88a8</code></span>）；</li><li>01:80:C2:00:00:0E - <a href="/docs/system-information-and-utilities/neighbor-discovery" rel="nofollow">Link Layer Discovery Protocol</a>、<a href="/docs/high-availability-solutions/multi-chassis-link-aggregation-group" rel="nofollow">Multi-chassis Link Aggregation Group</a> 和 <a href="/docs/system-information-and-utilities/precision-time-protocol">Precision Time Protocol</a>；</li></ul><br/><strong>重要：</strong>流控制 MAC 地址 01:80:C2:00:00:01 为例外；网桥不会转发该地址的数据包。<br/> |
| **frame-types** (*admit-all \| admit-only-untagged-and-priority-tagged \| admit-only-vlan-tagged*; 默认值：**admit-all**) | 指定网桥端口上允许的帧类型。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **igmp-snooping** (*yes \| no*; 默认值：**no**) | 启用多播组和端口学习，防止多播流量泛洪至网桥中的所有接口。 |
| **igmp-version** (*2 \| 3*; 默认值：**2**) | 选择生成 IGMP 成员查询时使用的 IGMP 版本，此时网桥接口充当 IGMP querier。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **ingress-filtering** (*yes \| no*; 默认值：**yes**) | 启用或禁用 VLAN 入站过滤，该过滤检查入站端口是否为网桥 VLAN 表中收到的 VLAN ID 的成员。默认情况下，不存在于网桥 VLAN 表中的 VLAN 将在发送出（egress）前被丢弃，但该属性允许在接收数据包时（ingress）丢弃。应与 `frame-types` 一起使用，指定入站流量应为带标签还是不带标签。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。该设置自 RouterOS v7 起默认启用。 |
| **ip-source-guard** (*yes \| no*; 默认值：**no**) | 启用或禁用 IP Source Guard。启用时，网桥将根据 DHCP snooping 绑定数据库，验证在非信任端口上收到的 IPv4 数据包的源 IP 地址。源 MAC–IP 配对与入站端口的绑定条目不匹配的数据包将被丢弃。在信任端口上，所有数据包将不经验证直接转发。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **l2mtu** (*read-only*; 默认值：) | L2MTU 表示不带 MAC 头时该接口可发送的帧的最大大小。网桥将自动设置 L2MTU 值，并使用任一关联网桥端口的最低 L2MTU 值。该值不能手动更改。 |
| **last-member-interval** (*time*; 默认值：**1s**) | 当网桥端口上的最后一个客户端退订多播组，且网桥充当活动 querier 时，网桥将发送组特定的 IGMP/MLD 查询，以确认没有其他客户端仍订阅。该设置更改这些查询的响应时间。如果在一段时间内（<code>last-member-interval</code> * <code>last-member-query-count</code>）未收到成员报告，则将从多播数据库（MDB）中删除该多播组。<br/>如果网桥端口配置了 fast-leave，则将立即删除该多播组，不发送任何查询。<br/>仅当 <code>igmp-snooping</code> 和 <code>multicast-querier</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。 |
| **last-member-query-count** (*integer: 0..4294967295*; 默认值：**2**) | `last-member-interval` 经过多少次后，IGMP/MLD snooping 网桥停止转发某个多播流。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **max-hops** (*integer: 6..40*; 默认值：**20**) | BPDU 在启用 MSTP 的网络同一区域中可通过的网桥数量，超过后将忽略该 BPDU。仅当 `protocol-mode` 设置为 `mstp` 时，该属性才生效。 |
| **max-learned-entries** (*integer: 0..4294967295 \| auto \| unlimited*; 默认值：**auto**) | 设置网桥接口学习的主机数量上限。默认值为 <span className="ros-icon-success"><code>auto</code></span>，取决于已安装的内存容量。可设置高于默认值的值，或选择 <code>unlimited</code> 选项，但会增加内存不足的风险。<br/>某些内存大小的默认值如下：<br/><ul><li>64 MB 为 8192；</li><li>128 MB 为 16384；</li><li>256 MB 为 32768；</li><li>512 MB 为 65536；</li><li>1024 MB 或更高为 131072。</li></ul>该限制仅适用于网桥接口，不适用于交换机 FDB 表的硬件限制。即使达到网桥限制，交换机仍可继续学习主机，直至其硬件限制，并作出正确的转发决策。但这些额外主机不会出现在 <code>/interface/bridge/host</code> 表中，也无法监控。此外，达到该限制可能会影响 MLAG 主机同步。<br/>该设置自 RouterOS 7.16 起可用。 |
| **max-message-age** (*time: 6s..40s*; 默认值：**00:00:20**) | 更改根网桥传输的 BPDU 数据包中的 Max Age 值。根网桥发送 Max Age 设置为 `max-message-age` 值、Message Age 为 0 的 BPDU。每个后续网桥在发送其 BPDU 前都会递增 Message Age。当网桥收到 Message Age 等于或大于 Max Age 的 BPDU 时，将忽略该 BPDU。仅当 `protocol-mode` 设置为 `stp` 或 `rstp` 时，该属性才生效。 |
| **membership-interval** (*time*; 默认值：**4m20s**) | 如果桥端口上未收到 IGMP/MLD 成员报告，Multicast Database (MDB) 中的条目被删除前的时间量。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **mld-version** (*1 \| 2*; 默认值：**1**) | 选择生成 MLD 成员查询时使用的 MLD 版本，此时网桥接口充当 MLD querier。仅当网桥具有活动 IPv6 地址，且 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **mtu** (*integer*; 默认值：**auto**) | 最大传输单元。默认情况下，网桥将自动设置 MTU，并使用任一关联网桥端口的最低 MTU 值。未添加任何网桥端口时，默认网桥 MTU 值为 1500。可手动设置 MTU 值，但不能超过网桥 L2MTU 或最低网桥端口 L2MTU。如果新增网桥端口的 L2MTU 小于网桥的 <code>actual-mtu</code>（由 <code>mtu</code> 属性设置），则手动设置的值将被忽略，网桥将如同设置了 <code>mtu=auto</code> 一样工作。<br/>在网桥上添加 VLAN 接口时，如果 VLAN 使用高于默认 1500 的 MTU，建议手动设置网桥的 MTU。 |
| **multicast-querier** (*yes \| no*; 默认值：**no**) | Multicast querier 会定期生成 IGMP/MLD 通用成员查询，所有支持 IGMP/MLD 的设备都会以 IGMP/MLD 成员报告响应。通常由 PIM（多播）路由器或 IGMP Proxy 生成这些查询。<br/>使用该属性可使启用了 IGMP/MLD snooping 的网桥生成 IGMP/MLD 通用成员查询。在 Layer2 网络中没有活动 querier（PIM 路由器或 IGMP Proxy）时，应使用该属性。如果 Layer2 网络中没有多播 querier，则不会更新 Multicast Database (MDB)；已学习条目将超时，IGMP/MLD snooping 将无法正常工作。<br/>仅生成不带标签的 IGMP/MLD 通用成员查询。IGMP 查询以网桥接口自身的 IPv4 地址为源地址发送（见 <code>querier-uses-bridge-address</code>），MLD 查询以网桥接口的 IPv6 链路本地地址发送。如果检测到外部 IGMP/MLD querier（见监控值 <code>igmp-querier</code> 和 <code>mld-querier</code>），网桥将不发送查询。<br/>仅当 <code>igmp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。 |
| **multicast-router** (*disabled \| permanent \| temporary-query*; 默认值：**temporary-query**) | 多播路由器端口是连接多播路由器或 querier 的端口。在该端口上发送未注册的多播流和 IGMP/MLD 成员报告。该设置更改网桥接口自身的多播路由器状态。该属性可用于将 IGMP/MLD 成员报告发送到网桥接口，以进行后续多播路由或代理。仅当 <code>igmp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 网桥接口上的多播路由器状态已禁用。无论网桥接口上配置如何，均不会向网桥接口发送未注册的多播流和 IGMP/MLD 成员报告。</li><li><span className="ros-icon-success"><code>permanent</code></span> - 网桥接口上的多播路由器状态已启用。无论网桥接口上配置如何，未注册的多播流和 IGMP/MLD 成员报告都会发送到网桥接口自身。</li><li><span className="ros-icon-success"><code>temporary-query</code></span> - 使用 IGMP/MLD 查询自动检测网桥接口上的多播路由器状态。</li></ul> |
| **name** (*text*; 默认值：**bridgeN**) | 网桥接口的名称。 |
| **port-cost-mode** (*long \| short*; 默认值：**long**) | 更改桥接端口的 port path-cost 和 internal-path-cost 模式，使用基于接口速率的自动值。该设置不影响手动配置了 <code>path-cost</code> 或 <code>internal-path-cost</code> 属性的桥接端口。以下示例说明了对应特定数据速率的 path-cost（中间速率按比例计算）：<br/><details><summary>Path-cost 表</summary><table><thead><tr><th>数据速率</th><th>Long</th><th>Short</th></tr></thead><tbody><tr><td>10 Mbps</td><td>2,000,000</td><td>100</td></tr><tr><td>100 Mbps</td><td>200,000</td><td>19</td></tr><tr><td>1 Gbps</td><td>20,000</td><td>4</td></tr><tr><td>10 Gbps</td><td>2,000</td><td>2</td></tr><tr><td>25 Gbps</td><td>800</td><td>1</td></tr><tr><td>40 Gbps</td><td>500</td><td>1</td></tr><tr><td>50 Gbps</td><td>400</td><td>1</td></tr><tr><td>100 Gbps</td><td>200</td><td>1</td></tr></tbody></table></details>对于硬件卸载的 bond 接口，将应用所有绑定成员端口中的最高 path-cost；该值不受 bonding 总链路速率的影响。<br/>对于虚拟接口（如 VLAN、EoIP、VXLAN 和非硬件卸载 bond），以及 wifi、wireless 和 60GHz 接口，long 模式下 path-cost 为 20,000，short 模式下为 10。<br/>对于动态桥接接口（例如 wifi、wireless、PPP、VPLS），path-cost 默认值为 long 模式 20,000、short 模式 10。但可通过动态将接口添加到网桥的服务手动覆盖，例如使用 CAPsMAN <code>datapath.bridge-cost</code> 设置。<br/>使用 <a href="/docs/bridging-and-switching#bridge-port-monitoring">端口监控</a> 查看应用的 path-cost。<br/>当 <code>protocol-mode</code> 设置为 <code>stp</code>、<code>rstp</code> 或 <code>mstp</code> 时，该属性生效。 |
| **priority** (*integer: 0..65535 十进制格式或 0x0000-0xffff 十六进制格式*; 默认值：**32768 / 0x8000**) | 网桥优先级，用于 R/STP 确定根网桥，用于 MSTP 确定 CIST 和 IST 区域根网桥。当 <code>protocol-mode</code> 设置为 <code>none</code> 时，该属性无效。<br/><strong>有效值：</strong>网桥优先级必须按 4096 (0x1000) 的步长设置。最低 12 位将被忽略。有效值包括：0x0000、0x1000、0x2000、0x3000、0x4000、0x5000、0x6000、0x7000、0x8000、0x9000、0xa000、0xb000、0xc000、0xd000、0xe000、0xf000（或其十进制等效值：0、4096、8192、12288、16384、20480、24576、28672、32768、36864、40960、45056、49152、53248、57344、61440）。 |
| **protocol-mode** (*none \| rstp \| stp \| mstp*; 默认值：**rstp**) | 选择 Spanning Tree Protocol (STP) 或 Rapid spanning tree protocol (RSTP)，为任意桥接 LAN 确保无环拓扑。RSTP 在拓扑变化后提供更快的生成树收敛。选择 MSTP 以在多个 VLAN 间确保无环拓扑。<br/>范围在 <strong>01:80:C2:00:00:0x</strong> 内的保留 MAC 地址转发已与 <code>protocol-mode=none</code> 分离，现可通过 RouterOS v7.16 起的可控属性 <code>forward-reserved-addresses</code> 控制。 |
| **pvid** (*integer: 1..4094*; 默认值：**1**) | Port VLAN ID (pvid) 指定未带标签的入站流量分配至哪个 VLAN。例如，适用于从网桥 IP 发送至桥接端口的帧。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **querier-interval** (*time*; 默认值：**4m15s**) | 更改检测到的 querier 和 multicast-router 端口的超时时间。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **querier-uses-bridge-address** (*yes \| no*; 默认值：**yes**) | 启用时，网桥 IGMP querier 将使用网桥接口自身的 IPv4 地址作为 IGMP 查询数据包的源地址，而不是默认的 0.0.0.0。某些多播客户端认为来自 0.0.0.0 的查询无效且不予响应，这可能导致 snooping 表条目超时时多播流中断。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 且网桥接口已分配 IPv4 地址时，该属性才生效。该设置仅适用 IPv4 (IGMP)。MLD 查询始终使用网桥接口的 IPv6 链路本地地址。 |
| **query-interval** (*time*; 默认值：**2m5s**) | 更改网桥接口充当 IGMP/MLD querier 时发送 IGMP/MLD 通用成员查询的间隔。发送最后一次启动查询后开始计时。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **query-response-interval** (*time*; 默认值：**10s**) | 该设置更改网桥充当 IGMP/MLD querier 时通用 IGMP/MLD 查询的响应时间。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **region-name** (*text*; 默认值：) | MSTP 区域名称。仅当 `protocol-mode` 设置为 `mstp` 时，该属性才生效。 |
| **region-revision** (*integer: 0..65535*; 默认值：**0**) | MSTP 配置修订号。仅当 `protocol-mode` 设置为 `mstp` 时，该属性才生效。 |
| **ra-guard** (*yes \| no*; 默认值：**no**) | RA guard - 一种安全功能，可根据授权的信任端口列表验证入站 Router Advertisement。 |
| **startup-query-count** (*integer: 0..4294967295*; 默认值：**2**) | 指定网桥接口启用时或活动 querier 超时时，必须发送通用 IGMP/MLD 查询的次数。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **startup-query-interval** (*time*; 默认值：**31s250ms**) | 指定启动通用 IGMP/MLD 查询之间的间隔。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。 |
| **transmit-hold-count** (*integer: 1..10*; 默认值：**6**) | 端口发送状态机用于限制发送速率的 Transmit Hold Count。 |
| **vlan-filtering** (*yes \| no*; 默认值：**no**) | 全局启用或禁用网桥的 VLAN 功能。 |

:::danger
更改某些属性可能会导致网桥暂时禁用所有端口。在生产环境中更改此类属性时必须考虑到这一点，因为它可能导致所有数据包被临时丢弃。此类属性包括 `vlan-filtering`、`protocol-mode`、`igmp-snooping`、`fast-forward` 等。
:::

### 示例 {#example}

以下示例演示如何创建并验证用于简单二层交换的基本网桥接口。该配置会创建一个网桥，将多个以太网端口组合成单个交换网段。

```ros
[admin@MikroTik] > /interface/bridge/add
[admin@MikroTik] > interface bridge print 
Flags: X - disabled, R - running 
0 R name="bridge1" mtu=auto actual-mtu=1500 l2mtu=65535 arp=enabled arp-timeout=auto mac-address=5E:D2:42:95:56:7F protocol-mode=rstp fast-forward=yes 
igmp-snooping=no auto-mac=yes ageing-time=5m priority=0x8000 max-message-age=20s forward-delay=15s transmit-hold-count=6 vlan-filtering=no 
dhcp-snooping=no 
```

### 网桥监控 {#bridge-monitoring}

要监控网桥接口的当前状态，请使用 `monitor` 命令。

**子菜单：** `/interface/bridge/monitor`

| 属性 | 说明 |
| :-- | :-- |
| **bridge-id** (*priority.MAC address*) | 本地网桥标识符，格式为 bridge-priority.bridge-MAC-address。 |
| **current-mac-address** (*MAC address*) | 网桥当前的 MAC 地址。 |
| **designated-port-count** (*integer*) | 指定网桥端口的数量。 |
| **declared-vlan-ids** (*integer 1..4094*) | 通过 [MVRP 协议](/docs/bridging-and-switching#mvrp)在网桥接口上声明的 VLAN。 |
| **fast-forward** (*yes \| no*) | 网桥快速转发是否处于活动状态。 |
| **igmp-querier** (*none* \| *interface & IPv4 address*) | 显示检测到的 IGMP 查询器所在的网桥端口和源 IP 地址。仅显示检测到的外部 IGMP 查询器，本地网桥 IGMP 查询器（包括 IGMP Proxy 和 PIM）不会显示。仅当启用 `igmp-snooping` 时才会显示该监控值。 |
| **mld-querier** (*none* \| *interface & IPv6 address*) | 显示检测到的 MLD 查询器所在的网桥端口和源 IPv6 地址。仅显示检测到的外部 MLD 查询器，本地网桥 MLD 查询器不会显示。仅当启用 `igmp-snooping` 且网桥具有活动 IPv6 地址时才会显示该监控值。 |
| **mst-config-digest** (*integer*) | VLAN 到 MST 实例 ID 映射的计算哈希值。 |
| **multicast-router** (*yes \| no*) | 显示端口上是否检测到组播路由器。仅当启用 `igmp-snooping` 时才会显示该监控值。 |
| **port-count** (*integer*) | 网桥端口的数量。 |
| **regional-root-bridge-id** (*priority.MAC address*) | 区域根网桥 ID，格式为 bridge-priority.bridge-MAC-address。仅在启用 MSTP 时适用。 |
| **registered-vlan-ids** (*integer 1..4094*) | 通过 [MVRP 协议](/docs/bridging-and-switching#mvrp)在网桥接口上注册的 VLAN。 |
| **root-bridge** (*yes \| no*) | 显示该网桥是否为生成树的根网桥。 |
| **root-bridge-id** (*priority.MAC address*) | 根网桥 ID，格式为 bridge-priority.bridge-MAC-address。 |
| **root-path-cost** (*integer*) | 到根网桥的路径总开销。 |
| **root-port** (*name*) | 连接根网桥的端口。 |
| **state** (*enabled \| disabled*) | 网桥的状态。 |

```ros
[admin@MikroTik] /interface/bridge/monitor bridge1
                    state: enabled                         
      current-mac-address: 2C:C8:1B:FF:92:F4               
                bridge-id: 0x1000.2C:C8:1B:FF:92:F4        
              root-bridge: yes                             
           root-bridge-id: 0x1000.2C:C8:1B:FF:92:F4        
  regional-root-bridge-id: 0x1000.2C:C8:1B:FF:92:F4        
           root-path-cost: 0                               
                root-port: none                            
               port-count: 2                               
    designated-port-count: 2                               
        mst-config-digest: d2b171a8ad95f593c241fc33d419a88c
             fast-forward: no                              
         multicast-router: no                              
             igmp-querier: none                            
              mld-querier: none                            
        declared-vlan-ids: 1                               
      registered-vlan-ids: 1                               
```

## Spanning Tree Protocol

---

RouterOS 网桥接口能够运行 Spanning Tree Protocol，以确保拓扑无环且具备冗余性。对于仅有 2 台网桥的小型网络，STP 带来的好处不多；但对于较大的网络，正确配置 STP 至关重要，将 STP 相关值保留为默认值，即使只有一台网桥发生故障，也可能导致网络完全不可达。要实现正确的无环且冗余拓扑，必须正确设置网桥优先级、端口路径开销和端口优先级。

:::danger
在 RouterOS 中，可以为网桥优先级设置 0 到 65535 之间的任意值，而 IEEE 802.1W 标准规定网桥优先级必须以 4096 为步长。这可能导致与不支持此类值的设备之间出现兼容性问题。为避免兼容性问题，建议仅使用以下优先级：0、4096、8192、12288、16384、20480、24576、28672、32768、36864、40960、45056、49152、53248、57344、61440
:::

STP 有多个变体；目前 RouterOS 支持 STP、RSTP 和 MSTP。可根据需要选用其中一种；部分设备能够通过硬件卸载运行其中某些协议；有关哪些设备支持该功能的详细信息，请参阅“硬件卸载”章节。STP 被认为已经过时且速度较慢；在所有网络拓扑中，它几乎已完全被 RSTP 取代，而 RSTP 与 STP 向后兼容。对于依赖 VLAN 的网络拓扑，建议使用 MSTP，因为它是 VLAN 感知协议，并且能够按 VLAN 组进行负载均衡。设计启用 STP 的网络时需要考虑诸多因素，更详细的案例研究请参阅 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol) 一文。在 RouterOS 中，`protocol-mode` 属性控制所使用的 STP 变体。

:::info
RouterOS 的网桥不支持 PVST 及其变体。PVST BPDU（MAC 目的地址为 01:00:0C:CC:CC:CD）会被 RouterOS 网桥视为典型的组播数据包。简单来说，它们会经过 RouterOS 网桥/交换机的转发逻辑，并可能被加上标记（tagged）或不加标记（untagged）。
:::

:::info
根据 IEEE 802.1ad 标准，符合 IEEE 802.1Q 的网桥所发送的 BPDU 与 IEEE 802.1ad 网桥不兼容。这意味着，在同一个 Layer2 域内的所有网桥上都应使用相同的网桥 VLAN 协议；否则，(R/M)STP 将无法正常工作。
:::

### 每端口 STP {#per-port-stp}

在某些情况下，您可能需要限制单个端口或多个端口上的 STP 功能。下面给出了不同使用场景的示例。

:::danger
更改默认的 (R/M)STP 功能时请务必小心；请确保您了解 STP 和 BPDU 的工作原理。配置不当的 (R/M)STP 可能导致意外行为。
:::

#### 创建边缘端口并启用 BPDU Guard {#create-edge-ports-and-enable-bpdu-guard}

边缘端口连接不参与 STP 的终端设备，例如工作站或路由器。设置 `edge=yes` 后，端口可跳过 STP 的 listening 和 learning 状态，并直接进入 forwarding 状态。为保护网络免受连接到边缘端口的未经授权的网桥或交换机的影响，还应启用 `bpdu-guard=yes`。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 edge=yes bpdu-guard=yes
add bridge=bridge1 interface=ether2
```

当受保护端口收到 BPDU 时，网桥端口变为 inactive 状态，并添加以下日志条目：

```text
2026-09-21 13:46:30 bridge,stp,warning bpdu-guard disabling ether1 due to received bpdu
```

该端口保持 inactive 状态，直至手动重新启用。打印网桥端口表，以查看 `I`（inactive）标志和 BPDU Guard 说明性注释：

```ros
[admin@MikroTik] /interface/bridge/port/print
Flags: I - INACTIVE; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, TRUSTED-ARP, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#    INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  TRUSTED-ARP  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
;;; BPDU guard changed port role to disabled due to received BPDU frame, manual bridge port re-enable is required
0 IH ether1     bridge1  yes  none     no       no          no              no           no          yes         yes   auto               1  admit-all
1  H ether2     bridge1  yes  none     no       no          no              no           no          no          auto  auto               1  admit-all
```

先移除未授权的网桥，或更正 BPDU 源。端口重新启用后，inactive 标志和 BPDU Guard 注释将被清除：

```ros
[admin@MikroTik] /interface/bridge/port/disable [find interface=ether1]
[admin@MikroTik] /interface/bridge/port/enable [find interface=ether1]
[admin@MikroTik] /interface/bridge/port/print
Flags: H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, TRUSTED-ARP, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#   INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  TRUSTED-ARP  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
0 H ether1     bridge1  yes  none     no       no          no              no           no          yes         yes   auto               1  admit-all
1 H ether2     bridge1  yes  none     no       no          no              no           no          no          auto  auto               1  admit-all
```

#### Enable Root Guard

Root Guard 是一种生成树安全功能，可防止端口成为根端口，从而保护活动生成树拓扑不受外部网桥影响。在本示例中，**ether1** 配置了 `restricted-role=yes`。无论该端口的最佳生成树优先级向量如何，此设置都会阻止它成为 CIST 或任何 MSTI 的根端口。此类端口将被选为 Alternate Port（处于 discarding 状态），并且只要持续收到更优的 BPDU，就会保持该状态。当它不再检测到更优的根路径时，将自动转换为 forwarding 状态。网络管理员可以启用此设置，以防止外部网桥影响活动生成树。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 restricted-role=yes
add bridge=bridge1 interface=ether2
[admin@MikroTik] /interface/bridge/port/monitor [find]
                  interface: ether1                   ether2            
                     status: in-bridge                in-bridge          
                    port-id: 0x80.1                   0x80.2            
                       role: alternate-port           designated-port
                  edge-port: no                       yes           
        edge-port-discovery: yes                      yes            
        point-to-point-port: yes                      yes            
               external-fdb: no                       no             
               sending-rstp: yes                      yes            
                   learning: no                       yes            
                 forwarding: no                       yes            
           actual-path-cost: 2000                     2000           
    internal-root-path-cost: 2000                                    
       designated-bridge-id: 0x7000.64:D1:54:C7:3A:6E                
   designated-internal-cost: 0                        0              
         designated-port-id: 0x80.1                   0x80.2         
  designated-remaining-hops: 20                       20             
                 tx-rx-bpdu: 2/363                    4/1049         
        discard-transitions: 0                        0              
        forward-transitions: 0                        0              
                   tx-rx-tc: 0/2                      2/4            
           topology-changes: 0                        1              
       last-topology-change:                          34m53s         
           multicast-router: no                       yes            
           hw-offload-group: switch1                  switch1        
          declared-vlan-ids:                          
        registered-vlan-ids:                          
```

## 网桥设置 {#bridge-settings}

---

在网桥设置菜单中，可以控制所有网桥接口的某些功能，并监控全局网桥计数器。

**子菜单：** `/interface/bridge/settings`

| 属性 | 说明 |
| :-- | :-- |
| **use-ip-firewall** (*yes \| no*；默认： **no**) | 将网桥转发的流量定向到 <a href="/docs/firewall-and-quality-of-service/firewall">IP/IPv6 防火墙</a>（请参阅 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#flow-of-bridged-packet">数据包流</a> 文章，了解 IP/IPv6 路由的 prerouting、forward 和 postrouting 章节的详细信息）。以下为启用该设置可完成特定任务的若干使用场景：<br/><ul><li>如需为流经网桥端口的流量分配 <a href="/docs/firewall-and-quality-of-service/queues#simple-queue" rel="nofollow">简单队列</a> 或全局 <a href="/docs/firewall-and-quality-of-service/queues#queue-tree" rel="nofollow">队列树</a> 时。</li><li>如需对流经网桥端口的流量使用 IP/IPv6 防火墙功能，而该流量通常会绕过 IP/IPv6 防火墙时。</li></ul><br/><strong>注意：</strong>启用 <code>use-ip-firewall</code> 功能将关闭网桥 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path">Fast Path</a>，进而影响通过该网桥传输的连接的 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack">fasttrack</a> 能力。由于该设置会引入额外的处理步骤（prerouting、forward 和 postrouting 链），转发数据包时 CPU 使用率将进一步上升。<br/><strong>路由流量</strong>，包括来自 VLAN 接口的流量（例如在网桥上创建的 <code>/interface/vlan</code>），<strong>已由 IP 防火墙处理</strong>。在这种情况下，启用该设置无额外效果。<br/> |
| **use-ip-firewall-for-pppoe** (*yes \| no*；默认： **no**) | 将网桥转发的未加密 PPPoE 封装流量定向到 IP/IPv6 防火墙。仅当 `use-ip-firewall` 设置为 `yes` 时，该属性才生效。 |
| **use-ip-firewall-for-vlan** (*yes \| no*；默认： **no**) | 将网桥转发的带 VLAN 标签的流量定向到 IP/IPv6 防火墙。仅当 <code>use-ip-firewall</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。<br/>如需使用 IP/IPv6 防火墙，并且网桥的 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 已启用（该功能涉及 VLAN 标签处理），则还应启用 <code>use-ip-firewall-for-vlan=yes</code>。<br/>启用该设置后，当数据包在 VLAN 接口之间路由时（例如 <code>/interface/vlan</code>），IP 防火墙中的 <code>in-interface</code>（<strong>prerouting</strong> 链）将匹配网桥接口，而不是单个 VLAN 接口。 |
| **allow-fast-path** (*yes \| no*；默认： **yes**) | 是否全局启用网桥 Fast Path。 |
| **bridge-fast-path-active** (*yes \| no*；默认： *)* | 显示网桥 Fast Path 是否全局处于活动状态。不显示每个网桥接口的 Fast Path 状态。 |
| **bridge-fast-path-packets** (*integer*；默认： *)* | 显示网桥 Fast Path 转发的数据包数量。 |
| **bridge-fast-path-bytes** (*integer*；默认： *)* | 显示网桥 Fast Path 转发的字节数。 |
| **bridge-fast-forward-packets** (*integer*；默认： *)* | 显示网桥 Fast Forward 转发的数据包数量。 |
| **bridge-fast-forward-bytes** (*integer*；默认： *)* | 显示网桥 Fast Forward 转发的字节数。 |

:::warning
如果要将 Simple Queues 或全局 Queue Tree 分配给由网桥转发的流量，则需要启用 `use-ip-firewall` 属性。如果不使用该属性，网桥流量将永远不会到达 postrouting 链。Simple Queues 和全局 Queue Tree 工作在 postrouting 链中。要为网桥中的 VLAN 或 PPPoE 流量分配 Simple Queues 或全局 Queue Tree，还应启用相应的属性。
:::

## 端口设置 {#port-settings}

---

Port 子菜单用于向特定网桥中添加接口。

**子菜单：** `/interface/bridge/port`

| 属性 | 说明 |
| :-- | :-- |
| **auto-isolate** (*yes \| no*；默认：**no**) | 启用后，如果未收到来自相邻网桥的 BPDU，则阻止端口从丢弃状态进入转发状态。仅在收到 BPDU 时，端口才变为转发状态。仅当 `protocol-mode` 设置为 `rstp` 或 `mstp` 且 `edge` 设置为 `no` 时，该属性才生效。 |
| **bpdu-guard** (*yes \| no*；默认：**no**) | 在端口上启用或禁用 BPDU Guard 功能。如果端口收到 BPDU，该功能会将端口置于禁用角色，并要求手动禁用和启用端口。应使用该功能防止网桥遭受与 BPDU 相关的攻击。当 `protocol-mode` 设置为 `none` 时，该属性不生效。 |
| **bridge** (*name*；默认：**none**) | 对应接口归属的网桥接口。 |
| **broadcast-flood** (*yes \| no*；默认：**yes**) | 启用时，网桥将广播流量泛洪至所有网桥出口端口。禁用时，网桥在出口端口丢弃广播流量。可用于过滤出口端口上的所有广播流量。广播流量是指目标 MAC 地址为 **FF:FF:FF:FF:FF:FF** 的流量。此类流量对 DHCP、ARP、NDP、BOOTP（Netinstall）等多种协议至关重要。该选项不会限制发往 CPU 的流量泛洪。 |
| **edge** (*auto \| no \| no-discover \| yes \| yes-discover*；默认：**auto**) | 将端口设置为边缘端口或非边缘端口，或启用边缘端口发现。边缘端口连接至未连接其他网桥的 LAN。边缘端口在 STP 中跳过学习和侦听状态，并直接进入转发状态。这可缩短 STP 初始化时间。如果端口配置为发现边缘端口，一旦网桥检测到边缘端口收到 BPDU，该端口即成为非边缘端口。当 <code>protocol-mode</code> 设置为 <code>none</code> 时，该属性不生效。<ul><li><span className="ros-icon-success"><code>no</code></span> - 禁用发现的非边缘端口。参与 STP 的学习和侦听状态。在与连接的网桥交换 BPDU 并达成一致之前，不会进入转发状态。如果未收到 BPDU，端口可能无限期保持非转发状态。</li><li><span className="ros-icon-success"><code>no-discover</code></span> - 启用发现的非边缘端口。参与 STP 的学习和侦听状态。如果未收到 BPDU，端口可成为边缘端口。</li><li><span className="ros-icon-success"><code>yes</code></span> - 未启用发现的边缘端口。直接进入转发状态。</li><li><span className="ros-icon-success"><code>yes-discover</code></span> - 启用发现的边缘端口。直接进入转发状态。</li><li><span className="ros-icon-success"><code>auto</code></span> - 与 <span className="ros-icon-success"><code>no-discover</code></span> 相同，但还会检测网桥端口是否为已禁用 bridge-mode 的 Wireless 接口。此类接口将自动设置为未启用发现的边缘端口。</li></ul> |
| **fast-leave** (*yes \| no*；默认：**no**) | 在网桥端口上启用 IGMP/MLD 快速离开功能。收到 IGMP/MLD 离开消息时，网桥停止向该网桥端口转发组播流量。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **frame-types** (*admit-all \| admit-only-untagged-and-priority-tagged \| admit-only-vlan-tagged*；默认：**admit-all**) | 指定网桥端口上允许的入站帧类型。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **ingress-filtering** (*yes \| no*；默认：**yes**) | 启用或禁用 VLAN 入站过滤。该功能检查入站端口在网桥 VLAN 表中是否为所接收 VLAN ID 的成员。应与 `frame-types` 一起使用，以指定入站流量应为已标记还是未标记。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。自 RouterOS v7 起，该设置默认启用。 |
| **learn** (*auto \| no \| yes*；默认：**auto**) | 更改网桥端口上的 MAC 学习行为<ul><li><span className="ros-icon-success"><code>yes</code></span> - 启用 MAC 学习</li><li><span className="ros-icon-success"><code>no</code></span> - 禁用 MAC 学习</li><li><span className="ros-icon-success"><code>auto</code></span> - 检测网桥端口是否为 Wireless 接口，并使用 Wireless 注册表代替 MAC 学习；如果 Wireless 接口设置为 <span className="ros-icon-success"><code>ap-bridge</code></span>、<span className="ros-icon-success"><code>bridge</code></span>、<span className="ros-icon-success"><code>wds-slave</code></span> 模式之一，且 Wireless 接口的网桥模式已禁用，则使用 Wireless 注册表。</li></ul> |
| **multicast-router** (*disabled \| permanent \| temporary-query*；默认：**temporary-query**) | 组播路由器端口是连接组播路由器或查询器的端口。在该端口上发送未注册组播流和 IGMP/MLD 成员报告。该设置更改网桥端口的组播路由器状态。该属性可用于将 IGMP/MLD 成员报告发送至特定网桥端口，以进行后续组播路由或代理。仅当 <code>igmp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 网桥端口的组播路由器状态为禁用。无论连接到该端口的是什么，都不会向该网桥端口发送未注册组播和 IGMP/MLD 成员报告。</li><li><span className="ros-icon-success"><code>permanent</code></span> - 网桥端口的组播路由器状态为启用。无论连接到该端口的是什么，都向该网桥端口发送未注册组播和 IGMP/MLD 成员报告。</li><li><span className="ros-icon-success"><code>temporary-query</code></span> - 使用 IGMP/MLD 查询自动检测网桥端口的组播路由器状态。</li></ul> |
| **horizon** (*integer 0..429496729*；默认：**none**) | 使用水平分割网桥功能防止网桥环路。为一组端口设置相同的值，以防止它们将数据发送至具有相同 horizon 值的端口。水平分割是软件功能，会禁用硬件卸载。 |
| **hw** (*yes \| no*；默认：**yes**) | 允许在支持 HW 卸载的接口上启用或禁用[硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)。对于 [EoIP](/docs/virtual-private-networks/eoip) 或 [VLAN](/docs/vlan) 等软件接口，该设置会被忽略且不生效。某些网桥或端口功能可自动禁用 HW 卸载；使用 `print` 命令查看 “H” 标志是否处于活动状态。 |
| **internal-path-cost** (*integer: 1..200000000*；默认： ) | 区域内 MSTI0 到该接口的路径成本。如果未手动配置，网桥会根据接口速率和 <code>port-cost-mode</code> 设置自动确定 internal-path-cost。要恢复自动确定并删除任何手动应用的值，只需在 <code>internal-path-cost</code> 属性前使用感叹号。仅当 <code>protocol-mode</code> 设置为 <code>mstp</code> 时，该属性才生效。<br/><code>/interface/bridge/port/set [find interface=sfp28-1] !internal-path-cost</code> 使用 <a href="/docs/bridging-and-switching#bridge-port-monitoring">端口监控</a> 查看已应用的 internal-path-cost。<br/> |
| **interface** (*name*；默认：**none**) | 接口或接口列表的名称。 |
| **path-cost** (*integer: 1..200000000*；默认： ) | 到该接口的路径成本。STP 和 RSTP 使用该成本确定最佳路径，MSTP 使用该成本确定区域间的最佳路径。如果未手动配置，网桥会根据接口速率和 <code>port-cost-mode</code> 设置自动确定 path-cost。要恢复自动确定并删除任何手动应用的值，只需在 <code>path-cost</code> 属性前使用感叹号。当 <code>protocol-mode</code> 设置为 <code>none</code> 时，该属性不生效。<br/><code>/interface/bridge/port/set [find interface=sfp28-1] !path-cost</code> 使用 <a href="/docs/bridging-and-switching#bridge-port-monitoring">端口监控</a> 查看已应用的 path-cost。<br/> |
| **point-to-point** (*auto \| yes \| no*；默认：**auto**) | 指定网桥端口是否通过点到点链路连接至网桥，以在发生故障时更快收敛。将该属性设置为 `yes` 后，链路强制为点到点链路，并跳过检查机制；该机制检测并等待此单条链路上其他设备的 BPDU。将该属性设置为 `no` 表示预期链路会收到来自多个设备的 BPDU。将该属性设置为 `yes` 可显著改善 (R/M)STP 收敛时间。一般仅在链路可能连接其他设备时才将该属性设置为 `no`。这主要与 Wireless 介质和以太网集线器有关。如果以太网链路为全双工，`auto` 会启用点到点功能。当 `protocol-mode` 设置为 `none` 时，该属性不生效。 |
| **priority** (*0x00 \| 0x10 \| 0x20 \| 0x30 \| 0x40 \| 0x50 \| 0x60 \| 0x70 \| 0x80 \| 0x90 \| 0xa0 \| 0xb0 \| 0xc0 \| 0xd0 \| 0xe0 \| 0xf0*；默认：**0x80**) | 接口优先级。STP 使用该优先级确定根端口，MSTP 使用该优先级确定区域间的根端口。必须以 16（0x10）的步长设置。 |
| **pvid** (*integer 1..4094*；默认：**1**) | 端口 VLAN ID（pvid）指定未标记入站流量所归属的 VLAN。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **restricted-role** (*yes \| no*；默认：**no**) | 在端口上启用或禁用受限角色。启用后，无论其最佳生成树优先级向量如何，都阻止端口成为 CIST 或任何 MSTI 的根端口。此类端口将被选为 Alternate Port（丢弃状态），并在持续收到更优 BPDU 时保持该状态。当不再检测到更优根路径时，端口将自动进入转发状态。网络管理员可启用该设置，防止外部网桥影响活动生成树；该功能也称为 root-guard 或 root-protection。仅当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性才生效（自 RouterOS v7.14 起支持 STP 和 RSTP）。 |
| **restricted-tcn** (*yes \| no*；默认：**no**) | 在端口上启用或禁用拓扑变化通知（TCN）处理。启用后，端口不会将收到的拓扑变化通知传播至其他端口，并且端口自身引起的任何变化也不会向其他端口发送拓扑变化通知。该参数默认禁用。网络管理员可设置该参数，防止外部网桥导致本地网络中的 MAC 地址冲刷。仅当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性才生效（自 RouterOS v7.14 起支持 STP 和 RSTP）。 |
| **tag-stacking** (*yes \| no*；默认：**no**) | 强制将所有数据包视为未标记数据包。无论入站端口上的数据包是否已有 VLAN 标记，都会为其添加另一个 VLAN 标记。数据包将标记为与 `pvid` 值匹配的 VLAN ID，并使用 `ether-type` 中指定的 EtherType。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **trusted** (*yes \| no*；默认：**no**) | 启用时，允许通过该端口将 DHCP 数据包转发至 DHCP Server。主要用于防止未经授权的服务器向用户提供恶意信息。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **trusted-arp** (*yes \| no*；默认：**no**) | 启用时，到达该端口的 ARP 数据包在不与 DHCP snooping 绑定数据库进行校验的情况下转发。禁用时，将到达该端口的 ARP 数据包与 DHCP snooping 绑定数据库进行校验，并丢弃发送方 MAC–IP 对与绑定项不匹配的数据包。仅当 `arp-inspection` 设置为 `yes` 时，该属性才生效。 |
| **trusted-dhcpv6** (*yes \| no*；默认：**no**) | 启用时，允许通过该端口将 DHCPv6 数据包转发至 DHCP Server。主要用于防止未经授权的服务器向用户提供恶意信息。仅当 `dhcpv6-snooping` 设置为 `yes` 时，该属性才生效。 |
| **trusted-ra** (*yes \| no*；默认：**no**) | 指定是否允许端口转发 IPv6 Router Advertisement 消息；连接至合法路由器的端口设置为 **yes**，阻止未经授权来源的端口设置为 **no**。仅当 `ra-guard` 设置为 `yes` 时，该属性才生效。 |
| **unknown-multicast-flood** (*yes \| no*；默认：**yes**) | 更改网桥端口的组播泛洪选项，且仅控制出口流量。启用时，网桥允许将组播数据包泛洪至指定网桥端口；禁用时，网桥限制将组播流量泛洪至指定网桥端口。该设置影响所有组播流量，包括非 IP、IPv4、IPv6 以及链路本地组播范围（例如 224.0.0.0/24 和 ff02::1）。<br/> 注意，当 <code>igmp-snooping</code> 启用且检测到 IGMP/MLD 查询器时，网桥将自动限制未知 IP 组播泛洪，因此 IGMP/MLD snooping 配置不强制要求该设置。<br/> 与 <code>igmp-snooping</code> 一起使用该设置时，网桥端口上唯一允许的组播流量是 MDB 表中的已知组播。 |
| **unknown-unicast-flood** (*yes \| no*；默认：**yes**) | 更改网桥端口的未知单播泛洪选项，且仅控制出口流量。启用时，网桥允许将未知单播数据包泛洪至指定网桥端口；禁用时，网桥限制将未知单播流量泛洪至指定网桥端口。<br/> 如果主机表中未学习到某个 MAC 地址，则该流量被视为未知单播流量，并泛洪至所有端口。一旦收到网桥端口上的数据包，源 MAC 地址即被添加到网桥主机表，MAC 地址学习过程随即完成。由于网桥必须至少在网桥端口上收到一个数据包才能学习 MAC 地址，建议使用静态网桥主机项，避免在 MAC 地址学习完成前数据包被丢弃。 |

:::info
RouterOS 每个网桥最多可处理 1024 个桥接接口；该上限是固定的，无法修改。如果尝试将更多接口添加为网桥端口，可能会导致不可预测的行为。
:::

### 示例 {#example-1}

此示例演示如何将以太网端口添加到现有网桥接口，以创建简单的二层交换配置。将 **ether1** 和 **ether2** 添加到 **bridge1** 后，这些物理端口便成为同一交换网段的一部分，连接到任一端口的设备可以像在同一 LAN 中一样相互通信。

首先，将各端口添加到网桥接口：

```ros
[admin@MikroTik] /interface/bridge/port/add bridge=bridge1 interface=ether1
[admin@MikroTik] /interface/bridge/port/add bridge=bridge1 interface=ether2
```

通过显示网桥端口表来验证配置：

```ros
[admin@MikroTik] /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE       BRIDGE       HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     ether1          bridge1      yes  100     0x80         10                 10       none
 1     ether2          bridge1      yes  200     0x80         10                 10       none
```

输出结果确认两个端口现已桥接在一起。**H** 标志表示硬件卸载已启用，即由交换芯片负责转发数据包，以获得最佳性能。每个端口的默认 PVID（端口 VLAN ID）分别为 100 和 200，且均使用标准 STP 优先级 0x80。

### 接口列表 {#interface-lists}

从 RouterOS v6.41 开始，接口列表可以作为网桥端口添加并进行排序。接口列表将多个接口分组，从而简化防火墙规则的配置。以下示例演示如何将接口列表添加到网桥：

```ros
/interface/list
add name=LAN1
add name=LAN2
/interface/list/member
add interface=ether1 list=LAN1
add interface=ether2 list=LAN1
add interface=ether3 list=LAN2
add interface=ether4 list=LAN2
/interface/bridge/port
add bridge=bridge1 interface=LAN1
add bridge=bridge1 interface=LAN2
```

将接口列表添加到网桥后，列表中的各个端口会显示为动态端口条目：

```ros
[admin@MikroTik] /interface/bridge/port> pr
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE       BRIDGE       HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     LAN1            bridge1      yes    1     0x80         10                 10       none
 1  D  ether1          bridge1      yes    1     0x80         10                 10       none
 2  D  ether2          bridge1      yes    1     0x80         10                 10       none
 3     LAN2            bridge1      yes    1     0x80         10                 10       none
 4  D  ether3          bridge1      yes    1     0x80         10                 10       none
 5  D  ether4          bridge1      yes    1     0x80         10                 10       none
```

可以使用 `move` 命令重新排列接口列表的显示顺序。第二个参数指定所选接口列表应放置在其之前的位置。以下示例演示如何对接口列表进行排序：

```ros
[admin@MikroTik] > /interface/bridge/port/move 3 0
[admin@MikroTik] > /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE       BRIDGE       HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     LAN2            bridge1      yes    1     0x80         10                 10       none
 1  D  ether3          bridge1      yes    1     0x80         10                 10       none
 2  D  ether4          bridge1      yes    1     0x80         10                 10       none
 3     LAN1            bridge1      yes    1     0x80         10                 10       none
 4  D  ether1          bridge1      yes    1     0x80         10                 10       none
 5  D  ether2          bridge1      yes    1     0x80         10                 10       none
```

:::warning
使用 `move` 命令时，第二个参数表示“before id”位置，它决定了所选接口列表将被移动到何处。如果将第一个接口列表移动到第二个接口列表的位置，该命令不会产生任何效果，因为第一个列表本来就已经位于第二个列表之前。
:::

### VLAN 表中的接口列表 {#interface-lists-in-vlan-table}

从 RouterOS 7.17 开始，网桥 VLAN 表中的 `tagged` 和 `untagged` 属性可以使用接口列表。该增强功能让 VLAN 到端口的分配更加灵活：只需修改接口列表成员，而无需逐一更新每个网桥 VLAN 条目。

如果为 `tagged` 和 `untagged` 指定了不同的接口列表，且接口成员之间存在重叠，则 `untagged` 列表优先。可以使用 `print` 命令，通过 `current-tagged` 和 `current-untagged` 属性查看当前接口配置。

以下示例演示如何将新接口添加到现有接口列表，从而自动更新网桥端口和 VLAN 表，而无需直接修改这些菜单中的设置：

```ros
/interface/list
add name=vlan10_untagged
add name=vlan20_untagged
add name=vlan_tagged
/interface/list/member
add interface=ether2 list=vlan10_untagged
add interface=ether3 list=vlan10_untagged
add interface=ether4 list=vlan20_untagged
add interface=sfp-sfpplus1 list=vlan_tagged
/interface/bridge
add frame-types=admit-only-vlan-tagged name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 frame-types=admit-only-untagged-and-priority-tagged interface=vlan10_untagged pvid=10
add bridge=bridge1 frame-types=admit-only-untagged-and-priority-tagged interface=vlan20_untagged pvid=20
add bridge=bridge1 frame-types=admit-only-vlan-tagged interface=vlan_tagged
/interface/bridge/vlan
add bridge=bridge1 tagged=vlan_tagged vlan-ids=10
add bridge=bridge1 tagged=vlan_tagged vlan-ids=20

[admin@MikroTik] /interface/bridge/port/print 
Flags: D - DYNAMIC; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#    INTERFACE        BRIDGE   HW   PVID  PRIORITY  HORIZON
0    vlan10_untagged  bridge1  yes    10  0x80      none   
1 DH ether2           bridge1  yes    10  0x80      none   
2 DH ether3           bridge1  yes    10  0x80      none   
3    vlan20_untagged  bridge1  yes    20  0x80      none   
4 DH ether4           bridge1  yes    20  0x80      none   
5    vlan_tagged      bridge1  yes     1  0x80      none   
6 DH sfp-sfpplus1     bridge1  yes     1  0x80      none   

[admin@MikroTik] /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1        10                  ether2          
                                       ether3          
;;; added by pvid
1 D bridge1        20                  ether4          
2   bridge1        10  sfp-sfpplus1                    
3   bridge1        20  sfp-sfpplus1                 

# make necessary changes to interface list members:
/interface/list/member/add list=vlan20_untagged interface=ether5
/interface/list/member/add list=vlan_tagged interface=sfp-sfpplus2 

# verify changes in bridge port and vlan menus:
[admin@MikroTik] > /interface/bridge/port/print 
Flags: D - DYNAMIC; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#    INTERFACE        BRIDGE   HW   PVID  PRIORITY  HORIZON
0    vlan10_untagged  bridge1  yes    10  0x80      none   
1 DH ether2           bridge1  yes    10  0x80      none   
2 DH ether3           bridge1  yes    10  0x80      none   
3    vlan20_untagged  bridge1  yes    20  0x80      none   
4 DH ether4           bridge1  yes    20  0x80      none   
5 DH ether5           bridge1  yes    20  0x80      none   
6    vlan_tagged      bridge1  yes     1  0x80      none   
7 DH sfp-sfpplus1     bridge1  yes     1  0x80      none   
8 DH sfp-sfpplus2     bridge1  yes     1  0x80      none   

[admin@MikroTik] > /interface/bridge/vlan/print 
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1        10                  ether2          
                                       ether3          
;;; added by pvid
1 D bridge1        20                  ether4          
                                       ether5          
2   bridge1        10  sfp-sfpplus1                    
                       sfp-sfpplus2                    
3   bridge1        20  sfp-sfpplus1                    
                       sfp-sfpplus2                    
```

### 网桥端口监控 {#bridge-port-monitoring}

要监控网桥端口的当前状态，请使用 `monitor` 命令。

**子菜单：** `/interface/bridge/port/monitor`

| 属性 | 说明 |
| :-- | :-- |
| **actual-path-cost** (*integer: 1..200000000*) | 显示实际端口路径开销。该值可手动设置，也可根据接口速率和 `port-cost-mode` 设置自动确定。 |
| **declared-vlan-ids** (*integer 1..4094*) | 接口通过 [MVRP Protocol](/docs/bridging-and-switching#mvrp) 声明的 VLAN。 |
| **designated-bridge-id** (*priority.MAC address*) | 显示指定桥标识符，该值由端口的优先级向量确定。 |
| **designated-cost** (*integer*) | 显示指定根路径开销，该值由端口的优先级向量确定。 |
| **designated-internal-cost** (*integer*) | 显示指定内部根路径开销，该值由端口的优先级向量确定。 |
| **designated-message-age**(*time)* | 显示指定消息年龄，该值由端口的优先级向量确定。 |
| **designated-max-age** (*time)* | 显示指定最大年龄，该值由端口的优先级向量确定。BPDU 数据包可通过的网桥数量由 `max-message-age` 参数指定。 |
| **designated-port-id** (*priority*.*integer*) | 显示指定端口标识符，该值由端口的优先级向量确定。 |
| **designated-remaining-hops** (*integer*) | 显示指定剩余跳数，该值由端口的优先级向量确定。表示数据包在到达目的地之前允许经过的跳数。 |
| **discard-transitions** (*integer*) | 计数器，记录端口进入丢弃状态的次数。 |
| **edge-port** (*yes \| no*) | 端口是否为边缘端口。 |
| **edge-port-discovery** (*yes \| no*) | 端口是否设置为自动检测边缘端口。 |
| **external-fdb** (*yes \| no*) | 是否使用注册表代替转发数据库。 |
| **forwarding** (*yes \| no*) | 显示端口是否未被 (R/M)STP 阻塞。 |
| **forward-transitions** (*integer*) | 计数器，记录端口进入转发状态的次数。 |
| **hw-offload-group** (*switchX*) | 端口使用的交换芯片。 |
| **interface** (*name*) | 接口名称。 |
| **last-topology-change** (*time)* | 最近拓扑变化计时器，记录自上次变化以来经过的时间。 |
| **learning** (*yes \| no*) | 显示端口是否能够学习 MAC 地址。 |
| **multicast-router** (*yes \| no*) | 显示端口上是否检测到组播路由器。仅当启用 `igmp-snooping` 时才显示该监控值。 |
| **registered-vlan-ids** (*integer 1..4094*) | 接口通过 [MVRP Protocol](/docs/bridging-and-switching#mvrp) 注册的 VLAN。 |
| **port-id** (*priority*.*integer*) | 在 Spanning Tree Protocol 中，每个端口都有唯一的端口标识符。优先级[十六进制] + 端口号。 |
| **point-to-point-port** (*yes \| no*) | 端口是否以全双工（yes）或半双工（no）方式连接到网桥端口。 |
| **role** (*designated \| root-port \| alternate \| backup \| disabled*) | (R/M)STP 算法分配的端口角色： <br/><ul><li><span className="ros-icon-success"><code>disabled-port</code></span> - 已禁用或未激活的端口。</li><li><span className="ros-icon-success"><code>root-port</code></span> - 朝向根桥且具有通往根桥的最佳（最低开销）路径的端口。每个网桥仅选举一个根端口（根桥本身除外）。</li><li><span className="ros-icon-success"><code>alternative-port</code></span> - 朝向根桥但不会转发流量的端口。如果当前根端口发生故障，该端口提供通往根桥的备用路径。</li><li><span className="ros-icon-success"><code>designated-port</code></span> - 背向根桥并将流量从根桥转发到下游设备的端口。</li><li><span className="ros-icon-success"><code>backup-port</code></span> - 背向根桥但会转发流量的端口。该端口在同一网段上作为指定端口的备用。</li></ul> 在 RouterOS 中，<strong>role</strong> 监控属性即使启用了 STP 模式也会显示 RSTP 角色，例如 <code>alternate-port</code> 和 <code>backup-port</code>。虽然这在技术上并不正确，但不会影响 STP 的运行。这是因为 STP 对所有阻塞端口的处理方式相同，不区分其用途（例如作为潜在的备用路径）。显示的角色只是 RSTP 功能的反映，在使用 STP 时没有实际影响。详情请参阅 <a href="/docs/bridging-and-switching/user-guides/spanning-tree-protocol#stp-and-rstp">STP 和 RSTP 页面</a>。 |
| **root-path-cost** (*integer*) | 通往根桥的路径总开销。 |
| **sending-rstp** (*yes \| no*) | 端口是否使用 RSTP 或 MSTP BPDU 类型。当启用了 RSTP/MSTP 的端口收到 STP BPDU 时，端口将转换为 STP 类型。此设置**并不**表示 BPDU 是否实际发送。 |
| **status** (*in-bridge \| inactive*) | 端口状态：<ul><li><span className="ros-icon-success"><code>in-bridge</code></span> - 端口已启用</li><li><span className="ros-icon-success"><code>inactive</code></span> - 端口已禁用。</li></ul> |
| **tx-rx-bpdu** (*integer*) | BPDU 消息发送/接收计数器。 |
| **tx-rx-tc** (*integer*) | 已发送/接收的拓扑变化消息。 |
| **topology-changes** (*integer*) | 拓扑变化计数器。 |

```ros
[admin@MikroTik] /interface/bridge/port/monitor [find interface=ether1] 
                  interface: ether1                  
                     status: in-bridge               
                    port-id: 0x80.1                  
                       role: root-port               
                  edge-port: no                      
        edge-port-discovery: yes                     
        point-to-point-port: yes                     
               external-fdb: no                      
               sending-rstp: yes                     
                   learning: yes                     
                 forwarding: yes                     
           actual-path-cost: 20000                   
    internal-root-path-cost: 20000                   
       designated-bridge-id: 0x1000.2C:C8:1B:FF:92:F4
   designated-internal-cost: 0                       
         designated-port-id: 0x80.1                  
  designated-remaining-hops: 20                      
                 tx-rx-bpdu: 3/63                    
        discard-transitions: 0                       
        forward-transitions: 1                       
                   tx-rx-tc: 2/0                     
           topology-changes: 1                       
       last-topology-change: 2m5s                    
           multicast-router: no                      
           hw-offload-group: switch1                 
          declared-vlan-ids: 1                       
        registered-vlan-ids: 1                       
```

## 主机表 {#hosts-table}

---

主机表显示已在网桥接口上学习到的 MAC 地址。该表还显示各种标志，这些标志提供有关每个主机条目的附加信息。通过 `/interface/bridge/host` 子菜单访问主机表。

**子菜单：** `/interface/bridge/host`

| 属性 | 说明 |
| :-- | :-- |
| **bridge**（*只读：name*） | 主机条目所属的网桥 |
| **disabled**（*只读：flag*） | 表示静态主机条目是否已禁用 |
| **dynamic**（*只读：flag*） | 表示主机是否为动态学习 |
| **external**（*只读：flag*） | 表示主机是否从外部表学习，例如交换芯片或 Wireless 注册表。在硬件卸载的桥接端口上添加的静态主机条目不显示此标志 |
| **invalid**（*只读：flag*） | 表示主机条目是否无效。对于已移除接口上的静态配置主机，可能出现此标志 |
| **local**（*只读：flag*） | 表示主机条目是否由网桥自身创建，这会显示所有本地接口 |
| **mac-address**（*只读：MAC address*） | 主机的 MAC 地址 |
| **on-interface**（*只读：name*） | 主机连接的桥接端口 |

### 监控 {#monitoring}

要查看活动主机表，请使用 `print` 命令。该表显示已在网桥接口上学习到的所有 MAC 地址，以及标志指示和连接详情。

```ros
[admin@MikroTik] /interface/bridge/host/print
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE            BRIDGE
0   D   B8:69:F4:C9:EE:D7      ether1                  bridge1
1   D   B8:69:F4:C9:EE:D8      ether2                  bridge1
2   DL  CC:2D:E0:E4:B3:38      bridge1                 bridge1
3   DL  CC:2D:E0:E4:B3:39      ether2                  bridge1
```

输出如下：

- **D** 标志：动态学习到的 MAC 地址
- **DL** 标志：本地接口 MAC 地址（网桥本身及其端口接口）
- **VID**：与主机条目关联的 VLAN ID
- **ON-INTERFACE**：学习到该主机的网桥端口
- **BRIDGE**：该主机所属的网桥接口

### 静态条目 {#static-entries}

网桥主机表支持静态 MAC 地址条目配置。静态条目适用于两个主要场景：将特定流量引导至指定端口，以及通过禁用动态 MAC 学习并仅依赖预配置的静态条目来保障设备资源安全。

下表列出了静态 MAC 地址条目的所有可配置参数：

**子菜单：** `/interface/bridge/host`

| 属性 | 说明 |
| :-- | :-- |
| **bridge**（*name*；默认值：**none**） | 该 MAC 地址分配到的网桥接口。 |
| **disabled**（*yes \| no*；默认值：**no**） | 启用或禁用静态 MAC 地址条目。 |
| **interface**（*name*；默认值：**none**） | 该 MAC 地址流量转发到的接口名称。 |
| **mac-address**（*MAC address*；默认值：） | 要以静态方式添加到主机表的 MAC 地址。 |
| **vid**（*integer: 1..4094*；默认值：） | 与该静态 MAC 地址条目关联的 VLAN ID。 |

**示例：** 要将目标 MAC 地址为 **4C:5E:0C:4D:12:43** 的全部流量仅通过 **ether2** 转发，请使用以下命令：

```ros
/interface/bridge/host
add bridge=bridge1 interface=ether2 mac-address=4C:5E:0C:4D:12:43
```

## 组播表 {#multicast-table}

---

组播表显示通过 IGMP/MLD 监听学习到的组播组成员信息。在网桥上启用 IGMP/MLD 监听后，设备会主动监视 IGMP/MLD 网络通信，以构建由活动组播组及其订阅端口成员组成的组播数据库（MDB）。随后，网桥利用这些信息，将组播流量智能地仅转发到连接了感兴趣接收设备的端口，而不是把组播流量泛洪到所有端口。

请注意，发往链路本地组播组 224.0.0.0/24 和 ff02::1 的数据包是该行为的例外——这些地址始终无限制地泛洪到所有端口和 VLAN，因为它们用于网络协议操作。

要查看当前多播数据库条目表，请在 multicast database 子菜单中执行 `print` 命令。

**子菜单：** `/interface/bridge/mdb`

| 属性 | 说明 |
| :-- | :-- |
| <strong>bridge</strong>（<em>只读：name</em>） | 显示该条目所属的网桥接口。 |
| <strong>group</strong>（*只读：*ipv4 | ipv6 |
| <strong>on-interface</strong>（<em>只读：name</em>） | 显示已加入该组播组的网桥端口。 |
| <strong>vid</strong>（<em>只读：integer</em>） | 显示该组播组的 VLAN ID，仅当启用 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时适用。 |

```ros
[admin@MikroTik] /interface/bridge/mdb/print 
Flags: D - DYNAMIC
Columns: GROUP, VID, ON-PORTS, BRIDGE
 #   GROUP              VID  ON-PORTS  BRIDGE 
 0 D ff02::2              1  bridge1   bridge1
 1 D ff02::6a             1  bridge1   bridge1
 2 D ff02::1:ff00:0       1  bridge1   bridge1
 3 D ff02::1:ff01:6a43    1  bridge1   bridge1
 4 D 229.1.1.1           10  ether2    bridge1
 5 D 229.2.2.2           10  ether3    bridge1
                             ether2           
 6 D ff02::2             10  ether5    bridge1
                             ether3           
                             ether2           
                             ether4           
```

### 静态条目 {#static-entries-1}

自 RouterOS 7.7 版本起，可以为 IPv4 和 IPv6 组播组创建静态 MDB 条目。

**子菜单：** `/interface/bridge/mdb`

| 属性 | 说明 |
| :-- | :-- |
| **bridge**（*name*；默认：） | 将分配该 MDB 条目的网桥接口。 |
| **disabled**（*yes \| no*；默认：**no**） | 禁用或启用该静态 MDB 条目。 |
| **group**（*ipv4 \| ipv6 \| MAC address*；默认：） | IPv4、IPv6 或 MAC 组播地址。无法为链路本地组播组 224.0.0.0/24 和 ff02::1 创建静态条目，因为这些数据包始终会在所有端口和 VLAN 上泛洪。 |
| **interface**（*name*；默认：） | 组播组将被转发到的网桥端口列表。 |
| **vid**（*integer: 1..4094*；默认：） | 创建 MDB 条目所用的 VLAN ID，仅在启用 `vlan-filtering` 时生效。未指定 VLAN ID 时，该条目将以共享 VLAN 模式工作，并动态应用于特定端口的所有已定义 VLAN ID。 |

例如，要在 VLAN 10 的端口 ether2 和 ether3 上为组播组 229.10.10.10 创建静态 MDB 条目，请使用以下命令：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=229.10.10.10 interface=ether2,ether3 vid=10
```

使用 `print` 命令验证结果：

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=229.10.10.10
Columns: GROUP, VID, ON-PORTS, BRIDGE
 # GROUP         VID  ON-PORTS  BRIDGE 
12 229.10.10.10   10  ether2    bridge1
                      ether3   
```

如果某个 IPv6 组播组不需要被侦听，并且希望将其泛洪到所有端口和 VLAN，则可以在所有 VLAN 和端口（包括网桥接口本身）上创建静态 MDB 条目。使用以下命令为组播组 ff02::2 在所有 VLAN 和端口上创建静态 MDB 条目（请根据实际环境修改 `ports` 设置）：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=ff02::2 interface=bridge1,ether2,ether3,ether4,ether5

[admin@MikroTik] > /interface/bridge/mdb/print where group=ff02::2
Flags: D - DYNAMIC
Columns: GROUP, VID, ON-PORTS, BRIDGE
 #   GROUP    VID  ON-PORTS  BRIDGE 
 0   ff02::2                 bridge1
15 D ff02::2    1  bridge1   bridge1
16 D ff02::2   10  bridge1   bridge1
                   ether2           
                   ether3           
                   ether4           
                   ether5           
17 D ff02::2   20  bridge1   bridge1
                   ether2           
                   ether3           
18 D ff02::2   30  bridge1   bridge1
                   ether2           
                   ether3     
```

## 网桥硬件卸载 {#bridge-hardware-offloading}

---

如果设备带有内置交换芯片，就可以将多个端口组合在一起进行交换。网桥是一种会消耗 CPU 资源的软件功能，而网桥硬件卸载允许使用内置交换芯片以线速转发数据包。配置正确时，这有助于实现更高的吞吐量。

![HWoffloading_diagram](/img/8d426fcfc1794e99.webp)

从某个端口接收到的数据包总是先经过交换逻辑。交换逻辑决定数据包应发往哪些端口，通常依据目的 MAC 地址。硬件转发的数据包在 RouterOS 中不可见（只有统计信息会显示数据包已通过）。这是因为数据包已由交换芯片处理，从未到达 CPU。

数据包可通过交换机 CPU 端口转发到 CPU，用于管理访问、路由、防火墙规则或流量控制。这需要根据具体设备和应用场景进行配置。请查阅具体设备的手册页面：

- [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)
- [CRS1xx/2xx series switches](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)
- [Non-CRS series switches](/docs/bridging-and-switching/switch-chip-features)

:::danger
某些网桥和以太网端口属性与交换芯片设置直接相关。更改此类属性可能会触发 **交换芯片复位**，暂时禁用所有以太网端口。在生产环境中更改属性时，务必考虑这一点。此类属性包括 DHCP Snooping、IGMP Snooping、VLAN filtering、L2MTU、Flow Control 等。可触发交换芯片复位的具体设置取决于设备型号。
:::

:::warning
[CRS1xx/2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples#multiple-switch-groups) 每颗交换芯片支持多个硬件卸载网桥。其他所有设备仅支持一个。在 `/interface/bridge/port` 下使用 `hw=yes/no` 选择使用硬件卸载的网桥。
:::

以下表格列出了每种交换芯片类型下，哪些网桥功能支持硬件卸载（✓），哪些会禁用硬件卸载（✗）：

### 搭载 Marvell Prestera 交换芯片的 MikroTik 设备 {#mikrotik-devices-with-marvell-prestera-switch}

例如：CRS3xx、CRS4xx、CRS5xx、CRS8xx、CCR2116、CCR2216、RDS2216。请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering | ✓ |
| IGMP Snooping | ✓ |
| DHCP Snooping | ✓ |
| ARP Inspection | ✓ |
| IP Source Guard | ✓ |
| DHCPv6 Snooping | ✓ |
| RA Guard | ✓ |
| Bonding¹ | ✓ |
| MLAG | ✓ |
| Horizon | ✗ |

¹ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` bonding 接口支持硬件卸载。其他模式不支持硬件卸载。交换机始终使用 Layer2+Layer3+Layer4 作为发送哈希策略，更改发送哈希策略不会产生任何效果。

### 88E6393X, 88E6191X, 88E6190

例如：RB5009 系列、L009 系列、CCR2004-16G-2S+。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering¹ | ✓ |
| IGMP Snooping² | ✓ |
| DHCP Snooping² | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| Bonding³ | ✓ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 不支持 `ether-type=0x88a8` 或 `ether-type=0x9100`（仅支持默认的 `ether-type=0x8100`）。不支持 `tag-stacking=yes`。使用这些功能会禁用硬件卸载。  
² 不支持 QinQ，仅解析第一个 VLAN 标签。带双标签的 DHCP 或 IGMP 数据包可能会被错误处理。  
³ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` bonding 接口支持硬件卸载。其他模式不支持硬件卸载。仅限于 Layer2 发送哈希，更改发送哈希策略不会产生任何效果。

### MT7621, MT7531, EN7523, RTL8367

例如：hEX S、hAP ax lite、hEX Refresh、RBM33G、RB4011、RB1100AHx4。请参阅 [交换芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering¹ | ✓ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 不支持 `ether-type=0x88a8` 或 `ether-type=0x9100`（仅支持默认的 `ether-type=0x8100`）。不支持 `tag-stacking=yes`。使用这些功能会禁用 HW offload。

### CRS1xx/CRS2xx series

例如：CRS105，CRS106，CRS109，CRS112，CRS125，CRS210，CRS212，CRS226。参阅 [CRS1xx/2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| IGMP Snooping¹ | ✓ |
| DHCP Snooping¹ | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 在 VLAN 交换配置中，该功能无法正常工作。

### QCA8337, Atheros8327, Atheros8316

例如：RB3011、RB1100AHx2、RB850Gx2、cAP ac、wAP ac、Audience、mANTBox、CCR1009。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| DHCP Snooping¹ | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 在 VLAN 交换配置中，该功能无法正常工作。

### Atheros8227, Atheros7240

例如：hAP lite、hEX lite、PowerBox、wsAP ac lite、RBmAP2nD。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | 硬件卸载 |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

### IPQ-PPE, QCA8386, PIPE 98PX1012

例如：hAP ax 系列、cAP ax、Chateau ax 系列、hAP be³ Media、CCR2004-1G-12S+2XS。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

:::danger
在 **IPQ-PPE** 上使用 `protocol-mode=none` 会启用硬件卸载网桥，并可能导致问题。  
建议保持默认的 `protocol-mode=rstp` 设置，或在 `/interface/bridge/port` 下手动设置 `hw=no`，以使用非硬件卸载网桥。
:::

### 示例 {#example-2}

以下示例演示如何使用启用了硬件卸载的网桥来配置端口交换。该配置会创建一个网桥接口，并将多个以太网接口添加为网桥端口。默认使用 `hw=yes` 网桥端口设置。

```ros
/interface bridge
add name=bridge1
/interface bridge port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

检查网桥端口表中的 **H** 标志，以确认硬件卸载已启用：

```ros
[admin@MikroTik] /interface/bridge/port/print 
Flags: H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#   INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
0 H ether2     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all  
1 H ether3     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all  
2 H ether4     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all  
3 H ether5     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all  
```

## 网桥 VLAN 过滤 {#bridge-vlan-filtering}

---

网桥 VLAN 过滤支持 VLAN 感知的二层转发，并允许在网桥内修改 VLAN 标签。该功能使网桥的运行方式更接近传统以太网交换机，并有助于解决将 VLAN 接口加入网桥时可能出现的生成树兼容性问题。强烈建议配置网桥 VLAN 过滤，以符合 STP（IEEE 802.1D）和 RSTP（IEEE 802.1W）标准；在 RouterOS 中必须启用 MSTP（IEEE 802.1s）支持。

VLAN 的主要设置是 `vlan-filtering`，它全局控制网桥的 VLAN 感知和 VLAN 标签处理。当 `vlan-filtering` 设置为 `no` 时，网桥会忽略 VLAN 标签，以共享 VLAN 学习（SVL）模式运行，并且无法修改数据包的 VLAN 标签。启用 `vlan-filtering` 会激活所有与网桥 VLAN 相关的功能，并切换为独立 VLAN 学习（IVL）模式。除了将端口加入二层转发之外，网桥本身也充当接口，因此具有端口 VLAN ID（pvid）。

:::warning
目前，配备 Marvell Prestera 交换机以及 RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531 和 EN7523 交换芯片的 MikroTik 设备（自 RouterOS v7 起）可以同时使用网桥 VLAN 过滤和硬件卸载。启用网桥 VLAN 过滤后，其他设备无法利用内置交换芯片的优势。这些设备应按照《Basic VLAN switching guide》中描述的方法进行配置。使用不当的配置方法可能会导致网络出现吞吐量问题。
:::

### 网桥 VLAN 表 {#bridge-vlan-table}

网桥 VLAN 表定义每个 VLAN 的端口成员关系，并指定出站流量的 VLAN 标签操作。配置为 `tagged` 的端口会发送带有相应 VLAN ID 的帧，而配置为 `untagged` 的端口会在发送帧前移除 VLAN 标签。`frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 的网桥端口，会自动作为 untagged 端口添加到其配置的 PVID 中。

**子菜单：** `/interface/bridge/vlan`

| 属性 | 描述 |
| :-- | :-- |
| <strong>bridge</strong> (<em>name</em>；默认：<strong>none</strong>) | 该 VLAN 条目适用的网桥接口。 |
| <strong>disabled</strong> (<em>yes</em> | <em>no</em>；默认：<strong>no</strong>) |
| <strong>tagged</strong> (<em>interface</em>；默认：<strong>none</strong>) | 发送带 VLAN 标签的数据帧的接口或 <a href="/docs/cli-reference/interface/list">接口列表</a>。该设置接受逗号分隔的值，例如 <code>tagged=ether1,ether2</code>。 |
| <strong>untagged</strong> (<em>interface</em>；默认：<strong>none</strong>) | 发送不带 VLAN 标签的数据帧的接口或 <a href="/docs/cli-reference/interface/list">接口列表</a>。该设置接受逗号分隔的值，例如 <code>untagged=ether3,ether4</code>。 |
| <strong>vlan-ids</strong> (<em>integer 1..4094</em>；默认：<strong>1</strong>) | 此端口配置的 VLAN ID 或 VLAN ID 列表。该设置接受 VLAN ID 范围和逗号分隔的值，例如 <code>vlan-ids=100-115,120,122,128-130</code>。 |

:::danger
`vlan-ids` 参数可以指定 VLAN 集合或范围，但仅应将其用于带标签端口配置。当为接入端口配置指定多个 VLAN 时，无论 PVID 值如何，带标签数据包都可能通过错误的接入端口以不带标签数据包的形式发送。
:::

:::warning
使用网桥 VLAN 过滤时，确保所有必需的接口都已添加到网桥 VLAN 表。

要使路由功能在同一设备上通过使用网桥 VLAN 过滤的端口正常工作，必须允许访问网桥接口（当使用硬件卸载的 VLAN 过滤时，这包括 switch-cpu 端口）。可以手动将网桥接口本身作为带标签端口添加到 VLAN 表来完成此操作。自 RouterOS v7.16 起，将 VLAN 接口添加到启用了 VLAN 过滤的网桥时，会自动完成此操作（在 `/interface/bridge/vlan` 菜单下会出现一条注释为“added by vlan on bridge”的动态条目）。更多示例请参阅 VLAN 间路由和管理访问章节。

自 RouterOS 7.20 起，当同一 VLAN ID 跨越多个交换芯片，或同时用于硬件端口和软件端口时，会添加一条名为“added by switch-cpu”的动态带标签条目。
:::

:::danger
允许访问 CPU 时，即允许从特定端口访问路由器/交换机本身。这并不总是可取。当允许从特定 VLAN ID 和端口访问 CPU 时，请确保实施适当的防火墙过滤规则以保护设备。使用防火墙过滤规则仅允许访问所需服务。
:::

:::warning
配置不当的网桥 VLAN 过滤可能导致安全问题。在生产环境中部署设备之前，请确保完全了解[网桥 VLAN 表](/docs/bridging-and-switching/user-guides/bridge-vlan-table)的工作方式。
:::

### 网桥端口设置 {#bridge-port-settings}

每个网桥端口都有多个与 VLAN 相关的设置，用于控制未标记 VLAN 的成员关系、VLAN 标记与去标记行为，以及基于 VLAN 标记是否存在的数据包过滤。

**子菜单：** `/interface/bridge/port`

| 属性 | 说明 |
| :-- | :-- |
| <strong>frame-types</strong> (<em>admit-all</em> | <em>admit-only-untagged-and-priority-tagged</em> |
| <strong>ingress-filtering</strong> (<em>yes</em> | <em>no</em>; 默认：<strong>yes</strong>) |
| <strong>pvid</strong> (<em>整数：1..4094</em>; 默认：<strong>1</strong>) | 端口 VLAN ID（pvid）指定未标记的入站流量分配到哪个 VLAN。仅当 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。 |
| <strong>tag-stacking</strong> (<em>yes</em> | <em>no</em>; 默认：<strong>no</strong>) |

### 网桥主机表 {#bridge-host-table}

网桥主机表显示在网桥接口上学习到的 MAC 地址。启用 vlan-filtering 后，该表还会显示每个学习到的 MAC 地址关联的 VLAN ID，从而启用独立 VLAN 学习（IVL）模式。

```ros
[admin@MikroTik] > /interface/bridge/host/print where !local 
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE       BRIDGE
0   D   CC:2D:E0:E4:B3:AA  300 ether3             bridge1
1   D   CC:2D:E0:E4:B3:AB  400 ether4             bridge1
```

### VLAN 示例：Trunk 端口与 Access 端口 {#vlan-example-trunk-and-access-ports}

本节演示如何配置基本的 VLAN 环境：一个 trunk 端口和多个 access 端口。trunk 端口（ether2）在交换机之间或至路由器之间承载带标签的 VLAN 流量，而 access 端口（ether6、ether7、ether8）用于连接终端设备，并使用不带标签的 VLAN 流量。

![access_ports](/img/dcbdce357964f958.webp)

#### 步骤 1：创建网桥接口 {#step-1-create-the-bridge-interface}

创建一个禁用了 `vlan-filtering` 的网桥接口。这一点很重要，因为启用 VLAN 过滤会立即限制流量，可能在配置完成之前就使你无法访问设备。有关在 VLAN 配置期间管理设备访问权限的详细信息，请参阅[管理访问配置](#management-access-configuration)一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### 步骤 2：添加网桥端口并配置 PVID {#step-2-add-bridge-ports-and-configure-pvid}

将物理接口添加到网桥，并为接入端口配置端口 VLAN ID（pvid）。pvid 决定未标记流量进入网桥时被分配到哪个 VLAN。`frame-types` 设置控制每个端口接受的流量类型：仅带标签、仅不带标签，或两者。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

#### 步骤 3：创建网桥 VLAN 表条目 {#step-3-create-bridge-vlan-table-entries}

创建网桥 VLAN 表条目。trunk 端口（ether2）必须配置为带标签成员，这意味着它将发送和接收带有 VLAN 标签的帧。接入端口会根据其 pvid 设置自动添加为不带标签成员，因此只需在每个 VLAN 条目中指定带标签端口。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=200
add bridge=bridge1 tagged=ether2 vlan-ids=300
add bridge=bridge1 tagged=ether2 vlan-ids=400
```

#### 步骤 4：启用 VLAN 过滤 {#step-4-enable-vlan-filtering}

配置完所有 VLAN 设置后，在网桥上启用 VLAN 过滤，以激活 VLAN 功能。

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

#### 步骤 5：（可选）拒绝未标记流量 {#step-5-optional-reject-untagged-traffic}

作为可选的安全措施，可通过更改 frame-type 将网桥设置为拒绝未标记流量。这样可避免使用默认的 VLAN 1（pvid=1），并确保仅接受正确标记的流量。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

### VLAN 示例 - Trunk 和 Hybrid 端口 {#vlan-example---trunk-and-hybrid-ports}

![hybrid_ports](/img/90b987271e134d95.webp)

创建网桥并禁用 `vlan-filtering`，以免在 VLAN 完全配置完成之前失去对路由器的访问。如需对网桥进行管理访问，请参阅[管理访问配置](/docs/bridging-and-switching#management-access-configuration)一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

添加网桥端口，并在混合 VLAN 端口上指定 `pvid`，以便将未标记流量分配到目标 VLAN。在 ether2 上使用 `frame-types` 设置仅接受带标记的数据包。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200
add bridge=bridge1 interface=ether7 pvid=300
add bridge=bridge1 interface=ether8 pvid=400
```

添加 Bridge VLAN 条目，并在其中指定带标记端口。在此示例中，ether6、ether7、ether8 端口也会执行出方向 VLAN 标记，从而将它们变为混合端口。`frame-types` 设置为 `admit-all` 的网桥端口会自动作为 `pvid` VLAN 的未标记端口添加。

```ros
/interface/bridge/vlan 
add bridge=bridge1 tagged=ether2,ether7,ether8 vlan-ids=200
add bridge=bridge1 tagged=ether2,ether6,ether8 vlan-ids=300
add bridge=bridge1 tagged=ether2,ether6,ether7 vlan-ids=400
```

最后，VLAN 配置完成后，启用 Bridge VLAN Filtering。

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

可选步骤：在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的无标签 VLAN 1（`pvid=1`）。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

:::danger
无需将接入端口添加为无标签端口，因为系统会将其作为无标签端口动态添加，并带有 `pvid` 中指定的 VLAN ID；只需将 Trunk 端口指定为带标签端口即可。所有设置了相同 `pvid` 的端口都将以单条条目添加为无标签端口。必须考虑到网桥本身也是一个端口，同样具有 `pvid` 值；这意味着对于具有相同 `pvid` 的端口，网桥端口也会被添加为无标签端口。可以通过以下方式规避此行为：为所有端口（包括 Trunk 端口和网桥本身）设置不同的 `pvid`，或者将 `frame-type` 设置为 `accept-only-vlan-tagged`。
:::

### VLAN 示例：通过网桥进行 InterVLAN 路由 {#vlan-example---intervlan-routing-by-bridge}

![vlan_routing](/img/f659d62947a98802.webp)

创建网桥并禁用 `vlan-filtering`，以免在 VLAN 完全配置完成之前失去对路由器的访问。如需对网桥进行管理访问，请参阅[管理访问配置](/docs/bridging-and-switching#management-access-configuration)一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

添加网桥端口，并为 VLAN 接入端口指定 `pvid`，将其未标记流量划分到目标 VLAN。使用 `frame-types` 设置仅接受未标记数据包。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

添加 Bridge VLAN 条目，并在其中指定带标签端口。在本示例中，**bridge1** 接口是 VLAN 中继，将进一步转发流量以进行 VLAN 间路由。将 `frame-types` 设置为 `admit-only-untagged-and-priority-tagged` 的网桥端口，会自动作为 `pvid` VLAN 的未标记端口添加。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 vlan-ids=200
add bridge=bridge1 tagged=bridge1 vlan-ids=300
add bridge=bridge1 tagged=bridge1 vlan-ids=400
```

在 **bridge1** 上配置 VLAN 接口，以允许在路由层面处理带标签的 VLAN 流量，并设置 IP 地址，确保按规划实现 VLAN 间路由。

```ros
/interface/vlan
add interface=bridge1 name=VLAN200 vlan-id=200
add interface=bridge1 name=VLAN300 vlan-id=300
add interface=bridge1 name=VLAN400 vlan-id=400

/ip/address
add address=20.0.0.1/24 interface=VLAN200
add address=30.0.0.1/24 interface=VLAN300
add address=40.0.0.1/24 interface=VLAN400
```

最后，VLAN 配置完成后，启用 Bridge VLAN Filtering：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

可选步骤：在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的未标记 VLAN 1（`pvid=1`）。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

自 RouterOS v7 起，部分设备可使用 L3 硬件卸载来路由流量。详情请参阅 [L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading)。

### 管理访问配置 {#management-access-configuration}

在使用网桥 VLAN 过滤的设备上，有多种方式可以设置管理访问。以下是一些最常用的方法，用于正确启用对路由器/交换机的访问。首先创建一个未启用 VLAN 过滤的网桥：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### 无 VLAN 过滤的未标记访问 {#untagged-access-without-vlan-filtering}

在网桥上未启用 VLAN 过滤，且需要通过未标记流量进行管理访问时，配置很简单。唯一必需的步骤是直接将 IP 地址分配给网桥接口本身。由于网桥在二层运行且不进行 VLAN 标记，任何进入网桥端口的未标记流量都无需额外配置即可与分配给网桥接口的 IP 地址通信。

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

当网络设计中不包含 VLAN 过滤时，此方法提供了用于管理目的访问路由器或交换机的最简单方式。

#### 不使用 VLAN 过滤的带标签访问 {#tagged-access-without-vlan-filtering}

当需要通过带标签的 VLAN 流量管理路由器/交换机，但不启用网桥 VLAN 过滤时，可使用此方法。在此场景中，会在网桥之上创建独立的 VLAN 接口，以处理带标签的管理流量。当需要通过特定 VLAN ID 访问设备，同时保持网桥配置简单直接时，此方法非常有用。

要配置带标签的管理访问，请先在网桥上创建具有所需 VLAN ID 的 VLAN 接口，然后为该 VLAN 接口分配 IP 地址。这样，路由器即可通过带标签的 VLAN 访问，同时网桥保持默认状态（未启用 VLAN 过滤）。VLAN 接口作为逻辑子接口，继承父网桥接口的 MAC 地址。

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

此配置在网桥上创建管理 VLAN（VLAN 99），使设备可通过任何承载 VLAN 99 带标签流量的端口，使用 IP 地址 192.168.99.1 访问。

#### 使用 VLAN 过滤的带标签访问 {#tagged-access-with-vlan-filtering}

在网桥上启用 VLAN 过滤且需要通过带标签流量进行管理访问的场景中，需要进行额外的配置步骤。该方法允许您通过指定端口上的带标签流量，使用特定的 VLAN ID（本示例中为 VLAN 99）访问路由器/交换机的管理接口。

首先，在网桥之上创建 VLAN 接口，并为其分配 IP 地址。该 VLAN 接口将处理带标签的管理流量：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

接下来，必须在网桥 VLAN 表中添加相应的条目，以允许在发起管理访问的端口上传输带标签流量。例如，如果需要使用 VLAN 99 的带标签流量从 **ether3**、**ether4** 和 **sfp-sfpplus1** 端口访问设备，请将 **bridge1** 接口本身加入带标签端口列表（网桥接口必须带标签，VLAN 接口才能与交换机 CPU 通信）：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3,ether4,sfp-sfpplus1 vlan-ids=99
```

在 VLAN 表配置正确后，即可在网桥上启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

此配置通过带标签的 VLAN 99 流量启用管理访问，同时保留 VLAN 过滤的安全优势。网桥接口本身也作为带标签成员包含在内，以确保 VLAN 接口与交换机 CPU 之间能够为路由和管理目的正常通信。

### 使用 VLAN 过滤时的未标记访问 {#untagged-access-with-vlan-filtering}

当启用网桥 VLAN 过滤且需要使用未标记流量访问设备时，必须确保管理 VLAN 接口使用与未标记端口 VLAN ID（通过 `pvid` 参数配置）相同的 VLAN ID。这可确保来自接入端口的未标记流量能够与路由器的管理接口正常通信。

首先，在网桥上创建 VLAN 接口并为其分配 IP 地址，方法与上一个示例相同。该 VLAN 接口将处理管理流量：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

例如，如果希望未打标签的端口 **ether2** 和 **ether3** 能够与 VLAN 99 管理接口通信，则必须为这些端口配置与管理工作 VLAN ID 相匹配的 `pvid` 值。此外，还需要将网桥接口本身作为带标签端口成员添加到 VLAN 表中，这样路由器才能处理带标签的管理流量。如果特定网络拓扑需要，也可以添加其他带标签端口（带标签端口配置的更多详细信息请参阅前面的示例）：

```ros
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan 
add bridge=bridge1 tagged=bridge1 untagged=ether2,ether3 vlan-ids=99
```

完成 VLAN 表配置后，可以在网桥上启用 VLAN filtering。这将激活所有与 VLAN 相关的功能，并开始根据 VLAN 设置过滤流量：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

#### 更改网桥接口的无标签 VLAN {#changing-untagged-vlan-for-the-bridge-interface}

如果使用 VLAN 过滤，可以通过 `pvid` 设置更改网桥接口的未标记 VLAN ID。请注意，创建可路由的 VLAN 接口并允许网桥上的带标记流量是更灵活且通常更推荐的选择。

首先，在网桥接口上创建 IP 地址。

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

例如，未标记的 **bridge1** 流量应当能够与未标记的 **ether2** 和 **ether3** 端口以及 VLAN 99 中带标记的 **sfp-sfpplus1** 端口通信。为此，应为 **bridge1**、**ether2**、**ether3** 配置相同的 `pvid`，并将 sfp-sfpplus1 添加为带标记成员。

```ros
/interface/bridge
set [find name=bridge1] pvid=99
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=bridge1,ether2,ether3 vlan-ids=99
```

之后即可启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::warning
如果不需要通过 IP 地址连接路由器/交换机，则可以跳过添加 IP 地址的步骤，因为通过二层协议（例如 MAC-telnet）连接路由器/交换机在两种情况下都能正常工作。
:::

### VLAN 隧道（QinQ） {#vlan-tunneling-qinq}

自 RouterOS v6.43 起，RouterOS 网桥符合 IEEE 802.1ad，并且可以基于 Service VLAN ID（0x88a8）而非 Customer VLAN ID（0x8100）来过滤 VLAN ID。可以套用与 IEEE 802.1Q VLAN 过滤相同的原则（可沿用相同的设置示例）。下面是常见 **提供商网桥** 的拓扑：

![Provider_bridge](/img/0285416b3135c6c9.webp)

在此示例中，**R1**、**R2**、**R3** 和 **R4** 可能通过 802.1Q（CVID）发送任意带 VLAN 标记的流量，但 **SW1** 和 **SW2** 需要以某种方式隔离路由器之间的流量，使 **R1** 只能与 **R3** 通信，而 **R2** 只能与 **R4** 通信。为此，可以用 SVID 标记所有入站流量，并仅在特定端口上允许这些 VLAN。首先，在网桥上启用由 `802.1ad` 引入的服务标签 0x88a8。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x88a8
```

在此设置中，**ether1** 和 **ether2** 将作为 Access 端口（untagged），使用 `pvid` 参数为每个端口的所有入向流量打上标签，请在 **SW1** 和 **SW2** 上执行以下命令：

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200
add interface=ether2 bridge=bridge1 pvid=300
add interface=ether3 bridge=bridge1
```

在网桥 VLAN 表中指定 tagged 和 untagged 端口。请在 **SW1** 和 **SW2** 上执行以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

配置好网桥 VLAN 表后，即可启用网桥 VLAN 过滤。请在 **SW1** 和 **SW2** 上执行以下命令：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::danger
启用 vlan-filtering 会过滤掉发往 CPU 的流量。在启用 VLAN 过滤之前，应确保已设置管理端口。

请注意，如果使用的是新的 EtherType/TPID 0x88a8（service tag），并且还需要为 Service VLAN 配置 VLAN 接口，则还必须在 VLAN 接口上应用 `use-service-tag` 参数。
:::

:::danger
当配置了 `ether-type=0x8100` 时，网桥会检查外层 VLAN 标签，以确认其是否使用 EtherType `0x8100`。如果网桥收到的数据包外层标签具有不同的 EtherType，则会将该数据包标记为 `untagged`。由于 RouterOS 仅检查数据包的外层标签，因此在使用 802.1ad 协议时无法过滤 802.1Q 数据包。
:::

:::warning
目前，只有配备 Marvell Prestera 交换芯片的 MikroTik 设备能够使用 Service tag、EtherType/TPID `0x88a8` 实现硬件卸载的 VLAN 过滤。
:::

:::danger
搭载 Marvell-98DX3257 交换芯片的设备（例如 CRS354 系列）不支持在 1Gbps 以太网接口上针对其他 VLAN 类型（`0x88a8` 和 `0x9100`）进行 VLAN 过滤。
:::

### 标签堆叠 {#tag-stacking}

自 RouterOS v6.43 起，可以在任何现有 VLAN 标签之上强制添加新的 VLAN 标签。此功能可用于实现 CVID 堆叠设置，即在现有 CVID 标签之前添加 CVID（0x8100）标签。此类设置与 Provider bridge 设置非常相似。若要实现相同设置但使用多个 CVID 标签（CVID 堆叠），可以使用相同的拓扑：

![Tag_stacking](/img/ed256f307c0776d1.webp)

在此示例中，**R1**、**R2**、**R3** 和 **R4** 可能发送任意带 VLAN 标签的流量，可以是 802.1ad、802.1Q 或任何其他类型的流量，但 **SW1** 和 **SW2** 需要以某种方式隔离路由器之间的流量，使 **R1** 只能与 **R3** 通信，而 **R2** 只能与 **R4** 通信。为此，可以用新的 CVID 标签标记所有入站流量，并仅在某些端口上允许这些 VLAN。首先选择正确的 EtherType，然后在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x8100
```

在此设置中，**ether1** 和 **ether2** 将忽略所有现有的 VLAN 标签，并添加新的 VLAN 标签。使用 `pvid` 参数标记每个端口上的所有入站流量，并在这些端口上允许 `tag-stacking`。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200 tag-stacking=yes
add interface=ether2 bridge=bridge1 pvid=300 tag-stacking=yes
add interface=ether3 bridge=bridge1
```

在网桥 VLAN 表中指定 tagged 和 untagged 端口。只需指定外层标签的 VLAN ID。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

配置网桥 VLAN 表后，即可启用网桥 VLAN 过滤；只有启用该过滤，pvid 参数才会生效。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::danger
启用 vlan-filtering 会过滤掉发往 CPU 的流量；在启用 VLAN 过滤之前，应确保已设置管理端口。
:::

### MVRP

Multiple VLAN Registration Protocol (MVRP) 是一种基于 Multiple Registration Protocol (MRP) 的协议，允许向桥接 LAN 的其他成员注册属性（对于 MVRP，即 VLAN ID）。

MRP 应用可以做出或撤销属性声明，从而使这些属性在其他 MRP 参与者处被注册或离开。

其工作原理如下。

MRP 由两部分组成：

- **Applicant** - 负责发送声明（或离开声明）。其行为可按端口通过 `mvrp-applicant-state` 设置进行配置，也可按 VLAN 通过 `mvrp-forbidden` 设置进行配置。
- **Registrar** - 负责注册接收到的声明。其配置可按端口通过 `mvrp-registrar-state` 设置，也可按 VLAN 通过 `mvrp-forbidden` 设置。

**注册传播：** 网桥端口上收到的注册会动态地将该特定端口变为带标签的 VLAN 成员。此外，与该注册关联的属性会以声明的形式传播到所有活动（转发）的网桥端口。

**声明操作：** 在 MVRP 中，已配置的 VLAN 会在每个端口上声明，但只有当从 LAN 收到声明时，才会将它们配置为这些 VLAN 的成员（Registrar 将注册该 VLAN）。从终端站点的角度看，单个声明会在整个 LAN 的每个上游端口上被注册。当另一个终端站点声明同一属性时，两个（或更多）终端站点之间会建立一条注册路径，见下图。

MVRP 有助于在网桥网络中动态传播 VLAN 信息，并仅在需要的端口上配置 VLAN。这样可以通过避免不必要的流量泛洪来提高网络效率。

如前所述，MVRP 仅在处于转发状态的端口上生效。在 MSTP 中，只有当端口在 VLAN 所映射到的 MSTI 中处于转发状态时，才会进行声明和注册。

点对点端口可加快注册（或离开）过程。手动配置 `point-to-point=yes` 对非以太网接口可能更有利。

![MVRP](/img/33d81c5bbb103a21.webp)

#### 属性参考 {#property-reference}

**子菜单：** `/interface/bridge`

| 属性 | 说明 |
| :-- | :-- |
| **mvrp**（*yes* \| *no*；默认值：**no**） | 为网桥启用 MVRP。该功能确保 MAC 地址 01:80:C2:00:00:21 被截获而不转发。必须启用 `vlan-filtering`。 |

**子菜单：** `/interface/bridge/port`

port 菜单可按端口分别控制申请者与注册者设置。

| 属性 | 说明 |
| :-- | :-- |
| **mvrp-applicant-state**（*non-participant \| normal-participant*；默认：**normal-participant**） | MVRP 申请者选项：<br/><ul><li><strong>non-participant</strong> - 端口不发送任何 MRP 消息；</li><li><strong>normal-participant </strong>- 端口正常参与 MRP 交换。</li></ul> |
| **mvrp-registrar-state**（*fixed \| normal*；默认：**normal**） | MVRP 注册者选项：<br/><ul><li><strong>fixed</strong> - 端口忽略所有 MRP 消息，并在所有已配置的 VLAN 中保持 Registered（IN）状态。</li><li><strong>normal </strong>- 端口接收 MRP 消息，并按照标准处理这些消息。</li></ul> |

要监控当前声明和注册的 VLAN ID，请使用 `monitor` 命令。

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find interface=sfp-sfpplus1]
            interface: sfp-sfpplus1
               status: in-bridge
          port-number: 1
                 role: designated-port
            edge-port: no
  edge-port-discovery: yes
  point-to-point-port: yes
         external-fdb: no
         sending-rstp: yes
             learning: yes
           forwarding: yes
     actual-path-cost: 2000
     hw-offload-group: switch1
    declared-vlan-ids: 1,10,20-21
  registered-vlan-ids: 1,10,20,30-33
```

**子菜单：** `/interface/bridge/vlan`

对于那些属于静态 VLAN 的端口，或者由端口 `pvid` 设置创建的动态无标记 VLAN 的端口，都会被当作“fixed”（固定）端口处理。这意味着注册器会忽略所有 MRP 消息，并且对这些 VLAN 保持已注册（IN）状态。

当一个 VLAN 既不是手动配置的，也不是由端口 `pvid` 设置创建的时，网桥端口上收到的注册可以动态地把该特定端口指定为带标签的 VLAN 成员。`mvrp-forbidden` 功能允许你创建一个端口列表，这些端口被限制注册特定的 VLAN ID。

静态或动态的 VLAN 将由申请方声明，除非该功能已被端口的 `mvrp-applicant-state` 或 VLAN 的 `mvrp-forbidden` 设置禁用。

| 属性 | 说明 |
| :-- | :-- |
| **mvrp-forbidden**（*interfaces*；默认值：） | 这些端口会忽略所有 MRP 消息并保持未注册（MT）状态，同时不允许申请方声明特定的 VLAN ID。 |

**子菜单：** `/interface/bridge/vlan/mvrp`

MVRP 属性菜单可用于查看 MVRP 内部属性状态，其定义参见 IEEE 802.1Q-2011。

| 属性 | 说明 |
| :-- | :-- |
| **applicant-state** | 声明属性的 Applicant 状态机。其状态可以是 VO、VP、VN、AN、AA、QA、LA、AO、QO、AP、QP 或 LO。每个状态由两个字母组成。 <br/> 第一个字母表示状态： <br/><ul><li>V—非常急切；</li><li>A—急切；</li><li>Q—安静；</li><li>L—离开。</li></ul> 第二个字母表示成员状态： <br/><ul><li>A - 活动成员；</li><li>P - 被动成员；</li><li>O - 观察者；</li><li>N - 新成员。</li></ul> 例如，VP 表示“非常急切，被动成员”。 |
| **registrar-state** | 记录其他参与者所声明属性注册状态的 Registrar 状态机。其状态可以是 IN、LV 或 MT： <br/><ul><li>IN—已注册；</li><li>LV—之前已注册，但现已超时；</li><li>MT—未注册。</li></ul> |

```ros
[admin@Mikrotik] /interface/bridge/vlan/mvrp/print where vlan-id=10
Columns: BRIDGE, PORT, VLAN-ID, REGISTRAR-STATE, APPLICANT-STATE, LAST-EVENT
 #  BRIDGE    PORT           VLAN-ID  REGISTRAR-STATE  APPLICANT-STATE  LAST-EVENT
 1  bridge67  sfp-sfpplus1        10  IN               Quiet Active     JoinIn    
 9  bridge67  sfp-sfpplus5        10  MT               Quiet Active     JoinEmpty 
17  bridge67  sfp-sfpplus9        10  MT               Quiet Active     JoinEmpty 
25  bridge67  sfp-sfpplus13       10  IN               Quiet Active     JoinIn 
```

## 快速转发 {#fast-forward}

---

Fast Forward 可在特定条件下加快数据包转发。启用 Fast Forward 后，网桥处理数据包的速度会更快，因为它可以跳过多项与网桥相关的检查，包括 MAC 学习。以下列出使 Fast Forward 生效所**必须**满足的条件：

- 网桥的 `fast-forward` 设置为 `yes`。
- 网桥仅有 2 个处于运行状态的端口。
- 两个网桥端口均支持 [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path)，且 Fast Path 在端口上以及网桥全局均处于活动状态。
- 网桥硬件卸载已禁用。
- 网桥 VLAN 过滤已禁用。
- 网桥 DHCP snooping 已禁用。
- `unknown-multicast-flood` 设置为 `yes`。
- `unknown-unicast-flood` 设置为 `yes`。
- `broadcast-flood` 设置为 `yes`。
- 网桥的 MAC 地址与其中一个网桥从属端口的 MAC 地址相同。
- 两个端口的 `horizon` 均设置为 `none`。

:::warning
Fast Forward 会禁用 MAC 学习；这是为实现更快的数据包转发而做的有意设计。MAC 学习可防止流量泛洪到多个接口，但当数据包只能通过一个接口发出时，并不需要 MAC 学习。
:::

:::danger
启用硬件卸载时，Fast Forward 会被禁用。硬件卸载生效时可达到完整的线速性能，因为它会使用内置交换芯片（如果设备上有的话）。Fast forward 使用 CPU 转发数据包。比较吞吐量结果时，会得到如下结果：硬件卸载 > Fast Forward > Fast Path > Slow Path。
:::

可以检查 Fast Forward 已处理的数据包数量：

```ros
[admin@MikroTik] /interface/bridge/settings> pr
              use-ip-firewall: no
     use-ip-firewall-for-vlan: no
    use-ip-firewall-for-pppoe: no
              allow-fast-path: yes
      bridge-fast-path-active: yes
     bridge-fast-path-packets: 0
       bridge-fast-path-bytes: 0
  bridge-fast-forward-packets: 16423
    bridge-fast-forward-bytes: 24864422
```

:::warning
如果数据包由 Fast Path 处理，则 Fast Forward 未处于活动状态。数据包计数可作为 Fast Forward 是否处于活动状态的指示。
:::

自 RouterOS 6.44 起，可以监控 Fast Forward 状态，例如：

```ros
[admin@MikroTik] /interface/bridge/monitor bridge1 
                  state: enabled
    current-mac-address: B8:69:F4:C9:EE:D7
            root-bridge: yes
         root-bridge-id: 0x8000.B8:69:F4:C9:EE:D7
         root-path-cost: 0
              root-port: none
             port-count: 2
  designated-port-count: 2
           fast-forward: yes
```

:::danger
禁用或启用 fast-forward 会暂时禁用所有网桥端口，以使设置生效。在生产环境中更改此属性时，必须考虑到这一点，因为这可能导致所有数据包被暂时丢弃。
:::

## IGMP/MLD Snooping

---

网桥支持 IGMP/MLD snooping。它控制组播流，并防止组播在不必要的端口上泛洪。其设置位于网桥菜单中，并且在每个网桥接口上独立生效。软件驱动的实现在所有搭载 RouterOS 的设备上均可工作，而配备 Marvell Prestera 交换芯片以及 88E6393X、88E6191X、88E6190 交换芯片的 MikroTik 设备还支持通过硬件卸载实现 IGMP/MLD snooping。更多详情请参阅 [IGMP/MLD snooping manual](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)。

## DHCP Snooping 和 DHCP Option 82 {#dhcp-snooping-and-dhcp-option-82}

---

DHCP Snooping 和 DHCP Option 82 由网桥支持。DHCP Snooping 是一种二层安全功能，可防止未经授权的 DHCP 服务器向用户提供恶意信息。在 RouterOS 中，可以指定哪些网桥端口为可信端口（已知 DHCP 服务器所在的位置，应转发 DHCP 报文），哪些为不可信端口（通常用于接入端口，收到的 DHCP 服务器报文将被丢弃）。DHCP Option 82 是由启用了 DHCP Snooping 的设备提供的附加信息（Agent Circuit ID 和 Agent Remote ID），用于识别设备本身和 DHCP 客户端。

![Dhcp_snooping](/img/1e3b5abc626baf0c.webp)

在本示例中，SW1 和 SW2 是启用了 DHCP Snooping 和 Option 82 的设备。首先，需要创建网桥、分配接口并标记可信端口。在 **SW1** 上使用以下命令：

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2 trusted=yes
```

对于 SW2，配置类似，但还需要将 ether1 标记为可信，因为该接口将接收已添加 Option 82 的 DHCP 报文。如果所有端口都要接收添加了 Option 82 的 DHCP 报文，则需将其标记为可信，否则这些报文将被丢弃。此外，将 ether3 添加到同一网桥，并保持该端口不可信，假设此处存在未经授权（仿冒）的 DHCP 服务器。在 **SW2** 上使用以下命令：

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge interface=ether1 trusted=yes
add bridge=bridge interface=ether2 trusted=yes
add bridge=bridge interface=ether3
```

接下来，需要启用 DHCP Snooping 并配置 Option 82。从 RouterOS 7.23 版本开始，可以使用预定义变量（例如 BRIDGEMAC、HOSTNAME、INTERFACE、VID）配置自定义 Remote ID 和 Circuit ID 值。详情请参阅 `dhcp-agent-circuit-id`、`dhcp-agent-remote-id` 属性。如果 DHCP 服务器不支持 DHCP Option 82，或者未实施任何与 Option 82 相关的策略，则此步骤并非必需。在本配置示例中，在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge
set [find where name="bridge"] dhcp-snooping=yes dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)"
```

现在，两台设备都将分析在网桥端口上收到的 DHCP 报文。**SW1** 负责添加和移除 DHCP Option 82。**SW2** 将阻止恶意 DHCP 服务器接收任何发现报文，并丢弃来自 ether3 的恶意 DHCP 服务器报文。

:::warning
目前，配备 Marvell Prestera 交换芯片以及 88E6393X、88E6191X、88E6190 交换芯片的 MikroTik 设备完全支持硬件卸载的 DHCP Snooping 和 Option 82。对于 CRS1xx 和 CRS2xx 系列交换机，可以在使用 VLAN 交换的同时使用 DHCP Snooping，但此时必须确保 DHCP 数据包通过出方向 ACL 规则携带正确的 VLAN 标签发出。其他设备能够在硬件卸载的同时使用 DHCP Snooping 和 Option 82 功能，但必须确保设备上未应用任何与 VLAN 相关的配置，否则 DHCP Snooping 和 Option 82 可能无法正常工作。请参阅 Bridge Hardware Offloading 章节中的受支持功能。
:::

:::info
从 RouterOS v7.17 开始，bonding 接口上的 DHCP snooping 支持硬件卸载。
:::

### DHCP Snooping 绑定表 {#dhcp-snooping-binding-table}

DHCP snooping 绑定数据库是由网桥生成的运行时表，用于存储连接到受信任端口的 DHCP 服务器所提供的 DHCP 租约。每个条目记录客户端的 MAC 地址、分配的 IP 地址、租约过期时间、VLAN ID，以及观察到该客户端的物理接口。网桥可利用此数据库提升安全性。具体而言，当帧到达不受信任的端口时，交换机会在转发数据包之前验证源 MAC/IP 对是否与存储的绑定匹配，从而阻止来自恶意 DHCP 服务器或伪造主机的流量，防止地址盗用攻击，并启用 IP-Source-Guard、ARP-Inspection 等功能。

DHCPv4 snooping 绑定表的当前实现基于现有的 `/interface/bridge/host` 表构建。相关 DHCP 信息从经过网桥的 DHCP 报文中获取。

:::danger
The DHCP snooping binding table is cleared whenever the bridge interface configuration is changed, including enabling the `arp-inspection` or `ip-source-guard` features. As a result, IPv4 and ARP traffic on untrusted ports is interrupted until clients obtain or renew their DHCP leases. To repopulate the binding table more quickly, disable and re-enable the untrusted Ethernet interfaces or reboot the switch.
:::

The current status of the DHCP client is indicated by the `dhcpv4-status`. The possible status values are as follows: `searching`, `requesting`, `bound`, `renewing`, `rebinding`, `expired`, and `relay-agent`. The last one can appear only when a DHCP request message is received from a DHCP client hiding behind a relay agent.

The `dhcpv4-ip` shows the IP addresses granted by DHCP servers, while the `dhcpv4-server-id` column indicates the server ID. The `dhcpv4-expires-after` column shows the time left till the end of the current lease period provided by the DHCP server to a client.

When VLAN filtering is enabled on the bridge each host is identified not only by its MAC address, but by a pair MAC - VLAN ID.

The active DHCP binding table entries in Winbox:

![FDB with DHCP binding table in Winbox](/img/a51a51d564206202.png)

The active DHCP binding table entries in console:

![FDB with DHCP binding table in console](/img/509a91e9576f9771.png)

### ARP Inspection and IP Source Guard

ARP Inspection and IP Source Guard are Layer 2 security features that use the DHCP snooping binding table to prevent address spoofing attacks. ARP Inspection validates ARP packets against the binding database, dropping any that do not match. IP Source Guard validates the source IP address of IPv4 packets, dropping those not found in a binding entry for the ingress port. On trusted ports, all ARP packets and IP traffic are forwarded without verification.

First, enable DHCP snooping on the bridge and mark the ports connected to your DHCP server as trusted:

```ros
/interface/bridge/set [find name="bridge1"] dhcp-snooping=yes
/interface/bridge/port/set [find interface=ether1] trusted=yes
```

Enable ARP inspection and designate trusted ARP ports:

```ros
/interface/bridge/set [find name="bridge1"] arp-inspection=yes
/interface/bridge/port/set [find interface=ether1] trusted-arp=yes
```

Enable IP Source Guard:

```ros
/interface/bridge/set [find name="bridge1"] ip-source-guard=yes
```

:::danger
The DHCP snooping binding table is cleared whenever the bridge interface configuration is changed, including enabling the `arp-inspection` or `ip-source-guard` features. As a result, IPv4 and ARP traffic on untrusted ports is interrupted until clients obtain or renew their DHCP leases. To repopulate the binding table more quickly, disable and re-enable the untrusted Ethernet interfaces or reboot the switch.
:::

Print the bridge host table to verify that DHCP bindings are being learned:

```ros
/interface/bridge/host/print where dhcpv4-status
```

Check the `/interface/ethernet/switch/rule` to verify switch ACL rules are applied (supported only on Marvell Prestera switch chips):

```ros
[admin@MikroTik] > /interface/ethernet/switch/rule/print 
Flags: D - DYNAMIC
0 D switch=switch1 mac-protocol=ip protocol=udp src-port=67-68 dst-port=67-68 copy-to-cpu=no redirect-to-cpu=yes mirror=no
 
1 D switch=switch1 ports=ether2,ether3,ether4 mac-protocol=arp copy-to-cpu=no redirect-to-cpu=yes mirror=no
 
2 D ;;; IPSG (Pass Untrusted)
    switch=switch1 ports=ether2 src-mac-address=D6:3F:38:20:8D:2B/FF:FF:FF:FF:FF:FF mac-protocol=ip src-address=192.168.88.8/255.255.255.255 copy-to-cpu=no redirect-to-cpu=no mirror=no
 
3 D ;;; IPSG (Pass Untrusted)
    switch=switch1 ports=ether3 src-mac-address=6C:3B:6B:EB:76:AA/FF:FF:FF:FF:FF:FF mac-protocol=ip src-address=192.168.88.9/255.255.255.255 copy-to-cpu=no redirect-to-cpu=no mirror=no
 
4 D ;;; IPSG (Drop Untrusted)
    switch=switch1 ports=ether2,ether3,ether4 mac-protocol=ip copy-to-cpu=no redirect-to-cpu=no mirror=no new-dst-ports=""
```

Look for `bridge,warning` log entries to detect blocked packets:

```ros
/log/print where topics~"bridge" and topics~"warning"

2026-07-26 12:08:29 bridge,warning ether2: dropped IP packet on untrusted port - MAC/IP does not match binding table entry (IP=192.168.88.55, MAC=6c:3b:6b:eb:76:aa)

2026-07-26 13:55:02 bridge,warning ether2: dropped ARP packet on untrusted port - unknown MAC/IP combination (src IP=192.168.88.55, MAC=6c:3b:6b:eb:76:aa)
```

## DHCPv6 Snooping / DHCPv6 Shield

DHCPv6 Snooping is a Layer2 security feature that prevents unauthorized DHCPv6 servers from providing malicious information to users. In RouterOS, you can specify which bridge ports are trusted (where the known DHCPv6 server resides and DHCPv6 messages should be forwarded) and which are untrusted (usually used for access ports, received DHCPv6 server messages will be dropped, effectively implementing DHCPv6-Shield).

The DHCPv6 Option 18 (Interface-Id) and Option 37 (Remote-Id) are additional information provided by DHCPv6 Snooping enabled devices that allow identifying the device itself and DHCPv6 clients.

IPv6 allows a more granular approach as well as flexibility with the DHCPv6 Relay agent process. Functionally, these serve the exact same purpose as IPv4's Option 82: Option 18 acts as the Circuit ID (identifying the specific port/VLAN the client is attached to), and Option 37 acts as the Remote ID (identifying the relay agent or switch hardware itself).

- Option 18 - identifies the specific interface (port) on which the client's message was received. It ensures the server knows exactly where the request came through so it can apply the correct policy.
- Option 37 - identifies the relay agent (the switch or router) itself. It contains a unique caller ID (like the DUID—DHCP Unique Identifier). It tells the server which specific device in the network is talking to it.

## RA Guard

---

The RA guard feature is intended for discarding IPv6 packets containing router advertisement (RA) messages arriving on bridge ports specified by the user as untrusted ones, thereby allowing one to prevent potential rogue RA message-based attacks or accidental network misconfiguration. When enabled, it is possible to set each bridge port either as trusted or untrusted (by default all the bridge ports are set as RA untrusted).

Here are the network scheme and core principle behind IPv6 RA Guard (Router Advertisement Guard).

![RAguard](/img/0db2c93dce1fec4d.webp)

|  |
| :-- |
| <br/><code>#Layer 2 Access Switch - enabling RA guard on the main bridge</code><br/><code>/interface/bridge</code><br/><code>add name=bridge</code><br/><code>/interface/bridge</code><br/><code>set [find where name="bridge"] ra-guard=yes</code><br/><code>/interface/bridge/port</code><br/><code>add bridge=bridge interface=etherUplink Trusted RA=yes</code><br/><code>add bridge=bridge interface=etherX</code><br/><code>add bridge=bridge interface=etherY</code><br/><code>add bridge=bridge interface=etherZ</code><br/> |

### The Problem: Why is this needed?

In IPv6, devices use ICMPv6 to auto-configure themselves.

Router Advertisements (Type 134): Routers broadcast these messages to tell hosts: "I am the gateway, and here is your network prefix."

The Threat: If a user accidentally connects a consumer router (like a home Wi-Fi router) or a malicious actor launches a tool (like `Rogue RA`) on an access port, that device will start broadcasting RAs.

The Result: Other hosts on the network will auto-configure their IPv6 addresses based on the rogue device and set the rogue device as their default gateway. This causes a Man-in-the-Middle attack or a complete denial of service.

Here is the network scheme and the core principle behind IPv6 RA Guard (Router Advertisement Guard).

### The Core Principle: "Trust vs. Untrust"

The fundamental principle of IPv6 RA Guard is logically identical to DHCP Snooping in IPv4. It creates a security boundary within the Layer 2 switch infrastructure by categorizing switch ports into two roles:

- Trusted Ports: Ports connected to legitimate, authorized IPv6 routers. These ports are allowed to send Router Advertisement (RA) packets.
- Untrusted Ports: Ports connected to end-user hosts. These ports are blocked from sending RA packets.

### Packet parsing process

For ports not configured as RA Trusted, the RA Guard parser traverses the extension header chain until it encounters a non-extension header. The parsing process and subsequent actions are governed by the following rules:

**Transport Layer Termination**: If the parser encounters a valid transport layer header—such as TCP, UDP, ESP, RSVP, or an encapsulated IPv4/IPv6 header—parsing terminates and the packet is forwarded (subject to standard bridge checks).

- Drop Conditions - The packet is discarded if:

1. It fails to contain a transport layer header.
2. The final extension header in the chain does not specify NO\_NEXT\_HEADER (59) in its "Next Header" field.
3. If the ICMP message type is found to be 134, the packet is dropped.

- Fragmentation Handling: These parsing rules apply exclusively to the first fragment of fragmented IPv6 packets. Subsequent fragments are forwarded regardless of their content, as they do not contain the protocol headers necessary for RA identification.

## Bridge Firewall

---

The bridge firewall implements packet filtering and thereby provides security functions that are used to manage data flow to, from, and through the bridge.

[Packet flow diagram](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) shows how packets are processed through the router. It is possible to force bridge traffic to go through `/ip/firewall/filter` rules (see the bridge settings).

There are two bridge firewall tables:

- **filter** - bridge firewall with three predefined chains:
  - **input** - filters packets, where the destination is the bridge (including those packets that will be routed, as they are destined to the bridge MAC address anyway).
  - **output** - filters packets, which come from the bridge (including those packets that have been routed normally).
  - **forward** - filters packets, which are to be bridged (note: this chain is not applied to the packets that should be routed through the router, just to those that are traversing between the ports of the same bridge).
- **nat** - bridge network address translation provides ways for changing source/destination MAC addresses of the packets traversing a bridge. Has two built-in chains:
  - **srcnat** - used for "hiding" a host or a network behind a different MAC address. This chain is applied to the packets leaving the router through a bridged interface.
  - **dstnat** - used for redirecting some packets to other destinations.

You can put packet marks in the bridge firewall (filter and NAT), which are the same as the packet marks in the IP firewall configured by `'/ip/firewall/mangle'`. In this way, packet marks put by the bridge firewall can be used in the 'IP firewall', and vice versa.

General bridge firewall properties are described in this section. Some parameters that differ between nat and filter rules are described in further sections.

**Sub-menu:** `/interface/bridge/filter, /interface/bridge/nat`

| Property | Description |
| :-- | :-- |
| **802.3-sap** (*integer*; Default: ) | DSAP (Destination Service Access Point) and SSAP (Source Service Access Point) are 2 one-byte fields, which identify the network protocol entities which use the link-layer service. These bytes are always equal. Two hexadecimal digits may be specified here to match an SAP byte. |
| **802.3-type** (*integer*; Default: ) | Ethernet protocol type, placed after the IEEE 802.2 frame header. Works only if 802.3-sap is 0xAA (SNAP - Sub-Network Attachment Point header). For example, AppleTalk can be indicated by the SAP code of 0xAA followed by a SNAP type code of 0x809B. |
| **action** (*accept \| drop \| jump \| log \| mark-packet \| passthrough \| return \| set-priority*; Default: ) | Action to take if the packet is matched by the rule:<ul><li>accept - accept the packet. The packet is not passed to the next firewall rule</li><li>drop - silently drop the packet</li><li>jump - jump to the user-defined chain specified by the value of <span className="ros-icon-success"><code>jump-target</code></span> parameter</li><li>log - add a message to the system log containing the following data: in-interface, out-interface, src-mac, protocol, src-ip:port-&gt;dst-ip:port and length of the packet. After the packet is matched it is passed to the next rule in the list, similar as <span className="ros-icon-success"><code>passthrough</code></span></li><li>mark-packet - place a mark specified by the new-packet-mark parameter on a packet that matches the rule</li><li>passthrough - if the packet is matched by the rule, increase counter and go to next rule (useful for statistics)</li><li>return - passes control back to the chain from where the jump took place</li><li>set-priority - set priority specified by the new-priority parameter on the packets sent out through a link that is capable of transporting priority (VLAN or WMM-enabled wireless interface). <a href="/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority" rel="nofollow">Read more</a></li></ul> |
| **arp-dst-address** (*IP address*; Default: ) | ARP destination IP address. |
| **arp-dst-mac-address** (*MAC address*; Default: ) | ARP destination MAC address. |
| **arp-gratuitous** (*yes \| no*; Default: ) | Matches ARP gratuitous packets. |
| **arp-hardware-type** (*integer*; Default: **1**) | ARP hardware type. This is normally Ethernet (Type 1). |
| **arp-opcode** (*arp-nak \| drarp-error \| drarp-reply \| drarp-request \| inarp-reply \| inarp-request \| reply \| reply-reverse \| request \| request-reverse*; Default: ) | ARP opcode (packet type)<ul><li>arp-nak - negative ARP reply (rarely used, mostly in ATM networks)</li><li>drarp-error - Dynamic RARP error code, saying that an IP address for the given MAC address can not be allocated</li><li>drarp-reply - Dynamic RARP reply, with a temporary IP address assignment for a host</li><li>drarp-request - Dynamic RARP request to assign a temporary IP address for the given MAC address</li><li>inarp-reply - InverseARP Reply</li><li>inarp-request - InverseARP Request</li><li>reply - standard ARP reply with a MAC address</li><li>reply-reverse - reverse ARP (RARP) reply with an IP address assigned</li><li>request - standard ARP request to a known IP address to find out unknown MAC address</li><li>request-reverse - reverse ARP (RARP) request to a known MAC address to find out the unknown IP address (intended to be used by hosts to find out their own IP address, similarly to DHCP service)</li></ul> |
| **arp-packet-type** (*integer 0..65535 \| hex 0x0000-0xffff*; Default: ) | ARP Packet Type. |
| **arp-src-address** (*IP address*; Default: ) | ARP source IP address. |
| **arp-src-mac-address** (*MAC addres*; Default: ) | ARP source MAC address. |
| **chain** (*text*; Default: ) | Bridge firewall chain, which the filter is functioning in (either a built-in one, or a user-defined one). |
| **dst-address** (*IP address*; Default: ) | Destination IP address (only if MAC protocol is set to IP). |
| **dst-address6** (*IPv6 address*; Default: ) | Destination IPv6 address (only if MAC protocol is set to IPv6). |
| **dst-mac-address** (*MAC address*; Default: ) | Destination MAC address. |
| **dst-port** (*integer 0..65535*; Default: ) | Destination port number or range (only for TCP or UDP protocols). |
| **in-bridge** (*name*; Default: ) | Bridge interface through which the packet is coming in. |
| **in-bridge-list** (*name*; Default: ) | Set of bridge interfaces defined in interface list. Works the same as `in-bridge`. |
| **in-interface** (*name*; Default: ) | Physical interface (i.e., bridge port) through which the packet is coming in. |
| **in-interface-list** (*name*; Default: ) | Set of interfaces defined in interface list. Works the same as `in-interface`. |
| **ingress-priority** (*integer 0..63*; Default: ) | Matches the priority of an ingress packet. Priority may be derived from VLAN, WMM, DSCP or MPLS EXP bit. [read more](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority) |
| **ip-protocol** (*dccp \| ddp \| egp \| encap \| etherip \| ggp \| gre \| hmp \| icmp \| icmpv6 \| idpr-cmtp \| igmp \| ipencap \| ipip \| ipsec-ah \| ipsec-esp \| ipv6 \| ipv6-frag \| ipv6-nonxt \| ipv6-opts \| ipv6-route \| iso-tp4 \| l2tp \| ospf \| pim \| pup \| rdp \| rspf \| rsvp \| sctp \| st \| tcp \| udp \| udp-lite \| vmtp \| vrrp \| xns-idp \| xtp*; Default: ) | IP protocol (only if MAC protocol is set to IPv4)<ul><li>dccp - Datagram Congestion Control Protocol</li><li>ddp - Datagram Delivery Protocol</li><li>egp - Exterior Gateway Protocol</li><li>encap - Encapsulation Header</li><li>etherip - Ethernet-within-IP Encapsulation</li><li>ggp - Gateway-to-Gateway Protocol</li><li>gre - Generic Routing Encapsulation</li><li>hmp - Host Monitoring Protocol</li><li>icmp - IPv4 Internet Control Message Protocol</li><li>icmpv6 - IPv6 Internet Control Message Protocol</li><li>idpr-cmtp - Inter-Domain Policy Routing Control Message Transport Protocol</li><li>igmp - Internet Group Management Protocol</li><li>ipencap - IP in IP (encapsulation)</li><li>ipip - IP-within-IP Encapsulation Protocol</li><li>ipsec-ah - IPsec Authentication Header</li><li>ipsec-esp - IPsec Encapsulating Security Payload</li><li>ipv6 - Internet Protocol version 6</li><li>ipv6-frag - Fragment Header for IPv6</li><li>ipv6-nonxt - No Next Header for IPv6</li><li>ipv6-opts - Destination Options for IPv6</li><li>ipv6-route - Routing Header for IPv6</li><li>iso-tp4 - ISO Transport Protocol Class 4</li><li>l2tp - Layer Two Tunneling Protocol</li><li>ospf - Open Shortest Path First</li><li>pim - Protocol Independent Multicast</li><li>pup - PARC Universal Packet</li><li>rdp - Reliable Data Protocol</li><li>rspf - Radio Shortest Path First</li><li>rsvp - Reservation Protocol</li><li>sctp - Stream Control Transmission Protocol</li><li>st - Internet Stream Protocol</li><li>tcp - Transmission Control Protocol</li><li>udp - User Datagram Protocol</li><li>udp-lite - Lightweight User Datagram Protocol</li><li>vmtp - Versatile Message Transaction Protocol</li><li>vrrp - Virtual Router Redundancy Protocol</li><li>xns-idp - Xerox Network Systems Internet Datagram Protocol</li><li>xtp - Xpress Transport Protocol</li></ul> |
| **jump-target** (*name*; Default: ) | If `action=jump` specified, then specifies the user-defined firewall chain to process the packet. |
| **limit** (*integer/time,integer*; Default: ) | Matches packets up to a limited rate. A rule using this matcher will match until this limit is reached. <ul><li>count - maximum average packet rate, measured in packets per second (pps), unless followed by Time option</li><li>time - specifies the time interval over which the packet rate is measured</li><li>burst - number of packets to match in a burst</li></ul> |
| **log**(*yes \| no; Default:***no**) | Add a message to the system log containing the following data: in-interface, out-interface, src-mac, dst-mac, eth-protocol, ip-protocol, src-ip:port->dst-ip:port, and length of the packet. |
| **log-prefix** (*text*; Default: ) | Defines the prefix to be printed before the logging information. |
| **mac-protocol** (*802.2 \| arp \| capsman \| dot1x \| homeplug-av \| ip \| ipv6 \| ipx \| lacp \| length \| lldp \| loop-protect \| macsec \| mpls-multicast \| mpls-unicast \| mvrp \| packing-compr \| packing-simple \| pppoe \| pppoe-discovery \| rarp \| romon \| service-vlan \| vlan \| integer 0..65535 \| hex 0x0000-0xffff*; Default: ) | Ethernet payload type (MAC-level protocol). To match protocol type for VLAN encapsulated frames (0x8100 or 0x88a8), a vlan-encap property should be used.<ul><li>802.2 - 802.2 Frames (0x0004)</li><li>arp - Address Resolution Protocol (0x0806)</li><li>homeplug-av - HomePlug AV MME (0x88E1)</li><li>ip - Internet Protocol version 4 (0x0800)</li><li>ipv6 - Internet Protocol Version 6 (0x86DD)</li><li>ipx - Internetwork Packet Exchange (0x8137)</li><li>length - Packets with length field (0x0000-0x05DC)</li><li>lldp - Link Layer Discovery Protocol (0x88CC)</li><li>loop-protect - Loop Protect Protocol (0x9003)</li><li>mpls-multicast - MPLS multicast (0x8848)</li><li>mpls-unicast - MPLS unicast (0x8847)</li><li>mvrp - Multiple VLAN Registration protocol (0x88F5)</li><li>packing-compr - Encapsulated packets with compressed <a href="/docs/system-information-and-utilities/ip-packing">IP packing</a> (0x9001)</li><li>packing-simple - Encapsulated packets with simple <a href="/docs/system-information-and-utilities/ip-packing">IP packing</a> (0x9000)</li><li>pppoe - PPPoE Session Stage (0x8864)</li><li>pppoe-discovery - PPPoE Discovery Stage (0x8863)</li><li>rarp - Reverse Address Resolution Protocol (0x8035)</li><li>service-vlan - Provider Bridging (IEEE 802.1ad) &amp; Shortest Path Bridging IEEE 802.1aq (0x88A8)</li><li>vlan - VLAN-tagged frame (IEEE 802.1Q) and Shortest Path Bridging IEEE 802.1aq with NNI compatibility (0x8100)</li></ul> |
| **new-packet-mark** (*string*; Default: ) | Sets a new packet-mark value. |
| **new-priority** (*integer \| from-ingress*; Default: ) | Sets a new priority for a packet. This can be the VLAN, WMM or MPLS EXP priority [Read more](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority). This property can also be used to set an internal priori |
| **out-bridge** (*name*; Default: ) | Outgoing bridge interface. |
| **out-bridge-list** (*name*; Default: ) | Set of bridge interfaces defined in interface list. Works the same as `out-bridge`. |
| **out-interface** (*name*; Default: ) | Interface that the packet is leaving the bridge through. |
| **out-interface-list** (*name*; Default: ) | Set of interfaces defined in [interface list](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters). Works the same as `out-interface`. |
| **packet-mark** (*name*; Default: ) | Match packets with a certain packet mark. |
| **packet-type** (*broadcast \| host \| multicast \| other-host*; Default: ) | MAC frame type:<ul><li>broadcast - broadcast MAC packet</li><li>host - packet is destined to the bridge itself</li><li>multicast - multicast MAC packet</li><li>other-host - packet is destined to some other unicast address, not to the bridge itself</li></ul> |
| **src-address** (*IP address*; Default: ) | Source IP address (only if MAC protocol is set to IPv4). |
| **src-address6** (*IPv6 address*; Default: ) | Source IPv6 address (only if MAC protocol is set to IPv6). |
| **src-mac-address** (*MAC address*; Default: ) | Source MAC address. |
| **src-port** (*integer 0..65535*; Default: ) | Source port number or range (only for TCP or UDP protocols). |
| **stp-flags** (*topology-change \| topology-change-ack*; Default: ) | The BPDU (Bridge Protocol Data Unit) flags. Bridges exchange configuration messages named BPDU periodically for preventing loops<ul><li>topology-change - topology change flag is set when a bridge detects port state change, to force all other bridges to drop their host tables and recalculate network topology</li><li>topology-change-ack - topology change acknowledgment flag is sent in replies to the notification packets</li></ul> |
| **stp-forward-delay** (*integer 0..65535*; Default: ) | Forward delay timer. |
| **stp-hello-time** (*integer 0..65535*; Default: ) | STP hello packets time. |
| **stp-max-age** (*integer 0..65535*; Default: ) | Maximal STP message age. |
| **stp-msg-age** (*integer 0..65535*; Default: ) | STP message age. |
| **stp-port** (*integer 0..65535*; Default: ) | STP port identifier. |
| **stp-root-address** (*MAC address*; Default: ) | Root bridge MAC address. |
| **stp-root-cost** (*integer 0..65535*; Default: ) | Root bridge cost. |
| **stp-root-priority** (*integer 0..65535*; Default: ) | Root bridge priority. |
| **stp-sender-address** (*MAC address*; Default: ) | STP message sender MAC address. |
| **stp-sender-priority** (*integer 0..65535*; Default: ) | STP sender priority. |
| **stp-type** (*config \| tcn*; Default: ) | The BPDU type:<ul><li>config - configuration BPDU</li><li>tcn - topology change notification</li></ul> |
| **tls-host** (*string*; Default: ) | Allows matching https traffic based on TLS SNI hostname. Accepts [GLOB syntax](https://en.wikipedia.org/wiki/Glob_(programming)) for wildcard matching. Note that the matcher will not be able to match the hostname if the TLS handshake frame is fragmented into multiple TCP segments (packets). |
| **vlan-encap** (*802.2 \| arp \| ip \| ipv6 \| ipx \| length \| mpls-multicast \| mpls-unicast \| pppoe \| pppoe-discovery \| rarp \| vlan \| integer 0..65535 \| hex 0x0000-0xffff*; Default: ) | Matches the MAC protocol type encapsulated in the VLAN frame. |
| **vlan-id** (*integer 0..4095*; Default: ) | Matches the VLAN identifier field. |
| **vlan-priority** (*integer 0..7*; Default: ) | Matches the VLAN priority (priority code point) |

Footnotes:

- STP matchers are only valid if the destination MAC address is `01:80:C2:00:00:00/FF:FF:FF:FF:FF:FF` (Bridge Group address), also STP should be enabled.

- ARP matchers are only valid if mac-protocol is `arp` or `rarp`.

- VLAN matchers are only valid for `0x8100` or `0x88a8` ethernet protocols.

- IP or IPv6 related matchers are only valid if mac-protocol is either set to `ip` or `ipv6`.

- 802.3 matchers are only consulted if the actual frame is compliant with IEEE 802.2 and IEEE 802.3 standards. These matchers are ignored for other packets.

### Bridge Packet Filter

This section describes specific bridge filter options.

**Sub-menu:** `/interface/bridge/filter`

| Property | Description |
| :-- | :-- |
| **action** (*accept \| drop \| jump \| log \| mark-packet \| passthrough \| return \| set-priority*; Default: **accept**) | Action to take if the packet is matched by the rule:<ul><li>accept - accept the packet. No action, i.e., the packet is passed through without undertaking any action, and no more rules are processed in the relevant list/chain</li><li>drop - silently drop the packet (without sending the ICMP reject message)</li><li>jump - jump to the chain specified by the value of the jump-target argument</li><li>log - add a message to the system log containing the following data: in-interface, out-interface, src-mac, dst-mac, eth-proto, protocol, src-ip:port-&gt;dst-ip:port and length of the packet. After the packet is matched it is passed to the next rule in the list, similar to passthrough</li><li>mark - mark the packet to use the mark later</li><li>passthrough - ignore this rule and go on to the next one. Acts the same way as a disabled rule, except for the ability to count packets</li><li>return - return to the previous chain, from where the jump took place</li><li>set-priority - set priority specified by the new-priority parameter on the packets sent out through a link that is capable of transporting priority (VLAN or WMM-enabled wireless interface). <a href="/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority" rel="nofollow">Read more</a></li></ul> |

### Bridge NAT

This section describes specific bridge NAT options.

**Sub-menu:** `/interface/bridge/nat`

| Property | Description |
| :-- | :-- |
| **action** (*accept \| drop \| jump \| mark-packet \| redirect \| set-priority \| arp-reply \| dst-nat \| log \| passthrough \| return \| src-nat*; Default: **accept**) | Action to take if the packet is matched by the rule:<ul><li>accept - accept the packet. No action, i.e., the packet is passed through without undertaking any action, and no more rules are processed in the relevant list/chain</li><li>arp-reply - send a reply to an ARP request (any other packets will be ignored by this rule) with the specified MAC address (only valid in dstnat chain)</li><li>drop - silently drop the packet (without sending the ICMP reject message)</li><li>dst-nat - change the destination MAC address of a packet (only valid in dstnat chain)</li><li>jump - jump to the chain specified by the value of the jump-target argument</li><li>log - log the packet</li><li>mark - mark the packet to use the mark later</li><li>passthrough - ignore this rule and go on to the next one. Acts the same way as a disabled rule, except for the ability to count packets</li><li>redirect - redirect the packet to the bridge itself (only valid in dstnat chain)</li><li>return - return to the previous chain, from where the jump took place</li><li>set-priority - set the priority specified by the new-priority parameter on the packets sent out through a link that is capable of transporting priority (VLAN or WMM-enabled wireless interface). <a href="/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority" rel="nofollow">Read more</a></li><li>src-nat - change the source MAC address of a packet (only valid in srcnat chain)</li></ul> |
| **to-arp-reply-mac-address** (*MAC address*; Default: ) | Source MAC address to put in the Ethernet frame and the ARP payload, when `action=arp-reply` is selected |
| **to-dst-mac-address** (*MAC address*; Default: ) | Destination MAC address to put in Ethernet frames, when `action=dst-nat` is selected |
| **to-src-mac-address** (*MAC address*; Default: ) | Source MAC address to put in Ethernet frames, when `action=src-nat` is selected |

## See also

---

- [CRS1xx/2xx series switches](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)
- [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)
- [Switch chip features](/docs/bridging-and-switching/switch-chip-features)
- [MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)
- [Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
- [Bridge VLAN Table](/docs/bridging-and-switching/user-guides/bridge-vlan-table)
