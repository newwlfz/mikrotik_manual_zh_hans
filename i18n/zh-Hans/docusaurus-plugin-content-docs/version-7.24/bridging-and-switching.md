---
title: "Bridging and Switching"
tags:
  - 'bridging'
  - 'stp'
  - 'arp'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T19:03:43.032Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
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

| 属性 | 描述 |
| :-- | :-- |
| **add-dhcp-option82**（*yes* \| *no*；默认值：**no**） | <strong>重要：</strong>从 <strong>RouterOS 7.23 版</strong>起，此设置已被移除。现在可以使用预定义变量（如 BRIDGEMAC、HOSTNAME、INTERFACE、VID）配置自定义 Remote ID 和 Circuit ID 值。详情请参阅下方的 <code>dhcp-agent-circuit-id</code> 和 <code>dhcp-agent-remote-id</code> 属性。如果早期版本（7.22 或更早）启用了此设置，升级后配置将自动更新为新格式。<br/>是否将 DHCP Option 82 信息（Agent Remote ID 和 Agent Circuit ID）添加到 DHCP 数据包中。可与支持 Option 82 的 DHCP 服务器配合使用，以分配 IP 地址并实施策略。仅当 <code>dhcp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，此属性才生效。<br/>在 RouterOS 7.22 或更早版本中，这些值是预定义的，无法修改：<br/><ul><li>对于 Agent Remote ID，RouterOS 使用网桥接口的 MAC 地址，格式为“xx:xx:xx:xx:xx:xx”（小写，以冒号分隔）。</li><li>对于 Agent Circuit ID，RouterOS 使用 DHCP 客户端所连接接口的接口名和 VLAN ID，以冒号分隔（interface:vlan-id）。仅当网桥上启用了 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时才包含 VLAN ID。</li></ul>例如（<code>vlan-filtering=yes</code>）：<br/>Agent Remote ID - cc:2d:e0:01:6a:43 Agent Circuit ID - ether2:10<br/> |
| **admin-mac**（*MAC address*；默认值：**none**） | 网桥的静态 MAC 地址。仅当 `auto-mac` 设置为 `no` 时，此属性才生效。 |
| **ageing-time**（*time*；默认值：**00:05:00**） | 主机信息在网桥数据库中保留的时长。 |
| **arp**（*disabled* \| *enabled* \| *local-proxy-arp \| proxy-arp \| reply-only*；默认值：**enabled**） | 地址解析协议设置<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 接口不使用 ARP</li><li><span className="ros-icon-success"><code>enabled</code></span> - 接口使用 ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span> - 路由器在该接口上执行代理 ARP，并将应答发送到同一接口</li><li><span className="ros-icon-success"><code>proxy-arp</code></span> - 路由器在该接口上执行代理 ARP，并将应答发送到其他接口</li><li><span className="ros-icon-success"><code>reply-only</code></span> - 接口仅响应来自与 IP/ARP 表中静态条目匹配的 IP 地址/MAC 地址组合的请求。不会在 IP/ARP 表中自动存储动态条目。因此，为确保通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout**（*auto \| integer*；默认值：**auto**） | 从某个 IP 地址不再收到数据包后，ARP 记录在 ARP 表中保留的时长。值 `auto` 等于 `/ip/settings` 中 `arp-timeout` 的值，默认为 30s。 |
| **auto-mac**（*yes \| no*；默认值：**yes**） | 当配置为 <code>auto-mac=yes</code> 时，网桥将按以下优先级顺序自动为网桥接口选择 MAC 地址：<br/><ol><li>从属于该网桥的以太网接口中选择；</li><li>从网桥中的非以太网接口中选择（例如 WiFi 或隧道）；</li><li>如果以上均不可用，则随机生成一个地址。</li></ol>如果配置发生更改，例如向网桥添加了新端口，则仅当出现更高优先级的地址来源时，网桥的 MAC 地址才会更新。例如，如果网桥最初使用随机生成的 MAC，之后添加了以太网接口，则 MAC 将根据最高可用优先级更新（在此例中为以太网接口）。如果当前 MAC 关联的端口被移动到其他网桥，网桥也会更新 MAC 地址。<br/>当前 MAC 地址及其优先级会被保存，并在重启后继续使用。<br/>当配置为 <code>auto-mac=no</code> 时，可以使用 <code>admin-mac</code> 属性手动设置静态 MAC 地址。 |
| **comment**（*string*；默认值：） | 接口的简短描述。 |
| **dhcp-agent-circuit-id**（*string*；默认值：**!dhcp-agent-circuit-id**） | 指定经过网桥的 DHCP 报文中 Option 82 的 <strong>Circuit ID</strong> 子选项值。字符串长度限制为 255 个字符。<br/>此设置取代了已弃用的 <code>add-dhcp-option82</code> 属性。如果早期版本（7.22 或更早）启用了 <code>add-dhcp-option82</code>，升级后配置将自动更新为新格式：$(INTERFACE):$(VID)。通过 GUI 配置该设置时也会显示此格式。<br/>支持以下变量：<br/><ul><li>$(BRIDGEMAC) - 当前网桥 MAC 地址，格式为“xx:xx:xx:xx:xx:xx”（小写，以冒号分隔）；</li><li>$(HOSTNAME) - 系统标识；</li><li>$(INTERFACE) - DHCP 客户端所连接的接口名称；</li><li>$(VID) - DHCP 客户端使用的 VLAN ID。如果 DHCP 客户端不带标签，则 VID 对应端口的 <span className="ros-background-accent-green-bolder"><code>pvid</code></span>。仅当网桥上启用了 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时适用。</li></ul>变量语法规则<br/><ul><li>变量必须括在圆括号中，并以美元符号（$）为前缀。</li><li>从终端配置时，美元符号必须使用反斜杠转义（），否则它将被解释为 RouterOS 脚本变量。</li></ul>示例：<br/><code>/interface/bridge</code><br/><code>add add-dhcp-option82=yes dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" dhcp-snooping=yes name=bridge1 vlan-filtering=yes</code> 仅当 <code>dhcp-snooping</code> 设置为 yes 时，此属性才生效。<br/> |
| **dhcpv6-agent-circuit-id**（*string*；默认值：**!dhcpv6-agent-circuit-id**） | 指定经过网桥的 DHCPv6 报文中 Option 18 的 <strong>Interface ID</strong> 子选项值。<code>dhcpv6-agent-circuit-id</code> 属性遵循与 <code>dhcp-agent-circuit-id</code> 相同的规则。<br/> |
| **dhcp-agent-remote-id**（*string*；默认值：**!dhcp-agent-remote-id**） | 指定经过网桥的 DHCP 报文中 Option 82 的 <strong>Remote ID</strong> 子选项值。字符串长度限制为 255 个字符。<br/>此设置取代了已弃用的 <code>add-dhcp-option82</code> 属性。如果早期版本（7.22 或更早）启用了 <code>add-dhcp-option82</code>，升级后配置将自动更新为新格式：$(BRIDGEMAC)。通过 GUI 配置该设置时也会显示此格式。<br/>支持以下变量：<br/><ul><li>$(BRIDGEMAC) - 当前网桥 MAC 地址，格式为“xx:xx:xx:xx:xx:xx”（小写，以冒号分隔）；</li><li>$(HOSTNAME) - 系统标识；</li><li>$(INTERFACE) - DHCP 客户端所连接的接口名称；</li><li>$(VID) - DHCP 客户端使用的 VLAN ID。如果 DHCP 客户端不带标签，则 VID 对应端口的 <span className="ros-background-accent-green-bolder"><code>pvid</code></span>。仅当网桥上启用了 <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> 时适用。</li></ul>变量语法规则<br/><ul><li>变量必须括在圆括号中，并以美元符号（$）为前缀。</li><li>从终端配置时，美元符号必须使用反斜杠转义（），否则它将被解释为 RouterOS 脚本变量。</li></ul>示例：<br/><code>/interface/bridge</code><br/><code>add add-dhcp-option82=yes dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)" dhcp-snooping=yes name=bridge1 vlan-filtering=yes</code> 仅当 <code>dhcp-snooping</code> 设置为 yes 时，此属性才生效。<br/> |
| **dhcpv6-agent-remote-id**（*string*；默认值：**!dhcpv6-agent-remote-id**） | 指定经过网桥的 DHCPv6 报文中 Option 37 的 <strong>Remote ID</strong> 子选项值。<code>dhcpv6-agent-remote-id</code> 属性遵循与 <code>dhcp-agent-remote-id</code> 相同的规则。<br/> |
| **dhcp-snooping**（*yes \| no*；默认值：**no**） | 启用或禁用网桥上的 DHCP Snooping。<br/><br/><strong>注意：</strong>启用 DHCP snooping 功能会关闭网桥 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path">fast-path</a>，进而影响经过该网桥的连接进行 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack">fasttrack</a> 的能力。<br/> |
| **dhcpv6-snooping**（*yes \| no*；默认值：**no**） | 启用或禁用网桥上的 DHCPv6 Snooping。<br/><br/><strong>注意：</strong>启用 DHCP snooping 功能会关闭网桥 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path">fast-path</a>，进而影响经过该网桥的连接进行 <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack">fasttrack</a> 的能力。<br/> |
| **disabled**（*yes \| no*；默认值：**no**） | 更改网桥是否被禁用。 |
| **ether-type**（*0x9100 \| 0x8100 \| 0x88a8*；默认值：**0x8100**） | 更改用于确定数据包是否带有 VLAN 标签的 EtherType。具有匹配 EtherType 的数据包将被视为带标签的数据包。仅当 `vlan-filtering` 设置为 `yes` 时，此属性才生效。 |
| **fast-forward**（*yes \| no*；默认值：**yes**） | Fast Path 的一种特殊且更快的实现，仅在具有 2 个接口的网桥上有效（默认仅对新网桥启用）。详情请参阅 Fast Forward 部分。 |
| **forward-delay**（*time*；默认值：**00:00:15**） | 网桥接口初始化阶段（即路由器启动或启用接口之后）在监听/学习状态下花费的时间，之后网桥将开始正常工作。 |
| **forward-reserved-addresses**（*yes \| no*：默认值：**no**） | 是否转发位于 <strong>01:80:C2:00:00:0x</strong> 范围内的 IEEE 保留组播 MAC 地址。符合 R/M/STP 标准的网桥应避免转发这些数据包；仅当 <code>protocol-mode</code> 设置为 <code>none</code> 时才能应用此属性。<br/>启用保留 MAC 地址的转发可能会影响依赖这些地址的某些协议。建议仅在绝对必要时才启用转发，例如在透明网桥场景中（如延长长距离链路、将网桥用作介质转换器或进行网络分析）。<br/>以下是 RouterOS 使用的一些重要 MAC 地址和协议：<br/><ul><li>01:80:C2:00:00:00 - <a href="/docs/bridging-and-switching#spanning-tree-protocol" rel="nofollow">Spanning Tree Protocol (STP)</a>；</li><li>01:80:C2:00:00:01 - <a href="/docs/wired-connections/ethernet" rel="nofollow">Ethernet</a> 流控制；</li><li>01:80:C2:00:00:02 - <a href="/docs/high-availability-solutions/bonding#8023ad" rel="nofollow">Link Aggregation Control Protocol (LACP)</a>；</li><li>01:80:C2:00:00:03 - <a href="/docs/authentication-authorization-accounting/dot1x" rel="nofollow">Dot1x</a> 客户端和服务器；</li><li>01:80:C2:00:00:08 - Spanning Tree Protocol（适用于 802.1ad 网桥，使用 <span className="ros-background-accent-green-bolder"><code>ether-type=0x88a8</code></span>）；</li><li>01:80:C2:00:00:0D - <a href="/docs/bridging-and-switching#mvrp" rel="nofollow">Multiple VLAN Registration protocol</a>（适用于 802.1ad 网桥，使用 <span className="ros-background-accent-green-bolder"><code>ether-type=0x88a8</code></span>）；</li><li>01:80:C2:00:00:0E - <a href="/docs/system-information-and-utilities/neighbor-discovery" rel="nofollow">Link Layer Discovery Protocol</a>、<a href="/docs/high-availability-solutions/multi-chassis-link-aggregation-group" rel="nofollow">Multi-chassis Link Aggregation Group</a> 和 <a href="/docs/system-information-and-utilities/precision-time-protocol">Precision Time Protocol</a>；</li></ul><br/><strong>重要：</strong>流控制 MAC 地址 01:80:C2:00:00:01 是例外；网桥不会转发它。<br/> |
| **frame-types**（*admit-all \| admit-only-untagged-and-priority-tagged \| admit-only-vlan-tagged*；默认值：**admit-all**） | 指定网桥端口上允许的帧类型。仅当 `vlan-filtering` 设置为 `yes` 时，此属性才生效。 |
| **igmp-snooping**（*yes \| no*；默认值：**no**） | 启用组播组和端口学习，以防止组播流量泛洪到网桥中的所有接口。 |
| **igmp-version**（*2 \| 3*；默认值：**2**） | 当网桥接口充当 IGMP 查询器时，选择用于生成 IGMP 成员查询的 IGMP 版本。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **ingress-filtering**（*yes \| no*；默认值：**yes**） | 启用或禁用 VLAN 入口过滤，即检查入口端口是否为网桥 VLAN 表中收到的 VLAN ID 的成员。默认情况下，网桥 VLAN 表中不存在的 VLAN 会在发出（出口）之前被丢弃，但此属性允许在收到数据包时（入口）将其丢弃。应与 `frame-types` 一起使用，以指定入口流量应带标签还是不带标签。仅当 `vlan-filtering` 设置为 `yes` 时，此属性才生效。自 RouterOS v7 起，该设置默认启用。 |
| **l2mtu**（*read-only*；默认值：） | L2MTU 表示此接口可发送的不含 MAC 头的帧的最大大小。L2MTU 值将由网桥自动设置，并使用所有关联网桥端口中最小的 L2MTU 值。此值无法手动更改。 |
| **last-member-interval**（*time*；默认值：**1s**） | 当网桥端口上的最后一个客户端取消订阅某个组播组，且网桥充当主动查询器时，网桥将发送特定于该组的 IGMP/MLD 查询，以确保没有其他客户端仍在订阅。该设置更改这些查询的响应时间。如果在特定时间段内（<code>last-member-interval</code> * <code>last-member-query-count</code>）未收到成员报告，则该组播组将从组播数据库（MDB）中移除。<br/>如果网桥端口配置了 fast-leave，则组播组会立即移除，而不发送任何查询。<br/>仅当 <code>igmp-snooping</code> 和 <code>multicast-querier</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，此属性才生效。 |
| **last-member-query-count**（*integer: 0..4294967295*；默认值：**2**） | 在 IGMP/MLD snooping 网桥停止转发某个组播流之前，`last-member-interval` 应经过多少次。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **max-hops**（*integer: 6..40*；默认值：**20**） | 在启用 MSTP 的同一区域网络中，BPDU 在被忽略之前可以经过的网桥数量。仅当 `protocol-mode` 设置为 `mstp` 时，此属性才生效。 |
| **max-learned-entries**（*integer: 0..4294967295 \| auto \| unlimited*；默认值：**auto**） | 设置网桥接口可学习的最大主机数。默认值为 <span className="ros-icon-success"><code>auto</code></span>，取决于已安装的 RAM 容量。可以设置高于默认值的值，或选择 <code>unlimited</code> 选项，但这会增加内存耗尽的风险。<br/>特定 RAM 容量的默认值：<br/><ul><li>64 MB 时为 8192；</li><li>128 MB 时为 16384；</li><li>256 MB 时为 32768；</li><li>512 MB 时为 65536；</li><li>1024 MB 或更高时为 131072。</li></ul>此限制专门适用于网桥接口，而非交换机 FDB 表上的硬件限制。即使达到网桥限制，交换机仍可在硬件限制范围内继续学习主机并做出正确的转发决策。但是，这些额外的主机不会出现在 <code>/interface/bridge/host</code> 表中，也无法被监控。此外，达到此限制可能会影响 MLAG 主机同步。<br/>此设置自 RouterOS 7.16 版起可用。 |
| **max-message-age**（*time: 6s..40s*；默认值：**00:00:20**） | 更改根网桥发送的 BPDU 报文中的 Max Age 值。根网桥发送的 BPDU 中 Max Age 设置为 `max-message-age` 值，Message Age 为 0。每个后续网桥在发送其 BPDU 之前都会递增 Message Age。一旦网桥收到 Message Age 等于或大于 Max Age 的 BPDU，该 BPDU 将被忽略。仅当 `protocol-mode` 设置为 `stp` 或 `rstp` 时，此属性才生效。 |
| **membership-interval**（*time*；默认值：**4m20s**） | 如果网桥端口上未收到 IGMP/MLD 成员报告，组播数据库（MDB）中的条目在被移除之前保留的时间。仅当 `igmp-snooping` 设置为 `yes` 时，此属性才生效。 |
| **mld-version**（*1 \| 2*；默认值：**1**） | 当网桥接口充当 MLD 查询器时，选择用于生成 MLD 成员查询的 MLD 版本。仅当网桥具有活动的 IPv6 地址，且 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **mtu**（*integer*；默认值：**auto**） | 最大传输单元。默认情况下，网桥将自动设置 MTU，并使用所有关联网桥端口中最小的 MTU 值。未添加任何网桥端口时，默认网桥 MTU 值为 1500。MTU 值可以手动设置，但不能超过网桥 L2MTU 或最低的网桥端口 L2MTU。如果添加的新网桥端口 L2MTU 小于网桥的 <code>actual-mtu</code>（由 <code>mtu</code> 属性设置），则手动设置的值将被忽略，网桥将表现得如同设置了 <code>mtu=auto</code>。<br/>在网桥上添加 VLAN 接口时，如果 VLAN 使用的 MTU 高于默认值 1500，建议手动设置网桥的 MTU。 |
| **multicast-querier**（*yes \| no*；默认值：**no**） | 组播查询器会定期生成 IGMP/MLD 通用成员查询，所有支持 IGMP/MLD 的设备都会以 IGMP/MLD 成员报告进行响应。通常由 PIM（组播）路由器或 IGMP Proxy 生成这些查询。<br/>通过使用此属性，可以使启用了 IGMP/MLD snooping 的网桥生成 IGMP/MLD 通用成员查询。当二层网络中没有活动的查询器（PIM 路由器或 IGMP Proxy）时，应使用此属性。如果二层网络中没有组播查询器，组播数据库（MDB）将不会更新；已学习的条目将超时，IGMP/MLD snooping 将无法正常工作。<br/>仅生成不带标签的 IGMP/MLD 通用成员查询。IGMP 查询以网桥接口自身的 IPv4 地址作为源地址发送（请参阅 <code>querier-uses-bridge-address</code>），MLD 查询以网桥接口的 IPv6 链路本地地址发送。如果检测到外部 IGMP/MLD 查询器，网桥将不发送查询（请参阅监控值 <code>igmp-querier</code> 和 <code>mld-querier</code>）。<br/>仅当 <code>igmp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，此属性才生效。 |
| **multicast-router**（*disabled \| permanent \| temporary-query*；默认值：**temporary-query**） | 组播路由器端口是连接组播路由器或查询器的端口。在该端口上，将发送未注册的组播流和 IGMP/MLD 成员报告。此设置更改网桥接口自身的组播路由器状态。此属性可用于将 IGMP/MLD 成员报告发送到网桥接口，以便进一步进行组播路由或代理。仅当 <code>igmp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，此属性才生效。<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 禁用网桥接口上的组播路由器状态。无论网桥接口上配置了什么，都不会将未注册的组播和 IGMP/MLD 成员报告发送到网桥接口。</li><li><span className="ros-icon-success"><code>permanent</code></span> - 启用网桥接口上的组播路由器状态。无论网桥接口上配置了什么，未注册的组播和 IGMP/MLD 成员报告都会发送到网桥接口本身。</li><li><span className="ros-icon-success"><code>temporary-query</code></span> - 使用 IGMP/MLD 查询自动检测网桥接口上的组播路由器状态。</li></ul> |
| **name**（*text*；默认值：**bridgeN**） | 网桥接口的名称。 |
| **port-cost-mode**（*long \| short*；默认值：**long**） | 更改桥接端口的端口路径开销和内部路径开销模式，根据接口速度使用自动值。此设置不影响手动配置了 <code>path-cost</code> 或 <code>internal-path-cost</code> 属性的桥接端口。以下示例说明了特定数据速率对应的路径开销（中间速率按比例计算）：<br/><details><summary>路径开销表</summary><table><thead><tr><th>数据速率</th><th>Long</th><th>Short</th></tr></thead><tbody><tr><td>10 Mbps</td><td>2,000,000</td><td>100</td></tr><tr><td>100 Mbps</td><td>200,000</td><td>19</td></tr><tr><td>1 Gbps</td><td>20,000</td><td>4</td></tr><tr><td>10 Gbps</td><td>2,000</td><td>2</td></tr><tr><td>25 Gbps</td><td>800</td><td>1</td></tr><tr><td>40 Gbps</td><td>500</td><td>1</td></tr><tr><td>50 Gbps</td><td>400</td><td>1</td></tr><tr><td>100 Gbps</td><td>200</td><td>1</td></tr></tbody></table></details>对于硬件卸载的 bonding 接口，将应用所有绑定成员端口中最高路径开销；此值不受 bonding 总链路速度的影响。<br/>对于虚拟接口（如 VLAN、EoIP、VXLAN 和非硬件卸载的 bond），以及 wifi、wireless 和 60GHz 接口，long 模式分配路径开销 20,000，short 模式分配 10。<br/>对于动态桥接接口（例如 wifi、wireless、PPP、VPLS），long 模式的路径开销默认为 20,000，short 模式默认为 10。但是，可以由动态添加接口到网桥的服务手动覆盖，例如使用 CAPsMAN 的 <code>datapath.bridge-cost</code> 设置。<br/>使用 <a href="/docs/bridging-and-switching#bridge-port-monitoring">端口监控</a> 观察应用的路径开销。<br/>当 <code>protocol-mode</code> 设置为 <code>stp</code>、<code>rstp</code> 或 <code>mstp</code> 时，此属性生效。 |
| **priority**（*integer: 0..65535 decimal format or 0x0000-0xffff hex format*；默认值：**32768 / 0x8000**） | 网桥优先级，由 R/STP 用于确定根网桥，由 MSTP 用于确定 CIST 和 IST 区域根网桥。当 <code>protocol-mode</code> 设置为 <code>none</code> 时，此属性无效。<br/><strong>有效值：</strong>网桥优先级必须以 4096（0x1000）为步长设置。最低的 12 位被忽略。有效值为：0x0000、0x1000、0x2000、0x3000、0x4000、0x5000、0x6000、0x7000、0x8000、0x9000、0xa000、0xb000、0xc000、0xd000、0xe000、0xf000（或其十进制等价值：0、4096、8192、12288、16384、20480、24576、28672、32768、36864、40960、45056、49152、53248、57344、61440）。 |
| **protocol-mode**（*none \| rstp \| stp \| mstp*；默认值：**rstp**） | 选择生成树协议（STP）或快速生成树协议（RSTP），以确保任何桥接 LAN 的无环拓扑。RSTP 在拓扑变化后提供更快的生成树收敛。选择 MSTP 以确保跨多个 VLAN 的无环拓扑。<br/>对位于 <strong>01:80:C2:00:00:0x</strong> 范围内的保留 MAC 地址的转发已与 <code>protocol-mode=none</code> 分离，自 RouterOS v7.16 起作为可控制属性 <code>forward-reserved-addresses</code> 提供。 |
| **pvid**（*integer: 1..4094*；默认值：**1**） | 端口 VLAN ID（pvid）指定不带标签的入口流量被分配到哪个 VLAN。例如，它适用于从网桥 IP 发送到网桥端口的帧。仅当 `vlan-filtering` 设置为 `yes` 时，此属性才生效。 |
| **querier-interval**（*time*；默认值：**4m15s**） | 更改检测到的查询器和组播路由器端口的超时时间。仅当 `igmp-snooping` 设置为 `yes` 时，此属性才生效。 |
| **querier-uses-bridge-address**（*yes \| no*；默认值：**yes**） | 启用后，网桥 IGMP 查询器使用网桥接口自身的 IPv4 地址作为 IGMP 查询报文的源地址，而不是默认的 0.0.0.0。某些组播客户端认为来自 0.0.0.0 的查询无效而不作响应，这可能导致 snooping 表条目超时时组播流中断。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 且网桥接口分配了 IPv4 地址时，此属性才生效。此设置仅适用于 IPv4（IGMP）。MLD 查询始终使用网桥接口的 IPv6 链路本地地址。 |
| **query-interval**（*time*；默认值：**2m5s**） | 当网桥接口充当 IGMP/MLD 查询器时，更改发送 IGMP/MLD 通用成员查询的间隔。该间隔从最后一次启动查询发送时开始计算。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **query-response-interval**（*time*；默认值：**10s**） | 该设置更改网桥作为 IGMP/MLD 查询器时通用 IGMP/MLD 查询的响应时间。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **region-name**（*text*；默认值：） | MSTP 区域名称。仅当 `protocol-mode` 设置为 `mstp` 时，此属性才生效。 |
| **region-revision**（*integer: 0..65535*；默认值：**0**） | MSTP 配置修订号。仅当 `protocol-mode` 设置为 `mstp` 时，此属性才生效。 |
| **ra-guard**（*yes \| no*；默认值：**no**） | RA guard - 一种安全功能，根据授权可信端口列表验证传入的路由器通告。 |
| **startup-query-count**（*integer: 0..4294967295*；默认值：**2**） | 指定当网桥接口启用或活动查询器超时时，必须发送通用 IGMP/MLD 查询的次数。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **startup-query-interval**（*time*；默认值：**31s250ms**） | 指定启动通用 IGMP/MLD 查询之间的间隔。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，此属性才生效。 |
| **transmit-hold-count**（*integer: 1..10*；默认值：**6**） | 端口传输状态机用于限制传输速率的传输保持计数。 |
| **vlan-filtering**（*yes \| no*；默认值：**no**） | 全局启用或禁用网桥的 VLAN 功能。 |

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

#### 创建边缘端口 {#create-edge-ports}

边缘端口用于连接没有其他网桥接入的终端设备，例如工作站或路由器。将网桥端口设置为边缘端口后，该端口将不再发送 BPDU（网桥协议数据单元），并会忽略收到的任何 BPDU。这样端口可直接进入转发状态，跳过标准的 STP 学习与侦听阶段，从而缩短网络收敛时间。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 edge=yes
add bridge=bridge1 interface=ether2
```

## 丢弃收到的 BPDU {#drop-received-bpdus}

当网桥启用了 STP/RSTP/MSTP 时，网桥防火墙过滤规则和 NAT 规则无法丢弃 BPDU，因为 BPDU 在网桥内部会接受特殊处理。不过，在某些交换芯片上，可以使用 ACL 规则丢弃特定端口收到的 BPDU：

在配备 Marvell Prestera 交换芯片的 MikroTik 设备上：

```ros
/interface/ethernet/switch/rule
add dst-mac-address=01:80:C2:00:00:00/FF:FF:FF:FF:FF:FF new-dst-ports="" port=ether1 switch=switch1
```

在支持访问控制列表（ACL）的 CRS1xx/CRS2xx 系列设备上：

```ros
/interface/ethernet/switch/acl
add action=drop mac-dst-address=01:80:C2:00:00:00 src-ports=ether1
```

此配置会丢弃 **ether1** 上收到的所有 BPDU。

:::danger
如果打算在某个端口上丢弃收到的 BPDU，请确保同时阻止 BPDU 从该端口所连接的接口发出。根网桥始终发送 BPDU，并且通常会等待更优的 BPDU（来自网桥 ID 更小的网桥）。但是，当网桥从根网桥转换为指定网桥时，必须暂时禁用新的根端口。如果只在一侧阻断 BPDU，该端口将在不同状态之间持续抖动。
:::

#### Enable BPDU guard

BPDU Guard 功能为网桥端口提供额外的安全防护。它旨在通过阻断收到 BPDU（Bridge Protocol Data Unit）的端口来防止潜在的网络问题，因为收到 BPDU 表明有未经授权的网桥设备接入。对于只应连接终端设备的边缘端口，此功能尤为有用。在本示例中，如果 **ether1** 收到 BPDU，该端口将被自动阻断，需要手动干预才能重新启用。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 bpdu-guard=yes
add bridge=bridge1 interface=ether2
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

| Property | Description |
| :-- | :-- |
| **use-ip-firewall** (*yes \| no*; Default: **no**) | Direct bridged traffic to <a href="/docs/firewall-and-quality-of-service/firewall">IP/IPv6 firewall</a> (prerouting, forward, and postrouting sections of IP/IPv6 routing, see more details on <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#flow-of-bridged-packet">Packet Flow</a> article). Below are some use cases when this setting can be enabled to accomplish certain tasks: <br/><ul><li>In case you want to assign <a href="/docs/firewall-and-quality-of-service/queues#simple-queue" rel="nofollow">Simple Queues</a> or global <a href="/docs/firewall-and-quality-of-service/queues#queue-tree" rel="nofollow">Queue Tree</a> for traffic flowing through bridged ports.</li><li>In case you want to use IP/IPv6 firewall capabilities for traffic flowing through bridged ports, which would normally bypass IP/IPv6 firewall.</li></ul><br/><strong>Caution:</strong> Enabling the <code>use-ip-firewall</code> feature will turn off bridge <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path">Fast Path</a>, which in turn affects the ability to <a href="/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack">fasttrack</a> connections going over that bridge. And because this setting introduces additional processing steps (prerouting, forward and postrouting chains), it will increase CPU usage even more when forwarding packets. <br/><strong>Routed traffic</strong>, including traffic from VLAN interfaces (e.g., <code>/interface/vlan</code> created on the bridge), <strong>is already processed by the IP firewall</strong>. In such cases, enabling this setting has no additional effect. <br/> |
| **use-ip-firewall-for-pppoe** (*yes \| no*; Default: **no**) | Direct bridged un-encrypted PPPoE encapsulated traffic to IP/IPv6 firewall. This property only has an effect when `use-ip-firewall` is set to `yes`. |
| **use-ip-firewall-for-vlan** (*yes \| no*; Default: **no**) | Direct bridged VLAN tagged traffic to IP/IPv6 firewall. This property only has an effect when <code>use-ip-firewall</code> is set to <span className="ros-icon-success"><code>yes</code></span>. <br/> If you need to use the IP/IPv6 firewall and bridge <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> is enabled (which involves VLAN tag handling), then you should also enable <code>use-ip-firewall-for-vlan=yes</code>. <br/> When this setting is enabled and packets are routed between VLAN interfaces (e.g., <code>/interface/vlan</code>), the <code>in-interface</code> in the IP firewall's <strong>prerouting</strong> chain will match the bridge interface instead of the individual VLAN interface. |
| **allow-fast-path** (*yes \| no*; Default: **yes**) | Whether to enable a bridge Fast Path globally. |
| **bridge-fast-path-active** (*yes \| no*; Default: *)* | Shows whether a bridge Fast Path is active globally. Fast Path status per bridge interface is not displayed. |
| **bridge-fast-path-packets** (*integer*; Default: *)* | Shows packet count forwarded by bridge Fast Path. |
| **bridge-fast-path-bytes** (*integer*; Default: *)* | Shows byte count forwarded by bridge Fast Path. |
| **bridge-fast-forward-packets** (*integer*; Default: *)* | Shows packet count forwarded by bridge Fast Forward. |
| **bridge-fast-forward-bytes** (*integer*; Default: *)* | Shows byte count forwarded by bridge Fast Forward. |

:::warning
如果要将 Simple Queues 或全局 Queue Tree 分配给由网桥转发的流量，则需要启用 `use-ip-firewall` 属性。如果不使用该属性，网桥流量将永远不会到达 postrouting 链。Simple Queues 和全局 Queue Tree 工作在 postrouting 链中。要为网桥中的 VLAN 或 PPPoE 流量分配 Simple Queues 或全局 Queue Tree，还应启用相应的属性。
:::

## 端口设置 {#port-settings}

---

Port 子菜单用于向特定网桥中添加接口。

**子菜单：** `/interface/bridge/port`

| 属性 | 描述 |
| :-- | :-- |
| **auto-isolate** (*yes \| no*；默认：**no**) | 启用后，如果未从邻居网桥收到 BPDU，则阻止端口从丢弃（discarding）状态进入转发（forwarding）状态。仅当收到 BPDU 时，端口才会切换为转发状态。仅当 `protocol-mode` 设置为 `rstp` 或 `mstp` 且 `edge` 设置为 `no` 时，该属性才生效。 |
| **bpdu-guard** (*yes \| no*；默认：**no**) | 启用或禁用端口上的 BPDU Guard 功能。如果端口收到 BPDU，该功能会将端口置于禁用角色，并且需要在收到 BPDU 后手动禁用并启用该端口。它应当用于防止网桥遭受与 BPDU 相关的攻击。当 `protocol-mode` 设置为 `none` 时，该属性无效。 |
| **bridge** (*name*；默认：**none**) | 相应接口所归属的网桥接口。 |
| **broadcast-flood** (*yes \| no*；默认：**yes**) | 启用后，网桥会将广播流量泛洪到所有网桥出端口。禁用后，网桥会在出端口丢弃广播流量。它可用于过滤出端口上的所有广播流量。广播流量是指以 **FF:FF:FF:FF:FF:FF** 作为目的 MAC 地址的流量。这类流量对 DHCP、ARP、NDP、BOOTP (Netinstall) 等许多协议至关重要。该选项不会限制向 CPU 的流量泛洪。 |
| **edge** (*auto \| no \| no-discover \| yes \| yes-discover*；默认：**auto**) | 将端口设置为边缘端口或非边缘端口，或启用边缘发现。边缘端口连接到没有其他网桥的局域网。边缘端口会跳过 STP 中的学习状态和侦听状态，直接进入转发状态。这可缩短 STP 初始化时间。如果端口配置为发现边缘端口，则一旦网桥检测到有 BPDU 到达边缘端口，该端口就会变为非边缘端口。当 <code>protocol-mode</code> 设置为 <code>none</code> 时，该属性无效。<ul><li><span className="ros-icon-success"><code>no</code></span> - 非边缘端口，禁用发现。它会参与 STP 中的学习状态和侦听状态。在交换 BPDU 并与所连接的网桥达成一致之前，它不会进入转发状态。如果未收到 BPDU，该端口可能会无限期地停留在非转发状态。</li><li><span className="ros-icon-success"><code>no-discover</code></span> - 非边缘端口，启用发现。它会参与 STP 中的学习状态和侦听状态。如果未收到 BPDU，端口可以成为边缘端口。</li><li><span className="ros-icon-success"><code>yes</code></span> - 边缘端口，不使用发现。它会直接进入转发状态。</li><li><span className="ros-icon-success"><code>yes-discover</code></span> - 边缘端口，启用发现。它会直接进入转发状态。</li><li><span className="ros-icon-success"><code>auto</code></span> - 与 <span className="ros-icon-success"><code>no-discover</code></span> 相同，但还会检测网桥端口是否为禁用了 bridge-mode 的 Wireless 接口。此类接口会被自动设置为不使用发现的边缘端口。</li></ul> |
| **fast-leave** (*yes \| no*；默认：**no**) | 启用网桥端口上的 IGMP/MLD 快速离开功能。当收到 IGMP/MLD 离开消息时，网桥会停止向该网桥端口转发组播流量。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **frame-types** (*admit-all \| admit-only-untagged-and-priority-tagged \| admit-only-vlan-tagged*；默认：**admit-all**) | 指定网桥端口上允许的入向帧类型。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **ingress-filtering** (*yes \| no*；默认：**yes**) | 启用或禁用 VLAN 入向过滤，该功能检查入端口是否为网桥 VLAN 表中收到的 VLAN ID 的成员。应与 `frame-types` 配合使用，以指定入向流量应为带标签还是不带标签。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。自 RouterOS v7 起，该设置默认启用。 |
| **learn** (*auto \| no \| yes*；默认：**auto**) | 更改网桥端口上的 MAC 学习行为<ul><li><span className="ros-icon-success"><code>yes</code></span> - 启用 MAC 学习</li><li><span className="ros-icon-success"><code>no</code></span> - 禁用 MAC 学习</li><li><span className="ros-icon-success"><code>auto</code></span> - 检测网桥端口是否为 Wireless 接口，并使用 Wireless 注册表代替 MAC 学习；如果 Wireless 接口设置为 <span className="ros-icon-success"><code>ap-bridge</code></span>、<span className="ros-icon-success"><code>bridge</code></span>、<span className="ros-icon-success"><code>wds-slave</code></span> 模式之一，且该 Wireless 接口的 bridge 模式已禁用，则将使用 Wireless 注册表。</li></ul> |
| **multicast-router** (*disabled \| permanent \| temporary-query*；默认：**temporary-query**) | 组播路由器端口是连接组播路由器或查询器的端口。未注册的组播流和 IGMP/MLD 成员报告将在此端口上发送。该设置会更改网桥端口的组播路由器状态。该属性可用于将 IGMP/MLD 成员报告发送到特定网桥端口，以便进一步进行组播路由或代理。仅当 <code>igmp-snooping</code> 设置为 <span className="ros-icon-success"><code>yes</code></span> 时，该属性才生效。<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 禁用网桥端口上的组播路由器状态。无论连接的是什么设备，未注册的组播和 IGMP/MLD 成员报告都不会发送到该网桥端口。</li><li><span className="ros-icon-success"><code>permanent</code></span> - 启用网桥端口上的组播路由器状态。无论连接的是什么设备，未注册的组播和 IGMP/MLD 成员报告都会发送到该网桥端口。</li><li><span className="ros-icon-success"><code>temporary-query</code></span> - 使用 IGMP/MLD 查询自动检测网桥端口上的组播路由器状态。</li></ul> |
| **horizon** (*integer 0..429496729*；默认：**none**) | 使用水平分割（split horizon）网桥功能防止网桥环路。为一组端口设置相同的值，可防止它们向具有相同 horizon 值的端口发送数据。水平分割是一种软件功能，会禁用硬件卸载。 |
| **hw** (*yes \| no*；默认：**yes**) | 允许在支持硬件卸载的接口上启用或禁用[硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)。对于 [EoIP](/docs/virtual-private-networks/eoip) 或 [VLAN](/docs/vlan) 等软件接口，该设置会被忽略且无效。某些网桥或端口功能会自动禁用硬件卸载，可使用 `print` 命令查看 “H” 标志是否处于活动状态。 |
| **internal-path-cost** (*integer: 1..200000000*；默认：) | 区域内 MSTI0 的接口路径开销。如果未手动配置，网桥会根据接口速率和 <code>port-cost-mode</code> 设置自动确定 internal-path-cost。要恢复自动确定并移除任何手动设置的值，只需在 <code>internal-path-cost</code> 属性前加上感叹号。仅当 <code>protocol-mode</code> 设置为 <code>mstp</code> 时，该属性才生效。<br/><code>/interface/bridge/port/set [find interface=sfp28-1] !internal-path-cost</code> 使用 <a href="/docs/bridging-and-switching#bridge-port-monitoring">端口监控</a> 观察已应用的 internal-path-cost。<br/> |
| **interface** (*name*；默认：**none**) | 接口或接口列表的名称。 |
| **path-cost** (*integer: 1..200000000*；默认：) | 接口的路径开销，STP 和 RSTP 用它确定最佳路径，MSTP 用它确定区域之间的最佳路径。如果未手动配置，网桥会根据接口速率和 <code>port-cost-mode</code> 设置自动确定 path-cost。要恢复自动确定并移除任何手动设置的值，只需在 <code>path-cost</code> 属性前加上感叹号。当 <code>protocol-mode</code> 设置为 <code>none</code> 时，该属性无效。<br/><code>/interface/bridge/port/set [find interface=sfp28-1] !path-cost</code> 使用 <a href="/docs/bridging-and-switching#bridge-port-monitoring">端口监控</a> 观察已应用的 path-cost。<br/> |
| **point-to-point** (*auto \| yes \| no*；默认：**auto**) | 指定网桥端口是否通过点对点链路连接到网桥，以便在发生故障时更快收敛。将此属性设置为 `yes` 会强制该链路为点对点链路，从而跳过检查机制，该机制用于检测并等待此单一链路上其他设备的 BPDU。将此属性设置为 `no` 表示预期该链路可以接收来自多个设备的 BPDU。将属性设置为 `yes` 可显著缩短 (R/M)STP 收敛时间。通常，只有在链路上可能连接其他设备时，才应将此属性设置为 `no`。这主要与无线介质和以太网集线器有关。如果以太网链路为全双工，`auto` 会启用点对点功能。当 `protocol-mode` 设置为 `none` 时，该属性无效。 |
| **priority** (*0x00 \| 0x10 \| 0x20 \| 0x30 \| 0x40 \| 0x50 \| 0x60 \| 0x70 \| 0x80 \| 0x90 \| 0xa0 \| 0xb0 \| 0xc0 \| 0xd0 \| 0xe0 \| 0xf0*；默认：**0x80**) | 接口的优先级，STP 用它确定根端口，MSTP 用它确定区域之间的根端口。必须按 16 (0x10) 的步长设置。 |
| **pvid** (*integer 1..4094*；默认：**1**) | 端口 VLAN ID (pvid) 指定不带标签的入向流量被分配到哪个 VLAN。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **restricted-role** (*yes \| no*；默认：**no**) | 启用或禁用端口上的受限角色。启用后，无论其最佳生成树优先级向量如何，都会阻止该端口成为 CIST 或任何 MSTI 的根端口。此类端口将被选为替代端口（丢弃状态），并且只要它继续收到更优的 BPDU，就会一直保持该状态。当它不再检测到更优根路径时，会自动转换为转发状态。网络管理员可以启用此设置，以防止外部网桥影响活动生成树，该功能也称为 root-guard 或 root-protection。当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性生效（自 RouterOS v7.14 起支持 STP 和 RSTP）。 |
| **restricted-tcn** (*yes \| no*；默认：**no**) | 启用或禁用端口上的拓扑变更通知 (TCN) 处理。启用后，端口不会将收到的拓扑变更通知传播到其他端口，并且由端口自身引起的任何变更也不会向其他端口产生拓扑变更通知。该参数默认禁用。网络管理员可设置它，以防止外部网桥在本地网络中引发 MAC 地址刷新。当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性生效（自 RouterOS v7.14 起支持 STP 和 RSTP）。 |
| **tag-stacking** (*yes \| no*；默认：**no**) | 强制将所有数据包视为不带标签的数据包。无论是否已存在 VLAN 标签，入端口上的数据包都会被加上另一个 VLAN 标签。数据包会被打上与 `pvid` 值匹配的 VLAN ID 标签，并使用 `ether-type` 中指定的 EtherType。仅当 `vlan-filtering` 设置为 `yes` 时，该属性才生效。 |
| **trusted** (*yes \| no*；默认：**no**) | 启用后，允许通过此端口向 DHCP 服务器转发 DHCP 数据包。主要用于防止未经授权的服务器向用户提供恶意信息。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **trusted-dhcpv6**(*yes \| no*；默认：**no**) | 启用后，允许通过此端口向 DHCP 服务器转发 DHCPv6 数据包。主要用于防止未经授权的服务器向用户提供恶意信息。仅当 `dhcpv6-snooping` 设置为 `yes` 时，该属性才生效。 |
| **trusted-ra** (*yes \| no*；默认：**no**) | 指定是否允许该端口转发 IPv6 路由器通告消息；对于连接到合法路由器的端口设置为 **yes**，设置为 **no** 以阻止未经授权的来源。仅当 `ra-guard` 设置为 `yes` 时，该属性才生效。 |
| **unknown-multicast-flood** (*yes \| no*；默认：**yes**) | 更改网桥端口上的组播泛洪选项，仅控制出向流量。启用后，网桥允许将组播数据包泛洪到指定的网桥端口；禁用后，网桥会限制组播流量泛洪到指定的网桥端口。该设置影响所有组播流量，包括非 IP、IPv4、IPv6 以及链路本地组播范围（例如 224.0.0.0/24 和 ff02::1）。<br/>请注意，当启用 <code>igmp-snooping</code> 并检测到 IGMP/MLD 查询器时，网桥会自动限制未知 IP 组播的泛洪，因此对于 IGMP/MLD 侦听部署，该设置并非必需。<br/>当此设置与 <code>igmp-snooping</code> 一起使用时，网桥端口上唯一允许的组播流量是来自 MDB 表的已知组播。 |
| **unknown-unicast-flood** (*yes \| no*；默认：**yes**) | 更改网桥端口上的未知单播泛洪选项，仅控制出向流量。启用后，网桥允许将未知单播数据包泛洪到指定的网桥端口；禁用后，网桥会限制未知单播流量泛洪到指定的网桥端口。<br/>如果 MAC 地址未在主机表中学习到，则该流量被视为未知单播流量，并会泛洪到所有端口。一旦在网桥端口上收到数据包并将源 MAC 地址添加到网桥主机表，就会学习到该 MAC 地址。由于网桥需要在网桥端口上至少收到一个数据包才能学习 MAC 地址，建议使用静态网桥主机条目，以避免在学习到 MAC 地址之前数据包被丢弃。 |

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

**Sub-menu:** `/interface/bridge/host`

| Property | Description |
| :-- | :-- |
| **bridge** (*read-only: name*) | The bridge to which the host entry belongs |
| **disabled** (*read-only: flag*) | Indicates whether the static host entry is disabled |
| **dynamic** (*read-only: flag*) | Indicates whether the host was dynamically learned |
| **external** (*read-only: flag*) | Indicates whether the host was learned from an external table, such as a switch chip or Wireless registration table. Static host entries added on hardware-offloaded bridge ports do not display this flag |
| **invalid** (*read-only: flag*) | Indicates whether the host entry is invalid. This flag may appear for statically configured hosts on an interface that has been removed |
| **local** (*read-only: flag*) | Indicates whether the host entry was created from the bridge itself, which displays all local interfaces |
| **mac-address** (*read-only: MAC address*) | The MAC address of the host |
| **on-interface** (*read-only: name*) | The bridge port to which the host is connected |

### Monitoring

To view the active hosts table, use the `print` command. The table displays all MAC addresses that have been learned on the bridge interface, along with flags indicators and connection details.

```ros
[admin@MikroTik] /interface/bridge/host/print
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE            BRIDGE
0   D   B8:69:F4:C9:EE:D7      ether1                  bridge1
1   D   B8:69:F4:C9:EE:D8      ether2                  bridge1
2   DL  CC:2D:E0:E4:B3:38      bridge1                 bridge1
3   DL  CC:2D:E0:E4:B3:39      ether2                  bridge1
```

The output shows:

- **D** flag: Dynamically learned MAC addresses
- **DL** flag: Local interface MAC addresses (the bridge itself and its ports interfaces)
- **VID**: VLAN ID associated with the host entry
- **ON-INTERFACE**: The bridge port where the host was learned
- **BRIDGE**: The bridge interface the host belongs to

### Static Entries

The bridge host table supports static MAC address entries configuration. Static entries is useful in two primary scenarios: directing specific traffic through a designated port, and securing device resources by disabling dynamic MAC learning while relying solely on pre-configured static entries.

The following table lists all configurable parameters for static MAC address entries:

**Sub-menu:** `/interface/bridge/host`

| Property | Description |
| :-- | :-- |
| **bridge** (*name*; Default: **none**) | The bridge interface to which the MAC address is assigned. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables the static MAC address entry. |
| **interface** (*name*; Default: **none**) | Name of the interface where the MAC address traffic is forwarded. |
| **mac-address** (*MAC address*; Default: ) | The MAC address to be added to the host table statically. |
| **vid** (*integer: 1..4094*; Default: ) | VLAN ID associated with the static MAC address entry. |

**Example:** To forward all traffic destined for MAC address **4C:5E:0C:4D:12:43** exclusively through **ether2**, use the following command:

```ros
/interface/bridge/host
add bridge=bridge1 interface=ether2 mac-address=4C:5E:0C:4D:12:43
```

## Multicast Table

---

The Multicast Table displays multicast group membership information learned through IGMP/MLD snooping. When IGMP/MLD snooping is enabled on a bridge, the device actively monitors IGMP/MLD network communications to build a Multicast Database (MDB) of active multicast groups and their subscribed ports members. The bridge then uses this information to intelligently forward multicast traffic only to ports where interested receivers devices are connected, rather than flooding all ports with multicast traffic.

Note that packets addressed to link-local multicast groups 224.0.0.0/24 and ff02::1 are exceptions to this behavior - these addresses are always flooded to all ports and VLANs without restriction, as they are used for network protocol operations.

To view the current multicast database entries table, use the `print` command in the multicast database submenu.

**Sub-menu:** `/interface/bridge/mdb`

| Property | Description |
| :-- | :-- |
| <strong>bridge</strong> (<em>read-only: name</em>) | Shows the bridge interface the entry belongs to. |
| <strong>group</strong> (*read-only:*ipv4 | ipv6 |
| <strong>on-interface</strong> (<em>read-only: name</em>) | Shows the bridge ports which are subscribed to the multicast group. |
| <strong>vid</strong> (<em>read-only: integer</em>) | Shows the VLAN ID for the multicast group, only applies when <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> is enabled. |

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

### Static entries

Since RouterOS version 7.7, it is possible to create static MDB entries for IPv4 and IPv6 multicast groups.

**Sub-menu:** `/interface/bridge/mdb`

| Property | Description |
| :-- | :-- |
| **bridge** (*name*; Default: ) | The bridge interface to which the MDB entry is going to be assigned. |
| **disabled** (*yes \| no*; Default: **no**) | Disables or enables the static MDB entry. |
| **group** (*ipv4 \| ipv6 \| MAC address*; Default: ) | The IPv4, IPv6 or MAC multicast address. Static entries for link-local multicast groups 224.0.0.0/24 and ff02::1 cannot be created, as these packets are always flooded on all ports and VLANs. |
| **interface** (*name*; Default: ) | The list of bridge ports to which the multicast group will be forwarded. |
| **vid** (*integer: 1..4094*; Default: ) | The VLAN ID on which the MDB entry will be created only applies when `vlan-filtering` is enabled. When VLAN ID is not specified, the entry will work in shared-VLAN mode and dynamically apply to all defined VLAN IDs for particular ports. |

For example, to create a static MDB entry for multicast group 229.10.10.10 on ports ether2 and ether3 on VLAN 10, use the command below:

```ros
/interface/bridge/mdb
add bridge=bridge1 group=229.10.10.10 interface=ether2,ether3 vid=10
```

Verify the results with the `print` command:

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=229.10.10.10
Columns: GROUP, VID, ON-PORTS, BRIDGE
 # GROUP         VID  ON-PORTS  BRIDGE 
12 229.10.10.10   10  ether2    bridge1
                      ether3   
```

In case a certain IPv6 multicast group does not need to be snooped and it is desired for it to be flooded on all ports and VLANs, it is possible to create a static MDB entry on all VLANs and ports, including the bridge interface itself. Use the command below to create a static MDB entry for multicast group ff02::2 on all VLANs and ports (modify the `ports` setting for your particular setup):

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

## Bridge Hardware Offloading

---

It is possible to switch multiple ports together if a device has a built-in switch chip. While a bridge is a software feature that will consume CPU's resources, the bridge hardware offloading will allow you to use the built-in switch chip to forward packets at wire speed. This allows you to achieve higher throughput if configured correctly.

![HWoffloading_diagram](/img/8d426fcfc1794e99.webp)

A packet that is received by one of the ports always passes through the switch logic first. Switch logic decides which ports the packet should be going to - usually based on the destination MAC address. Hardware-forwarded packets will not be visible to RouterOS (only statistics will show that a packet has passed through). This is because the packet was already processed by the switch chip and never reached the CPU.

Packets can be forwarded to the CPU via the switch CPU port for management access, routing, firewall rules, or traffic control. This requires configuration specific to your device and use case. Check the manual page for your specific device:

- [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)
- [CRS1xx/2xx series switches](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)
- [Non-CRS series switches](/docs/bridging-and-switching/switch-chip-features)

:::danger
Certain bridge and Ethernet port properties are directly related to switch chip settings. Changing such properties can trigger a **switch chip reset**, temporarily disabling all Ethernet ports. This must be taken into account whenever changing properties in production environments. Such properties include DHCP Snooping, IGMP Snooping, VLAN filtering, L2MTU, Flow Control, and others. The exact settings that can trigger a switch chip reset depend on the device's model.
:::

:::warning
[CRS1xx/2xx series switches](/docs/bridging-and-switching/crs1xx-and-2xx-series-switches#multiple-switch-groups) support multiple hardware offloaded bridges per switch chip. All other devices support only one. Use `hw=yes/no` under `/interface/bridge/port` to select which bridge uses hardware offloading.
:::

The following tables list which bridge features are supported with hardware offloading (✓) or disable hardware offloading (✗) for each switch chip type:

### MikroTik devices with Marvell Prestera Switch

For example: CRS3xx, CRS4xx, CRS5xx, CRS8xx, CCR2116, CCR2216, RDS2216. See [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering | ✓ |
| IGMP Snooping | ✓ |
| DHCP Snooping | ✓ |
| DHCPv6 Snooping | ✓ |
| RA Guard | ✓ |
| Bonding¹ | ✓ |
| MLAG | ✓ |
| Horizon | ✗ |

¹ Only `mode=802.3ad` (LACP), `mode=balance-xor` (static LAG) and `mode=active-backup` bonding interfaces are hardware offloaded. Other modes do not support HW offloading. The switch always uses Layer2+Layer3+Layer4 for transmit hash policy, changing transmit hash policy has no effect.

### 88E6393X, 88E6191X, 88E6190

For example: RB5009 series, L009 series, CCR2004-16G-2S+. See [Switch Chip Features](/docs/bridging-and-switching/switch-chip-features).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering¹ | ✓ |
| IGMP Snooping² | ✓ |
| DHCP Snooping² | ✓ |
| Bonding³ | ✓ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ Does not support `ether-type=0x88a8` or `ether-type=0x9100` (only default `ether-type=0x8100` is supported). No `tag-stacking=yes` support. Using these features disables HW offload.  
² No QinQ support, only the first VLAN tag is parsed. Double-tagged DHCP or IGMP packets may be processed incorrectly.  
³ Only `mode=802.3ad` (LACP), `mode=balance-xor` (static LAG) and `mode=active-backup` bonding interfaces are hardware offloaded. Other modes do not support HW offloading. Limited to Layer2 transmit hash, changing transmit hash policy has no effect.

### MT7621, MT7531, EN7523, RTL8367

For example: hEX S, hAP ax lite, hEX Refresh, RBM33G, RB4011, RB1100AHx4. See [Switch Chip Features](/docs/bridging-and-switching/switch-chip-features).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering¹ | ✓ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ Does not support `ether-type=0x88a8` or `ether-type=0x9100` (only default `ether-type=0x8100` is supported). No `tag-stacking=yes` support. Using these features disables HW offload.

### CRS1xx/CRS2xx series

For example: CRS105, CRS106, CRS109, CRS112, CRS125, CRS210, CRS212, CRS226. See [CRS1xx/2xx series switches](/docs/bridging-and-switching/crs1xx-and-2xx-series-switches).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| IGMP Snooping¹ | ✓ |
| DHCP Snooping¹ | ✓ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ Feature does not work properly in VLAN switching setups.

### QCA8337, Atheros8327, Atheros8316

For example: RB3011, RB1100AHx2, RB850Gx2, cAP ac, wAP ac, Audience, mANTBox, CCR1009. See [Switch Chip Features](/docs/bridging-and-switching/switch-chip-features).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| DHCP Snooping¹ | ✓ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ Feature does not work properly in VLAN switching setups.

### Atheros8227, Atheros7240

For example: hAP lite, hEX lite, PowerBox, wsAP ac lite, RBmAP2nD. See [Switch Chip Features](/docs/bridging-and-switching/switch-chip-features).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

### IPQ-PPE, QCA8386, PIPE 98PX1012

For example: hAP ax series, cAP ax, Chateau ax series, hAP be³ Media, CCR2004-1G-12S+2XS. See [Switch Chip Features](/docs/bridging-and-switching/switch-chip-features).

| Feature | HW Offload |
| :-- | :--: |
| STP/RSTP | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

:::danger
Using `protocol-mode=none` on **IPQ-PPE** enables HW offloaded bridge and can cause issues.  
It is recommended to use a non-HW offloaded bridge by keeping the default `protocol-mode=rstp` setting or by manually setting `hw=no` under `/interface/bridge/port`.
:::

### Example {#example-2}

The following example demonstrates how to configure port switching using a bridge with hardware offloading enabled. This configuration creates a bridge interface and adds multiple Ethernet interfaces as bridge ports. The `hw=yes` bridge port setting is used by default.

```ros
/interface bridge
add name=bridge1
/interface bridge port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

Verify that hardware offloading is active by checking the **H** flag in the bridge port table:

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

## Bridge VLAN Filtering

---

Bridge VLAN Filtering enables VLAN-aware Layer 2 forwarding and allows VLAN tag modification within the bridge. This feature makes the bridge operate more like a traditional Ethernet switch and helps resolve Spanning Tree compatibility issues that can occur when VLAN interfaces are bridged. Configuring Bridge VLAN Filtering is highly recommended to comply with STP (IEEE 802.1D) and RSTP (IEEE 802.1W) standards, and it is mandatory to enable MSTP (IEEE 802.1s) support in RouterOS.

The primary VLAN setting is `vlan-filtering`, which globally controls VLAN awareness and VLAN tag processing for the bridge. When `vlan-filtering` is set to `no`, the bridge ignores VLAN tags, operates in shared-VLAN-learning (SVL) mode, and cannot modify VLAN tags of packets. Enabling `vlan-filtering` activates all bridge VLAN-related functionality and switches to independent-VLAN-learning (IVL) mode. In addition to joining ports for Layer 2 forwarding, the bridge itself functions as an interface and therefore has a Port VLAN ID (pvid).

:::warning
Currently, MikroTik devices with Marvell Prestera switch and RTL8367, 88E6393X, 88E6191X, 88E6190, MT7621, MT7531, and EN7523 switch chips (since RouterOS v7) can use bridge VLAN filtering and hardware offloading simultaneously. Other devices cannot utilize the benefits of a built-in switch chip when bridge VLAN filtering is enabled. These devices should be configured according to the method described in the Basic VLAN switching guide. Using an improper configuration method can cause throughput issues in your network.
:::

### Bridge VLAN Table

The Bridge VLAN table defines per-VLAN port membership and specifies the VLAN tag action for egress traffic. Ports configured as `tagged` transmit frames with their corresponding VLAN ID, while ports configured as `untagged` remove the VLAN tag before transmitting frames. Bridge ports with `frame-types` set to `admit-all` or `admit-only-untagged-and-priority-tagged` are automatically added as untagged ports for their configured PVID.

**Sub-menu:** `/interface/bridge/vlan`

| Property | Description |
| :-- | :-- |
| <strong>bridge</strong> (<em>name</em>; Default: <strong>none</strong>) | The bridge interface to which this VLAN entry applies. |
| <strong>disabled</strong> (<em>yes</em> | <em>no</em>; Default: <strong>no</strong>) |
| <strong>tagged</strong> (<em>interface</em>; Default: <strong>none</strong>) | Interfaces or <a href="/docs/system-information-and-utilities/interface-lists">interface list</a> that transmit frames with a VLAN tag. This setting accepts comma-separated values, for example <code>tagged=ether1,ether2</code>. |
| <strong>untagged</strong> (<em>interface</em>; Default: <strong>none</strong>) | Interfaces or <a href="/docs/system-information-and-utilities/interface-lists">interface list</a> that transmit frames without a VLAN tag. This setting accepts comma-separated values, for example <code>untagged=ether3,ether4</code>. |
| <strong>vlan-ids</strong> (<em>integer 1..4094</em>; Default: <strong>1</strong>) | The VLAN ID or list of VLAN IDs for this port configuration. This setting accepts VLAN ID ranges as well as comma-separated values, for example <code>vlan-ids=100-115,120,122,128-130</code>. |

:::danger
The `vlan-ids` parameter can specify a set or range of VLANs, but this should only be used for tagged ports configurations. When multiple VLANs are specified for access ports configurations, tagged packets may be sent as untagged packets through the wrong access port, regardless of the PVID value.
:::

:::warning
Ensure all required interfaces are added to the bridge VLAN table when using bridge VLAN filtering.

For routing functions to work properly on the same device through ports using bridge VLAN filtering, you must allow access to the bridge interface (this includes the switch-cpu port when hardware-offloaded VLAN filtering is used). This can be done manually by adding the bridge interface itself to the VLAN table as a tagged port. Since RouterOS v7.16, this is done automatically when adding a VLAN interface to a bridge with VLAN filtering enabled (a dynamic entry with the comment "added by vlan on bridge" appears under the `/interface/bridge/vlan` menu). Additional examples can be found in the inter-VLAN routing and management access sections.

Since RouterOS 7.20, a dynamic tagged entry named "added by switch-cpu" is added when the same VLAN ID spans multiple switch chips or is used on both hardware and software ports.
:::

:::danger
When allowing access to the CPU, you are permitting access from a specific port to the router/switch itself. This is not always desirable. Ensure you implement proper firewall filter rules to secure your device when CPU access is allowed from a specific VLAN ID and port. Use firewall filter rules to allow access only to required services.
:::

:::warning
Improperly configured bridge VLAN filtering can cause security issues. Ensure you fully understand how the [Bridge VLAN table](/docs/bridging-and-switching/user-guides/bridge-vlan-table) operates before deploying your device in a production environment.
:::

### Bridge Port Settings

Each bridge port has multiple VLAN-related settings that control untagged VLAN membership, VLAN tagging and untagging behavior, and packet filtering based on VLAN tag presence.

**Sub-menu:** `/interface/bridge/port`

| Property | Description |
| :-- | :-- |
| <strong>frame-types</strong> (<em>admit-all</em> | <em>admit-only-untagged-and-priority-tagged</em> |
| <strong>ingress-filtering</strong> (<em>yes</em> | <em>no</em>; Default: <strong>yes</strong>) |
| <strong>pvid</strong> (<em>integer: 1..4094</em>; Default: <strong>1</strong>) | Port VLAN ID (pvid) specifies which VLAN the untagged ingress traffic is assigned to. This property only has an effect when <span className="ros-background-accent-green-bolder"><code>vlan-filtering</code></span> is set to <span className="ros-icon-success"><code>yes</code></span>. |
| <strong>tag-stacking</strong> (<em>yes</em> | <em>no</em>; Default: <strong>no</strong>) |

### Bridge host table

The Bridge host table displays MAC addresses that have been learned on a bridge interface. When vlan-filtering is enabled, the table also shows the VLAN ID associated with each learned MAC address, enabling independent VLAN learning (IVL) mode.

```ros
[admin@MikroTik] > /interface/bridge/host/print where !local 
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE       BRIDGE
0   D   CC:2D:E0:E4:B3:AA  300 ether3             bridge1
1   D   CC:2D:E0:E4:B3:AB  400 ether4             bridge1
```

### VLAN Example: Trunk and Access Ports

This section demonstrates how to configure a basic VLAN setup with one trunk port and multiple access ports. The trunk port (ether2) carries tagged VLAN traffic between switches or to a router, while access ports (ether6, ether7, ether8) connect to end devices and use untagged VLAN traffic.

![access_ports](/img/dcbdce357964f958.webp)

#### Step 1: Create the Bridge Interface

Create a bridge interface with `vlan-filtering` disabled. This is important because enabling VLAN filtering immediately restricts traffic, which could lock you out of the device before the configuration is complete. For detailed information on managing access to the device during VLAN configuration, refer to the [Management access configuration](#management-access-configuration) section.

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### Step 2: Add Bridge Ports and Configure PVID

Add the physical interfaces to the bridge and configure the Port VLAN ID (pvid) for access ports. The pvid determines which VLAN untagged traffic is assigned to when entering the bridge. The `frame-types` setting controls what kind of traffic each port accepts: tagged only, untagged only, or both.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

#### Step 3: Create Bridge VLAN Table Entries

Create the bridge VLAN table entries. The trunk port (ether2) must be configured as a tagged member, meaning it will send and receive frames with VLAN tags. Access ports are automatically added as untagged members based on their pvid setting, so you only need to specify the tagged port in each VLAN entry.

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=200
add bridge=bridge1 tagged=ether2 vlan-ids=300
add bridge=bridge1 tagged=ether2 vlan-ids=400
```

#### Step 4: Enable VLAN Filtering

Once all VLAN settings are configured, enable VLAN filtering on the bridge to activate the VLAN functionality.

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

#### Step 5: (Optional) Reject Untagged Traffic

As an optional security measure, you can set the bridge to reject untagged traffic by changing the frame-type. This prevents the default VLAN 1 (pvid=1) from being used and ensures only properly tagged traffic is accepted.

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

### VLAN Example - Trunk and Hybrid Ports

![hybrid_ports](/img/90b987271e134d95.webp)

Create a bridge with disabled `vlan-filtering` to avoid losing access to the router before VLANs are completely configured. If you need management access to the bridge, see the [Management access configuration](/docs/bridging-and-switching#management-access-configuration) section.

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

Add bridge ports and specify `pvid` on hybrid VLAN ports to assign untagged traffic to the intended VLAN.  Use the `frame-types` setting to accept only tagged packets on ether2.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200
add bridge=bridge1 interface=ether7 pvid=300
add bridge=bridge1 interface=ether8 pvid=400
```

Add Bridge VLAN entries and specify tagged ports in them. In this example, egress VLAN tagging is done on ether6, ether7, ether8 ports too, making them into hybrid ports. Bridge ports with `frame-types` set to `admit-all` will be automatically added as untagged ports for the `pvid` VLAN.

```ros
/interface/bridge/vlan 
add bridge=bridge1 tagged=ether2,ether7,ether8 vlan-ids=200
add bridge=bridge1 tagged=ether2,ether6,ether8 vlan-ids=300
add bridge=bridge1 tagged=ether2,ether6,ether7 vlan-ids=400
```

In the end, when VLAN configuration is complete, enable Bridge VLAN Filtering.

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

An Optional step is to set `frame-types=admit-only-vlan-tagged` on the bridge interface in order to disable the default untagged VLAN 1 (`pvid=1`).

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

:::danger
You don't have to add access ports as untagged ports, because they will be added dynamically as untagged ports with the VLAN ID that is specified in `pvid`, you can specify just the trunk port as a tagged port. All ports that have the same `pvid` set will be added as untagged ports in a single entry. You must take into account that the bridge itself is a port and it also has a `pvid` value, this means that the bridge port also will be added as an untagged port for the ports that have the same `pvid`. You can circumvent this behavior by either setting different `pvid` on all ports (even the trunk port and bridge itself), or using `frame-type` set to `accept-only-vlan-tagged`.
:::

### VLAN Example - InterVLAN Routing by Bridge

![vlan_routing](/img/f659d62947a98802.webp)

Create a bridge with disabled `vlan-filtering` to avoid losing access to the router before VLANs are completely configured.  If you need management access to the bridge, see the [Management access configuration](/docs/bridging-and-switching#management-access-configuration) section.

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

Add bridge ports and specify `pvid` for VLAN access ports to assign their untagged traffic to the intended VLAN. Use the `frame-types` setting to accept only untagged packets.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

Add Bridge VLAN entries and specify tagged ports in them. In this example **bridge1** interface is the VLAN trunk that will send traffic further to do InterVLAN routing. Bridge ports with `frame-types` set to `admit-only-untagged-and-priority-tagged` will be automatically added as untagged ports for the `pvid` VLAN.

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 vlan-ids=200
add bridge=bridge1 tagged=bridge1 vlan-ids=300
add bridge=bridge1 tagged=bridge1 vlan-ids=400
```

Configure VLAN interfaces on the **bridge1** to allow handling of tagged VLAN traffic at the routing level and set IP addresses to ensure routing between VLANs as planned.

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

In the end, when VLAN configuration is complete, enable Bridge VLAN Filtering:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

An optional step is to set `frame-types=admit-only-vlan-tagged` on the bridge interface in order to disable the default untagged VLAN 1 (`pvid=1`).

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

Since RouterOS v7, it is possible to route traffic using L3 HW offloading on certain devices. See more details on [L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading).

### Management access configuration

There are multiple ways to set up management access on a device that uses bridge VLAN filtering. Below are some of the most popular approaches to properly enable access to a router/switch. Start by creating a bridge without VLAN filtering enabled:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### Untagged Access Without VLAN Filtering

In cases where VLAN filtering is not enabled on the bridge and management access via untagged traffic is required, the configuration is straightforward. The only necessary step is to assign an IP address directly to the bridge interface itself. Since the bridge operates at Layer 2 without VLAN tagging, any untagged traffic entering the bridge ports will be able to communicate with the IP address assigned to the bridge interface without additional configuration.

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

This approach provides the simplest method for accessing the router or switch for management purposes when VLAN filtering is not part of the network design.

#### Tagged Access Without VLAN Filtering

This method is used when you want to manage the router/switch using tagged VLAN traffic, but without enabling bridge VLAN filtering. In this scenario, a separate VLAN interface is created on top of the bridge to handle the tagged management traffic. This approach is useful when you need to access the device through a specific VLAN ID while keeping the bridge configuration simple and straightforward.

To configure tagged management access, first create a VLAN interface on the bridge with the desired VLAN ID, then assign an IP address to that VLAN interface. This allows the router to be reachable through the tagged VLAN while maintaining the bridge in its default state (without VLAN filtering enabled). The VLAN interface acts as a logical sub-interface that inherits the MAC address from the parent bridge interface.

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

This configuration creates a management VLAN (VLAN 99) on the bridge, making the device accessible at IP address 192.168.99.1 through any port that carries VLAN 99 tagged traffic.

#### Tagged Access with VLAN Filtering

In scenarios where VLAN filtering is enabled on the bridge and management access through tagged traffic is required, additional configuration steps are necessary. This method allows you to reach the router/switch management interface using a specific VLAN ID (VLAN 99 in this example) through tagged traffic on designated ports.

First, create a VLAN interface on top of the bridge and assign an IP address to it. This VLAN interface will handle the tagged management traffic:

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

Next, you must add the appropriate entries to the bridge VLAN table to permit tagged traffic on the ports where management access will be initiated. For instance, if you need to access the device from ports **ether3**, **ether4**, and **sfp-sfpplus1** using VLAN 99 tagged traffic, include the **bridge1** interface itself in the tagged port list (the bridge interface must be tagged to allow the VLAN interface to communicate with the switch CPU):

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3,ether4,sfp-sfpplus1 vlan-ids=99
```

Once the VLAN table is properly configured, you can enable VLAN filtering on the bridge:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

This configuration enables management access through tagged VLAN 99 traffic while maintaining the security benefits of VLAN filtering. The bridge interface itself is included as a tagged member to ensure proper communication between the VLAN interface and the switch CPU for routing and management purposes.

### Untagged Access with VLAN Filtering

When bridge VLAN filtering is enabled and you need to access the device using untagged traffic, you must ensure that the management VLAN interface uses the same VLAN ID as the untagged port VLAN ID (configured via the `pvid` parameter). This ensures that untagged traffic from access ports can properly communicate with the router's management interface.

First, create a VLAN interface on the bridge and assign an IP address to it, just as you would in the previous example. This VLAN interface will handle the management traffic:

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

For example, if you want untagged ports **ether2** and **ether3** to be able to communicate with the VLAN 99 management interface, these ports must be configured with a `pvid` value that matches the management VLAN ID. Additionally, you need to add the bridge interface itself as a tagged port member in the VLAN table, which allows the router to process the tagged management traffic. You can also add additional tagged ports if needed for your specific network topology (see the previous examples for more details on tagged port configuration):

```ros
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan 
add bridge=bridge1 tagged=bridge1 untagged=ether2,ether3 vlan-ids=99
```

Once you have completed the VLAN table configuration, you can enable VLAN filtering on the bridge. This will activate all VLAN-related functionality and begin filtering traffic based on your VLAN settings:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

#### Changing untagged VLAN for the bridge interface

In case VLAN filtering is used, it is possible to change the untagged VLAN ID for the bridge interface using the `pvid` setting. Note that creating routable VLAN interfaces and allowing tagged traffic on the bridge is a more flexible and generally recommended option.

First, create an IP address on the bridge interface.

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

For example, untagged **bridge1** traffic should be able to communicate with untagged **ether2** and **ether3** ports and tagged **sfp-sfpplus1** port in VLAN 99. In order to achieve this, **bridge1**, **ether2**, **ether3** should be configured with the same `pvid` and sfp-sfpplus1 should be added as a tagged member.

```ros
/interface/bridge
set [find name=bridge1] pvid=99
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=bridge1,ether2,ether3 vlan-ids=99
```

After that you can enable VLAN filtering:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::warning
If the connection to the router/switch through an IP address is not required, then steps for adding an IP address can be skipped since a connection to the router/switch through Layer2 protocols (e.g. MAC-telnet) will be working either way.
:::

### VLAN Tunneling (QinQ)

Since RouterOS v6.43 the RouterOS bridge is IEEE 802.1ad compliant and it is possible to filter VLAN IDs based on Service VLAN ID (0x88a8) rather than Customer VLAN ID (0x8100). The same principles can be applied as with IEEE 802.1Q VLAN filtering (the same setup examples can be used). Below is a topology for a common **Provider bridge**:

![Provider_bridge](/img/0285416b3135c6c9.webp)

In this example, **R1**, **R2**, **R3,** and **R4** might be sending any VLAN tagged traffic by 802.1Q (CVID), but **SW1** and **SW2** need to isolate traffic between routers in a way that **R1** is able to communicate only with **R3**, and **R2** is only able to communicate with **R4**. To do so, you can tag all ingress traffic with an SVID and only allow these VLANs on certain ports. Start by enabling the service tag 0x88a8, introduced by `802.1ad`, on the bridge. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x88a8
```

In this setup, **ether1** and **ether2** are going to be access ports (untagged), use the `pvid` parameter to tag all ingress traffic on each port, use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200
add interface=ether2 bridge=bridge1 pvid=300
add interface=ether3 bridge=bridge1
```

Specify tagged and untagged ports in the bridge VLAN table. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

When the bridge VLAN table is configured, you can enable bridge VLAN filtering. Use these commands on **SW1** and **SW2:**

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::danger
By enabling vlan-filtering you will be filtering out traffic destined to the CPU. Before enabling VLAN filtering you should make sure that you set up a Management port.

Note that if you are using the new EtherType/TPID 0x88a8 (service tag) and you also need a VLAN interface for your Service VLAN, you will also have to apply the `use-service-tag` parameter on the VLAN interface.
:::

:::danger
When `ether-type=0x8100` is configured, the bridge checks the outer VLAN tag to see if it is using EtherType `0x8100`. If the bridge receives a packet with an outer tag that has a different EtherType, it will mark the packet as `untagged`. Since RouterOS only checks the outer tag of a packet, it is not possible to filter 802.1Q packets when the 802.1ad protocol is used.
:::

:::warning
Currently, only MikroTik devices with Marvell Prestera switch are capable of hardware offloaded VLAN filtering using the Service tag, EtherType/TPID `0x88a8`.
:::

:::danger
Devices with switch chip Marvell-98DX3257 (e.g. CRS354 series) do not support VLAN filtering on 1Gbps Ethernet interfaces for other VLAN types (`0x88a8` and `0x9100`).
:::

### Tag stacking

Since RouterOS v6.43 it is possible to forcefully add a new VLAN tag over any existing VLAN tags. This feature can be used to achieve a CVID stacking setup, where a CVID (0x8100) tag is added before an existing CVID tag. This type of setup is very similar to the Provider bridge setup. To achieve the same setup but with multiple CVID tags (CVID stacking) we can use the same topology:

![Tag_stacking](/img/ed256f307c0776d1.webp)

In this example **R1**, **R2**, **R3,** and **R4** might be sending any VLAN tagged traffic, it can be 802.1ad, 802.1Q or any other type of traffic, but **SW1** and **SW2** need to isolate traffic between routers in a way that **R1** is able to communicate only with **R3**, and **R2** is only able to communicate with **R4**. To do so, you can tag all ingress traffic with a new CVID tag and only allow these VLANs on certain ports. Start by selecting the proper EtherType, use these commands on **SW1** and **SW2**:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x8100
```

In this setup, **ether1** and **ether2** will ignore any VLAN tags that are present and add a new VLAN tag. Use the `pvid` parameter to tag all ingress traffic on each port and allow `tag-stacking` on these ports. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200 tag-stacking=yes
add interface=ether2 bridge=bridge1 pvid=300 tag-stacking=yes
add interface=ether3 bridge=bridge1
```

Specify tagged and untagged ports in the bridge VLAN table. You only need to specify the VLAN ID of the outer tag. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

When the bridge VLAN table is configured, you can enable bridge VLAN filtering, which is required in order for the pvid parameter to have any effect. Use these commands on **SW1** and **SW2:**

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::danger
By enabling vlan-filtering you will be filtering out traffic destined to the CPU; before enabling VLAN filtering you should make sure that you set up a Management port.
:::

### MVRP

Multiple VLAN Registration Protocol (MVRP) is a protocol based on Multiple Registration Protocol (MRP) which allows registering attributes (VLAN IDs in the case of MVRP) with other members of a Bridged LAN.

An MRP application can make or withdraw declarations of attributes which result in registration or leaving of those attributes with other MRP participants.

Here's how it works.

MRP consists of two parts:

- **Applicant** - responsible for sending declarations (or leaves). Its behavior can be configured on a per-port basis using the setting called `mvrp-applicant-state`, and per-VLAN using the `mvrp-forbidden` setting.
- **Registrar** - responsible for registering incoming declarations. Its configuration can be set per-port using the `mvrp-registrar-state` setting, and per-VLAN using the `mvrp-forbidden` setting.

**Registration Propagation:** Incoming registration on a bridge port dynamically makes that specific port a tagged VLAN member. Additionally, the attributes associated with this registration are spread to all active (forwarding) bridge ports as a declaration.

**Declaration Operation:** In case of MVRP, the configured VLANs get declared on each port, but they will only get configured as members of those VLANs when a declaration is received from the LAN (Registrar will register the VLAN). From the perspective of an end-station, a single declaration will be registered on each upstream port across the entire LAN. When another end-station declares the same attribute, a path of registrations will be made between the two (or more) end stations, see the picture below.

MVRP helps to dynamically propagate VLAN information throughout the bridged network and configure VLANs only on the needed ports. This makes the network efficient by avoiding unnecessary traffic flooding.

As noted before, MVRP is only active on ports that are forwarding. In the case of MSTP, declarations and registrations are made only if the port is forwarding in the MSTI in which the VLAN is mapped.

The point-to-point ports speed up the process of registration (or leaving). Manually configuring `point-to-point=yes` can be advantageous for non-Ethernet interfaces.

![MVRP](/img/33d81c5bbb103a21.webp)

#### Property Reference

**Sub-menu:** `/interface/bridge`

| Property | Description |
| :-- | :-- |
| **mvrp** (*yes* \| *no*; Default: **no**) | Enables MVRP for bridge. It ensures that the MAC address 01:80:C2:00:00:21 is trapped and not forwarded. The `vlan-filtering` must be enabled. |

**Sub-menu:** `/interface/bridge/port`

The port menu enables control over the applicant and registrar settings on a per-port basis.

| Property | Description |
| :-- | :-- |
| **mvrp-applicant-state** (*non-participant \| normal-participant;* Default: **normal-participant**) | MVRP applicant options: <br/><ul><li><strong>non-participant</strong> - port does not send any MRP messages;</li><li><strong>normal-participant </strong>- port participates normally in MRP exchanges.</li></ul> |
| **mvrp-registrar-state** (*fixed \| normal*; Default: **normal**) | MVRP registrar options: <br/><ul><li><strong>fixed</strong> - port ignores all MRP messages, and remains Registered (IN) in all configured vlans.</li><li><strong>normal </strong>- port receives MRP messages and handles them according to the standard.</li></ul> |

To monitor the currently declared and registered VLAN IDs, use the `monitor` command.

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

**Sub-menu:** `/interface/bridge/vlan`

All ports that are members of static VLANs or dynamic untagged VLANs created by the port `pvid` setting are treated as "fixed." This means the registrar disregards all MRP messages and remains registered (IN) for those VLANs.

When a VLAN is neither manually configured nor created by the port `pvid` setting, incoming registrations on a bridge port can dynamically designate that specific port as a tagged VLAN member. The `mvrp-forbidden` feature allows creating a list of ports that are restricted from registering for a specific VLAN ID.

VLANs that are static or dynamic will be declared by the applicants unless this functionality is disabled by the port's `mvrp-applicant-state`, or by the VLAN's `mvrp-forbidden` setting.

| Property | Description |
| :-- | :-- |
| **mvrp-forbidden** (*interfaces*; Default: ) | Ports that ignore all MRP messages and remain Not Registered (MT), as well as disable applicant from declaring specific VLAN ID. |

**Sub-menu:** `/interface/bridge/vlan/mvrp`

The MVRP attributes menu can be used to see internal MVRP attribute states, as specified in the IEEE 802.1Q-2011.

| Property | Description |
| :-- | :-- |
| **applicant-state** | The Applicant state machine that declares attributes. Its state can be VO, VP, VN, AN, AA, QA, LA, AO, QO, AP, QP, or LO. Each state consists of two letters. <br/> The first letter indicates the state: <br/><ul><li>V—Very anxious;</li><li>A—Anxious;</li><li>Q—Quiet;</li><li>L—Leaving.</li></ul> The second letter indicates the membership state: <br/><ul><li>A - Active member;</li><li>P - Passive member;</li><li>O - Observer;</li><li>N - New.</li></ul> For example, VP indicates "Very anxious, Passive member." |
| **registrar-state** | The Registrar state machine that records the registration state of attributes declared by other participants. Its state can be IN, LV, or MT: <br/><ul><li>IN—Registered;</li><li>LV—Previously registered, but now being timed out;</li><li>MT—Not registered.</li></ul> |

```ros
[admin@Mikrotik] /interface/bridge/vlan/mvrp/print where vlan-id=10
Columns: BRIDGE, PORT, VLAN-ID, REGISTRAR-STATE, APPLICANT-STATE, LAST-EVENT
 #  BRIDGE    PORT           VLAN-ID  REGISTRAR-STATE  APPLICANT-STATE  LAST-EVENT
 1  bridge67  sfp-sfpplus1        10  IN               Quiet Active     JoinIn    
 9  bridge67  sfp-sfpplus5        10  MT               Quiet Active     JoinEmpty 
17  bridge67  sfp-sfpplus9        10  MT               Quiet Active     JoinEmpty 
25  bridge67  sfp-sfpplus13       10  IN               Quiet Active     JoinIn 
```

## Fast Forward

---

Fast Forward allows forwarding packets faster under special conditions. When Fast Forward is enabled, then the bridge can process packets even faster since it can skip multiple bridge-related checks, including MAC learning. Below you can find a list of conditions that **MUST** be met in order for Fast Forward to be active:

- Bridge has `fast-forward` set to `yes`.
- Bridge has only 2 running ports.
- Both bridge ports support [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path), Fast Path is active on ports and globally on the bridge.
- Bridge Hardware Offloading is disabled.
- Bridge VLAN Filtering is disabled.
- Bridge DHCP snooping is disabled.
- `unknown-multicast-flood` is set to `yes`.
- `unknown-unicast-flood` is set to `yes`.
- `broadcast-flood` is set to `yes`.
- MAC address for the bridge matches a MAC address from one of the bridge slave ports.
- `horizon` for both ports is set to `none`.

:::warning
Fast Forward disables MAC learning; this is by design to achieve faster packet forwarding. MAC learning prevents traffic from flooding multiple interfaces, but MAC learning is not needed when a packet can only be sent out through just one interface.
:::

:::danger
Fast Forward is disabled when hardware offloading is enabled. Hardware offloading can achieve full wire-speed performance when it is active since it will use the built-in switch chip (if such exists on your device). Fast forward uses the CPU to forward packets. When comparing throughput results, you would get such results: Hardware offloading > Fast Forward > Fast Path > Slow Path.
:::

It is possible to check how many packets were processed by Fast Forward:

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
If packets are processed by Fast Path, then Fast Forward is not active. Packet count can be used as an indicator of whether Fast Forward is active or not.
:::

Since RouterOS 6.44 it is possible to monitor Fast Forward status, for example:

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
Disabling or enabling fast-forward will temporarily disable all bridge ports for settings to take effect. This must be taken into account whenever changing this property in production environments since it can cause all packets to be temporarily dropped.
:::

## IGMP/MLD Snooping

---

The bridge supports IGMP/MLD snooping. It controls multicast streams and prevents multicast flooding on unnecessary ports. Its settings are placed in the bridge menu and it works independently on every bridge interface. Software-driven implementation works on all devices with RouterOS, but MikroTik devices with Marvell Prestera switch, and 88E6393X, 88E6191X, 88E6190 switch chips also support IGMP/MLD snooping with hardware offloading. See more details on [IGMP/MLD snooping manual](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping).

## DHCP Snooping and DHCP Option 82

---

DHCP Snooping and DHCP Option 82 are supported by bridge. The DHCP Snooping is a Layer2 security feature that prevents unauthorized DHCP servers from providing malicious information to users. In RouterOS, you can specify which bridge ports are trusted (where a known DHCP server resides and DHCP messages should be forwarded) and which are untrusted (usually used for access ports, received DHCP server messages will be dropped). The DHCP Option 82 is additional information (Agent Circuit ID and Agent Remote ID) provided by DHCP Snooping enabled devices that allows identifying the device itself and DHCP clients.

![Dhcp_snooping](/img/1e3b5abc626baf0c.webp)

In this example, SW1 and SW2 are DHCP Snooping and Option 82-enabled devices. First, we need to create a bridge, assign interfaces and mark trusted ports. Use these commands on **SW1**:

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2 trusted=yes
```

For SW2, the configuration will be similar, but we also need to mark ether1 as trusted, because this interface is going to receive DHCP messages with Option 82 already added. You need to mark all ports as trusted if they are going to receive DHCP messages with added Option 82, otherwise these messages will be dropped. Also, we add ether3 to the same bridge and leave this port untrusted, imagining there is an unauthorized (rogue) DHCP server. Use these commands on **SW2**:

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge interface=ether1 trusted=yes
add bridge=bridge interface=ether2 trusted=yes
add bridge=bridge interface=ether3
```

Then we need to enable DHCP Snooping and configure Option 82. Starting from RouterOS version 7.23, it is possible to configure custom Remote ID and Circuit ID values using predefined variables (such as BRIDGEMAC, HOSTNAME, INTERFACE, VID). See the `dhcp-agent-circuit-id`, `dhcp-agent-remote-id` properties for more details. In case your DHCP server does not support DHCP Option 82 or you do not implement any Option 82-related policies, this step is not mandatory. In this configuration example, we are using these commands on **SW1** and **SW2**:

```ros
/interface/bridge
set [find where name="bridge"] dhcp-snooping=yes dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)"
```

Now both devices will analyze what DHCP messages are received on bridge ports. The **SW1** is responsible for adding and removing the DHCP Option 82. The **SW2** will limit rogue DHCP servers from receiving any discovery messages and drop malicious DHCP server messages from ether3.

:::warning
Currently, MikroTik devices with Marvell Prestera switch and 88E6393X, 88E6191X, 88E6190 switch chips fully support hardware offloaded DHCP Snooping and Option 82. For CRS1xx and CRS2xx series switches, it is possible to use DHCP Snooping along with VLAN switching, but then you need to make sure that DHCP packets are sent out with the correct VLAN tag using egress ACL rules. Other devices are capable of using DHCP Snooping and Option 82 features along with hardware offloading, but you must make sure that there is no VLAN-related configuration applied to the device, otherwise, DHCP Snooping and Option 82 might not work properly. See the Bridge Hardware Offloading section with supported features.
:::

:::info
Starting from RouterOS v7.17, DHCP snooping is supported with hardware offloading on bonding interfaces.
:::

### DHCP Snooping Binding Table

The DHCP snooping binding database is a runtime table generated by a bridge and intended to store DHCP leases provided by DHCP servers connected to trusted ports. Each entry records the client’s MAC address, assigned IP address, lease expiration time, VLAN ID, and the physical interface on which the client was seen. The bridge can utilize this database to enhance security. Namely, when a frame arrives on an untrusted port, the switch verifies that the source MAC/IP pair matches a stored binding before forwarding the packet, thereby blocking traffic from rogue DHCP servers or spoofed hosts, preventing address‑theft attacks, and enabling features such as IP‑Source‑Guard, ARP‑Inspection.

The present implementation of the DHCPv4 snooping binding table has been built on top of the existing `/interface/bridge/host` table. The relevant DHCP information is retrieved from DHCP messages traversing the bridge.

:::danger
The DHCP-related information collected by the bridge and summarized in the binding table is lost each time the bridge or just the DHCP snooping is disabled.
:::

The current status of the DHCP client is indicated by the `dhcpv4-status`. The possible status values are as follows: `searching`, `requesting`, `bound`, `renewing`, `rebinding`, `expired`, and `relay-agent`. The last one can appear only when a DHCP request message is received from a DHCP client hiding behind a relay agent.

The `dhcpv4-ip` shows the IP addresses granted by DHCP servers, while the `dhcpv4-server-id` column indicates the server ID. The `dhcpv4-expires-after` column shows the time left till the end of the current lease period provided by the DHCP server to a client.

When VLAN filtering is enabled on the bridge each host is identified not only by its MAC address, but by a pair MAC - VLAN ID.

The active DHCP binding table entries in Winbox:

![FDB with DHCP binding table in Winbox](/img/a51a51d564206202.png)

The active DHCP binding table entries in console:

![FDB with DHCP binding table in console](/img/509a91e9576f9771.png)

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

- [CRS1xx/2xx series switches](/docs/bridging-and-switching/crs1xx-and-2xx-series-switches)
- [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)
- [Switch chip features](/docs/bridging-and-switching/switch-chip-features)
- [MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)
- [Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
- [Bridge VLAN Table](/docs/bridging-and-switching/user-guides/bridge-vlan-table)
