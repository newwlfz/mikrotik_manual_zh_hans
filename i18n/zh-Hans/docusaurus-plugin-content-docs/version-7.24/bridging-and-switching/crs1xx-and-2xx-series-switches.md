---
title: "CRS1xx and 2xx series switches"
description: 'The page introduces MikroTik RouterOS CRS1xx and 2xx series switches, highlighting their high-performance features including Layer 2/3 switching, VLAN support, QoS tools, mirroring capabilities, and port isolation options. It details model differences, technical specifications like CPU speed and jumbo frame sizes, and provides abbreviations for VLAN-related terms.'
tags:
  - 'vlan'
  - 'qos'
  - 'switching'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/crs1xx-and-2xx-series-switches
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T11:49:33.698Z"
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

| Property | Description |
| :-- | :-- |
| **qos-scheme-precedence** (*da-based \| dscp-based \| ingress-acl-based \| pcp-based \| protocol-based \| sa-based \| vlan-based*; Default: **pcp-based, sa-based, da-based, dscp-based, protocol-based, vlan-based**) | Specifies applied QoS assignment schemes on the ingress of the port.<ul class="bullets"><li>da-based</li><li>dscp-based</li><li>ingress-acl-based</li><li>pcp-based</li><li>protocol-based</li><li>sa-based</li><li>vlan-based</li></ul> |
| **pcp-or-dscp-based-qos-change-dei** (*yes \| no*; Default: **no**) | Enables or disables PCP or DSCP based DEI change on the port. |
| **pcp-or-dscp-based-qos-change-pcp** (*yes \| no*; Default: **no**) | Enables or disables PCP or DSCP based PCP change on the port. |
| **pcp-or-dscp-based-qos-change-dscp** (*yes \| no*; Default: **no**) | Enables or disables PCP or DSCP based DSCP change on the port. |
| **dscp-based-qos-dscp-to-dscp-mapping** (*yes \| no*; Default: **yes**) | Enables or disables DSCP to internal DSCP mapping on the port. |
| **pcp-based-qos-drop-precedence-mapping** (*PCP/DEI-range:drop-precedence*; Default: **0-15:green**) | The new value of drop precedence for the PCP/DEI to drop precedence (drop \| green \| red \| yellow) mapping. Multiple mappings are allowed separated by a comma e.g. "0-7:yellow,8-15:red". |
| **pcp-based-qos-dscp-mapping** (*PCP/DEI-range:DEI*; Default: **0-15:0**) | The new value of DSCP for the PCP/DEI to DSCP (0..63) mapping. Multiple mappings are allowed separated by a comma e.g. "0-7:25,8-15:50". |
| **pcp-based-qos-dei-mapping** (*PCP/DEI-range:DEI*; Default: **0-15:0**) | The new value of DEI for the PCP/DEI to DEI (0..1) mapping. Multiple mappings are allowed separated by a comma e.g. "0-7:0,8-15:1". |
| **pcp-based-qos-pcp-mapping** (*PCP/DEI-range:DEI*; Default: **0-15:0**) | The new value of PCP for the PCP/DEI to PCP (0..7) mapping. Multiple mappings are allowed separated by a comma e.g. "0-7:3,8-15:4". |
| **pcp-based-qos-priority-mapping** (*PCP/DEI-range:DEI*; Default: **0-15:0**) | The new value of internal priority for the PCP/DEI to priority (0..15) mapping. Multiple mappings are allowed separated by a comma e.g. "0-7:5,8-15:15". |

| Property | Description |
| :-- | :-- |
| **priority-to-queue** (*priority-range:queue*; Default: **0-15:0,1:1,2:2,3:3**) | Internal priority (0..15) mapping to queue (0..7) per port. |
| <strong>per-queue-scheduling</strong> (<em>Scheduling-type:Weight</em>; Default: <strong>wrr-group0:1,wrr-group0:2,wrr-group0:4,wrr-group0:8,wrr-group0:16,wrr-group0:32,</strong><br/><strong>wrr-group0:64,wrr-group0:128</strong>) | Set port to use either strict or weighted round robin policy for traffic shaping for each queue group; each queue is separated by a comma. |

| Property | Description |
| :-- | :-- |
| <strong>ingress-customer-tpid-override</strong> (<em>yes &#124; no</em>; Default:<strong>!ingress-customer-tpid-override</strong>) <br/><strong>ingress-customer-tpid</strong> (<em>0..10000</em>; Default: <strong>0x8100</strong>) | Ingress customer TPID override allows accepting specific frames with a custom customer tag TPID. The default value is for the tag of 802.1Q frames. |
| <strong>egress-customer-tpid-override</strong> (<em>yes &#124; no</em>; Default: <strong>!egress-customer-tpid-override</strong>) <strong>egress-customer-tpid</strong> (<em>0..10000</em>; Default: <br/><strong>0x8100</strong>) | Egress customer TPID override allows custom identification for egress frames with a customer tag. The default value is for the tag of 802.1Q frames. |
| <strong>ingress-service-tpid-override</strong> (<em>yes &#124; no</em>; Default: <strong>!ingress-service-tpid-override</strong>) <br/><strong>ingress-service-tpid</strong> (<em>0..10000</em>; Default: <strong>0x88A8</strong>) | Ingress service TPID override allows accepting specific frames with a custom service tag TPID. The default value is for the service tag of 802.1AD frames. |
| <strong>egress-service-tpid-override</strong> (<em>yes &#124; no</em>; Default: <strong>!egress-service-tpid-override</strong>) <strong>egress-service-tpid</strong> (<em>0..10000</em>; Default: <br/><strong>0x88A8</strong>) | Egress service TPID override allows custom identification for egress frames with a service tag. The default value is for the service tag of 802.1AD frames. |

| Property | Description |
| :-- | :-- |
| **custom-drop-counter-includes** (*counters*; Default: **none**) | Custom include to count dropped packets for switch port custom-drop-packet counter.<ul><li><strong>device-loopback</strong></li><li><strong>fdb-hash-violation</strong></li><li><strong>exceeded-port-learn-limitation</strong></li><li><strong>dynamic-station-move</strong></li><li><strong>static-station-move</strong></li><li><strong>ufdb-source-drop</strong></li><li><strong>host-source-drop</strong></li><li><strong>unknown-host</strong></li><li><strong>ingress-vlan-filtered</strong></li></ul> |
| **queue-custom-drop-counter0-includes** (*counters*; Default: **none**) | Custom include to count dropped packets for switch port tx-queue-custom0-drop-packet and bytes for tx-queue-custom0-drop-byte counter. <br/><ul><li><strong>red</strong></li><li><strong>yellow</strong></li><li><strong>green</strong></li><li><strong>queue0</strong></li><li><strong>...</strong></li><li><strong>queue7</strong></li></ul> |
| **queue-custom-drop-counter1-includes** (*counters*; Default: **none**) | Custom include to count dropped packets for switch port tx-queue-custom1-drop-packet and bytes for tx-queue-custom1-drop-byte counter. <br/><ul><li><strong>red</strong></li><li><strong>yellow</strong></li><li><strong>green</strong></li><li><strong>queue0</strong></li><li><strong>...</strong></li><li><strong>queue7</strong></li></ul> |
| **policy-drop-counter-includes** (*counters*; Default: **none**) | Custom include to count dropped packets for switch port policy-drop-packet counter.<ul><li><strong>ingress-policing</strong></li><li><strong>ingress-acl</strong></li><li><strong>egress-policing</strong></li><li><strong>egress-acl</strong></li></ul> |

## Forwarding Databases

---

### Unicast FDB

The unicast forwarding database supports up to 16K MAC entries.

**Sub-menu:** `/interface/ethernet/switch/unicast-fdb`

| Property | Description |
| :-- | :-- |
| **action** (*action*; Default: **forward**) | Action for UFDB entry:<ul class="bullets"><li>dst-drop - Packets are dropped when their destination MAC matches the entry.</li><li>dst-redirect-to-cpu - Packets are redirected to the CPU when their destination MAC matches the entry.</li><li>forward - Packets are forwarded.</li><li>src-and-dst-drop - Packets are dropped when their source MAC or destination MAC matches the entry.</li><li>src-and-dst-redirect-to-cpu - Packets are redirected to CPU when their source MAC or destination MAC matches the entry.</li><li>src-drop - Packets are dropped when their source MAC matches the entry.</li><li>src-redirect-to-cpu - Packets are redirected to the CPU when their source MAC matches the entry.</li></ul> |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables Unicast FDB entry. |
| **isolation-profile** (*community1 \| community2 \| isolated \| promiscuous*; Default: **promiscuous**) | MAC level isolation profile. |
| **mac-address** (*MAC address*) | The action command applies to the packet when the destination MAC or source MAC matches the entry. |
| **mirror** (*yes \| no*; Default: **no**) | Enables or disables mirroring based on source MAC or destination MAC. |
| **port** (*port*) | Matching port for the Unicast FDB entry. |
| **qos-group** (*none*; Default: **none**) | Defined QoS group from the QoS group menu. |
| **svl** (*yes \| no*; Default: **no**) | Unicast FDB learning mode:<ul class="bullets"><li>Shared VLAN Learning (svl) - learning/lookup is based on MAC addresses - not on VLAN IDs.</li><li>Independent VLAN Learning (ivl) - learning/lookup is based on both MAC addresses and VLAN IDs.</li></ul> |
| **vlan-id** (*0..4095*) | Unicast FDB lookup/learning VLAN id. |

### Multicast FDB

CRS125 switch-chip supports up to 1024 entries in the MFDB for multicast forwarding. For each multicast packet, destination MAC or destination IP lookup is performed in the MFDB. MFDB entries are not automatically learned and can only be configured.

**Sub-menu:** `/interface/ethernet/switch/multicast-fdb`

| Property | Description |
| :-- | :-- |
| **address** (*X.X.X.X \| XX:XX:XX:XX:XX:XX*) | Matching IP address or MAC address for multicast packets. |
| **bypass-vlan-filter** (*yes \| no*; Default: **no**) | Allows bypassing VLAN filtering for matching multicast packets. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables Multicast FDB entry. |
| **ports** (*ports*) | Member ports for multicast traffic. |
| **qos-group** (*none*; Default: **none**) | Defined QoS group from QoS group menu. |
| **svl** (*yes \| no*; Default: **no**) | Multicast FDB learning mode:<ul class="bullets"><li>Shared VLAN Learning (svl) - learning/lookup is based on MAC addresses - not on VLAN IDs.</li><li>Independent VLAN Learning (ivl) - learning/lookup is based on both MAC addresses and VLAN IDs.</li></ul> |
| **vlan-id** (*0..4095*; Default: **0**) | Multicast FDB lookup VLAN ID. If the VLAN learning mode is IVL, VLAN id is lookup id, otherwise VLAN id = 0. |

### Reserved FDB

Cloud Router Switch supports 256 RFDB entries. Each RFDB entry can store either a Layer2 unicast or multicast MAC address with specific commands.

**Sub-menu:** `/interface/ethernet/switch/reserved-fdb`

| Property | Description |
| :-- | :-- |
| **action** (*copy-to-cpu \| drop \| forward \| redirect-to-cpu*; Default: **forward**) | Action for RFDB entry:<ul class="bullets"><li>copy-to-cpu - Packets are copied to the CPU when their destination MAC matches the entry.</li><li>drop - Packets are dropped when their destination MAC matches the entry.</li><li>forward - Packets are forwarded when their destination MAC matches the entry.</li><li>redirect-to-cpu - Packets are redirected to the CPU when their destination MAC matches the entry.</li></ul> |
| **bypass-ingress-port-policing** (*yes \| no*; Default: **no**) | Allows bypassing Ingress Port Policer for matching packets. |
| **bypass-ingress-vlan-filter** (*yes \| no*; Default: **no**) | Allows bypassing VLAN filtering for matching packets. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables Reserved FDB entry. |
| **mac-address** (*MAC address*; Default: **00:00:00:00:00:00**) | Matching MAC address for Reserved FDB entry. |
| **qos-group** (*none*; Default: **none**) | Defined QoS group from QoS group menu. |

## VLAN

---

### VLAN Table

The VLAN table supports 4096 VLAN entries for storing VLAN member information as well as other VLAN information such as QoS, isolation, forced VLAN, learning, and mirroring.

**Sub-menu:** `/interface/ethernet/switch/vlan`

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Indicates whether the VLAN entry is disabled. Only the enabled entry is applied to the lookup process and forwarding decision. |
| **flood** (*yes \| no*; Default: **no**) | Enables or disables forced VLAN flooding per VLAN. If the feature is enabled, the result of the destination MAC lookup in the UFDB or MFDB is ignored, <br/>and the packet is forced to flood in the VLAN. |
| **ingress-mirror** (*yes \| no*; Default: **no**) | Enables the ingress mirror per VLAN to support the VLAN-based mirror function. |
| **learn** (*yes \| no*; Default: **yes**) | Enables or disables source MAC learning for VLAN. |
| **ports** (*ports*) | Member ports of the VLAN. |
| **qos-group** (*none*; Default: **none**) | Defined QoS group from the QoS group menu. |
| **svl** (*yes \| no*; Default: **no**) | FDB lookup mode for lookup in UFDB and MFDB.<ul class="bullets"><li>Shared VLAN Learning (svl) - learning/lookup is based on MAC addresses - not on VLAN IDs.</li><li>Independent VLAN Learning (ivl) - learning/lookup is based on both MAC addresses and VLAN IDs.</li></ul> |
| **vlan-id** (*0..4095*) | VLAN ID of the VLAN member entry. |

### Egress VLAN Tag

Egress packets can be assigned different VLAN tag formats. The VLAN tags can be removed, added, or left as is when the packet is sent to the egress port (destination port). Each port has dedicated control of the egress VLAN tag format. The tag formats include:

- Untagged
- Tagged
- Unmodified

The Egress VLAN Tag table includes 4096 entries for VLAN tagging selection.

**Sub-menu:** `/interface/ethernet/switch/egress-vlan-tag`

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables the Egress VLAN Tag table entry. |
| **tagged-ports** (*ports*) | Ports that are tagged in egress. |
| **vlan-id** (*0..4095*) | VLAN ID which is tagged in egress. |

### Ingress/Egress VLAN Translation

The Ingress VLAN Translation table allows for up to 15 entries for each port. One or multiple fields can be selected from the packet header for lookup in the Ingress VLAN Translation table. The S-VLAN or C-VLAN or both configured in the first matched entry are assigned to the packet.

**Sub-menu:** `/interface/ethernet/switch/ingress-vlan-translation, /interface/ethernet/switch/egress-vlan-translation`

| Property | Description |
| :-- | :-- |
| **customer-dei** (*0..1*; Default: **none**) | Matching DEI of the customer tag. |
| **customer-pcp** (*0..7*; Default: **none**) | Matching PCP of the customer tag. |
| **customer-vid** (*0..4095*; Default: **none**) | Matching the VLAN ID of the customer tag. |
| **customer-vlan-format** (*any \| priority-tagged-or-tagged \| tagged \| untagged-or-tagged*; Default:**any**) | Type of frames with customer tag for which VLAN translation rule is valid. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables VLAN translation entry. |
| **new-customer-vid** (*0..4095*; Default: **none**) | The new customer VLAN ID replaces the matching customer VLAN ID. If set to 4095 and ingress VLAN translation is used, then traffic is dropped. |
| **new-service-vid** (*0..4095*; Default: **none**) | The new service VLAN ID replaces the matching service VLAN ID. |
| **pcp-propagation** (*yes \| no*; Default: **no**) | Enables or disables PCP propagation.<ul class="bullets"><li>If the port type is Edge, the customer PCP is copied from the service PCP.</li><li>If the port type is Network, the service PCP is copied from the customer PCP.</li></ul> |
| **ports** (*ports*) | Matching switch ports for VLAN translation rule. |
| **protocol** (*protocols*; Default: **none**) | Matching Ethernet protocol. *(only for Ingress VLAN Translation)* |
| **sa-learning** (*yes \| no*; Default: **no**) | Enables or disables source MAC learning after VLAN translation. *(only for Ingress VLAN Translation)* |
| **service-dei** (*0..1*; Default: **none**) | Matching DEI of the service tag. |
| **service-pcp** (*0..7*; Default: **none**) | Matching PCP of the service tag. |
| **service-vid** (*0..4095*; Default: **none**) | Matching VLAN ID of the service tag. |
| **service-vlan-format** (*any \| priority-tagged-or-tagged \| tagged \| untagged-or-tagged*; Default:**any**) | Type of frames with service tag for which VLAN translation rule is valid. |

Below is a table of traffic that triggers a rule that has a certain VLAN format set; note that traffic that is tagged with VLAN ID 0 is a special case that is also taken into account.

| Property | Description |
| :-- | :-- |
| **any** | Accepts:<ul><li>Untagged traffic</li><li>Tagged traffic</li><li>Tagged traffic with priority set</li><li>VLAN 0 traffic</li><li>VLAN 0 traffic with priority set</li></ul> |
| **priority-tagged-or-tagged** | Accepts:<ul><li>Tagged traffic</li><li>Tagged traffic with priority set</li><li>VLAN 0 traffic</li><li>VLAN 0 traffic with priority set</li></ul> |
| **tagged** | Accepts:<ul><li>Tagged traffic</li><li>Tagged traffic with priority set</li></ul> |
| **untagged-or-tagged** | Accepts:<ul><li>Untagged traffic</li><li>Tagged traffic</li><li>Tagged traffic with priority set</li></ul> |

:::danger
If `VLAN-format` is set to `any`, then `customer-vid``/``service-vid` set to `0` will trigger the switch rule with VLAN 0 traffic. In this case, the switch rule will be looking for untagged traffic or traffic with a VLAN 0 tag, and only `untagged-or-tagged` will filter out VLAN 0 traffic.
:::

### Protocol Based VLAN

The Protocol Based VLAN table is used to assign VID and QoS attributes to related protocol packets per port.

**Sub-menu:** `/interface/ethernet/switch/protocol-based-vlan`

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables Protocol Based VLAN entry. |
| **frame-type** (*ethernet \| llc \| rfc-1042*; Default: **ethernet**) | Encapsulation type of the matching frames. |
| **new-customer-vid** (*0..4095*; Default: **0**) | The new customer VLAN ID replaces the original customer VLAN ID for the specified protocol. If set to 4095, then traffic is dropped. |
| **new-service-vid** (*0..4095*; Default: **0**) | The new service VLAN ID replaces the original service VLAN ID for the specified protocol. |
| **ports** (*ports*) | Matching switch ports for Protocol-based VLAN rule. |
| **protocol** (*protocol*; Default: **0**) | Matching protocol for Protocol-based VLAN rule. |
| **qos-group** (*none*; Default: **none**) | Defined QoS group from the QoS group menu. |
| **set-customer-vid-for** (*all \| none \| tagged \| untagged-or-priority-tagged*; Default: **all**) | Customer VLAN ID assignment command for different packet types. |
| **set-qos-for** (*all \| none \| tagged \| untagged-or-priority-tagged*; Default: **none**) | Frame type for which QoS assignment command applies. |
| **set-service-vid-for** (*all \| none \| tagged \| untagged-or-priority-tagged*; Default: **all**) | Service VLAN ID assignment command for different packet types. |

### MAC Based VLAN

MAC Based VLAN table is used to assign a VLAN based on the source MAC.

**Sub-menu:** `/interface/ethernet/switch/mac-based-vlan`

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables MAC Based VLAN entry. |
| **new-customer-vid** (*0..4095*; Default: **0**) | The new customer VLAN ID replaces the original service VLAN ID for matched packets. If set to 4095, then traffic is dropped. |
| **new-service-vid** (*0..4095*; Default: **0**) | The new service VLAN ID replaces the original service VLAN ID for matched packets. |
| **src-mac-address** (*MAC address*) | Matching source MAC address for MAC based VLAN rule. |

:::warning
All CRS1xx/2xx series switches support up to 1024 MAC Based VLAN table entries.
:::

### 1:1 VLAN Switching

1:1 VLAN switching can be used to replace the regular L2 bridging for matched packets. When a packet hits a 1:1 VLAN switching table entry, the destination port information in the entry is assigned to the packet. The matched destination information in the UFDB and MFDB entries no longer applies to the packet.

**Sub-menu:** `/interface/ethernet/switch/one2one-vlan-switching`

| Property | Description |
| :-- | :-- |
| **customer-vid** (*0..4095*; Default: **0**) | Matching customer VLAN id for 1:1 VLAN switching. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables the 1:1 VLAN switching table entry. |
| **dst-port** (*port*) | Destination port for matched 1:1 VLAN switching packets. |
| **service-vid** (*0..4095*; Default: **0**) | Matching customer VLAN id for 1:1 VLAN switching. |

## Port Isolation/Leakage

---

The CRS switches support flexible multi-level isolation features, which can be used for user access control, traffic engineering and advanced security and network management. The isolation features provide an organized fabric structure allowing the user to easily program and control the access by port, MAC address, VLAN, protocol, flow, and frame type. The following isolation and leakage features are supported:

- Port-level isolation
- MAC-level isolation
- VLAN-level isolation
- Protocol-level isolation
- Flow-level isolation
- Free combination of the above

Port-level isolation supports different control schemes on the source port and destination port. Each entry can be programmed with access control for either the source port or the destination port.

- When the entry is programmed with source port access control, the entry is.

applied to the ingress packets.

- When the entry is programmed with destination port access control, the entry

is applied to the egress packets.

Port leakage allows bypassing egress VLAN filtering on the port. A leaky port is allowed to access other ports for various applications such as security, network control, and management. Note: When both isolation and leakage are applied to the same port, the port is isolated.

**Sub-menu:** `/interface/ethernet/switch/port-isolation`

**Sub-menu:** `/interface/ethernet/switch/port-leakage`

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables port isolation/leakage entry. |
| **flow-id** (*0..63*; Default: **none**) |  |
| **forwarding-type** (*bridged; routed*; Default: **bridged,routed**) | Matching traffic forwarding type on Cloud Router Switch. |
| **mac-profile** (*community1 \| community2 \| isolated \| promiscuous*; Default: **none**) | Matching MAC isolation/leakage profile. |
| **port-profile** (*0..31*; Default: **none**) | Matching Port isolation/leakage profile. |
| **ports** (*ports*; Default: **none**) | Isolated/leaked ports. |
| **protocol-type** (*arp; nd; dhcpv4; dhcpv6; ripv1*; Default: **arp,nd,dhcpv4,dhcpv6,ripv1**) | Included protocols for isolation/leakage. |
| **registration-status** (*known; unknown*; Default: **known,unknown**) | Registration status for matching packets. Known ones are present in UFDB and MFDB, and unknown ones are not. |
| **traffic-type** (*unicast; multicast; broadcast*; Default: **unicast,multicast,broadcast**) | Matching traffic type. |
| **type** (*dst \| src*; Default: **src**) | Lookup type of the isolation/leakage entry:<ul class="bullets"><li>src - Entry applies to ingress packets of the ports.</li><li>dst - Entry applies to egress packets of the ports.</li></ul> |
| **vlan-profile** (*community1 \| community2 \| isolated \| promiscuous*; Default: **none**) | Matching VLAN isolation/leakage profile. |

## Trunking

---

Trunking in the Cloud Router Switches provides static link aggregation groups with hardware automatic failover and load balancing. IEEE802.3ad and IEEE802.1ax compatible Link Aggregation Control Protocol is not supported. Up to 8 Trunk groups are supported with up to 8 Trunk member ports per Trunk group. CRS Port Trunking calculates transmit-hash based on all of the following parameters: L2 src-dst MAC + L3 src-dst IP + L4 src-dst Port.

**Sub-menu:** `/interface/ethernet/switch/trunk`

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables port trunking entry. |
| **member-ports** (*ports*) | Member ports of the Trunk group. |
| **name** (*string value*; Default: **trunkX**) | Name of the Trunk group. |

## Quality of Service

---

### Shaper

Traffic shaping restricts the rate and burst size of the flow which is transmitted out from the interface. The shaper is implemented by a token bucket. If the packet exceeds the maximum rate or the burst size, which means not enough tokens for the packet, the packet is stored in the buffer until there are enough tokens to transmit it.

**Sub-menu:** `/interface/ethernet/switch/shaper`

| Property | Description |
| :-- | :-- |
| **burst** (*integer*; Default: **100k**) | Maximum data rate which can be transmitted while the burst is allowed. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables traffic shaper entry. |
| **meter-unit** (*bit \| packet*; Default: **bit**) | Measuring units for traffic shaper rate. |
| **port** (*port*) | Physical port for traffic shaper. |
| **rate** (*integer*; Default: **1M**) | Maximum data rate limit. |
| **target** (*port \| queueX \| wrr-groupX*; Default: **port**) | Three levels of shapers are supported on each port (including CPU port):<ul class="bullets"><li>Port level - Entry applies to the port of the switch-chip.</li><li>WRR group level - Entry applies to one of the 2 Weighted Round Robin queue groups (wrr-group0, wrr-group1) on the port.</li><li>Queue level - Entry applies to one of the 8 queues (queue0 - queue7) on the port.</li></ul> |

### Ingress Port Policer

**Sub-menu:** `/interface/ethernet/switch/ingress-port-policer`

| Property | Description |
| :-- | :-- |
| **burst** (*integer*; Default: **100k**) | Maximum data rate which can be transmitted while the burst is allowed. |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables ingress port policer entry. |
| **meter-len** (*layer-1 \| layer-2 \| layer-3*; Default: **layer-1**) | Packet classification which sets the packet byte length for metering.<ul class="bullets"><li>layer-1 - includes the entire layer-2 frame + FCS + inter-packet gap + preamble.</li><li>layer-2 - includes the layer-2 frame + FCS.</li><li>layer-3 - includes only the layer-3 + ethernet padding without the layer-2 header and FCS.</li></ul> |
| **meter-unit** (*bit \| packet*; Default: **bit**) | Measuring units for traffic ingress port policer rate. |
| **new-dei-for-yellow** (*0..1 \| remap*; Default: **none**) | Remarked DEI for exceeded traffic if yellow-action is remark. |
| **new-dscp-for-yellow** (*0..63 \| remap*; Default: **none**) | Remarked DSCP for exceeded traffic if yellow-action is remark. |
| **new-pcp-for-yellow** (*0..7 \| remap*; Default: **none**) | Remarked PCP for exceeded traffic if yellow-action is remark. |
| **packet-types** (*packet-types*; Default: **all types from the description**) | Matching packet types for which the ingress port policer entry is valid. |
| **port** (*port*) | Physical port or trunk for the ingress port policer entry. |
| **rate** (*integer*) | Maximum data rate limit. |
| **yellow-action** (*drop \| forward \| remark*; Default: **drop**) | Performed action for exceeded traffic. |

### QoS Group

The global QoS group table is used for VLAN-based, Protocol-based, and MAC-based QoS group assignment configuration.

**Sub-menu:** `/interface/ethernet/switch/qos-group`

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
