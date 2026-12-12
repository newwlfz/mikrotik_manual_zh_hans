---
title: "CRS1xx and 2xx series switches"
description: 'The page introduces MikroTik RouterOS CRS1xx and 2xx series switches, highlighting their high-performance features including Layer 2/3 switching, VLAN support, QoS tools, mirroring capabilities, and port isolation options. It details model differences, technical specifications like CPU speed and jumbo frame sizes, and provides abbreviations for VLAN-related terms.'
tags:
  - 'vlan'
  - 'qos'
  - 'switching'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/crs1xx-and-2xx-series-switches
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T12:34:41.336Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

Cloud Router Switch 系列是高度集成的交换机，配备高性能 MIPS CPU 和功能丰富的数据包处理器。CRS 交换机可应用于各种以太网场景，包括非网管型交换机、二层网管型交换机、运营商交换机以及无线/有线统一数据包处理。配置示例请参阅 [Cloud Router Switch](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)。

:::danger
本文适用于 CRS1xx 和 CRS2xx 系列交换机，不适用于配备 Marvell Prestera 交换芯片的 MikroTik 设备（例如 CRS3xx）。有关配备 Marvell Prestera 交换芯片的 MikroTik 设备，请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features) 手册。
:::

| 功能 | 说明 |
| :-- | :-- |
| **转发** | <ul class="bullets"><li>可配置端口用于交换或路由</li><li>完全无阻塞的线速交换</li><li>单播 FDB 中最多 16k 条 MAC 表项，用于二层单播转发</li><li>组播 FDB 中最多 1k 条 MAC 表项，用于组播转发</li><li>保留 FDB 中最多 256 条 MAC 表项，用于控制和管理</li><li>所有转发数据库均支持 IVL 和 SVL</li><li>可配置基于端口的 MAC 学习限制</li><li>支持巨型帧（CRS1xx/2xx：9204 字节；CRS125/CRS109：4064 字节）</li><li>支持 IGMP Snooping</li></ul> |
| **镜像** | <ul class="bullets"><li>多种镜像类型：<ul class="bullets"><li>基于端口的镜像</li><li>基于 VLAN 的镜像</li><li>基于 MAC 的镜像</li></ul></li><li>2 个独立的镜像分析端口</li></ul> |
| **VLAN** | <ul class="bullets"><li>完全兼容 IEEE802.1Q 和 IEEE802.1ad VLAN</li><li>4k 个活动 VLAN</li><li>灵活的 VLAN 分配：<ul class="bullets"><li>基于端口的 VLAN</li><li>基于协议的 VLAN</li><li>基于 MAC 的 VLAN</li></ul></li><li>任意 VLAN 间的转换与交换</li><li>1:1 VLAN 交换（VLAN 到端口映射）</li><li>VLAN 过滤</li></ul> |
| **端口隔离与泄漏** | <ul class="bullets"><li>适用于 Private VLAN 实现</li><li>3 种端口配置类型：Promiscuous、Isolated 和 Community</li><li>最多 28 个 Community 配置</li><li>泄漏配置允许绕过出站 VLAN 过滤</li></ul> |
| **链路聚合** | <ul class="bullets"><li>支持静态链路聚合组</li><li>最多 8 个端口聚合组</li><li>每个端口聚合组最多 8 个成员端口</li><li>硬件自动故障转移和负载均衡</li></ul> |
| **服务质量（QoS）** | <ul class="bullets"><li>灵活的 QoS 分类和分配：<ul class="bullets"><li>基于端口</li><li>基于 MAC</li><li>基于 VLAN</li><li>基于协议</li><li>基于 PCP/DEI</li><li>基于 DSCP</li><li>基于 ACL</li></ul></li><li>QoS 重标记和重映射，用于服务提供商与客户端网络之间的 QoS 域转换</li><li>根据配置的优先级覆盖各项 QoS 分配</li></ul> |
| **整形与调度** | <ul class="bullets"><li>每个物理端口 8 个队列</li><li>按端口、按队列、按队列组整形</li></ul> |
| **访问控制列表** | <ul class="bullets"><li>入站和出站 ACL 表</li><li>最多 128 条 ACL 规则（受 RouterOS 限制）</li><li>基于端口以及 L2、L3、L4 协议头字段进行分类</li><li>ACL 操作包括过滤、转发以及修改协议头字段</li></ul> |

## Cloud Router Switch 型号 {#cloud-router-switch-models}

---

本表说明 Cloud Router Switch 各型号之间的主要差异。

|  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Model** | **Switch Chip** | **CPU** | **Wireless** | **SFP+ port** | **Access Control List** | **Jumbo Frame (Bytes)** |
| **CRS105-5S-FB** | QCA-8511 | 400MHz | - | - | + | 9204 |
| **CRS106-1C-5S** | QCA-8511 | 400MHz | - | - | + | 9204 |
| **CRS112-8G-4S** | QCA-8511 | 400MHz | - | - | + | 9204 |
| **CRS210-8G-2S+** | QCA-8519 | 400MHz | - | + | + | 9204 |
| **CRS212-1G-10S-1S+** | QCA-8519 | 400MHz | - | + | + | 9204 |
| **CRS226-24G-2S+** | QCA-8519 | 400MHz | - | + | + | 9204 |
| **CRS125-24G-1S** | QCA-8513L | 600MHz | - | - | - | 4064 |
| **CRS125-24G-1S-2HnD** | QCA-8513L | 600MHz | + | - | - | 4064 |
| **CRS109-8G-1S-2HnD** | QCA-8513L | 600MHz | + | - | - | 4064 |

## 缩写与说明 {#abbreviations-and-explanations}

---

CVID - 客户 VLAN ID：IEEE 802.1ad 帧的内层 VLAN 标签 ID

SVID - 服务 VLAN ID：IEEE 802.1ad 帧的外层 VLAN 标签 ID。

IVL - 独立 VLAN 学习：学习/查找同时基于 MAC 地址和 VLAN ID。

SVL - 共享 VLAN 学习：学习/查找基于 MAC 地址，而不基于 VLAN ID。

TPID - 标签协议标识符

PCP - Priority Code Point（优先级代码点）：3 位字段，表示 IEEE 802.1p 优先级

DEI - Drop Eligible Indicator（可丢弃指示）

DSCP - Differentiated Services Code Point（区分服务代码点）

Drop precedence - 丢弃优先级：CRS 交换机内部的一种 QoS 属性，用于数据包入队或丢弃。

## 端口交换 {#port-switching}

---

要在 CRS1xx/2xx 系列交换机上设置端口交换，请参阅[网桥硬件卸载](/docs/bridging-and-switching/crs1xx-and-2xx-series-switches#bridge-hardware-offloading)页面。

:::warning
在创建硬件卸载网桥时添加交换端口组，CRS 交换机会创建动态保留 VLAN 条目（VLAN4091、VLAN4090、VLAN4089 等）。这些 VLAN 是内部运行所必需的，其优先级低于用户配置的 VLAN。
:::

### 多个交换机分组 {#multiple-switch-groups}

CRS1xx/2xx 系列交换机允许使用多个启用硬件卸载的网桥；这样可以轻松隔离多个交换机分组。只需创建多个网桥并启用硬件卸载即可。

:::warning
多个启用硬件卸载的网桥配置旨在提供快速、简单的端口隔离方案，但会限制 CRS 交换机芯片支持的部分 VLAN 功能。对于高级配置，请在 CRS 交换机芯片内为所有端口使用一个网桥，配置 VLAN，并使用端口隔离配置文件隔离端口组。
:::

:::danger
CRS1xx/2xx 系列交换机可以在启用 (R)STP 的情况下运行多个启用硬件卸载的网桥，但不建议这样做，因为设备并非设计为在硬件层面运行多个 (R)STP 实例。要隔离多个交换机分组并启用 (R)STP，应使用端口隔离配置文件隔离端口组。
:::

## 全局设置 {#global-settings}

---

CRS 交换芯片可通过 `/interface/ethernet/switch` 控制台菜单进行配置。

**子菜单：** `/interface/ethernet/switch`

| 属性 | 说明 |
| :-- | :-- |
| **name**（*字符串值*；默认值：**switch1**） | 交换机的名称。 |
| **bridge-type**（*customer-vid-used-as-lookup-vid \| service-vid-used-as-lookup-vid*；默认值：**customer-vid-used-as-lookup-vid**） | 网桥类型定义将哪个 VLAN 标签用作 Lookup-VID。Lookup-VID 用作所有基于 VLAN 的查找的 VLAN 键。 |
| **mac-level-isolation**（*yes \| no*；默认值：**yes**） | 全局启用或禁用 MAC 层隔离。启用后，交换机将检查单播转发表中的源和目标 MAC 地址表项及其 `isolation-profile`。默认情况下，交换机会学习 MAC 地址并将其放入 `promiscuous` 隔离配置。创建静态单播表项时可以使用其他隔离配置。如果源或目标 MAC 地址位于 `promiscuous` 隔离配置中，则转发数据包。如果源和目标 MAC 地址都位于相同的 `community1` 或 `community2` 隔离配置中，则转发数据包。当源和目标 MAC 地址的隔离配置为 `isolated`，或者源和目标 MAC 地址的隔离配置来自不同的隔离组（例如源 MAC 地址为 `community1`，目标 MAC 地址为 `community2`）时，数据包会被丢弃。全局禁用 MAC 层隔离时，隔离将被绕过。 |
| **use-svid-in-one2one-vlan-lookup**（*yes \| no*；默认值：**no**） | 是否使用服务 VLAN ID 进行 1:1 VLAN 交换查找。 |
| **use-cvid-in-one2one-vlan-lookup**（*yes \| no*；默认值：**yes**） | 是否使用客户 VLAN ID 进行 1:1 VLAN 交换查找。 |
| <strong>multicast-lookup-mode</strong>（<em>dst-ip-and-vid-for-ipv4 &#124; dst-mac-and-vid-always</em>；<br/>默认值：<strong>dst-ip-and-vid-for-ipv4</strong>） | IPv4 组播桥接的查找模式。<ul class="bullets"><li>dst-mac-and-vid-always：对于所有数据包类型，查找键为目标 MAC 和 VLAN ID。</li><li>dst-ip-and-vid-for-ipv4：对于 IPv4 数据包，查找键为目标 IP 和 VLAN ID。对于其他数据包类型，查找键为目标 MAC 和 VLAN ID。</li></ul> |
| **unicast-fdb-timeout**（*时间间隔*；默认值：**5m**） | 单播 FDB 表项的超时时间。 |
| **override-existing-when-ufdb-full**（*yes \| no*；默认值：**no**） | 启用或禁用当 UFDB 已满时覆盖老化值最低的现有表项。 |

| 属性 | 说明 |
| :-- | :-- |
| **drop-if-no-vlan-assignment-on-ports**（*端口*；默认值：**none**） | 未应用基于 MAC 的 VLAN 分配、基于协议的 VLAN 分配或入口 VLAN 转换时丢弃帧的端口。 |
| **drop-if-invalid-or-src-port- -not-member-of-vlan-on-ports**（*端口*；默认值：**none**） | 丢弃无效帧以及其他端口 VLAN ID 帧的端口。 |
| **unknown-vlan-lookup-mode**（*ivl \| svl*；默认值：**svl**） | 具有无效 VLAN 的数据包的查找和学习模式。 |
| **forward-unknown-vlan**（*yes \| no*；默认值：**yes**） | 是否允许转发不属于 VLAN 表的 VLAN。 |

| 属性 | 说明 |
| :-- | :-- |
| **bypass-vlan-ingress-filter-for**（*protocols*；默认：**none**） | 从入方向 VLAN 过滤中排除的协议。即使这些协议的 VLAN 无效，也不会被丢弃。（arp、dhcpv4、dhcpv6、eapol、igmp、mld、nd、pppoe-discovery、ripv1） |
| **bypass-ingress-port-policing-for**（*protocols*；默认：**none**） | 从入方向端口监管中排除的协议。（arp、dhcpv4、dhcpv6、eapol、igmp、mld、nd、pppoe-discovery、ripv1） |
| **bypass-l2-security-check-filter-for**（*protocols*；默认：**none**） | 从策略规则安全检查中排除的协议。（arp、dhcpv4、dhcpv6、eapol、igmp、mld、nd、pppoe-discovery、ripv1） |

| 属性 | 说明 |
| :-- | :-- |
| **ingress-mirror0**（*port \| trunk,format*；默认：**none,modified**） | 第一个入方向镜像分析器端口或 trunk 及镜像格式：<ul class="bullets"><li>analyzer-configured - 数据包与发往目的地的数据包相同。VLAN 格式根据分析器端口的 VLAN 配置进行修改。</li><li>modified - 数据包与发往目的地的数据包相同。VLAN 格式根据出方向端口的 VLAN 配置进行修改。</li><li>original - 镜像流量时不更改原始入站数据包格式。但服务 VLAN 标签会在边缘端口被剥离。</li></ul> |
| **ingress-mirror1**（*port \| trunk,format*；默认：**none,modified**） | 第二个入方向镜像分析器端口或 trunk 及镜像格式：<ul class="bullets"><li>analyzer-configured - 数据包与发往目的地的数据包相同。VLAN 格式根据分析器端口的 VLAN 配置进行修改。</li><li>modified - 数据包与发往目的地的数据包相同。VLAN 格式根据出方向端口的 VLAN 配置进行修改。</li><li>original - 镜像流量时不更改原始入站数据包格式。但服务 VLAN 标签会在边缘端口被剥离。</li></ul> |
| **ingress-mirror-ratio**（*1/32768..1/1*；默认：**1/1**） | 入方向镜像数据包占所有数据包的比例。 |
| **egress-mirror0**（*port \| trunk,format*；默认：**none,modified**） | 第一个出方向镜像分析器端口或 trunk 及镜像格式：<ul class="bullets"><li>analyzer-configured - 数据包与发往目的地的数据包相同。VLAN 格式根据分析器端口的 VLAN 配置进行修改。</li><li>modified - 数据包与发往目的地的数据包相同。VLAN 格式根据出方向端口的 VLAN 配置进行修改。</li><li>original - 镜像流量时不更改原始入站数据包格式。但服务 VLAN 标签会在边缘端口被剥离。</li></ul> |
| **egress-mirror1**（*port \| trunk,format*；默认：**none,modified**） | 第二个出方向镜像分析器端口或 trunk 及镜像格式：<ul class="bullets"><li>analyzer-configured - 数据包与发往目的地的数据包相同。VLAN 格式根据分析器端口的 VLAN 配置进行修改。</li><li>modified - 数据包与发往目的地的数据包相同。VLAN 格式根据出方向端口的 VLAN 配置进行修改。</li><li>original - 镜像流量时不更改原始入站数据包格式。但服务 VLAN 标签会在边缘端口被剥离。</li></ul> |
| **egress-mirror-ratio**（*1/32768..1/1*；默认：**1/1**） | 出方向镜像数据包占所有数据包的比例。 |
| **mirror-egress-if-ingress-mirrored**（*yes \| no*；默认：**no**） | 当数据包同时应用入方向镜像和出方向镜像时，如果禁用此设置，则仅对数据包执行入方向镜像。如果启用此设置，则应用两种镜像类型。 |
| **mirror-tx-on-mirror-port**（*yes \| no*；默认：**no**） |  |
| **mirrored-packet-qos-priority**（*0..7*；默认：**0**） | 镜像数据包中重标记的优先级。 |
| **mirrored-packet-drop-precedence**（*drop \| green \| red \| yellow*；默认：**green**） | 镜像数据包中重标记的丢弃优先级。此 QoS 属性用于镜像数据包的入队或丢弃。 |
| **fdb-uses**（*mirror0 \| mirror1*；默认：**mirror0**） | 用于基于 FDB 的镜像的分析器端口。 |
| **vlan-uses**（*mirror0 \| mirror1*；默认：**mirror0**） | 用于基于 VLAN 的镜像的分析器端口。 |

## 端口设置 {#port-settings}

---

**子菜单：** `/interface/ethernet/switch/port`

| 属性 | 说明 |
| :-- | :-- |
| **vlan-type**（*edge-port \| network-port*；默认值：**network-port**） | 端口 VLAN 类型指定在 UFDB 学习中是否使用 VLAN ID。network 端口在 UFDB 中学习 VLAN ID，edge 端口则不学习（VLAN 0）。仅可在 IVL 学习模式下观察到。 |
| <strong>isolation-leakage-profile-override</strong>（<em>yes &#124; no</em>；默认值：<strong>!isolation-leakage-profile-override</strong>） <br/><strong>isolation-leakage-profile</strong>（<em>0..31</em>；） | 用于端口隔离/泄漏配置的自定义端口配置文件。<ul class="bullets"><li>端口级隔离配置文件 0。上联端口：允许该端口与设备中的所有端口通信。</li><li>端口级隔离配置文件 1。隔离端口：仅允许该端口与上联端口通信。</li><li>端口级隔离配置文件 2 - 31。团体端口：允许同一团体端口之间以及与上联端口通信。</li></ul> |
| **learn-override**（*yes \| no*；默认值：**!learn-override**） **learn-limit**（*1..1023*；默认值：**!learn-limit**） | 启用或禁用 MAC 地址学习，并设置端口上的 MAC 限制。当设置了 !learn-override 和 !learn-limit 时，MAC 学习限制默认禁用。自 RouterOS v6.42 起，`/interface/bridge/port` 菜单下的 learn-override 属性已由 learn 替代。 |
| **drop-when-ufdb-entry-src-drop**（*yes \| no*；默认值：**yes**） | 启用或禁用当 UFDB 表项动作为 src-drop 时丢弃数据包。 |
| **allow-unicast-loopback**（*yes \| no*；默认值：**no**） | 端口上的单播环回。启用后，对于已知单播数据包，当源端口和目标端口相同时，允许回送。 |
| **allow-multicast-loopback**（*yes \| no*；默认值：**no**） | 端口上的组播环回。启用后，对于已注册的组播或广播数据包，当源端口和目标端口相同时，允许回送。 |
| **action-on-static-station-move**（*copy-to-cpu \| drop \| forward \| redirect-to-cpu*；默认值：**forward**） | 当 UFDB 已包含具有该 MAC 但端口不同的静态表项时，对数据包执行的操作。 |
| **drop-dynamic-mac-move**（*yes \| no*；默认值：**no**） | 如果 MAC 已在另一个端口上学习，则在 UFDB 超时前阻止重新学习 MAC。 |

| 属性 | 说明 |
| :-- | :-- |
| **allow-fdb-based-vlan-translate**（*yes \| no*；默认值：**no**） | 启用或禁用端口上基于 MAC 的 VLAN 转换。 |
| <strong>allow-mac-based-service-vlan-assignment-for</strong>（<em>all-frames &#124; none &#124;</em><em>tagged-frame-only &#124; untagged-and-priority-tagged-frame-only</em>；默认值：<br/><strong>none</strong>） | 适用于基于 MAC 的服务 VLAN 转换的帧类型。 |
| <strong>allow-mac-based-customer-vlan-assignment-for</strong>（<em>all-frames &#124; none &#124;</em><em>tagged-frame-only &#124; untagged-and-priority-tagged-frame-only</em>；默认值：<br/><strong>none</strong>） | 适用于基于 MAC 的客户 VLAN 转换的帧类型。 |
| **default-customer-pcp**（*0..7*；默认值：**0**） | 端口的默认客户 PCP。 |
| **default-service-pcp**（*0..7*；默认值：**0**） | 端口的默认服务 PCP。 |
| **pcp-propagation-for-initial-pcp**（*yes \| no*；默认值：**no**） | 启用或禁用入方向初始 PCP 分配时的 PCP 传播。<ul class="bullets"><li>如果端口的 vlan-type 为 Edge 端口，则服务 PCP 从客户 PCP 复制。</li><li>如果端口的 vlan-type 为 Network 端口，则客户 PCP 从服务 PCP 复制。</li></ul> |
| **filter-untagged-frame**（*yes \| no*；默认值：**no**） | 是否在端口上过滤未标记帧。 |
| **filter-priority-tagged-frame**（*yes \| no*；默认值：**no**） | 是否在端口上过滤带优先级的标记帧。 |
| **filter-tagged-frame**（*yes \| no*；默认值：**no**） | 是否在端口上过滤标记帧。 |

| 属性 | 说明 |
| :-- | :-- |
| **egress-vlan-tag-table-lookup-key**（*according-to-bridge-type \| egress-vid*；默认值：**egress-vid**） | 出方向 VLAN 表（VLAN 标记）查找：<ul class="bullets"><li>egress-vid：配置 Edge 端口时，查找 VLAN ID 为 CVID；配置 Network 端口时，查找 VLAN ID 为 SVID。</li><li>according-to-bridge-type：配置客户 VLAN 网桥时，查找 VLAN ID 为 CVID；配置服务 VLAN 网桥时，查找 VLAN ID 为 SVID。对于服务 VLAN 网桥中的 Edge 端口，客户标记保持不变。</li></ul> |
| **egress-vlan-mode**（*tagged \| unmodified \| untagged*；默认值：**unmodified**） | 端口上的出方向 VLAN 标记操作。 |
| **egress-pcp-propagation**（*yes \| no*；默认值：**no**） | 启用或禁用出方向 PCP 传播。<ul class="bullets"><li>如果端口的 vlan-type 为 Edge 端口，则服务 PCP 从客户 PCP 复制。</li><li>如果端口的 vlan-type 为 Network 端口，则客户 PCP 从服务 PCP 复制。</li></ul> |

| 属性 | 说明 |
| :-- | :-- |
| **ingress-mirror-to**（*mirror0 \| mirror1 \| none*；默认值：**none**） | 用于基于端口的入方向镜像的分析端口。 |
| **ingress-mirroring-according-to-vlan**（*yes \| no*；默认值：**no**） |  |
| **egress-mirror-to**（*mirror0 \| mirror1 \| none*；默认值：**none**） | 用于基于端口的出方向镜像的分析端口。 |

| 属性 | 说明 |
| :-- | :-- |
| **qos-scheme-precedence** (*da-based \| dscp-based \| ingress-acl-based \| pcp-based \| protocol-based \| sa-based \| vlan-based*; 默认值：**pcp-based, sa-based, da-based, dscp-based, protocol-based, vlan-based**) | 指定在端口入方向应用的 QoS 分配方案。<ul class="bullets"><li>da-based</li><li>dscp-based</li><li>ingress-acl-based</li><li>pcp-based</li><li>protocol-based</li><li>sa-based</li><li>vlan-based</li></ul> |
| **pcp-or-dscp-based-qos-change-dei** (*yes \| no*; 默认值：**no**) | 启用或禁用端口上基于 PCP 或 DSCP 的 DEI 修改。 |
| **pcp-or-dscp-based-qos-change-pcp** (*yes \| no*; 默认值：**no**) | 启用或禁用端口上基于 PCP 或 DSCP 的 PCP 修改。 |
| **pcp-or-dscp-based-qos-change-dscp** (*yes \| no*; 默认值：**no**) | 启用或禁用端口上基于 PCP 或 DSCP 的 DSCP 修改。 |
| **dscp-based-qos-dscp-to-dscp-mapping** (*yes \| no*; 默认值：**yes**) | 启用或禁用端口上从 DSCP 到内部 DSCP 的映射。 |
| **pcp-based-qos-drop-precedence-mapping** (*PCP/DEI-range:drop-precedence*; 默认值：**0-15:green**) | PCP/DEI 到丢弃优先级（drop \| green \| red \| yellow）映射的新丢弃优先级值。允许多个映射，用逗号分隔，例如“0-7:yellow,8-15:red”。 |
| **pcp-based-qos-dscp-mapping** (*PCP/DEI-range:DEI*; 默认值：**0-15:0**) | PCP/DEI 到 DSCP（0..63）映射的新 DSCP 值。允许多个映射，用逗号分隔，例如“0-7:25,8-15:50”。 |
| **pcp-based-qos-dei-mapping** (*PCP/DEI-range:DEI*; 默认值：**0-15:0**) | PCP/DEI 到 DEI（0..1）映射的新 DEI 值。允许多个映射，用逗号分隔，例如“0-7:0,8-15:1”。 |
| **pcp-based-qos-pcp-mapping** (*PCP/DEI-range:DEI*; 默认值：**0-15:0**) | PCP/DEI 到 PCP（0..7）映射的新 PCP 值。允许多个映射，用逗号分隔，例如“0-7:3,8-15:4”。 |
| **pcp-based-qos-priority-mapping** (*PCP/DEI-range:DEI*; 默认值：**0-15:0**) | PCP/DEI 到优先级（0..15）映射的新内部优先级值。允许多个映射，用逗号分隔，例如“0-7:5,8-15:15”。 |

| 属性 | 说明 |
| :-- | :-- |
| **priority-to-queue** (*priority-range:queue*; 默认值：**0-15:0,1:1,2:2,3:3**) | 每个端口的内部优先级（0..15）到队列（0..7）的映射。 |
| <strong>per-queue-scheduling</strong> (<em>Scheduling-type:Weight</em>; 默认值：<strong>wrr-group0:1,wrr-group0:2,wrr-group0:4,wrr-group0:8,wrr-group0:16,wrr-group0:32,</strong><br/><strong>wrr-group0:64,wrr-group0:128</strong>) | 为每个队列组设置端口使用严格优先级或加权轮询策略进行流量整形；每个队列用逗号分隔。 |

| 属性 | 说明 |
| :-- | :-- |
| <strong>ingress-customer-tpid-override</strong> (<em>yes &#124; no</em>; 默认值：<strong>!ingress-customer-tpid-override</strong>) <br/><strong>ingress-customer-tpid</strong> (<em>0..10000</em>; 默认值：<strong>0x8100</strong>) | 入方向客户 TPID 覆盖允许接收带有自定义客户标签 TPID 的特定帧。默认值对应 802.1Q 帧的标签。 |
| <strong>egress-customer-tpid-override</strong> (<em>yes &#124; no</em>; 默认值：<strong>!egress-customer-tpid-override</strong>) <strong>egress-customer-tpid</strong> (<em>0..10000</em>; 默认值：<br/><strong>0x8100</strong>) | 出方向客户 TPID 覆盖允许为带客户标签的出方向帧自定义标识。默认值对应 802.1Q 帧的标签。 |
| <strong>ingress-service-tpid-override</strong> (<em>yes &#124; no</em>; 默认值：<strong>!ingress-service-tpid-override</strong>) <br/><strong>ingress-service-tpid</strong> (<em>0..10000</em>; 默认值：<strong>0x88A8</strong>) | 入方向服务 TPID 覆盖允许接收带有自定义服务标签 TPID 的特定帧。默认值对应 802.1AD 帧的服务标签。 |
| <strong>egress-service-tpid-override</strong> (<em>yes &#124; no</em>; 默认值：<strong>!egress-service-tpid-override</strong>) <strong>egress-service-tpid</strong> (<em>0..10000</em>; 默认值：<br/><strong>0x88A8</strong>) | 出方向服务 TPID 覆盖允许为带服务标签的出方向帧自定义标识。默认值对应 802.1AD 帧的服务标签。 |

| 属性 | 说明 |
| :-- | :-- |
| **custom-drop-counter-includes** (*counters*; Default: **none**) | 自定义包含项，用于统计交换机端口 custom-drop-packet 计数器的丢弃数据包。<ul><li><strong>device-loopback</strong></li><li><strong>fdb-hash-violation</strong></li><li><strong>exceeded-port-learn-limitation</strong></li><li><strong>dynamic-station-move</strong></li><li><strong>static-station-move</strong></li><li><strong>ufdb-source-drop</strong></li><li><strong>host-source-drop</strong></li><li><strong>unknown-host</strong></li><li><strong>ingress-vlan-filtered</strong></li></ul> |
| **queue-custom-drop-counter0-includes** (*counters*; Default: **none**) | 自定义包含项，用于统计交换机端口 tx-queue-custom0-drop-packet 的丢弃数据包以及 tx-queue-custom0-drop-byte 计数器的字节数。 <br/><ul><li><strong>red</strong></li><li><strong>yellow</strong></li><li><strong>green</strong></li><li><strong>queue0</strong></li><li><strong>...</strong></li><li><strong>queue7</strong></li></ul> |
| **queue-custom-drop-counter1-includes** (*counters*; Default: **none**) | 自定义包含项，用于统计交换机端口 tx-queue-custom1-drop-packet 的丢弃数据包以及 tx-queue-custom1-drop-byte 计数器的字节数。 <br/><ul><li><strong>red</strong></li><li><strong>yellow</strong></li><li><strong>green</strong></li><li><strong>queue0</strong></li><li><strong>...</strong></li><li><strong>queue7</strong></li></ul> |
| **policy-drop-counter-includes** (*counters*; Default: **none**) | 自定义包含项，用于统计交换机端口 policy-drop-packet 计数器的丢弃数据包。<ul><li><strong>ingress-policing</strong></li><li><strong>ingress-acl</strong></li><li><strong>egress-policing</strong></li><li><strong>egress-acl</strong></li></ul> |

## 转发表数据库 {#forwarding-databases}

---

### 单播 FDB {#unicast-fdb}

单播转发表最多支持 16K 条 MAC 表项。

**子菜单：** `/interface/ethernet/switch/unicast-fdb`

| 属性 | 描述 |
| :-- | :-- |
| **action** (*action*；默认：**forward**) | UFDB 条目的动作：<ul class="bullets"><li>dst-drop - 当数据包的目标 MAC 与该条目匹配时，丢弃数据包。</li><li>dst-redirect-to-cpu - 当数据包的目标 MAC 与该条目匹配时，将数据包重定向到 CPU。</li><li>forward - 转发数据包。</li><li>src-and-dst-drop - 当数据包的源 MAC 或目标 MAC 与该条目匹配时，丢弃数据包。</li><li>src-and-dst-redirect-to-cpu - 当数据包的源 MAC 或目标 MAC 与该条目匹配时，将数据包重定向到 CPU。</li><li>src-drop - 当数据包的源 MAC 与该条目匹配时，丢弃数据包。</li><li>src-redirect-to-cpu - 当数据包的源 MAC 与该条目匹配时，将数据包重定向到 CPU。</li></ul> |
| **disabled** (*yes \| no*；默认：**no**) | 启用或禁用单播 FDB 条目。 |
| **isolation-profile** (*community1 \| community2 \| isolated \| promiscuous*；默认：**promiscuous**) | MAC 层隔离配置。 |
| **mac-address** (*MAC address*) | 当目标 MAC 或源 MAC 与该条目匹配时，action 命令会应用于该数据包。 |
| **mirror** (*yes \| no*；默认：**no**) | 启用或禁用基于源 MAC 或目标 MAC 的镜像。 |
| **port** (*port*) | 单播 FDB 条目的匹配端口。 |
| **qos-group** (*none*；默认：**none**) | 来自 QoS group 菜单的已定义 QoS 组。 |
| **svl** (*yes \| no*；默认：**no**) | 单播 FDB 学习模式：<ul class="bullets"><li>共享 VLAN 学习（svl） - 学习和查找基于 MAC 地址，而不是 VLAN ID。</li><li>独立 VLAN 学习（ivl） - 学习和查找同时基于 MAC 地址和 VLAN ID。</li></ul> |
| **vlan-id** (*0..4095*) | 单播 FDB 查找/学习的 VLAN ID。 |

### 组播 FDB {#multicast-fdb}

CRS125 交换芯片在 MFDB 中最多支持 1024 个条目，用于组播转发。对于每个组播数据包，会在 MFDB 中执行目标 MAC 或目标 IP 查找。MFDB 条目不会自动学习，只能手动配置。

**子菜单：** `/interface/ethernet/switch/multicast-fdb`

| 属性 | 说明 |
| :-- | :-- |
| **address** (*X.X.X.X \| XX:XX:XX:XX:XX:XX*) | 用于匹配组播数据包的 IP 地址或 MAC 地址。 |
| **bypass-vlan-filter** (*yes \| no*；默认：**no**) | 允许对匹配的组播数据包绕过 VLAN 过滤。 |
| **disabled** (*yes \| no*；默认：**no**) | 启用或禁用组播 FDB 表项。 |
| **ports** (*ports*) | 组播流量的成员端口。 |
| **qos-group** (*none*；默认：**none**) | 在 QoS group 菜单中定义的 QoS 组。 |
| **svl** (*yes \| no*；默认：**no**) | 组播 FDB 学习模式：<ul class="bullets"><li>共享 VLAN 学习（svl）：学习/查找基于 MAC 地址，而不是 VLAN ID。</li><li>独立 VLAN 学习（ivl）：学习/查找同时基于 MAC 地址和 VLAN ID。</li></ul> |
| **vlan-id** (*0..4095*；默认：**0**) | 组播 FDB 查找 VLAN ID。如果 VLAN 学习模式为 IVL，则 VLAN ID 为查找 ID；否则 VLAN ID = 0。 |

### 保留 FDB {#reserved-fdb}

Cloud Router Switch 支持 256 个 RFDB 表项。每个 RFDB 表项均可通过特定命令存储一个二层单播或组播 MAC 地址。

**子菜单：** `/interface/ethernet/switch/reserved-fdb`

| 属性 | 说明 |
| :-- | :-- |
| **action** (*copy-to-cpu \| drop \| forward \| redirect-to-cpu*；默认：**forward**) | RFDB 表项的操作：<ul class="bullets"><li>copy-to-cpu - 当数据包的目的 MAC 地址与该表项匹配时，将数据包复制到 CPU。</li><li>drop - 当数据包的目的 MAC 地址与该表项匹配时，丢弃数据包。</li><li>forward - 当数据包的目的 MAC 地址与该表项匹配时，转发数据包。</li><li>redirect-to-cpu - 当数据包的目的 MAC 地址与该表项匹配时，将数据包重定向到 CPU。</li></ul> |
| **bypass-ingress-port-policing** (*yes \| no*；默认：**no**) | 允许匹配的数据包绕过 Ingress Port Policer。 |
| **bypass-ingress-vlan-filter** (*yes \| no*；默认：**no**) | 允许匹配的数据包绕过 VLAN 过滤。 |
| **disabled** (*yes \| no*；默认：**no**) | 启用或禁用 Reserved FDB 表项。 |
| **mac-address** (*MAC 地址*；默认：**00:00:00:00:00:00**) | 用于 Reserved FDB 表项的匹配 MAC 地址。 |
| **qos-group** (*none*；默认：**none**) | 在 QoS group 菜单中定义的 QoS 组。 |

## VLAN

---

### VLAN 表 {#vlan-table}

VLAN 表支持 4096 个 VLAN 表项，用于存储 VLAN 成员信息以及 QoS、隔离、强制 VLAN、学习和镜像等其他 VLAN 信息。

**子菜单：** `/interface/ethernet/switch/vlan`

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认值：**no**） | 指示该 VLAN 条目是否已禁用。仅启用的条目会应用于查找过程和转发决策。 |
| **flood**（*yes \| no*；默认值：**no**） | 启用或禁用每个 VLAN 的强制 VLAN 泛洪。启用该功能后，将忽略在 UFDB 或 MFDB 中进行目标 MAC 查找的结果，<br/>并强制数据包在该 VLAN 内泛洪。 |
| **ingress-mirror**（*yes \| no*；默认值：**no**） | 启用每个 VLAN 的入口镜像，以支持基于 VLAN 的镜像功能。 |
| **learn**（*yes \| no*；默认值：**yes**） | 启用或禁用 VLAN 的源 MAC 学习。 |
| **ports**（*ports*） | VLAN 的成员端口。 |
| **qos-group**（*none*；默认值：**none**） | 在 QoS group 菜单中定义的 QoS 组。 |
| **svl**（*yes \| no*；默认值：**no**） | 用于在 UFDB 和 MFDB 中查找的 FDB 查找模式。<ul class="bullets"><li>共享 VLAN 学习（svl）——学习/查找基于 MAC 地址，而不是 VLAN ID。</li><li>独立 VLAN 学习（ivl）——学习/查找同时基于 MAC 地址和 VLAN ID。</li></ul> |
| **vlan-id**（*0..4095*） | VLAN 成员条目的 VLAN ID。 |

### Egress VLAN Tag

出口数据包可以分配不同的 VLAN 标签格式。当数据包发送到出口端口（目的端口）时，可以移除、添加 VLAN 标签，或保持原样。每个端口都独立控制出口 VLAN 标签格式。标签格式包括：

- 未标记
- 已标记
- 未修改

Egress VLAN Tag 表包含 4096 个条目，用于 VLAN 标记选择。

**子菜单：** `/interface/ethernet/switch/egress-vlan-tag`

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认值：**no**） | 启用或禁用 Egress VLAN Tag 表项。 |
| **tagged-ports** (*ports*) | 在出方向打标签的端口。 |
| **vlan-id** (*0..4095*) | 在出方向打标签的 VLAN ID。 |

### 入方向/出方向 VLAN 转换 {#ingressegress-vlan-translation}

入方向 VLAN 转换表最多支持每个端口 15 个条目。可以从数据包头部选择一个或多个字段，用于在入方向 VLAN 转换表中查找。第一个匹配条目中配置的 S-VLAN 或 C-VLAN（或两者）将分配给该数据包。

**子菜单：** `/interface/ethernet/switch/ingress-vlan-translation, /interface/ethernet/switch/egress-vlan-translation`

| 属性 | 说明 |
| :-- | :-- |
| **customer-dei** (*0..1*; 默认：**none**) | 匹配客户标签的 DEI。 |
| **customer-pcp** (*0..7*; 默认：**none**) | 匹配客户标签的 PCP。 |
| **customer-vid** (*0..4095*; 默认：**none**) | 匹配客户标签的 VLAN ID。 |
| **customer-vlan-format** (*any \| priority-tagged-or-tagged \| tagged \| untagged-or-tagged*; 默认：**any**) | VLAN 转换规则所适用的、带客户标签的帧类型。 |
| **disabled** (*yes \| no*; 默认：**no**) | 启用或禁用 VLAN 转换条目。 |
| **new-customer-vid** (*0..4095*; 默认：**none**) | 新的客户 VLAN ID 将替换匹配的客户 VLAN ID。如果设置为 4095 且使用入方向 VLAN 转换，则丢弃流量。 |
| **new-service-vid** (*0..4095*; 默认：**none**) | 新的服务 VLAN ID 将替换匹配的服务 VLAN ID。 |
| **pcp-propagation** (*yes \| no*; 默认：**no**) | 启用或禁用 PCP 传播。<ul class="bullets"><li>如果端口类型为 Edge，则从服务 PCP 复制客户 PCP。</li><li>如果端口类型为 Network，则从客户 PCP 复制服务 PCP。</li></ul> |
| **ports** (*ports*) | VLAN 转换规则匹配的交换机端口。 |
| **protocol** (*protocols*; 默认：**none**) | 匹配以太网协议。*（仅适用于入方向 VLAN 转换）* |
| **sa-learning** (*yes \| no*; 默认：**no**) | 启用或禁用 VLAN 转换后的源 MAC 学习。*（仅适用于入方向 VLAN 转换）* |
| **service-dei** (*0..1*; 默认：**none**) | 匹配服务标签的 DEI。 |
| **service-pcp** (*0..7*; 默认：**none**) | 匹配服务标签的 PCP。 |
| **service-vid** (*0..4095*; 默认：**none**) | 匹配服务标签的 VLAN ID。 |
| **service-vlan-format** (*any \| priority-tagged-or-tagged \| tagged \| untagged-or-tagged*; 默认：**any**) | VLAN 转换规则所适用的、带服务标签的帧类型。 |

下表列出了会触发已设置特定 VLAN 格式的规则的流量；请注意，带有 VLAN ID 0 标签的流量属于特殊情况，也会被纳入考虑。

| 属性 | 描述 |
| :-- | :-- |
| **any** | 接受：<ul><li>未标记流量</li><li>已标记流量</li><li>带优先级设置的已标记流量</li><li>VLAN 0 流量</li><li>带优先级设置的 VLAN 0 流量</li></ul> |
| **priority-tagged-or-tagged** | 接受：<ul><li>已标记流量</li><li>带优先级设置的已标记流量</li><li>VLAN 0 流量</li><li>带优先级设置的 VLAN 0 流量</li></ul> |
| **tagged** | 接受：<ul><li>已标记流量</li><li>带优先级设置的已标记流量</li></ul> |
| **untagged-or-tagged** | 接受：<ul><li>未标记流量</li><li>已标记流量</li><li>带优先级设置的已标记流量</li></ul> |

:::danger
如果将 `VLAN-format` 设置为 `any`，那么将 `customer-vid``/``service-vid` 设置为 `0` 会以 VLAN 0 流量触发交换规则。此时，交换规则会查找未标记流量或带有 VLAN 0 标记的流量，并且只有 `untagged-or-tagged` 会过滤掉 VLAN 0 流量。
:::

### 基于协议的 VLAN {#protocol-based-vlan}

Protocol Based VLAN 表用于按端口为相关协议数据包分配 VID 和 QoS 属性。

**子菜单：** `/interface/ethernet/switch/protocol-based-vlan`

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认值：**no**） | 启用或禁用基于协议的 VLAN 条目。 |
| **frame-type**（*ethernet \| llc \| rfc-1042*；默认值：**ethernet**） | 匹配帧的封装类型。 |
| **new-customer-vid**（*0..4095*；默认值：**0**） | 新的客户 VLAN ID 将替换指定协议的原始客户 VLAN ID。如果设置为 4095，则丢弃流量。 |
| **new-service-vid**（*0..4095*；默认值：**0**） | 新的服务 VLAN ID 将替换指定协议的原始服务 VLAN ID。 |
| **ports**（*ports*） | 基于协议的 VLAN 规则所匹配的交换机端口。 |
| **protocol**（*protocol*；默认值：**0**） | 基于协议的 VLAN 规则所匹配的协议。 |
| **qos-group**（*none*；默认值：**none**） | 从 QoS 组菜单中定义的 QoS 组。 |
| **set-customer-vid-for**（*all \| none \| tagged \| untagged-or-priority-tagged*；默认值：**all**） | 针对不同数据包类型的客户 VLAN ID 分配命令。 |
| **set-qos-for**（*all \| none \| tagged \| untagged-or-priority-tagged*；默认值：**none**） | 适用 QoS 分配命令的帧类型。 |
| **set-service-vid-for**（*all \| none \| tagged \| untagged-or-priority-tagged*；默认值：**all**） | 针对不同数据包类型的服务 VLAN ID 分配命令。 |

### 基于 MAC 的 VLAN {#mac-based-vlan}

基于 MAC 的 VLAN 表用于根据源 MAC 地址分配 VLAN。

**子菜单：** `/interface/ethernet/switch/mac-based-vlan`

| 属性 | 描述 |
| :-- | :-- |
| **disabled** (*yes \| no*；默认：**no**) | 启用或禁用 MAC Based VLAN 条目。 |
| **new-customer-vid** (*0..4095*；默认：**0**) | 对于匹配的数据包，新的 customer VLAN ID 将替换原有的 service VLAN ID。若设为 4095，则丢弃流量。 |
| **new-service-vid** (*0..4095*；默认：**0**) | 对于匹配的数据包，新的 service VLAN ID 将替换原有的 service VLAN ID。 |
| **src-mac-address** (*MAC 地址*) | MAC Based VLAN 规则所匹配的源 MAC 地址。 |

:::warning
所有 CRS1xx/2xx 系列交换机最多支持 1024 条 MAC Based VLAN 表条目。
:::

### 1:1 VLAN 交换 {#11-vlan-switching}

1:1 VLAN 交换可用于替代匹配数据包的传统 L2 桥接。当数据包命中 1:1 VLAN 交换表项时，该表项中的目标端口信息会分配给该数据包。UFDB 和 MFDB 表项中匹配的目标信息不再应用于该数据包。

**子菜单：** `/interface/ethernet/switch/one2one-vlan-switching`

| 属性 | 说明 |
| :-- | :-- |
| **customer-vid** (*0..4095*; 默认：**0**) | 用于 1:1 VLAN 交换的匹配客户 VLAN ID。 |
| **disabled** (*yes \| no*; 默认：**no**) | 启用或禁用 1:1 VLAN 交换表项。 |
| **dst-port** (*port*) | 匹配的 1:1 VLAN 交换数据包的目标端口。 |
| **service-vid** (*0..4095*; 默认：**0**) | 用于 1:1 VLAN 交换的匹配客户 VLAN ID。 |

## Port Isolation/Leakage

---

CRS 交换机支持灵活的多级隔离功能，可用于用户访问控制、流量工程以及高级安全和网络管理。这些隔离功能提供有序的交换架构，使用户能够按端口、MAC 地址、VLAN、协议、流和帧类型轻松配置并控制访问。支持以下隔离和泄漏功能：

- 端口级隔离
- MAC 级隔离
- VLAN 级隔离
- 协议级隔离
- 流级隔离
- 上述功能的自由组合

端口级隔离支持在源端口和目标端口上使用不同的控制方案。每个条目均可配置为对源端口或目标端口进行访问控制。

- 当条目配置为源端口访问控制时，该条目为。

应用于入站数据包。

- 当条目配置了目的端口访问控制时，该条目

将应用于出站数据包。

端口泄漏允许绕过端口上的出站 VLAN 过滤。允许泄漏端口访问其他端口，以用于安全、网络控制和管理等各类应用。注意：当同一端口同时应用隔离和泄漏时，该端口将被隔离。

**子菜单：** `/interface/ethernet/switch/port-isolation`

**子菜单：** `/interface/ethernet/switch/port-leakage`

| 属性 | 描述 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认：**no**） | 启用或禁用端口隔离/泄漏条目。 |
| **flow-id**（*0..63*；默认：**none**） |  |
| **forwarding-type**（*bridged; routed*；默认：**bridged,routed**） | 匹配 Cloud Router Switch 上的流量转发类型。 |
| **mac-profile**（*community1 \| community2 \| isolated \| promiscuous*；默认：**none**） | 匹配的 MAC 隔离/泄漏配置文件。 |
| **port-profile**（*0..31*；默认：**none**） | 匹配的端口隔离/泄漏配置文件。 |
| **ports**（*ports*；默认：**none**） | 隔离/泄漏的端口。 |
| **protocol-type**（*arp; nd; dhcpv4; dhcpv6; ripv1*；默认：**arp,nd,dhcpv4,dhcpv6,ripv1**） | 隔离/泄漏包含的协议。 |
| **registration-status**（*known; unknown*；默认：**known,unknown**） | 匹配数据包的注册状态。known 表示该数据包存在于 UFDB 和 MFDB 中，unknown 表示不存在。 |
| **traffic-type**（*unicast; multicast; broadcast*；默认：**unicast,multicast,broadcast**） | 匹配的流量类型。 |
| **type**（*dst \| src*；默认：**src**） | 隔离/泄漏条目的查找类型：<ul class="bullets"><li>src - 该条目适用于端口的入方向数据包。</li><li>dst - 该条目适用于端口的出方向数据包。</li></ul> |
| **vlan-profile**（*community1 \| community2 \| isolated \| promiscuous*；默认：**none**） | 匹配的 VLAN 隔离/泄漏配置文件。 |

## Trunking

---

Cloud Router Switch 中的 Trunking 提供静态链路聚合组，并具备硬件自动故障转移和负载均衡能力。不支持与 IEEE802.3ad 和 IEEE802.1ax 兼容的链路聚合控制协议。最多支持 8 个 Trunk 组，每个 Trunk 组最多支持 8 个 Trunk 成员端口。CRS 端口 Trunking 根据以下全部参数计算发送哈希：L2 源-目的 MAC + L3 源-目的 IP + L4 源-目的端口。

**子菜单：** `/interface/ethernet/switch/trunk`

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认值：**no**） | 启用或禁用端口聚合（trunking）条目。 |
| **member-ports**（*ports*） | Trunk 组的成员端口。 |
| **name**（*string value*；默认值：**trunkX**） | Trunk 组的名称。 |

## 服务质量 {#quality-of-service}

---

### Shaper

流量整形（traffic shaping）用于限制从接口发出的数据流的速率和突发大小。整形器通过令牌桶实现。如果数据包超过最大速率或突发大小，即令牌不足以发送该数据包，则该数据包会被缓存在缓冲区中，直到有足够的令牌再将其发送出去。

**子菜单：** `/interface/ethernet/switch/shaper`

| 属性 | 描述 |
| :-- | :-- |
| **burst**（*integer*；默认：**100k**） | 允许突发时能够传输的最大数据速率。 |
| **disabled**（*yes \| no*；默认：**no**） | 启用或禁用流量整形条目。 |
| **meter-unit**（*bit \| packet*；默认：**bit**） | 流量整形速率的计量单位。 |
| **port**（*port*） | 流量整形的物理端口。 |
| **rate**（*integer*；默认：**1M**） | 最大数据速率限制。 |
| **target**（*port \| queueX \| wrr-groupX*；默认：**port**） | 每个端口（包括 CPU 端口）支持三级整形器：<ul class="bullets"><li>端口级别：条目应用于交换芯片的端口。</li><li>WRR 组级别：条目应用于端口上的 2 个加权轮询队列组之一（wrr-group0、wrr-group1）。</li><li>队列级别：条目应用于端口上的 8 个队列之一（queue0 - queue7）。</li></ul> |

### 入口端口监管器 {#ingress-port-policer}

**子菜单：** `/interface/ethernet/switch/ingress-port-policer`

| 属性 | 描述 |
| :-- | :-- |
| **burst**（*integer*；默认：**100k**） | 允许突发时可传输的最大数据速率。 |
| **disabled**（*yes \| no*；默认：**no**） | 启用或禁用入口端口策略器条目。 |
| **meter-len**（*layer-1 \| layer-2 \| layer-3*；默认：**layer-1**） | 用于计量的数据包分类，可设置数据包的字节长度。<ul class="bullets"><li>layer-1 - 包含整个 layer-2 帧 + FCS + 数据包间隔 + 前导码。</li><li>layer-2 - 包含 layer-2 帧 + FCS。</li><li>layer-3 - 仅包含 layer-3 + 以太网填充，不包含 layer-2 头和 FCS。</li></ul> |
| **meter-unit**（*bit \| packet*；默认：**bit**） | 流量入口端口策略器速率的计量单位。 |
| **new-dei-for-yellow**（*0..1 \| remap*；默认：**none**） | 当 yellow-action 为 remark 时，对超限流量重新标记的 DEI。 |
| **new-dscp-for-yellow**（*0..63 \| remap*；默认：**none**） | 当 yellow-action 为 remark 时，对超限流量重新标记的 DSCP。 |
| **new-pcp-for-yellow**（*0..7 \| remap*；默认：**none**） | 当 yellow-action 为 remark 时，对超限流量重新标记的 PCP。 |
| **packet-types**（*packet-types*；默认：**描述中的所有类型**） | 该入口端口策略器条目所适用的匹配数据包类型。 |
| **port**（*port*） | 入口端口策略器条目的物理端口或 trunk。 |
| **rate**（*integer*） | 最大数据速率限制。 |
| **yellow-action**（*drop \| forward \| remark*；默认：**drop**） | 对超限流量执行的操作。 |

### QoS 组 {#qos-group}

全局 QoS 组表用于基于 VLAN、基于协议和基于 MAC 的 QoS 组分配配置。

**子菜单：** `/interface/ethernet/switch/qos-group`

| Property | Description |
| :-- | :-- |
| **dei** (*0..1*; Default: **none**) | The new value of DEI for the QoS group. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables the protocol QoS group entry. |
| **drop-precedence** (*drop \| green \| red \| yellow*; Default: **green**) | Drop precedence is an internal QoS attribute used for packet enqueuing or dropping. |
| **dscp** (*0..63*; Default: **none**) | The new value of DSCP for the QoS group. |
| **name** (*string value*; Default: **groupX**) | Name of the QoS group. |
| **pcp** (*0..7*; Default: **none**) | The new value of PCP for the QoS group. |
| **priority** (*0..15*; Default: **0**) | Internal priority is of local significance for classifying traffic to different egress queues on a port. (1 is highest, 15 is lowest) |

### DSCP QoS Map

The global DSCP to QOS mapping table is used for mapping from the DSCP of the packet to new QoS attributes configured in the table.

**Sub-menu:** `/interface/ethernet/switch/dscp-qos-map`

| Property | Description |
| :-- | :-- |
| **dei** (*0..1*) | The new value of DEI for the DSCP to QOS mapping entry. |
| **drop-precedence** (*drop \| green \| red \| yellow*) | The new value of Drop precedence for the DSCP to QOS mapping entry. |
| **pcp** (*0..7*) | The new value of PCP for the DSCP to QOS mapping entry. |
| **priority** (*0..15*) | The new value of internal priority for the DSCP to QOS mapping entry. |

### DSCP To DSCP Map

The global DSCP to DSCP mapping table is used for mapping from the packet's original DSCP to the new DSCP value configured in the table.

**Sub-menu:** `/interface/ethernet/switch/dscp-to-dscp`

| Property | Description |
| :-- | :-- |
| **new-dscp** (*0..63*) | The new value of DSCP for the DSCP to DSCP mapping entry. |

### Policer QoS Map

**Sub-menu:** `/interface/ethernet/switch/policer-qos-map`

| Property | Description |
| :-- | :-- |
| **dei-for-red** (*0..1*; Default: **0**) | Policer DEI remapping value for red packets. |
| **dei-for-yellow** (*0..1*; Default: **0**) | Policer DEI remapping value for yellow packets. |
| **dscp-for-red** (*0..63*; Default: **0**) | Policer DSCP remapping value for red packets. |
| **dscp-for-yellow** (*0..63*; Default: **0**) | Policer DSCP remapping value for yellow packets. |
| **pcp-for-red** (*0..7*; Default: **0**) | Policer PCP remapping value for red packets. |
| **pcp-for-yellow** (*0..7*; Default: **0**) | Policer PCP remapping value for yellow packets. |

## Access Control List

---

Access Control List consists of ingress policy and egress policy engines and allows configuration of up to 128 policy rules (limited by RouterOS). It is an advanced tool for wire-speed packet filtering, forwarding, shaping, and modifying based on Layer2, Layer3, and Layer4 protocol header field conditions.

:::info
See the Summary section for Access Control List-supported Cloud Router Switch devices.
:::

:::danger
Due to hardware limitations, it is not possible to match broadcast/multicast traffic on specific ports. You should use port isolation, drop traffic on ingress ports, or use VLAN filtering to prevent certain broadcast/multicast traffic from being forwarded.
:::

**Sub-menu:** `/interface/ethernet/switch/acl`

### ACL condition part for MAC-related fields of packets

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables an ACL entry. |
| **table** (*egress \| ingress*; Default: **ingress**) | Selects the policy table for incoming or outgoing packets. |
| **invert-match** (*yes \| no*; Default: **no**) | Inverts the whole ACL rule matching. |
| **src-ports** (*ports,trunks*) | Matching physical source ports or trunks. |
| **dst-ports** (*ports,trunks*) | Matching physical destination ports or trunks. It is not possible to match broadcast/multicast traffic on the egress port due to a hardware limitation. |
| **mac-src-address** (*MAC address/Mask*) | Source MAC address and mask. |
| **mac-dst-address** (*MAC address/Mask*) | Destination MAC address and mask. |
| **dst-addr-registered** (*yes \| no*) | Defines whether to match packets with a registered state - packets whose destination MAC address is in UFDB/MFDB/RFDB. Valid only in the egress table. |
| **mac-protocol** (*802.2 \| arp \| homeplug-av \| ip \| ip-or-ipv6 \| ipv6 \| ipx \| lldp \| loop-protect \| mpls-multicast \| mpls-unicast \| mvrp \| non-ip \| packing-compr \| packing-simple \| pppoe \| pppoe-discovery \| rarp \| service-vlan \| vlan or integer: 0..65535 decimal format or 0x0000-0xffff hex format*) | Ethernet payload type (MAC-level protocol)<ul><li><strong>802.2</strong> - 802.2 Frames (0x0004)</li><li><strong>arp</strong> - Address Resolution Protocol (0x0806)</li><li><strong>capsman</strong> - CAPsMAN to CAP MAC layer connection (0x88BB)</li><li><strong>dot1x</strong> - EAPoL IEEE 802.1X (0x888E)</li><li><strong>homeplug-av</strong> - HomePlug AV MME (0x88E1)</li><li><strong>ip</strong> - Internet Protocol version 4 (0x0800)</li><li><strong>ip-or-ipv6</strong> - IPv4 or IPv6 (0x0800 or 0x86DD)</li><li><strong>ipv6</strong> - Internet Protocol Version 6 (0x86DD)</li><li><strong>ipx</strong> - Internetwork Packet Exchange (0x8137)</li><li><strong>lacp</strong> - Link Aggregation Control Protocol (0x8809)</li><li><strong>lldp</strong> - Link Layer Discovery Protocol (0x88CC)</li><li><strong>loop-protect</strong> - Loop Protect Protocol (0x9003)</li><li><strong>macsec</strong> - MAC security IEEE 802.1AE (0x88E5)</li><li><strong>mpls-multicast</strong> - MPLS multicast (0x8848)</li><li><strong>mpls-unicast</strong> - MPLS unicast (0x8847)</li><li><strong>mvrp</strong> - Multiple VLAN Registration protocol (0x88F5)</li><li><strong>non-ip</strong> - Not Internet Protocol version 4 (not 0x0800)</li><li><strong>packing-compr</strong> - Encapsulated packets with compressed <a href="/docs/system-information-and-utilities/ip-packing">IP packing</a> (0x9001)</li><li><strong>packing-simple</strong> - Encapsulated packets with simple <a href="/docs/system-information-and-utilities/ip-packing">IP packing</a> (0x9000)</li><li><strong>pppoe</strong> - PPPoE Session Stage (0x8864)</li><li><strong>pppoe-discovery</strong> - PPPoE Discovery Stage (0x8863)</li><li><strong>rarp</strong> - Reverse Address Resolution Protocol (0x8035)</li><li><strong>romon</strong> - Router Management Overlay Network RoMON (0x88BF)</li><li><strong>service-vlan</strong> - Provider Bridging (IEEE 802.1ad) &amp; Shortest Path Bridging IEEE 802.1aq (0x88A8)</li><li><strong>vlan</strong> - VLAN-tagged frame (IEEE 802.1Q) and Shortest Path Bridging IEEE 802.1aq with NNI compatibility (0x8100)</li></ul> |
| **drop-precedence** (*drop \| green \| red \| yellow*) | Matching internal drop precedence. Valid only in the egress table. |
| **custom-fields** |  |

### ACL condition part for VLAN-related fields of packets

| Property | Description |
| :-- | :-- |
| **lookup-vid** (*0..4095*) | VLAN ID used in lookup. It can be changed before reaching the egress table. |
| **service-vid** (*0-4095*) | Matching service VLAN ID. |
| **service-pcp** (*0..7*) | Matching service PCP. |
| **service-dei** (*0..1*) | Matching service DEI. |
| **service-tag** (*priority-tagged \| tagged \| tagged-or-priority-tagged \| untagged*) | Format of the service tag. |
| **customer-vid** (*0-4095*) | Matching customer VLAN ID. |
| **customer-pcp** (*0..7*) | Matching customer PCP. |
| **customer-dei** (*0..1*) | Matching customer DEI. |
| **customer-tag** (*priority-tagged \| tagged \| tagged-or-priority-tagged \| untagged*) | Format of the customer tag. |
| **priority** (*0..15*) | Matching internal priority. Valid only in the egress table. |

### ACL condition part for IPv4 and IPv6 related fields of packets

| Property | Description |
| :-- | :-- |
| **ip-src** (*IPv4/0..32*) | Matching source IPv4 address. |
| **ip-dst** (*IPv4/0..32*) | Matching destination IPv4 address. |
| **ip-protocol** (*tcp \| udp \| udp-lite \| other*) | IP protocol type. |
| **src-l3-port** (*0-65535*) | Matching Layer3 source port. |
| **dst-l3-port** (*0-65535*) | Matching Layer3 destination port. |
| **ttl** (*0 \| 1 \| max \| other*) | Matching TTL field of the packet. |
| **dscp** (*0..63*) | Matching DSCP field of the packet. |
| **ecn** (*0..3*) | Matching ECN field of the packet. |
| **fragmented** (*yes \| no*) | Whether to match fragmented packets. |
| **first-fragment** (*yes \| no*) | YES matches not fragmented and the first fragments, NO matches other fragments. |
| **ipv6-src** (*IPv6/0..128*) | Matching source IPv6 address. |
| **ipv6-dst** (*IPv6/0..128*) | Matching destination IPv6 address. |
| **mac-isolation-profile** (*community1 \| community2 \| isolated \| promiscuous*) | Matches isolation profile based on UFDB. Valid only in the egress policy table. |
| **src-mac-addr-state** (*dynamic-station-move \| sa-found \| sa-not-found \| static-station-move*) | Defines whether to match packets with registered state - packets whose destination MAC address is in UFDB/MFDB/RFDB. Valid only in the egress policy table. |
| **flow-id** (*0..63*) |  |

### ACL rule action part

| Property | Description |
| :-- | :-- |
| <strong>action</strong> (<em>copy-to-cpu &#124; drop &#124; forward &#124;</em><em>redirect-to-cpu &#124; send-to-new-dst-ports</em>; Default: <br/><strong>forward</strong>) | <ul class="bullets"><li>copy-to-cpu - Packets are copied to the CPU if they match the ACL conditions.</li><li>drop - Packets are dropped if they match the ACL conditions.</li><li>forward - Packets are forwarded if they match the ACL conditions.</li><li>redirect-to-cpu - Packets are redirected to the CPU if they match the ACL conditions.</li><li>send-to-new-dst-ports - Packets are sent to new destination ports if they match the ACL conditions.</li></ul> |
| **new-dst-ports** (*ports,trunks*) | If the action is "send-to-new-dst-ports", then this property sets which ports/trunks are the new destinations. |
| **mirror-to** (*mirror0 \| mirror1*) | Mirroring destination for ACL packets. |
| **policer** (*policer*) | Applied ACL Policer for ACL packets. |
| **src-mac-learn** (*yes \| no*) | Whether to learn the source MAC of the matched ACL packets. Valid only in the ingress policy table. |
| **new-service-vid** (*0..4095*) | New service VLAN ID for ACL packets. |
| **new-service-pcp** (*0..7*) | New service PCP for ACL packets. |
| **new-service-dei** (*0..1*) | New service DEI for ACL packets. |
| **new-customer-vid** (*0..4095*) | New customer VLAN ID for ACL packets. If set to 4095, then traffic is dropped. |
| **new-customer-pcp** (*0..7*) | New customer PCP for ACL packets. |
| **new-customer-dei** (*0..1*) | New customer DEI for ACL packets. |
| **new-dscp** (*0..63*) | New DSCP for ACL packets. |
| **new-priority** (*0..15*) | New internal priority for ACL packets. |
| **new-drop-precedence** (*drop \| green \| red \| yellow*) | New internal drop precedence for ACL packets. |
| **new-registered-state** (*yes \| no*) | Whether to modify packet status. YES sets packet status to registered, NO - unregistered. Valid only in the ingress policy table. |
| **new-flow-id** (*0..63*) |  |

### Filter bypassing part for ACL packets

| Property | Description |
| :-- | :-- |
| **attack-filter-bypass** (*yes \| no*; Default: **no**) |  |
| **ingress-vlan-filter-bypass** (*yes \| no*; Default: **no**) | Allows bypassing ingress VLAN filtering in the VLAN table for matching packets. This applies only to the ingress policy table. |
| **egress-vlan-filter-bypass** (*yes \| no*; Default: **no**) | Allows bypassing egress VLAN filtering in the VLAN table for matching packets. This applies only to the ingress policy table. |
| **isolation-filter-bypass** (*yes \| no*; Default: **no**) | Allows bypassing the Isolation table for matching packets. This applies only to the ingress policy table. |
| **egress-vlan-translate-bypass** (*yes \| no*; Default: **no**) | Allows bypassing the egress VLAN translation table for matching packets. |

### ACL Policer

**Sub-menu:** `/interface/ethernet/switch/acl/policer`

| Property | Description |
| :-- | :-- |
| **name** (*string*; Default: **policerX**) | Name of the Policer used in ACL. |
| **yellow-rate** (*integer*) | Maximum data rate limit for packets with yellow drop precedence. |
| **yellow-burst** (*integer*; Default: **0**) | Maximum data rate which can be transmitted while the burst is allowed for packets with yellow drop precedence. |
| **red-rate** (*integer*; Default: **0**) | Maximum data rate limit for packets with red drop precedence. |
| **red-burst** (*integer*; Default: **0**) | Maximum data rate which can be transmitted while the burst is allowed for packets with red drop precedence. |
| **meter-unit** (*bit \| packet*; Default: **bit**) | Measuring units for ACL traffic rate. |
| **meter-len** (*layer-1 \| layer-2 \| layer-3*; Default: **layer-1**) | Packet classification which sets the packet byte length for metering.<ul class="bullets"><li>layer-1 - includes entire layer-2 frame + FCS + inter-packet gap + preamble.</li><li>layer-2 - includes layer-2 frame + FCS.</li><li>layer-3 - includes only layer-3 + ethernet padding without layer-2 header and FCS.</li></ul> |
| **color-awareness** (*yes \| no*; Default: **no**) | YES makes the policer take into account pre-colored drop precedence, NO - ignores drop precedence. |
| **bucket-coupling** (*yes \| no*; Default: **no**) |  |
| **yellow-action** (*drop \| forward \| remark*; Default: **drop**) | Performed action for exceeded traffic with yellow drop precedence. |
| **new-dei-for-yellow** (*0..1 \| remap*) | New DEI for yellow drop precedence packets. |
| **new-pcp-for-yellow** (*0..7 \| remap*) | New PCP for yellow drop precedence packets. |
| **new-dscp-for-yellow** (*0..63 \| remap*) | New DSCP for yellow drop precedence packets. |
| **red-action** (*drop \| forward \| remark*; Default: **drop**) | Performed action for exceeded traffic with red drop precedence. |
| **new-dei-for-red** (*0..1 \| remap*) | New DEI for red drop precedence packets. |
| **new-pcp-for-red** (*0..7 \| remap*) | New PCP for red drop precedence packets. |
| **new-dscp-for-red** (*0..63 \| remap*) | New DSCP for red drop precedence packets. |

## See also

---

- [CRS1xx/2xx series switches examples](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)
- [Basic VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching)
- [Bridge Hardware Offloading](/docs/bridging-and-switching/crs1xx-and-2xx-series-switches#bridge-hardware-offloading)
- [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)
- [IGMP Snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)
- [DHCP Snooping and Option 82](/docs/bridging-and-switching/crs1xx-and-2xx-series-switches#dhcp-snooping-and-dhcp-option-82)
- [MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)
- [Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
