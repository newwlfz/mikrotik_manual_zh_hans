---
title: "文档更新 - 2026 年 11 月 25 日"
date: 2026-11-25T00:00:00.000Z
slug: /changelog-2026-11-25
source: https://manual.mikrotik.com/changelog/changelog-2026-11-25
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 25 日"
---

2026 年 11 月 25 日文档变更摘要。

## 图片和资源管理 {#image--asset-management}

全站图片审查已用基于各页面自身配置绘制的 Mermaid 或 SVG 图替换手绘或不匹配的示意图，在 WinBox 4 中按各页面示例重新截图，并为图片添加了描述性的 alt 文本。

-   **[VPN 页面](/docs/virtual-private-networks/)**：拓扑图现在使用各页面配置中的地址。[L2TP](/docs/virtual-private-networks/l2tp/) 显示服务器 203.0.113.1 和客户端 203.0.113.2，办公网络为 192.168.88.0/24；[SSTP](/docs/virtual-private-networks/sstp/) 为同一对地址；[OpenVPN](/docs/virtual-private-networks/openvpn/) 为位于 203.0.113.1 的办公网络，地址池为 10.0.0.10 到 10.0.0.100。[IPsec 站点到站点](/docs/virtual-private-networks/ipsec/site-to-site/) 示意图替换了一张 WireGuard 图和一张服务器后方 LAN 有误的图。[PPPoE](/docs/virtual-private-networks/pppoe/) 新增了 PADI、PADO、PADR 与 PADS 交互、会话阶段及 PADT 的时序图。Confluence 导入时曾作为 PPPoE 拓扑链接的一张 DDoS 僵尸网络图已从所有版本中移除。
-   **[数据包流向](/docs/firewall-and-quality-of-service/packet-flow-in-routeros/)、[Filter](/docs/firewall-and-quality-of-service/firewall/filter/)**：链示意图和四张交换芯片示意图已重绘为 SVG 和 Mermaid，每条演练路径均以编号步骤高亮显示。此前显示未解释的 `HTB*` 的旧概览已替换为硬件卸载图，并新增一句说明：交换芯片转发的数据包不会到达 CPU。
-   **[Bonding 示例](/docs/high-availability-solutions/user-guides/bonding-examples/)、[HTB](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket/)、[队列大小](/docs/firewall-and-quality-of-service/queues/queue-size/)、[队列突发](/docs/firewall-and-quality-of-service/queues/queue-burst/)、[VRF](/docs/user-guides/routing-and-networking-protocols/vrf/)**：Bonding 图中两台路由器的地址原本互换，现已改为包含两条 EoIP 隧道的 Mermaid 图。HTB 树使用示例中的 `parent=ether1` 而非 `parent=Local-interface`。队列突发图表按表格给出的高度绘制 `max-limit`、`burst-threshold` 和 `limit-at`。VRF 图显示每条链路的 VRF，且 VRF 示例已更正：客户二的 CE1 为 10.4.4.5/24 并经 10.4.4.3 路由，PE2 地址带有前缀长度。
-   **[SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp/)、[NetFlow 分析](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow/netflow-analysis-with-elasticsearch/)、[VRRP](/docs/high-availability-solutions/vrrp/)、[DHCP Relay](/docs/network-management/dhcp/relay/)、[Web Proxy](/docs/network-management/proxy/web-proxy/)、[IGMP/MLD 侦听](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping/)**：已重绘为 Mermaid，并更正了图中文字。
-   **[RA Guard](/docs/bridging-and-switching/)**：图现在使用示例中的端口，ether1 为受信任的上行链路，ether2 到 ether4 为不受信任。原先包含 `Trusted RA=yes` 的损坏单格表格已改为包含 `trusted-ra=yes` 的代码块，重复的 DHCP snooping 警告也已删除。
-   **[Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch/)、[Graphing](/docs/diagnostics-monitoring-and-troubleshooting/graphing/)、[Clock](/docs/system-information-and-utilities/clock/)、[NTP](/docs/system-information-and-utilities/ntp/)、[Note](/docs/system-information-and-utilities/note/)、[Scheduler](/docs/system-information-and-utilities/scheduler/)、[TFTP](/docs/system-information-and-utilities/tftp/)、[Wake-on-LAN](/docs/system-information-and-utilities/wake-on-lan/)、[Supout.rif](/docs/getting-started/supout-rif/)**：已在 WinBox 4 中按页面示例重新截图，Graphing 截图现在显示带有数据的图表。
-   **[WebFig](/docs/management-tools/webfig/)**：Skin Designer 截图原先是无法辨认的窄条，现已按可读宽度重新截取；文本示例现在使用与截图一致的 MTU 间隔；皮肤设计示例也说明了其三张截图各自展示的内容。
-   **[Windows 上的 Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows/)、[蓝牙标签追踪](/docs/internet-of-things/bluetooth/user-guides/bluetooth-tag-tracking-mqtt-thingsboard/)**：每张图片都有描述其内容的 alt 文本，且文本与截图一致。
-   **[ThingsBoard Container](/docs/containers/user-guides/container-thingsboard-mqtt-http-server/)**：删除了两张几乎重复的截图，文本改为引用前面的截图。
-   **[WinBox legacy](/docs/management-tools/winbox-legacy/)、[CAPsMAN](/docs/wireless/abgn/capsman/)**：加载器没有“Secure mode”复选框，但有“Open In New Window”复选框；步骤不再提及截图中不存在的标注；CAPsMAN 图注已移到其描述的截图之前。
-   **[Wireless](/docs/wireless/)**：已添加 alt 文本、模糊处理 MAC 地址，并修正了各无线指南中的图标签。
-   **[Back To Home（远程回家）](/docs/network-management/cloud/back-to-home/)、[File Share](/docs/network-management/cloud/file-share/)、[User Manager](/docs/authentication-authorization-accounting/user-manager/)**：显示了邀请链接密钥、真实用户名或内部地址的截图已替换。可打印凭证卡片下方的图片原先是 Confluence 错误框而非凭证，现在显示默认模板的输出。

## 桥接与交换 {#bridging--switching}

-   **[生成树](/docs/bridging-and-switching/user-guides/spanning-tree-protocol/)，[Dot1X](/docs/authentication-authorization-accounting/dot1x/)**：被生成树阻塞的端口在 `/interface` 和 `/interface/bridge/port` 中带有注释 `blocked by stp`，等待 Dot1X 认证的端口带有注释 `blocked by dot1x`。链路断开时，这两条注释均不显示。
-   **[交换机 ACL](/docs/bridging-and-switching/switch-chip-features/)**：说明了交换机规则中的 `cpu-high-priority` 和 QoS 操作参数，以及 WinBox 规则计数器。

## 系统 {#system}

-   **[邻居发现](/docs/system-information-and-utilities/neighbor-discovery/)**：`discovered-by` 仅在邻居仍通过某协议宣告自身时才列出该协议，因此当邻居在某一协议上静默、但在另一协议上仍能监听到时，其条目会保留。`cdp-version=auto` 发送 CDPv2，并仅在邻居报告 CDPv1 时添加 CDPv1；`running` 字段显示邻居宣告的功能。

## 高可用性解决方案 {#high-availability-solutions}

-   **[PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier/)**: 该示例现在在默认配置下仍可正常工作。Mangle 规则仅匹配 `connection-mark=no-mark` 与 `connection-state=new`，因此分类只运行一次。默认 fasttrack 规则需要 `connection-mark=no-mark`，否则其连接会跳过路由标记并从 main 表离开。两个提供商接口都加入 `WAN` 接口列表，新增的可选小节涵盖 `input` 和 `output` 链中路由器自身的连接。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr/)**：新增“备份并更换服务器”章节。客户端与服务器的本地 ID 配对，而不是与其地址或硬件配对，因此在另一台设备上恢复的二进制备份会获得新的本地 ID，客户端虽保持配对但会断开连接。该过程会将备用地址添加到客户端的 `controller-addresses`，保存 `/cmr/export show-sensitive`，在替换设备上安装 `cmr`，导入该文件并检查设备和客户端列表。若没有保存的本地 ID，请执行 `/cmr/client/forget`，然后重新配对客户端。

## 入门 {#getting-started}

-   **[IPv6 地址](/docs/getting-started/networking-fundamentals/ipv6-addresses/)**：明确了 IPv6 链路本地地址设置，并给出对应的 `/ipv6/address` 和 `/ipv6/settings` 行。

## 简介 {#introduction}

-   **[简介](/docs/introduction/)**：新增了 MikroTik 支持请求流程的说明。

## 硬件 {#hardware}

-   **硬件快速指南**：一批快速指南已完成处理并生成了 PDF。
